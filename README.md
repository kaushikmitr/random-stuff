

# KV Placement Policy Framework in EPP

## Summary

Build a framework in EPP for programmable KV placement and lifecycle management. It lets deployments plug in their own policies for deciding what KV to move, retain, demote, or release, and when, without prescribing the policy's algorithm, optimization objective, or workload assumptions.

The framework separates three concerns:

- **Policy plugins** decide what actions should be taken.
- **The executor** manages execution, scheduling, budgets, retries, and operation lifecycle.
- **Backend plugins** implement operations against specific KV locations and storage systems.

The framework supports built-in rule-based policies as well as custom Go implementations. It is designed to accommodate different KV locations, including per-engine CPU offload, shared node pools, and fleet-wide storage.

This proposal defines framework contracts, not a placement algorithm. Policies may use simple rules, heuristics, learned predictors, or custom algorithms. The examples below illustrate how a policy can use the framework; they are not requirements on every policy or on the executor.

## Context

Shared KV tiers make it possible to reuse KV across engines and sessions. However, the router may only know about KV produced by a particular pod, even when equivalent KV is available elsewhere.

Several mechanisms can support KV lifecycle operations:

- vLLM exposes mechanisms for KV transfer and lifecycle management, including KV hints, CPU retention and release, and secondary-tier adapters.
- P2P migration proposals explore moving KV between engines.
- Dedicated node pools can provide shared KV capacity.

The framework should make these mechanisms accessible through a common abstraction, without coupling policy implementations to a particular storage system or transfer mechanism.

## Core abstraction: KV locations

A **KV location** represents a place where KV blocks can reside and from which they may be read.

Examples include:

- An engine's local CPU offload tier.
- A shared node pool.
- A fleet-wide KV store.

A location exposes metadata describing its identity, tier, read cost, and the engines that can read from it. The framework distinguishes physical residency from accessibility: a block may reside in one location while being readable by multiple engines.

The data layer maintains residency information and makes it available to policy implementations. Residency and accessibility can change over time as blocks are added, removed, or become unavailable.

### Location metadata

A location should expose:

- **Identity:** a stable logical identifier for the location.
- **Tier:** the storage tier, such as local CPU, shared CPU, or remote storage.
- **Read cost:** information that can help a policy reason about access costs.
- **Residency:** which blocks are currently stored at the location.
- **Accessibility:** which engines can read blocks from the location.
- **Capabilities:** supported operations and their guarantees.

The framework should not assume that every location supports every operation or that every block is accessible from every engine.

### Intents

Policies express desired outcomes through intents. The executor and backend translate those intents into concrete operations.

Examples include:

| Intent | Meaning |
|---|---|
| `retain` | Express a preference to keep KV available for a period of time. |
| `demote` | Lower the retention priority of KV, allowing it to be evicted sooner. |
| `release` | Request that KV be removed from a location. |
| `migrate` | Establish residency at another location. |
| `migrate(copy)` | Copy KV to another location while preserving the source. |
| `migrate(move)` | Move KV to another location, releasing the source after the destination is established. |
| `fetch` | Request KV from a readable location for a request-time operation. |

Intents are independent of the backend operations used to fulfill them.

### Wire format and delivery

The framework supports two delivery paths:

- **Inline request path:** `kv_hints` carry hints associated with a live request.
- **Control path:** an RPC or equivalent control interface submits proactive, asynchronous operations.

The inline path should remain lightweight and nonblocking. Longer-running operations should be handled asynchronously by the executor.

## Mapping onto EPP

The framework maps onto EPP through the following components:

1. **Event sources:** EPP hooks, engine events, and agent lifecycle streams expose relevant changes.
2. **Producers:** translate source-specific events into framework observations and maintain the residency index.
3. **Policy plugins:** consume observations and emit intents.
4. **Executor:** schedules and executes intents, manages operation lifecycle, and enforces execution budgets.
5. **Backend plugins:** translate framework operations into storage- and engine-specific APIs.
6. **KV locations:** represent the actual places where KV resides.

This separation allows policies and backends to evolve independently.

## How it works

1. EPP hooks and agent hints provide observations about requests, engines, and KV lifecycle events.
2. The Agent Substrate lifecycle stream provides information about engine and location changes.
3. Producers normalize these events and update the residency index.
4. A policy consumes observations and emits one or more intents.
5. The executor validates and schedules those intents.
6. The appropriate backend performs the requested operation.
7. Operation outcomes are reported back to the executor and made available to policies.

The executor supports two execution paths:

- **Inline execution:** handles lightweight operations associated with a live request.
- **Background execution:** handles proactive and potentially long-running operations through an asynchronous queue.

The executor owns execution concerns such as budgets, queueing, priorities, retries, cancellation, and outcome reporting. It should not own policy decisions.

Backends advertise their capabilities so that the executor can determine which operations are supported by a particular location.

### Framework contracts

The framework needs explicit contracts between observations, policies, the executor, and backends. These contracts define interoperability without prescribing policy algorithms.

#### 1. Observation contract

The framework must distinguish physical residency from accessibility.

A shared copy is resident once, even if multiple engines can read it. The observation model should expose these concepts separately:

- Location identity.
- Block residency.
- Reader set or accessibility.
- Tier and read-cost metadata.
- Location availability and capability information.

Endpoint visibility should be derived from accessibility rather than treated as an independent copy of residency. Membership and availability are dynamic and must be reflected in observations.

#### 2. Identity and compatibility contract

A block identifier is meaningful only within its identity domain. For example, a 64-bit engine-local hash is not necessarily a portable storage key.

Compatibility may depend on:

