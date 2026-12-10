 
# KV Placement Policy Framework in EPP
 
Kaushik Mitra · Dec 9, 2026
 
## Summary
 
Build a framework in EPP for programmable KV placement and lifecycle management. Deployments plug in their own policies for what KV to move, retain, demote or release, and when, without the framework prescribing an algorithm, optimization objective or workload assumption.
 
The framework separates three concerns, and reuses EPP's existing data layer and plugin model for all of them:
 
- **Policy plugins** decide what should happen, including intent ordering and precedence, and emit intents.
- **The executor** executes those intents safely, enforcing budgets, managing operation lifecycles and reporting outcomes. Queueing, scheduling, retries and concurrency control are executor implementation choices.
- **Backend plugins**, one per kind of KV location, translate intents into operations on that location: an engine's CPU offload, a node's shared pool, or a fleet-wide store.
 
Policies can be rules in config, run by a built-in rules plugin, or custom Go. A deployment can mix the two, with at most one policy per kind: for example, retention as rules and placement in Go.
 
It lands in two steps. The first adds KV locations to the data layer: each location carries which engines can read it and its tier or read cost, so every engine that can read a shared tier gets credit for a hit there, weighted by how costly that tier is to read. That alone fixes routing for the shared tiers llm-d already supports, and needs no new engine work. The second adds the policies, executor and backends that act on locations ahead of a request.
 
This doc defines the framework's contracts, not a placement algorithm. The policies and config below show how a policy can use the framework; they are not requirements on every policy.
 
## Context
 
Shared KV tiers already run with llm-d, and the router can't see that they are shared. In the tiered prefix cache guide, a shared store gives every engine one pool, so a prefix written by one pod is a hit on any pod. The router tracks each prefix per pod, so it credits the hit only to the pod that wrote it and keeps pulling the session's turns back there, even when that pod is busy and another pod would get the same hit. #3047's node pools have the same gap within a node; llm-d-router #2586 proposed node and pool identities for it and was closed unmerged.
 
