This assessment targets senior systems engineers with real-world C, C++, and C# experience. It focuses on judgment, design reasoning, and production-grade tradeoffs rather than syntax recall. Questions are scenario-based and require written reasoning, not multiple choice., The package below contains problems, expected strong/weak response signals, and evaluation criteria to separate senior from mid-level answers.

## Problem 1 — Memory Management Under Stress (C/C++)
- Scenario: A low-latency service processes variable-sized messages from a network feed and reuses buffers to reduce allocations. Intermittently, the process’s RSS grows until OOM kills it. Logs show rare decoding errors and occasional retries. You must propose a diagnosis and mitigation plan.
- What to deliver: A short writeup describing the likely root causes, specific diagnostics, and code-level mitigations.
- Strong signals:
  - Hypotheses that connect RSS growth to fragmentation/leaks (e.g., allocator behavior, unbounded caches, mismatched ownership) and rare decode errors (e.g., UB from buffer reuse, double-free/aliasing).
  - Concrete investigation steps: heap profiling (jemalloc/malloc hooks), leak check, lifetime/ownership audit, guard pages/ASan/UBSan, stress with deterministic seeds, capture of allocation sites.
  - Mitigations with tradeoffs: pooling with bounds, slab/arena reset cadence, RAII/unique_ptr/shared_ptr review, correcting ownership semantics, backpressure on retries, validating buffer lifetimes across threads.
  - Risk/impact reasoning: how changes affect latency/throughput; rollback/observability plans.
- Weak signals:
  - Generic “use valgrind” without tying to workload; hand-wavy “optimize memory.”
  - Ignoring fragmentation vs. leak distinction; no boundedness/backpressure.
  - No plan to validate fixes under load or to prevent regressions.
- Evaluation criteria:
  - Technical depth on lifetime/ownership and allocator behavior.
  - Ability to design observable experiments, not just guesses.
  - Clarity on performance vs. safety tradeoffs and rollback/testing strategy.

## Problem 2 — Concurrency and Failure Semantics (C#)
- Scenario: A service uses async/await to process requests that write to a database and publish to a message bus. Occasionally, the write succeeds but the publish fails, leading to downstream inconsistencies. The current code wraps both operations in a try/catch and retries the whole block three times. Propose a robust redesign.
- What to deliver: A design note (text + sketch) covering flow, failure handling, idempotency, and observability.
- Strong signals:
  - Identifies exactly-once/at-least-once implications; recommends outbox pattern or transactional outbox with background dispatcher, or database + bus transactional guarantees where available.
  - Idempotent operations (e.g., dedupe keys, upserts), correlation IDs, poison handling, and retry policy tuned per failure type.
  - Separation of concerns: business logic vs. transport; structured logging/metrics/tracing for each phase.
  - Addresses concurrency hazards: ConfigureAwait in library calls, avoiding threadpool starvation, bounding concurrency with SemaphoreSlim/Channels.
- Weak signals:
  - “Retry everything” without idempotency; no distinction between transient and fatal errors.
  - Ignoring observability; ignoring ordering or deduplication.
- Evaluation criteria:
  - Correctness under partial failure; explicit contract for delivery semantics.
  - Clarity on idempotency strategy and data model changes.
  - Operational maturity: metrics, alerts, backpressure, poison flow.

## Problem 3 — Performance Tradeoffs in a Cross-Language Module (C/C++)
- Scenario: A C++ image-processing module is P/Invoked from C#. Latency P99 regressed after adding optional per-frame filters. CPU is mostly user time; perf shows cache misses around filter selection and frequent small heap allocations. Design a path to regain latency without removing features.
- What to deliver: A prioritized plan with proposed code changes and measurement strategy.
- Strong signals:
  - Proposes eliminating per-call allocations (arena per frame, SSO, object pools), reducing virtual dispatch/branch mispredicts (strategy table, function pointers, devirtualization).
  - Considers data layout for cache (SoA vs AoS), SIMD opportunities, and batching.
  - Measures via perf/ETW/EventPipe; ties changes to hypotheses; keeps ABI stable for P/Invoke.
- Weak signals:
  - Vague “optimize” with no plan; ignores interop cost; no cache awareness.
- Evaluation criteria:
  - Ability to connect perf data to code structure; incremental, measurable steps.
  - Awareness of interop costs and ABI stability.
  - Balancing throughput vs. latency and correctness.

## Problem 4 — Intentional Ambiguity Requiring Clarification (C/C#/C++)
- Scenario: You are asked to design a shared library that exposes a thread-safe “session” object used by multiple services. Requirements say “session operations must be atomic and fast,” but do not specify isolation level, contention profile, or allowed blocking. Provide an initial design and list the questions you must resolve with the product owner before finalizing.
- What to deliver: An initial sketch plus a clarification request.
- Strong signals:
  - Lists deferrable evaluation signals (must be clarified, not inferred): required isolation (e.g., snapshot vs. linearizable), max concurrency, read/write mix, timeout budgets, reentrancy expectations, cancellation semantics, memory limits per session, platform constraints (Windows/Linux), language ABI boundaries, and allowed blocking in callbacks.
  - Proposes provisional design with explicit placeholders (e.g., optimistic concurrency with retries, or lock-stripe + RW locks) and marks decisions as contingent on clarifications.
  - Documents observability and testing plan gated on clarified requirements.
- Weak signals:
  - Pretends requirements are clear; hard-codes a locking strategy without asking about isolation/latency budgets.
  - No explicit list of deferred signals.
- Evaluation criteria:
  - Quality of clarification questions and recognition of underspecification.
  - Provisional design appropriateness given unknowns; clear placeholders and fallback paths.
  - Risk awareness around deadlocks, starvation, and ABA/lifetime hazards.

## Review Rubric (apply per problem)
- Senior signals: concrete hypotheses tied to scenarios; explicit tradeoffs; bounded resources; observability and rollback/test plans; correct use of language/runtime primitives (RAII/ownership in C/C++; async, cancellation, and idempotency in C#); clarity on concurrency and failure models.
- Mid-level signals: partial recognition of issues but shallow plans; missing tradeoffs or observability; retries without idempotency; memory/perf comments without allocator/layout specifics.
- Superficial signals: generic advice, tool name-dropping without linkage to scenario, no validation plan, ignores production constraints.

## Usage Notes
- Require written reasoning, diagrams optional.
- Timebox: 90–120 minutes total; depth over breadth.
- Do not grade on syntax; grade on engineering judgment, completeness of risk/rollback, and clarity of assumptions.