- Model and model revision.
- Tokenizer.
- KV layout and configuration.
- Block size.
- LoRA adapter.
- Prefix hash scheme.
- Multimodal inputs and associated metadata.

Backends must advertise relevant identity and compatibility requirements. The framework should not mandate one universal block format or identifier scheme.

#### 3. Intent and migration contract

Policy intents must remain separate from backend operations.

For example, `migrate` expresses a desired residency outcome. The backend determines how that outcome is achieved.

The framework must distinguish copy from move semantics. For a move, the source must not be released until destination residency has been committed and, where required, verified as readable.

The operation lifecycle should distinguish states such as:

- Accepted.
- Running.
- Completed.
- Failed.
- Cancelled.
- Expired.

Acceptance must not be confused with completion. The contract should also define behavior for partial transfers, duplicate submissions, retries, capacity failures, and cancellation.

#### 4. Retention contract

Retention operations express preferences with explicit time bounds.

- `retain` is a time-bounded preference or lease, not necessarily a hard pin.
- `demote` lowers retention priority and permits earlier eviction; it is not equivalent to release.
- `release` requests removal from a location.

Backends advertise the guarantees they provide for these operations. The contract must also define how release interacts with active reads and transfers.

#### 5. Executor consistency contract

The framework must define the scope of revisions and generations, such as session, block, or location.

It must also define:

- Persistence across executor restarts.
- Behavior with multiple executor replicas.
- Idempotency and duplicate operation handling.
- Retry and cancellation semantics.
- Ordering and conflict resolution.
- Outcome reporting.

Where fencing is needed, the contract should distinguish guarantees enforced by the backend from checks performed only by the executor.

#### 6. Location and backend lifecycle

The framework must distinguish a stable logical location identifier from a particular instance or generation, such as a pod or pool daemon.

It should define registration, reader membership, capability discovery, unavailability, and deregistration. Backends should expose supported operation semantics and, where applicable, operation status and cancellation.

These contracts define what every implementation must agree on. They intentionally leave policy objectives, source-selection strategy, prediction, cost models, thresholds, rule ordering, and optimization algorithms to the policy implementation or deployment.

## Two kinds of policy

The framework supports multiple policy implementations.

### Built-in rules policy

A built-in rules policy provides a convenient implementation for common use cases. It can express retention and placement rules using configuration.

For example, a deployment might define rules to:

- Retain KV for sessions likely to continue.
- Demote KV after a period of inactivity.
- Release KV when it is no longer useful.
- Request migration to a shared location under configured conditions.

The rules policy is one possible implementation, not a required policy model. Its rule ordering, conditions, and decision procedures are specific to that implementation.

### Custom Go policies

Deployments can implement custom policies in Go when the built-in rules policy does not meet their requirements.

A custom policy can consume framework observations and emit intents using the same interfaces as the built-in policy. It can implement its own decision procedures without changing the executor or backend interfaces.

## Configuration example

The following is illustrative configuration for a rules-based policy. It is not a required schema or a recommended placement algorithm. Deployments can substitute a different policy implementation.

    policy:
      type: rules
      config:
        retention:
          - name: retain-active-session
            condition: session_active
            action: retain

          - name: demote-idle-session
            condition: session_idle
            action: demote

        placement:
          - name: migrate-to-shared
            condition: deployment_specific_condition
            action: migrate
            target: shared-node-pool

The actual schema and supported conditions are implementation-specific.

## Design considerations

### Policy and execution separation

Policies decide what should happen. The executor decides how to schedule and execute the requested operations.

This separation allows deployments to change policy implementations without changing storage integrations or execution infrastructure.

### Backend capability discovery

Backends advertise which operations they support and the guarantees they provide. The executor uses this information to validate and dispatch intents.

A backend may support retention but not migration, or migration by copy but not move. The framework should not assume uniform capabilities across locations.

### Per-location budgets

The executor can enforce budgets for operations against individual locations. This prevents one policy or workload from overwhelming a backend.

Budgets are execution constraints, not policy objectives.

### Asynchronous execution

Proactive placement and migration can be long-running. These operations should be submitted asynchronously and expose their lifecycle and outcomes.

Request-time operations should avoid blocking on unrelated background work.

### Coordination across replicas

The design should account for multiple EPP replicas and concurrent operations. The framework must define the consistency and fencing guarantees required to prevent conflicting operations.

Full multi-replica coordination can be introduced incrementally, provided the initial implementation has explicit limitations.

## Non-goals

This proposal does not prescribe:

- A particular placement or eviction algorithm.
- A particular optimization objective or cost model.
- A prediction model or workload assumption.
- A universal KV block identity or storage format.
- A guarantee that prefetched KV will be reused.
- GPU HBM allocation or eviction policy.
- Support for every operation on every KV location.

The framework provides the interfaces and execution machinery needed to implement different policies and integrate different backends.

## Rollout plan

### Step 1: Establish the framework

- Define the location, observation, intent, policy, executor, and backend interfaces.
- Add the residency index and event producers.
- Implement the executor's inline and background execution paths.
- Add a basic backend integration.
- Implement a simple rules-based policy as an example.

### Step 2: Expand integrations and policy support

- Add additional KV location backends.
- Add custom Go policy support.
- Improve operation lifecycle reporting and observability.
- Add coordination and consistency support for multiple EPP replicas.
- Benchmark different policy implementations and backend integrations.

## References

- [KV hint envelope and KV lifecycle support](https://github.com/vllm-project/vllm)
- [P2P migration proposal](https://github.com/llm-d/llm-d)
- [EPP and InferencePool documentation](https://github.com/kubernetes-sigs/gateway-api-inference-extension)