Separately, the mechanisms for acting on KV ahead of a request already exist. vLLM carries the KV hint envelope (#53423), handles `cpu.retain` and `cpu.release` / `cpu.invalidate` leases on its CPU offload tier (#70151, #71189), and forwards `kv.*` actions untouched through its secondary-tier adapter (#53624), where at least one vLLM secondary tier handles `kv.fetch` in the version vLLM CI pins today and implements the full `kv.*` set (`kv.evict_on_fetch`, `kv.prefetch`, `kv.move`, `kv.no_retain`, `kv.invalidate`) on its main branch. llm-d-router #2409 proposes P2P migration on vLLM's own offloading connector, and llm-d #3047 adds shared node pools as another place blocks can land.
 
What's missing is a model of where KV lives and who can read it, and the layer that decides when to use those actions: where policies run, what they see, and how their decisions reach a tier safely. Different workloads want different policies, so that layer has to let anyone plug in their own. That is this doc.
 
## The framework
 
```mermaid
flowchart LR
  P[Policy plugins] -->|intents| X[KV executor]
  D[EPP data layer] --> P
  X -->|validated operations| B[Location backends]
  B --> L[(KV locations)]
  L -->|KV events / observations| D
```
 
The configured policies share one data layer. The executor is the only part that reaches a KV location, so a badly behaved policy can spend its budget but can't hoard memory or flood the network. Placement and retention actions manage secondary tiers (engine CPU offload, node pools, shared stores); GPU HBM remains engine-managed and is observed read-only via KV events for routing.
 
### Core abstraction: KV locations
 
The framework never talks about tiers directly. It talks about KV locations: places where blocks can live. A location exposes its identity, its tier and read cost, which blocks it holds, which engines can read from it, and which operations it supports. Residency and accessibility are kept apart: a block in a shared pool is resident once, but readable by every engine on the node.
 
| Location kind | Readable by | Backend | Order |
| :---- | :---- | :---- | :---- |
| An engine's own CPU offload (and engine-attached secondary tiers) | That engine only | vLLM engine backend: `kv.*` and `cpu.*` envelope actions over the engine's connector control RPC (#68331, exposed over gRPC) or secondary-tier adapter (#53624); destination-pull P2P migrate via #2409 | First |
| A node's shared pool (#3047) | Every engine on that node | #3047 pool backend: same KV hint envelope (`kv.prefetch`/`kv.move` to the source node's pool daemon; `retain`, `kv.no_retain`, `kv.invalidate` to the holder node's pool daemon) — new envelope support on the #3047 daemon | Second |
| A fleet-wide store | Every engine in the pool | Store backend (indexed or unindexed backing store) | Later |
 
Three things follow from this:
 
* **Residency comes from KV events, one stream per indexed location.** Each indexed location's owner emits KV events: engines for their own offload, a pool daemon for a node pool, or a store that opts into event-driven or polled indexing. A fleet-wide store can also stay **unindexed** in EPP, keeping the router storage-unaware (tracking GPU and CPU tiers only), while still being registered as a location that policies can migrate from or to; once a target pod stages blocks into its CPU tier, that tier's normal KV events make the hit visible to routing. As today, producers consume KV events and build the index; policies read the producers' output, never the raw events. Which engines can read a location, and at what tier or read cost, is not emitted. The data layer holds it from topology in config or Kubernetes endpoint and node discovery: an engine reads its own offload, every engine on a node reads that node's pool, every engine reads a fleet store. For indexed locations, the data layer credits a hit to every reader while keeping the location's tier and cost, so the existing tier-aware scorer still tells GPU, CPU offload, node pools and remote stores apart, without special identities in the index.
* **Intents name a target location.** A policy says "migrate these blocks to location L" or "retain them at L". The policy determines the source location when one is needed, using the observations available through the data layer. The executor and backend carry out the intent; neither prescribes a source-selection algorithm. The wire action may be addressed to the source (`kv.prefetch`/`kv.move`) or the destination (#2409).
* **The backend for that location carries the intent out.** Adding a new tier means adding a backend, registering its locations, and (for indexed tiers) having its owner emit KV events, with no change to policies or the executor.
 
Without a shared tier, a migrate copies blocks into one engine's CPU offload, so only that engine gets the hit, rather than every engine on the node.
 
### Intents
 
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
 
## Two steps
 
The framework lands in two steps, and the first stands on its own.
 
| Step | What it adds | What it fixes | Depends on |
| :---- | :---- | :---- | :---- |
| 1. KV locations in the data layer | Locations with readers and tier or read cost, and residency per indexed location from KV events (or polling), consumed by the existing prefix producers | Routing for shared tiers: a hit in a shared store or a #3047 pool is credited to every engine that can read it, keeping tier-aware scoring, so turns are no longer pulled back to the pod that wrote the prefix | No new vLLM engine functionality. The location owner must expose residency through events or polling; this may require integration work in a pool daemon or store |
| 2. Policies, executor and backends | The `KVPlacementPolicy` plugin type, the executor plugin and `KVLocationBackend`s, a first rules policy, then Go policies and more backends | Acting ahead of a request: `migrate`, `retain`, `demote` and `release` | #2409, the connector control RPC (vLLM #68331, plus a gRPC `Control` method), and exact 64-bit block hashes (vLLM #71018, merged; llm-d-router #4329); for node pools, #3047 Phase 2 plus KV hint envelope support on the #3047 daemon |
 
Readers and tier metadata live in the data layer, not in backends, because scoring needs them even where nothing acts on a location. Backends only carry out intents.
 
Step 1 can be measured without any prediction: run the tiered prefix cache guide with a shared store, and compare TTFT and load balance with per-pod crediting against crediting every reader. Deployments that use approximate prefix producers, which read no events, need the store's events or polling for step 1.
 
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
 
These are the semantics and guarantees that policies, executors and backends agree on. The framework standardizes externally visible behavior and interoperability; it does not prescribe a particular executor's queueing, scheduling, retry or concurrency-control implementation. The requirements below describe behavior implementations must preserve, while implementation mechanisms remain open. Policies own objectives, source selection, prediction, cost models, thresholds, and the ordering and precedence of intents.
 
**1. Observations.** Residency and readers are separate: a shared copy is resident once and readable by many engines. Observations expose location identity, block residency, the reader set, tier and read cost, availability and capabilities. An engine's view of a block is derived from the reader sets of the locations holding it, not stored as another copy. Reader sets change as pods and daemons come and go; the data layer updates them from discovery, and a location that becomes unavailable stops crediting its readers until it is back. Where policies act on session lifecycle, the data layer must also expose which blocks a session references (directly or through a producer); lifecycle-driven release applies to those references, not blindly to physical blocks. The mechanism for maintaining session-to-block associations is producer- or backend-specific.
 
**2. Block identity and compatibility.** A block identifier is only meaningful in its identity domain: a 64-bit engine hash is not a portable storage key. Each location's backend declares its domain (hash scheme, block size, model and revision, tokenizer, LoRA adapter, multimodal inputs), and the executor only moves blocks between compatible locations. Intents carry whatever reference the target backend needs: engine 64-bit hashes when a warm source resolves them itself (P2P, `kv.prefetch`); `token_ids` or full 32-byte hashes when a cold pod stages from an unindexed store, so it can derive storage keys. No action carries the latter today, so that needs a new payload field or action. The framework mandates no universal block format.
 
**3. Operation lifecycle.** Every operation moves through `accepted`, `running`, then `completed`, `failed`, `cancelled` or `expired`; partial operations also expose per-block outcomes. Acceptance is never reported as completion. The executor owns the logical operation and coordinates the source and destination backends: the source makes blocks available, the destination establishes residency, and the executor reports completion only after destination residency is confirmed by a KV event or backend completion report. For a move, source release is requested only after that confirmation. The transport (push, pull or native migration) is backend-specific. Policies can observe acceptance, progress, completion, partial completion, failure and cancellation, including which blocks succeeded. Implementations must prevent duplicate execution of the same logical intent, identified by target, blocks and revision. Retry behavior, including which failures are retried and how backoff is applied, is executor-defined; failures and exhausted retries are reported to the policy. A session ending, or its turn being routed elsewhere, may lead a policy to invalidate pending moves by emitting `cancel`. The executor coordinates cancellation through the relevant backend and reports the outcome. Cancellation of an in-flight operation is subject to the backend's advertised capabilities.
 
**4. Retention and removal.** `retain` is a priority plus TTL lease that lapses on its own if renewal stops. `demote` lowers priority and permits earlier eviction; it does not remove anything. `release` expresses a request to remove KV from a location, distinct from clearing a retention lease. Native actions must preserve that distinction: for example, `cpu.release` clears a CPU-tier retention lease and must not be represented as confirmed physical removal. A backend uses an invalidation/removal operation when available, or reports that physical removal is unsupported or unconfirmed. The framework defines the meaning of these intents, while lease-renewal strategy and scheduling are executor responsibilities. Removal must not interrupt an active read or transfer: a backend that cannot safely remove blocks in use reports them as deferred or skipped, and the executor may retry when they become eligible. Each backend advertises which semantics it guarantees and which it treats as advice.
 
**5. Consistency.** Precedence is resolved at two levels. Within a policy, the policy defines how its competing intents are ordered and resolved. Across policy kinds, the operator configures which kind takes precedence when their intents conflict; the executor applies that precedence consistently, independent of arrival order. The framework imposes no universal ordering across intent types or policy kinds.
 
Every intent carries a revision scoped to its session, taken from its source where one exists (the #3175 generation and revision), and the executor rejects an intent older than one it has already applied, so a stale trigger never overrides a newer state. Executor state starts in memory: after a restart, leases are re-derived from residency and session state, and TTLs cover the gap. With several EPP replicas, `CrossReplicaSyncer.GetOrSet` lets one replica claim each out-of-band intent, and request-scoped intents belong to the replica serving the request. Revision checks are done by the executor; a backend that can enforce fencing itself advertises it. Shared budgets and lease failover across replicas follow in step 2, behind the same interfaces.
 
**6. Location lifecycle.** A location has a stable logical identifier (for example, a node's pool) and an instance generation (the daemon or pod behind it). Locations register from config or discovery, with their readers and capabilities. When the generation changes, the location's residency is cleared until its new instance reports, and in-flight operations against the old one are cancelled. Deregistering a location removes its readers' credit and cancels its operations.
 
## Two kinds of policy
 
Policies fall into two kinds. By default both are rules in config, run by the built-in rules plugin:
 
| Kind | What it decides | Examples |
| :---- | :---- | :---- |
| Retention rules | What to keep, demote or release, and for how long | By session state: idle → retain with a TTL; suspended → lower retain priority (engine CPU) or `demote` (secondary tiers); deleted → release. Extensible to block metadata (system prompts at high priority, scratchpads demoted) when producers provide it |
| Placement rules | Where to move blocks, and whether a move pays | On resuming, or when a session's turns move to another location: migrate its missing blocks to the target, if transfer beats recompute within budget |
 
Placement rules call built-in functions for the parts that need computation: predicting where a session's next turn will run (from EPP's scoring state), choosing the source (`cheapestReadableSource()` picks the location holding the blocks with the lowest read cost to the target), and comparing transfer time with recompute time. Their thresholds are rule parameters. Within this reference rules plugin, more specific rules take precedence, and `release` supersedes `retain` and `demote` when they conflict. These are example policy semantics, not framework-wide ordering requirements. The rules plugin is one implementation, not a required policy model.
 
Go is the alternative for either kind: a custom algorithm implementing the same plugin type, for logic rules can't express, including learned predictors. Each kind has at most one policy, rules or Go, so two policies of the same kind never make conflicting decisions.
 
## Example config
 
An illustrative EPP config, not a schema proposal or a recommended algorithm. Policies, the executor and location backends are EPP plugins; budgets are the executor's parameters, set as defaults per location kind and enforced per location instance.
 
```yaml
plugins:
  # Retention rules
  - type: kv-retention-rules
    parameters:
      rules:
        - on: session-idle
          retain: { priority: 80, ttl: 5m }
        - on: session-suspended          # lifecycle stream
          retain: { priority: 40, ttl: 30m }   # lower priority on engine CPU
          demote: {}                           # kv.no_retain on secondary tiers
        - on: session-final              # x-llm-d-session-final, or deleted/crashed
          release: {}                    # kv.invalidate / cpu.invalidate
 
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
      budgets:                           # defaults per kind, enforced per location instance
        node-pool:
          bandwidth: 10Gbps
          retainedBytes: 64Gi
          concurrentMoves: 8
        engine-cpu:
          retainedBytes: 16Gi
          concurrentMoves: 4

  # Location backends: one per kind of location. Readers and tier come from the
  # data layer's topology; a backend only carries out intents.
  - type: kv-vllm-engine-backend
    parameters:
      kind: engine-cpu                   # each engine's own CPU offload
      transport: grpc                    # inline kv_hints + connector control RPC
  - type: kv-node-pool-backend
    parameters:
      kind: node-pool                    # #3047 shared pool, one per node
      daemonPort: 5557                   # pool daemon's envelope endpoint
```
 
Session-event rules work from day one with the existing producers and the lifecycle stream; block-type matching and `predictedTarget()` follow as producer metadata and scorer-backed prediction mature.
 
The first two reference policies are one of each: session retention (retain while idle, lower priority or demote on suspend, release on delete), and placement that migrates a session's missing blocks when its turns move to another location. Together they exercise every layer and give a baseline against pull-on-request. Placement pays off when it acts before a turn arrives, on a resume hint or for the turns after a session moves; the turn that triggers the move is already served by request-time fetch.
 
## Design choices
 
1. **Retain is a preference, not a hard pin.** Every retain sets a priority and a TTL under a lease; `demote` lowers stickiness. Under memory pressure the tier can still evict, so no policy can starve engines of memory.
2. **Rules first, Go for custom algorithms.** The built-in functions rules call (target prediction, transfer versus recompute) grow from what real placement rules need.
3. **Budgets are per location instance, set by the operator.** Bandwidth, retained bytes and concurrent moves are defaulted per kind of location and enforced per instance. Budgets are execution limits, not policy objectives; policies never see or change them.
4. **Capabilities are advertised, not assumed.** A backend may support retention but not migration, or copy but not move. The executor validates every intent against the target's capabilities.
5. **Every shipped policy comes with a benchmark.** It replays agent traces through `inference-perf` and compares against pull-on-request. A policy ships only if it beats that baseline.
 
## Non-goals
 
- A particular placement or eviction algorithm, optimization objective, cost model or prediction model.
- A universal KV block identity or storage format.
- A guarantee that prefetched KV will be reused.
- GPU HBM allocation or eviction, which stays with the engine.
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
 
