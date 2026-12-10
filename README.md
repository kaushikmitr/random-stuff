
# KV Placement Policy Framework in EPP

Kaushik Mitra · Dec 9, 2026

## Summary

- **Premise:** Agent sessions come back predictably, but llm-d acts on KV only when a request arrives: nothing moves, keeps or drops a session's KV ahead of its next turn, and different workloads want different policies for doing so.
- **Proposal:** A policy framework in EPP: KV locations in the data layer, pluggable policies that decide what should happen to KV and emit it as intents (migrate, retain, demote, release), one executor that executes those intents within budgets, and one backend for each type of location, such as engine CPU offload or node pools.
- **Next steps:** Ship a thin slice first, session retention on engine CPU offload through every layer, which works with vLLM today; then out-of-band actions, then more kinds of location (see Rollout).

Build a framework in EPP for programmable KV placement and lifecycle management. Deployments plug in their own policies for what KV to move, retain, demote or release, and when, without the framework prescribing an algorithm, optimization objective or workload assumption.

The framework separates three concerns, and reuses EPP's existing data layer and plugin model for all of them:

- **Policy plugins** decide what should happen, including intent ordering and precedence, and emit intents.
- **The executor** executes those intents safely, enforcing budgets, managing operation lifecycles and reporting outcomes. Queueing, scheduling, retries and concurrency control are executor implementation choices.
- **Backend plugins**, one per kind of KV location, translate intents into operations on that location: an engine's CPU offload, a node's shared pool, or a fleet-wide store.

Policies can be rules in config, run by a built-in rules plugin, or custom Go. A deployment can mix the two, with at most one policy per kind: for example, retention as rules and placement in Go.

It lands in three steps: session retention on engine CPU offload through every layer, then actions with no request in flight, then more kinds of location (see Rollout).

This doc defines the framework's contracts, not a placement algorithm. The policies and config below show how a policy can use the framework; they are not requirements on every policy.

## Context

