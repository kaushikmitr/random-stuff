# KV Placement Policy Framework in EPP

Kaushik Mitra · Dec 9, 2026

## Summary

Agent sessions come back predictably. Yet llm-d acts on KV only when a request arrives. Nothing moves, keeps or drops a session's KV ahead of its next turn. Different workloads also want different policies for doing so.

We propose a framework in EPP for programmable KV placement and lifecycle management. A deployment plugs in its own policies for what KV to move, retain, demote or release, and when. The framework does not prescribe an algorithm, an optimization objective or a workload assumption.

The framework separates two concerns. Both reuse EPP's existing data layer and plugin model.

- **Policy plugins decide what should happen.** They read KV locations and session state from the data layer. They emit intents: retain, demote, release, migrate, cancel. They also set the order and precedence of those intents.
- **One executor carries out the intents safely.** It enforces budgets, manages each operation's lifecycle and reports outcomes. Queueing, scheduling, retries and concurrency control are its implementation choices.

A policy can be rules in config, run by a built-in rules plugin, or custom Go. A deployment can mix the two, with at most one policy per kind. For example, retention can be rules and placement can be Go.

This doc defines the framework's contracts, not a placement algorithm. The policies and config below show how a policy can use the framework. They are not requirements on every policy.

The framework is the same for GPU and TPU serving. Policies, intents and the executor know nothing about the accelerator. Only the executor's location handlers talk to the engine. On TPU the engine already offloads KV through TPU Sync. Support for the KV hint actions there is in progress.

## Context

The mechanisms for acting on KV ahead of a request already exist:

- **vLLM accepts KV hints on a request.** The hints travel in the KV hint envelope, the `kv_hints` field that holds a list of actions (vLLM #53423).
- **vLLM's CPU offload tier handles retention leases.** A lease is a priority plus a time to live. The actions are `cpu.retain`, `cpu.release` and `cpu.invalidate` (vLLM #70151, #71189).
- **vLLM forwards `kv.*` actions to its secondary tiers untouched.** A secondary tier is a KV store that sits behind the engine's CPU offload. The adapter is vLLM #53624. At least one secondary tier handles `kv.fetch` in the version vLLM CI pins today. On its main branch it implements the full set: `kv.evict_on_fetch`, `kv.prefetch`, `kv.move`, `kv.no_retain` and `kv.invalidate`.
- **P2P transfer exists, but only on a request.** vLLM's P2P secondary tier pulls blocks from a peer when a request that needs them arrives.
- **Out-of-band migration is proposed.** llm-d-router #2409 moves blocks between engines with no request in flight. It builds on that same P2P tier and on the connector control RPC.
- **Shared node pools are proposed.** llm-d #3047 adds them as another place blocks can land.

The missing layer is the one that decides when to use those actions. It must say where policies run, what they see, and how their decisions reach a tier safely. Different workloads want different policies, so that layer has to let anyone plug in their own. That layer is this doc.

Modelling locations has a side benefit. Today the router tracks prefixes per pod. It credits a hit in a shared tier only to the pod that wrote it. That applies to a shared store and to a node pool from llm-d #3047. Knowing which engines can read each location fixes that too. llm-d-router #2586 tried node and pool identities for it and was closed unmerged.

The framework is also where the KV ideas from the [Agent Substrate x llm-d co-design](https://docs.google.com/document/d/1LoRJpnDmBof1hgrDYo0T_aYr9jYO7ubMhiL1Ybmd2Mg/edit?resourcekey=0-As34s4cNFZxGDH7UjYQAPg) would run in llm-d. Those ideas are demoting KV during long tool calls, warming it on resume, and copying a parent prefix on forks. This follows that doc's principle that only the router directs KV placement.

## The framework

![KV placement framework: policies decide, the executor acts on the locations](kv-placement-framework.png)

The configured policies share one data layer. The executor is the only part that reaches a KV location. A badly behaved policy can spend its budget, but it cannot hoard memory or flood the network.

Placement and retention actions manage the tiers outside accelerator memory: engine CPU offload, node pools and shared stores. Accelerator memory stays under the engine's control. The router only observes it, through KV events, for routing.

### KV locations

A KV location is a place where blocks live. Locations are data in EPP's data layer, not a plugin. The two plugin types below, policies and the executor, act on them.

The KV index already tracks blocks per pod and tier from KV events. Locations add two things to it:

1. **A location identity.** A policy can then name a location, as in "retain at engine-7's CPU tier".
2. **Who can read it.** For an engine's own CPU offload that is only the engine. For shared tiers (step 3) it is every engine on the node or in the pool, taken from topology.

A location carries five things:

```
// KVLocation: one place KV blocks can live. Pseudocode, not an exact type.
KVLocation {
    id       // stable name, e.g. "engine-7/cpu" or "node-a/pool"
    kind     // engine-cpu, node-pool or store. Selects the executor's handler.
    tier     // medium from KV events (cpu, storage, ...). The scorer weights it.
    owner    // which secondary tier holds the blocks, from KV events. Empty for the engine's own CPU tier.
    readers  // engines that can load blocks from it directly, with no transfer. Matters from step 3.
}
```

Residency means that a location holds a block.

A location does not replace the KV index's `PodEntry`. Nothing like it exists in llm-d today.

- **Each index entry keeps its per-block fields.** Those are `Speculative` and the KV cache group.
- **An entry's pod plus tier map to one location.** The pod and tier are `PodIdentifier` and `DeviceTier`. The location holds the per-location fields above.
- **`id` and `tier` name what the index already has.**
- **`owner` comes from vLLM KV events.** llm-d already decodes it (llm-d-router #3910), but the index drops it today.
- **`kind` and `readers` are new.**

The two connect by key. A location registry maps each entry's pod plus tier to its location. Scoring and policies can then go from a block's entries to their locations and readers. A shared tier's events have no pod. Its entries carry the location's ID in place of a pod, for example `node-a/pool`, and the registry expands that one entry to all its readers. The KV index still records which blocks a location holds. Tier weights stay a scorer parameter.

The executor has one handler for each kind of location. A handler is the code that turns an intent into operations on that kind. A location's `kind` selects it. All `engine-cpu` locations share one handler, whatever pod they are on.

Supporting a new kind of location takes two things. The executor gets a handler for it. The store behind it emits KV events, so the index knows what it holds.

When a move needs a source, the policy picks it. The wire action goes to the source (`kv.prefetch` or `kv.move`) or to the destination (llm-d-router #2409).

A shared store can also stay unindexed. Policies can still migrate from it. The hit shows up once the blocks land in an engine's CPU tier.

### KV policies

A KV policy is a plugin that decides what should happen to KV, and when. It reads what the data layer knows: KV locations, prefix matches, session state and load. It runs when a trigger fires. A trigger is an EPP hook, a lifecycle signal, or the executor's periodic tick. The policy returns intents. It never calls a location itself, which is what makes it safe for anyone to write one.

```go
// KVPlacementPolicy decides what should happen to KV. Illustrative.
type KVPlacementPolicy interface {
    Kind() PolicyKind                                 // retention or placement. At most one of each.
    Triggers() []TriggerType                          // which triggers it runs on
    Decide(ctx context.Context, t Trigger, s Snapshot) []Intent
}

// Intent names an outcome at a location. It says nothing about how to get there.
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

Policies express outcomes. The executor chooses the operations.

| Intent | Meaning |
| :---- | :---- |
| `retain` | Keep KV available for a bounded time. It is a lease with a priority and a TTL, not a hard pin. |
| `demote` | Lower the retention priority so KV can be evicted sooner. It is not the same as release. |
| `release` | Remove KV from a location |
| `migrate` (copy) | Establish residency at another location and keep the source |
| `migrate` (move) | Establish residency at another location, then release the source |
| `cancel` | Withdraw a pending intent. An operation already running is stopped where the location supports cancellation. |

`migrate` works across pods and nodes, and between tiers. Examples are staging from a shared store into an engine's CPU tier, and flushing a CPU tier to a store. A `migrate` may carry an initial `retain` at the destination, so prefetched blocks survive until the next turn.

Request-time fetch is not a policy intent. It stays with routing, in the existing `p2p-source-producer`. The executor only carries it inline.

#### Two kinds of policy

Policies fall into two kinds. By default both are rules in config, run by the built-in rules plugin.

| Kind | What it decides | Examples |
| :---- | :---- | :---- |
| Retention rules | What to keep, demote or release, and for how long | By session state. Idle: retain with a TTL. Suspended: lower the retain priority on engine CPU, or `demote` on secondary tiers. Deleted: release. This can extend to block metadata when producers provide it, such as system prompts at high priority and scratchpads demoted. |
| Placement rules | Where to move blocks, and whether a move pays | On resuming, or when a session's turns move to another location: migrate its missing blocks to the target, if transfer beats recompute within budget. |

Placement rules call built-in functions for the parts that need computation:

- **Predicting where a session's next turn will run.** This uses EPP's scoring state.
- **Choosing the source.** `cheapestReadableSource()` picks the readable location in the cheapest tier, using the benchmarked transfer-time parameters.
- **Comparing transfer time with recompute time.**

The thresholds are rule parameters. Within this reference rules plugin, more specific rules take precedence, and `release` supersedes `retain` and `demote` when they conflict. These are example policy semantics, not ordering requirements for the whole framework. The rules plugin is one implementation, not a required policy model.

Go is the alternative for either kind. A custom algorithm implements the same plugin type. It suits logic that rules cannot express, including learned predictors. Each kind has at most one policy, rules or Go, so two policies of the same kind never make conflicting decisions.

### KV executor

The executor is the one plugin that turns intents into actions on locations. Exactly one is configured. The operator chooses it. A policy author does not ship one.

For each intent the executor does five things:

1. It checks that the target location supports the action.
2. It applies budgets and revisions.
3. It acts on the location.
4. It renews leases.
5. It reports the outcome back to the data layer. Policies can then tell whether their moves paid off.

The executor also owns the periodic tick (`tickInterval`). On each tick it renews leases and checks budgets again. It also runs any policy that asked to be triggered periodically, for example to rebalance. Policies never see how the executor acts.

```go
// KVExecutor carries out intents. Illustrative.
type KVExecutor interface {
    // Inline: called in PreRequest. Returns kv_hints for the outgoing request.
    Attach(ctx context.Context, req *Request, intents []Intent) KVHints
    // Background: queues intents and returns at once. Its own loop runs them.
    Submit(intents []Intent)
}
```

The executor's config lists the kinds of location it handles. Each kind is a handler inside the executor, behind an internal interface. The interface covers which actions the handler supports, how it encodes an intent as envelope actions, and how it executes, polls and cancels. For engine CPU on vLLM, `retain` becomes `cpu.retain` and `release` becomes `cpu.invalidate`. Adding node pools or stores later means adding a handler, not a new plugin type.

The executor carries out intents in two ways:

* **Inline, on a live request.** This applies when the intent targets the engine a request is already going to. The executor encodes the intent as envelope actions and attaches them to the request as `kv_hints` on the `vllm.Inference` gRPC API. It does this in `PreRequest`, as llm-d-router #4303 does for `kv.fetch`. There is no extra network call, and it works with vLLM today.
* **In the background, with no request.** Everything else goes on a queue: prefetch and move, renewing an idle session's lease, and release driven by a lifecycle signal. `Submit` returns at once, so the executor never adds latency to routing. Its own loop starts with EPP like other background data sources. The loop drains the queue within budgets, polls transfers in flight and processes cancellations. For engines it uses the connector control RPC (vLLM #68331, plus a gRPC `Control` method). For llm-d #3047 node pools it uses the pool daemon, which needs new envelope support.

## Mapping onto EPP

The framework is EPP's existing data layer and plugin model, not a new engine. KV locations and triggers are changes to the data layer and the hooks. KV policies and the executor are new plugin types.

| Part | In EPP | Exists today | New |
| :---- | :---- | :---- | :---- |
| KV location | Data layer: the KV index plus a location registry | The KV index's `PodEntry` (pod plus tier), from engine KV events | A location identity that policies can name. Readers for shared tiers (step 3). |
| Triggers | EPP hooks, data-layer sources and producers | `PreRequest`, response and endpoint hooks. Prefix match, session state and load producers. | Session lineage (llm-d-router #3912). Harness hints (llm-d-router #4210). The agent lifecycle stream (llm-d #3175). |
| KV policy | A `KVPlacementPolicy` plugin type: Go, or rules in config run by a built-in rules plugin | Nothing | The plugin type and its trigger wiring |
| KV executor | A `KVExecutor` plugin, exactly one, with a handler per kind of location | Nothing | Inline `kv_hints` in `PreRequest`, and a background loop. The engine CPU handler comes first. llm-d #3047 node pools and stores come later. |

## Rollout

The framework lands in three steps. The first is a thin slice through every layer that works with vLLM today.

| Step | What it adds | What it delivers | Depends on |
| :---- | :---- | :---- | :---- |
| 1. Retention on engine CPU, inline | The `KVPlacementPolicy` and `KVExecutor` plugin types. Engine CPU offload as the only kind of location, using the tiers today's index already tracks per pod. Session retention rules. Delivery inline as `kv_hints` on the request. | A session's KV is kept while it is live, kept at lower priority when suspended, and released when it ends | Nothing new. `cpu.retain` and `cpu.invalidate` are merged in vLLM (#70151, #71189), and `kv_hints` ride on `vllm.Inference` gRPC. |
| 2. Acting with no request in flight | The executor's background path. Lease renewal. `migrate`. Lifecycle triggers. | Idle sessions keep their leases. KV is prefetched or moved ahead of a session's next turn. | The connector control RPC (vLLM #68331, plus a gRPC `Control` method). llm-d-router #2409. Real block hashes (vLLM #71018, merged, and llm-d-router #4329). The llm-d #3175 lifecycle stream. |
| 3. More kinds of location | llm-d #3047 node pools and shared stores, with readers and tier in the data layer | Moves and retention on shared tiers. As a side effect, routing credits a shared-tier hit to every reader. | llm-d #3047 Phase 2, plus KV hint envelope support on its daemon. Residency events or polling from stores. |

Step 1 has no out-of-band path, so a lease cannot be renewed while a session sits idle. The policy sets a TTL on the session's last request that is long enough to cover the expected gap. The lease lapses safely if the session does not return.

Readers and tier metadata live in the data layer, not in the executor. Scoring needs them even where nothing acts on a location. Deployments that use approximate prefix producers need a shared store's events or polling for step 3.

## Triggers

Triggers come from EPP hooks and from agents.

- **`PreRequest` fires after routing.** One use is when a session's turn lands away from its blocks.
- **The end of a response marks a session going idle or ending.**
- **Endpoint watch events mark scale-up.** That is a chance to warm a new replica.
- **The executor's periodic tick covers rebalancing.**
- **Agents can send hints.** A harness often knows what comes next before the router does.

Agent hints arrive in two ways:

- **On the request, read by a producer.** They use the Agent Harness Protocol headers proposed in llm-d-router #4210: `x-llm-d-session-id`, `x-llm-d-parent-session-id`, `x-llm-d-session-final` and `x-llm-d-speculative-prefill`. A session key from an actor JWT also works.
- **As an out-of-band stream, read by a background source.** It is keyed by the same session key.

Agent session lifecycle is a concrete hint source. llm-d #3175 proposes that Agent Substrate publish each session's lifecycle state to llm-d as a signal stream. Each event carries a verified session key, an actor generation, a revision and a state. A producer turns those events into triggers, and policies map them to intents:

| Lifecycle state | Intent |
| :---- | :---- |
| `suspended` | Keep the session identity. Lower the retain priority (`cpu.retain`) on engine CPU offload, or `demote` (`kv.no_retain`) on secondary tiers. Blocks can then be evicted under capacity pressure, and they are not deleted at once. |
| `resuming` | A best-effort, budgeted migrate (`kv.prefetch` or `kv.move`) of the session's missing blocks to where it will run. Resume never waits on it. |
| `deleted` or `crashed` (terminal) | `release` (`kv.invalidate` or `cpu.invalidate`) the session's blocks within a fixed time bound |

If a signal is lost, retain TTLs still expire, so nothing leaks.

## Framework contracts

Policies and the executor agree on these guarantees. Queueing, scheduling, retries and replica coordination are left to implementations.

1. **Residency is separate from readers.** A shared copy is resident once. It is credited to every engine that can read it, weighted by that location's tier.
2. **Block identity depends on the location.** Each kind of location declares its identity domain: hash scheme, block size, model, tokenizer, LoRA and multimodal inputs. Blocks move only between compatible locations. A 64-bit engine hash is not a portable storage key.
3. **A move releases its source only after the destination is confirmed.** Confirmation is a KV event or the location's completion report. Acceptance is never reported as completion.
4. **Retention is a lease, and removal is explicit.** `retain` is a priority plus a TTL that lapses unless renewed. `demote` lowers the priority and removes nothing. `release` removes. Clearing a lease, as `cpu.release` does, is not removal. Release never interrupts an active read.
5. **Ordering is explicit.** A policy orders its own intents. The operator sets precedence across policy kinds. Session-scoped revisions, from llm-d #3175 where available, stop a stale trigger from overriding newer state.
6. **A location has a stable identity, and it reports when its contents are gone.** An engine restart is one case. The location's residency is then cleared, and operations against it are cancelled.

## Example config

This is an illustrative EPP config. It is not a schema proposal or a recommended algorithm. Policies and the executor are EPP plugins. For simplicity it configures a single kind of location, each engine's own CPU offload. Budgets are the executor's parameters, enforced per engine.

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

  # Executor: inline kv_hints and background intents, within budgets
  - type: kv-executor
    parameters:
      tickInterval: 1s
      locations:                         # kinds of location it handles
        engine-cpu:
          engine: vllm                   # or sglang
          budget:                        # enforced per engine
            retainedBytes: 16Gi
            concurrentMoves: 4
```

Session-event rules work from day one with the existing producers and the lifecycle stream. Block-type matching and `predictedTarget()` follow as producer metadata and scorer-backed prediction mature.

The first two reference policies are one of each kind:

- **Session retention.** Retain while idle, lower the priority or demote on suspend, and release on delete.
- **Placement.** Migrate a session's missing blocks when its turns move to another location.

Together they exercise every layer and give a baseline against pull-on-request. Placement pays off when it acts before a turn arrives. That is on a resume hint, or for the turns after a session moves. The turn that triggers the move is already served by request-time fetch.

## Design choices

1. **Retain is a preference, not a hard pin.** Every retain sets a priority and a TTL under a lease. `demote` lowers that priority. Under memory pressure the tier can still evict, so no policy can starve engines of memory.
2. **Rules first, Go for custom algorithms.** The built-in functions that rules call, such as target prediction and transfer against recompute, grow from what real placement rules need.
3. **Budgets are per location instance, set by the operator.** Bandwidth, retained bytes and concurrent moves have a default per kind of location and are enforced per instance. Budgets are execution limits, not policy objectives. Policies never see or change them.
4. **Capabilities are advertised, not assumed.** A kind of location may support retention but not migration, or copy but not move. The executor validates every intent against the target's capabilities.
5. **Every shipped policy comes with a benchmark.** It replays agent traces through `inference-perf` and compares against pull-on-request. A policy ships only if it beats that baseline.

## Alternatives considered

- **Request-time actions only.** Examples are today's `p2p-source-producer` and Dynamo's hint policies. Nothing can act while a session is idle or before it resumes.
- **Leave decisions to each tier's local policy.** Examples are KVCR's policy and vLLM's eviction. A local policy cannot see other nodes, routing decisions or session state.
- **One built-in placement policy.** Interactive agents, batch jobs and RL rollouts want different policies. A framework lets each bring its own.
- **Policies calling tiers directly, with no executor.** There would be no shared budgets, deduplication or lease renewal, and one bad policy could flood the network.
- **A shared node pool as the only model.** Per-engine tiers are what vLLM and SGLang ship today. The framework models both.

## Next steps

Proposed sizing, to be confirmed with owners:

- **Short term (2-3 weeks):** step 1. The two plugin types, the engine CPU handler and session retention rules, inline on gRPC. Align with Agent Substrate on lifecycle signals and header naming.
- **Mid term (4-6 weeks):** step 2. The executor's background path and lease renewal, once the connector control RPC has a gRPC method. Then `migrate`, once llm-d-router #2409 and #4329 land.
- **Long term (a quarter):** step 3. llm-d #3047 node-pool and shared-store handlers. Placement policies benchmarked against pull-on-request.

## Non-goals

- A particular placement or eviction algorithm, optimization objective, cost model or prediction model.
- A universal KV block identity or storage format.
- A guarantee that prefetched KV will be reused.
- Accelerator memory on GPU or TPU, for now. Allocation and eviction stay with the engine. Advisory hints are a later extension. One example is demoting KV during a long tool call, then prefetching it back with vLLM #70499.
- Every operation on every kind of location.

## Sources

* llm-d-router #2409: Proactive P2P KV-Cache Migration API
* llm-d #3047: CPU Cache Sharing proposal
* llm-d-router #2586: credit shared KV tiers via node/pool identities
* llm-d-router #3910: preserve session and storage-location fields (`locality`, `ownership`) in vLLM KV events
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