The mechanisms for acting on KV ahead of a request already exist. vLLM carries the KV hint envelope (#53423), handles `cpu.retain` and `cpu.release` / `cpu.invalidate` leases on its CPU offload tier (#70151, #71189), and forwards `kv.*` actions untouched through its secondary-tier adapter (#53624), where at least one vLLM secondary tier handles `kv.fetch` in the version vLLM CI pins today and implements the full `kv.*` set (`kv.evict_on_fetch`, `kv.prefetch`, `kv.move`, `kv.no_retain`, `kv.invalidate`) on its main branch. llm-d-router #2409 proposes P2P migration on vLLM's own offloading connector, and llm-d #3047 adds shared node pools as another place blocks can land.

What's missing is the layer that decides when to use those actions: where policies run, what they see, and how their decisions reach a tier safely. Different workloads want different policies, so that layer has to let anyone plug in their own. That is this doc.

A side benefit of modelling locations: today the router credits a hit in a shared tier (a shared store, or a #3047 node pool) only to the pod that wrote it, because it tracks prefixes per pod. Knowing which engines can read each location fixes that too (llm-d-router #2586 tried node and pool identities for it and was closed unmerged).

It is also where the [Agent Substrate x llm-d co-design](https://docs.google.com/document/d/1LoRJpnDmBof1hgrDYo0T_aYr9jYO7ubMhiL1Ybmd2Mg/edit?resourcekey=0-As34s4cNFZxGDH7UjYQAPg) ideas for KV would run in llm-d (demoting KV during long tool calls, warming it on resume, copying a parent prefix on forks), in line with that doc's principle that only the router directs KV placement.

## The framework

![KV placement framework: policies decide, the executor acts, backends reach the locations](kv-placement-framework.png)

The configured policies share one data layer. The executor is the only part that reaches a KV location, so a badly behaved policy can spend its budget but can't hoard memory or flood the network. Placement and retention actions manage secondary tiers (engine CPU offload, node pools, shared stores); GPU HBM remains engine-managed and is observed read-only via KV events for routing.

### KV locations

A KV location is a place where blocks live. The KV index already tracks blocks per pod and tier from KV events. Locations add two things to it:

1. **A location identity,** so a policy can name a location ("retain at engine-7's CPU tier").
2. **Who can read it.** For an engine's own CPU offload that is just the engine; for shared tiers (step 3) it is every engine on the node or in the pool, from topology.

```go
// KVLocation is one place KV blocks can live. Illustrative.
type KVLocation struct {
    ID         LocationID   // stable identity, e.g. "engine-7/cpu" or "node-a/pool"
    Kind       LocationKind // engine-cpu, node-pool or store; selects the backend
    Tier       Tier         // from KV events (cpu, storage, ...); the scorer weights it
    Readers    []EndpointID // engines that can read it; only the owner for engine CPU
    Generation uint64       // the instance behind it; residency is cleared when it changes
}
```

`KVLocation` does not replace the KV index's `PodEntry`. Each index entry keeps its per-block fields (`Speculative`, KV cache group); its pod plus tier (`PodIdentifier`, `DeviceTier`) map to one `KVLocation`, which holds the per-location fields. `ID` and `Tier` name what the index already has; `Readers` and `Generation` are new. The two connect by key: a location registry maps each entry's pod plus tier to its `KVLocation`, so scoring and policies go from a block's entries to their locations, readers and backends. A shared tier's events have no pod, so its entries carry the location's ID in place of a pod (`node-a/pool`), and the registry expands that one entry to all its readers. Which blocks a location holds stays in the KV index. Tier weights stay a scorer parameter.

A location's `Kind` picks the backend plugin that acts on it: every `engine-cpu` location, whichever engine, goes through the same engine backend. The backend advertises which actions it supports. Adding a tier means adding a backend and having its owner emit KV events. When a move needs a source, the policy picks it; the wire action goes to the source (`kv.prefetch`/`kv.move`) or the destination (#2409). A shared store can also stay unindexed: policies can still migrate from it, and the hit shows up once the blocks land in an engine's CPU tier.

### KV policies

A KV policy is a plugin that decides what should happen to KV and when. It reads what the data layer knows (KV locations, prefix matches, session state, load), runs when a trigger fires (an EPP hook, a lifecycle signal or a periodic tick), and returns intents. It never calls a location itself.

```go
// KVPlacementPolicy decides what should happen to KV. Illustrative.
type KVPlacementPolicy interface {
    Kind() PolicyKind                                 // retention or placement; at most one of each
    Triggers() []TriggerType                          // which triggers it runs on
    Decide(ctx context.Context, t Trigger, s Snapshot) []Intent
}

// Intent names an outcome at a location; it says nothing about how to get there.
type Intent struct {
    Action   Action       // retain, demote, release, migrate, cancel
    Blocks   []BlockHash
    Target   LocationID   // where the outcome applies
    Source   LocationID   // for migrate: where to copy from, chosen by the policy
    Move     bool         // for migrate: release the source once the target is confirmed
    Lease    *Lease       // for retain: priority and TTL
    Revision uint64       // newer intents for the same session supersede older ones
}
```

#### Intents

Policies express outcomes; backends choose the operations.

| Intent | Meaning |
| :---- | :---- |
| `retain` | Keep KV available for a bounded time: a priority plus TTL lease, not a hard pin |
| `demote` | Lower retention priority so KV can be evicted sooner; not the same as release |
| `release` | Remove KV from a location |
| `migrate` (copy) | Establish residency at another location, keeping the source |
| `migrate` (move) | Establish residency at another location, then release the source |
| `cancel` | Withdraw a pending intent; an operation already running is stopped where the backend supports cancellation |

`migrate` works across pods and nodes, and between tiers (staging from a shared store into an engine's CPU tier, or flushing a CPU tier to a store). A `migrate` may carry an initial `retain` at the destination so prefetched blocks survive until the next turn. Request-time fetch is not a policy intent: it stays with routing (the existing `p2p-source-producer`), and the executor only carries it inline.

### Wire format and delivery

The vLLM engine backend speaks vLLM's KV hint envelope (vLLM RFC #53421). vLLM handles `cpu.*` actions on its CPU offload tier and forwards `kv.*` actions through its secondary-tier adapter (#53624) without reading them. The backend translates each intent into an envelope action:

| Intent | Envelope action | Received by | Meaning and status |
| :---- | :---- | :---- | :---- |
| `retain` | `cpu.retain` | Holder engine | Best-effort lease (priority + TTL) on the CPU tier. Merged in vLLM (#70151) |
| `demote` | `kv.no_retain` (secondary tiers); lower-priority `cpu.retain` or `cpu.release` (engine CPU) | Holder tier or engine | Set or clear "don't keep" advice on named blocks (`kv.no_retain` reaches secondary tiers via #53624; on main branch, not yet in vLLM's CI-pinned version). vLLM's CPU tier has no `demote` verb and approximates it with lower retain priority or release |
| `release` | `cpu.invalidate` (engine CPU), or `kv.invalidate` (secondary tiers) | Holder engine or tier | Drop named blocks unless in use; `cpu.release` only clears a lease and is not removal. `cpu.*` merged in vLLM (#70151, #71189); `kv.invalidate` is on a secondary tier's main branch via #53624 |
| `migrate` (copy) | `kv.prefetch` | Source (or destination in #2409) | Source has a destination endpoint fetch named blocks from it (or the destination pulls over P2P in #2409). Implemented on a secondary tier's main branch; proactive use without a live request needs the connector control RPC (vLLM #68331, plus a gRPC `Control` method), exact 64-bit block hashes (vLLM #71018, merged: hint payloads sent as `payload_json`), and engine block hashes in the router index (llm-d-router #4329) |
| `migrate` (move) | `kv.move` | Source | `kv.prefetch`, then the source drops its copy. Same transport and status as `kv.prefetch` |
| Request-time fetch (routing, not policy) | `kv.fetch` / `kv.evict_on_fetch` | Destination | Pull named blocks from a source endpoint for a live request; `kv.evict_on_fetch` then drops the source copy. `kv.fetch` is in the secondary-tier version vLLM CI pins today; `kv.evict_on_fetch` is on its main branch |

Policies stay at the intent level, not the wire format. Each backend advertises which intents it supports: secondary tiers handle `demote` via `kv.no_retain` and `release` via `kv.invalidate`, while vLLM's CPU tier supports `retain` leases via `cpu.retain` and approximates `demote`. A backend for a new kind of location implements the same intent interface.

The envelope travels over one of two paths:

* **Inline on a live request (`kv_hints`):** request-time `kv.fetch` / `kv.evict_on_fetch`, and opportunistic `retain`, `demote` or `release` targeting the chosen engine, ride on the outgoing request as `kv_hints` on the `vllm.Inference` gRPC API, llm-d's default transport to vLLM. EPP writes them in `PreRequest`, as llm-d-router #4303 does for `kv.fetch`. This path does no network I/O of its own: only envelope serialization and budget accounting.
* **Out-of-band over control RPC:** proactive actions (`kv.prefetch`, `kv.move`, idle-session `retain` renewals, lifecycle-driven `kv.no_retain` / `kv.invalidate` / `cpu.invalidate`) run from the executor's background loop, over the engine's connector control RPC (vLLM #68331 adds it as `POST /v1/kv_connector/rpc`; a gRPC `Control` method calling the same `kv_connector_rpc` keeps EPP on gRPC), or the node's pool daemon for #3047 node pools (new work: today the #3047 daemon speaks ZMQ `lookup`/`prepare_load`/`prepare_store`, not the KV hint envelope).

## Mapping onto EPP

The framework is EPP's existing data layer and plugin model, not a new engine:

| Layer | In EPP | Exists today | New |
| :---- | :---- | :---- | :---- |
| Event streams (background) | Data-layer sources that producers bind to. Policies never read raw events | Engine KV events, consumed by the prefix-cache, session and in-flight load producers | KV events from indexed shared locations (pool daemons, event-emitting stores), each naming its location and credited to every reader with its tier and cost; agent lifecycle stream (llm-d #3175) |
| Producers (what policies read) | `DataProducer`s | Prefix match over a per-pod, tier-aware index built from KV events; session state; endpoint load metrics; request parsing | Session lineage (llm-d-router #3912, open); engine block hashes in the KV index (llm-d-router #4329); request hints from the Agent Harness Protocol (llm-d-router #4210, open): session and parent session ids, session-final, speculative prefill |
| Policy | A `KVPlacementPolicy` plugin type: Go, or rules in config run by a built-in rules plugin | Nothing | The plugin type and its trigger wiring |
| Execution | A `KVExecutor` plugin, plus a `KVLocationBackend` plugin type per kind of location | Nothing | Executor and backends |

## Rollout

The framework lands in three steps. The first is a thin slice through every layer that works with vLLM today.

| Step | What it adds | What it delivers | Depends on |
| :---- | :---- | :---- | :---- |
| 1. Retention on engine CPU, inline | The `KVPlacementPolicy`, `KVExecutor` and `KVLocationBackend` plugin types; engine CPU offload as the only kind of location, using the tiers today's index already tracks per pod; session retention rules; delivery inline as `kv_hints` on the request | A session's KV is kept while it is live, kept at lower priority when suspended, and released when it ends | Nothing new: `cpu.retain` and `cpu.invalidate` are merged in vLLM (#70151, #71189), and `kv_hints` ride on `vllm.Inference` gRPC |
| 2. Acting with no request in flight | The executor's background path; lease renewal; `migrate`; lifecycle triggers | Idle sessions keep their leases; KV is prefetched or moved ahead of a session's next turn | The connector control RPC (vLLM #68331, plus a gRPC `Control` method), #2409, real block hashes (vLLM #71018, merged; llm-d-router #4329), and the #3175 lifecycle stream |
| 3. More kinds of location | #3047 node pools and shared stores, with readers and tier in the data layer | Moves and retention on shared tiers; as a side effect, routing credits a shared-tier hit to every reader | #3047 Phase 2 plus KV hint envelope support on its daemon; residency events or polling from stores |

In step 1, with no out-of-band path, a lease cannot be renewed while a session sits idle: the policy sets a TTL on the session's last request long enough to cover the expected gap, and the lease lapses safely if the session does not return. Readers and tier metadata live in the data layer, not in backends, because scoring needs them even where nothing acts on a location; deployments that use approximate prefix producers need a shared store's events or polling for step 3.

## How it works

* **Triggers come from EPP hooks and from agents.** `PreRequest` fires after routing, for example when a session's turn lands away from its blocks. The end of a response marks a session going idle or ending. Endpoint watch events mark scale-up, a chance to warm a new replica. A periodic tick covers rebalancing. Agents can also send hints, since a harness often knows what comes next before the router does. Hints come two ways: on the request, read by a producer, using the Agent Harness Protocol headers proposed in llm-d-router #4210 (`x-llm-d-session-id`, `x-llm-d-parent-session-id`, `x-llm-d-session-final`, `x-llm-d-speculative-prefill`) or a session key from an actor JWT; or as an out-of-band stream, read by a background source and keyed by the same session key.
* **Agent session lifecycle is a concrete hint source.** llm-d #3175 proposes that Agent Substrate publish each session's lifecycle state to llm-d as a signal stream, each event carrying a verified session key, actor generation, revision and state. A producer turns those events into triggers, and policies map them to intents:

| Lifecycle state | Intent |
| :---- | :---- |
| `suspended` | Keep the session identity; lower retain priority (`cpu.retain`) on engine CPU offload, or `demote` (`kv.no_retain`) on secondary tiers, so blocks can be evicted under capacity pressure rather than deleted immediately |
| `resuming` | Best-effort, budgeted migrate (`kv.prefetch` / `kv.move`) of the session's missing blocks to where it will run; resume never waits on it |
| `deleted` or `crashed` (terminal) | `release` (`kv.invalidate` / `cpu.invalidate`) the session's blocks within a fixed time bound |

If a signal is lost, retain TTLs still expire, so nothing leaks.

* **Policies only emit intents.** They never call a tier directly, which is what makes it safe for anyone to write one.
* **The executor runs inline and background paths.** Exactly one executor plugin is configured. Inline, on `PreRequest`, it performs budget accounting and attaches `kv_hints` to the outgoing request. Everything else it queues and returns at once, so it never adds latency to routing. Its background loop, started with EPP like other background data sources, drains the queue within budgets, executes operations through the backends, polls in-flight transfers, processes policy-issued cancellations, and maintains active leases according to their TTLs. It reports outcomes back to the data layer so policies can tell whether their moves paid off. The executor enforces execution budgets and operation-safety guarantees; scheduling, retries and concurrency control are implementation choices. Choosing an executor is an operator decision, not something a policy author ships.
* **Backends make it tier-agnostic.** Each `KVLocationBackend` implements `migrate` / `poll` / `cancel` / `retain` / `renew` / `demote` / `release`, and advertises which it supports, for one kind of location. The first is the vLLM engine backend, over the connector control RPC on gRPC; then #3047's node pool, over the pool daemon; other stores can add their own.

## Framework contracts

Policies, executors and backends agree on these guarantees; queueing, scheduling, retries and replica coordination are left to implementations.

1. **Residency is separate from readers.** A shared copy is resident once and credited to every engine that can read it, weighted by that location's tier.
2. **Block identity depends on the location.** Each backend declares its identity domain (hash scheme, block size, model, tokenizer, LoRA, multimodal inputs), and blocks move only between compatible locations; a 64-bit engine hash is not a portable storage key.
3. **A move releases its source only after the destination is confirmed,** by a KV event or the backend's completion report. Acceptance is never reported as completion.
4. **Retention is a lease, and removal is explicit.** `retain` is a priority plus TTL that lapses unless renewed; `demote` lowers priority without removing anything; `release` removes, and clearing a lease (such as `cpu.release`) is not removal. Release never interrupts an active read.
5. **Ordering is explicit.** A policy orders its own intents, the operator sets precedence across policy kinds, and session-scoped revisions (from #3175 where available) stop a stale trigger from overriding newer state.
6. **A location has a stable identity and an instance generation.** When the instance behind it changes, its residency is cleared until the new instance reports, and operations against the old one are cancelled.

## Two kinds of policy

Policies fall into two kinds. By default both are rules in config, run by the built-in rules plugin:

| Kind | What it decides | Examples |
| :---- | :---- | :---- |
| Retention rules | What to keep, demote or release, and for how long | By session state: idle → retain with a TTL; suspended → lower retain priority (engine CPU) or `demote` (secondary tiers); deleted → release. Extensible to block metadata (system prompts at high priority, scratchpads demoted) when producers provide it |
| Placement rules | Where to move blocks, and whether a move pays | On resuming, or when a session's turns move to another location: migrate its missing blocks to the target, if transfer beats recompute within budget |

Placement rules call built-in functions for the parts that need computation: predicting where a session's next turn will run (from EPP's scoring state), choosing the source (`cheapestReadableSource()` picks the readable location in the cheapest tier, using the benchmarked transfer-time parameters), and comparing transfer time with recompute time. Their thresholds are rule parameters. Within this reference rules plugin, more specific rules take precedence, and `release` supersedes `retain` and `demote` when they conflict. These are example policy semantics, not framework-wide ordering requirements. The rules plugin is one implementation, not a required policy model.

Go is the alternative for either kind: a custom algorithm implementing the same plugin type, for logic rules can't express, including learned predictors. Each kind has at most one policy, rules or Go, so two policies of the same kind never make conflicting decisions.

## Example config

An illustrative EPP config, not a schema proposal or a recommended algorithm. Policies, the executor and location backends are EPP plugins; for simplicity it configures a single kind of location, each engine's own CPU offload; budgets are the executor's parameters, enforced per engine.

```yaml
plugins:
  # Retention rules
  - type: kv-retention-rules
    parameters:
      rules:
        - on: session-idle
          retain: { priority: 80, ttl: 5m }
        - on: session-suspended          # lifecycle stream
          retain: { priority: 40, ttl: 30m }   # demote: lower retain priority
        - on: session-final              # x-llm-d-session-final, or deleted/crashed
          release: {}

  # Placement rules
  - type: kv-placement-rules
    parameters:
      rules:
        - on: session-moved              # a turn was routed away from its blocks
          migrate:
            blocks: session-delta        # only blocks missing at the destination
            from: cheapestReadableSource()
            to: routedLocation
            minPrefixTokens: 4096
            retainOnTarget: { priority: 70, ttl: 2m }
            if: transferTime() < 0.5 * recomputeTime()
        - on: session-resuming           # lifecycle stream or speculative-prefill hint
          migrate:
            blocks: session-delta
            from: cheapestReadableSource()
            to: predictedTarget()
            retainOnTarget: { priority: 70, ttl: 2m }
            if: transferTime() < recomputeTime()

  # Executor: inline kv_hints and background intents, within the budget
  - type: kv-executor
    parameters:
      tickInterval: 1s
      backend: engine-cpu                # pluginRef to the backend below
      budget:                            # enforced per engine
        retainedBytes: 16Gi
        concurrentMoves: 4

  # Location backend (a KVLocationBackend): each engine's CPU offload, used only by the executor
  - name: engine-cpu
    type: kv-engine-cpu-backend
    parameters:
      engine: vllm                       # or sglang; the backend maps intents to that engine's actions
      transport: grpc                    # inline kv_hints + the engine's control RPC
```

Session-event rules work from day one with the existing producers and the lifecycle stream; block-type matching and `predictedTarget()` follow as producer metadata and scorer-backed prediction mature.

The first two reference policies are one of each: session retention (retain while idle, lower priority or demote on suspend, release on delete), and placement that migrates a session's missing blocks when its turns move to another location. Together they exercise every layer and give a baseline against pull-on-request. Placement pays off when it acts before a turn arrives, on a resume hint or for the turns after a session moves; the turn that triggers the move is already served by request-time fetch.

## Design choices

1. **Retain is a preference, not a hard pin.** Every retain sets a priority and a TTL under a lease; `demote` lowers stickiness. Under memory pressure the tier can still evict, so no policy can starve engines of memory.
2. **Rules first, Go for custom algorithms.** The built-in functions rules call (target prediction, transfer versus recompute) grow from what real placement rules need.
3. **Budgets are per location instance, set by the operator.** Bandwidth, retained bytes and concurrent moves are defaulted per kind of location and enforced per instance. Budgets are execution limits, not policy objectives; policies never see or change them.
4. **Capabilities are advertised, not assumed.** A backend may support retention but not migration, or copy but not move. The executor validates every intent against the target's capabilities.
5. **Every shipped policy comes with a benchmark.** It replays agent traces through `inference-perf` and compares against pull-on-request. A policy ships only if it beats that baseline.

## Alternatives considered

- **Request-time actions only** (today's `p2p-source-producer`, or Dynamo's hint policies): nothing can act while a session is idle or before it resumes.
- **Leave decisions to each tier's local policy** (KVCR's, or vLLM's eviction): a local policy can't see other nodes, routing decisions or session state.
- **One built-in placement policy:** interactive agents, batch jobs and RL rollouts want different policies; a framework lets each bring its own.
- **Policies calling tiers directly, with no executor:** no shared budgets, deduplication or lease renewal, and one bad policy could flood the network.
- **A shared node pool as the only model:** per-engine tiers are what vLLM and SGLang ship today; the framework models both.

## Next steps

Proposed sizing, to be confirmed with owners:

- **Short term (2-3 weeks):** step 1. The three plugin types, the engine CPU backend and session retention rules, inline on gRPC. Align with Agent Substrate on lifecycle signals and header naming.
- **Mid term (4-6 weeks):** step 2. The executor's background path and lease renewal once the connector control RPC has a gRPC method; then `migrate` once #2409 and #4329 land.
- **Long term (a quarter):** step 3. A #3047 node-pool backend and shared stores; placement policies benchmarked against pull-on-request.

## Non-goals

- A particular placement or eviction algorithm, optimization objective, cost model or prediction model.
- A universal KV block identity or storage format.
- A guarantee that prefetched KV will be reused.
- GPU HBM, for now. Allocation and eviction stay with the engine; advisory GPU hints (such as demoting KV during a long tool call, then prefetching it back with vLLM #70499) are a later extension.
- Every operation on every kind of location.

## Sources

* llm-d-router #2409: Proactive P2P KV-Cache Migration API
* llm-d #3047: CPU Cache Sharing proposal
* llm-d-router #2586: credit shared KV tiers via node/pool identities
* llm-d-router #3912: session block paths against KV-event residency
* llm-d-router #4210: Agent Harness Protocol (Agent Context and Agent Hints)
* llm-d #3175: Agent Substrate lifecycle to demote, prefetch and release session KV
* llm-d-router #4303: `p2p-source-producer` writes `kv.fetch` hints on `vllm.Inference` gRPC
* llm-d-router #4207: drop client-supplied `kv_hints` on `vllm.Inference`
* llm-d-router #4329: Send real KV block hashes in `kv.fetch` hints
* vLLM #53421 / #53423: KV hint envelope RFC and implementation
* vLLM #53624: secondary-tier KV hint envelope adapter
* vLLM #70151 / #71189: CPU-tier retention leases and invalidate
* vLLM #71018: lossless JSON forms (`payload_json`) for gRPC `Struct` fields, fixing 64-bit `block_hashes` (bug #68216)
* vLLM #68331: generic control RPC channel (`POST /v1/kv_connector/rpc`)
* llm-d guide: tiered prefix cache

