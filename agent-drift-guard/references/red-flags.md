# Red Flags

Use this file when a change starts to feel clean but may actually be hiding failure, spreading ownership, or adding unjustified structure.

## Contract Drift Patterns

These are strong signs the codebase has multiple conflicting stories about the same behavior:

- docs describe behavior that no current code path performs
- tests lock in behavior that contradicts current docs
- runtime code computes a branch or flag that is never exercised
- a side effect exists with no confirmed reader or consumer
- a feature appears implemented because helper functions exist, but no call site uses them

Questions to ask:
- What behavior is actually live right now?
- What behavior do tests currently enforce?
- What behavior do docs claim is intended?
- Which source is stale?
- Who actually consumes this side effect or output?

Prefer:
- reconciling the contract before refactoring
- confirming the live consumer path before preserving or expanding behavior
- deleting dead branches when the behavior is not real
- updating stale docs/tests as part of the same bounded change

## Failure-Hiding Patterns

Treat these as high-risk unless the behavior is explicitly correct for the domain:

- broad `try/catch` around application logic
- `catch` blocks that log and continue
- returning `[]`, `{}`, `null`, or fallback objects after unexpected errors
- defaulting missing config or env values to safe behavior
- swallowing network, database, parsing, or permission errors
- converting failed writes into best-effort success states
- optional chaining or nullish defaults used to bypass broken invariants

Questions to ask:
- Is this handling a known boundary condition or hiding an unknown defect?
- Would failing here be clearer and safer than continuing?
- If this path is wrong, how would anyone notice?

Prefer:
- narrow error handling at real boundaries
- explicit validation of required inputs/config
- error propagation with context
- domain-specific fallback only when it is truly correct

## Speculative Abstraction Patterns

Treat these as suspicious when introduced for one use case:

- new base class, wrapper, adapter, manager, engine, or registry
- generic hook or utility extracted from one component
- service layer added without multiple consumers
- orchestration layer created to avoid direct calls between two local modules
- reusable component extracted before the second real reuse case
- feature-local logic promoted to shared folders because it might be reused

Questions to ask:
- What exact duplication exists today?
- How many concrete consumers exist now?
- Is this abstraction reducing current complexity or preparing for imagined complexity?
- Would a reader understand the feature faster with this layer or slower?

Prefer:
- duplication over premature generalization
- feature-local modules over shared modules
- direct composition over indirection
- extraction only after repetition becomes real

## Complexity Creep Patterns

These changes often look organized but increase cognitive load:

- turning one straightforward module into many small files without a real boundary gain
- introducing extra types/interfaces that mirror existing shapes without adding safety
- creating helper functions that obscure rather than clarify intent
- splitting logic across hooks, services, stores, and utils for a single flow
- introducing global state for local UI or local data flow
- adding configuration surfaces for behavior that has only one valid mode

Questions to ask:
- Did this reduce the number of concepts or just spread them out?
- Did it reduce branching and coupling, or only rename them?
- Could this be smaller and still clear?
- What new knowledge must a maintainer now carry?

Prefer:
- fewer files with stronger cohesion
- inline clarity over abstract helpers
- local state over global state
- narrow public interfaces

## Broad Cleanup Drift

These refactors often feel productive while increasing fragmentation:

- renaming or moving many files to improve consistency without fixing a concrete defect
- touching a whole feature surface when the actual issue lives in one seam
- splitting modules because they feel large before naming the coupling or failure problem
- proposing standardization mainly because neighboring files differ in style

Questions to ask:
- What exact seam is broken?
- What specific user-visible, debugging, or ownership problem does this broader cleanup solve?
- If I changed only the narrow seam, what would still be wrong?
- Am I improving the system, or satisfying an aesthetic preference for uniformity?

Prefer:
- seam-level refactors with a clear cut line
- local inconsistency over wider fragmentation when the inconsistency is harmless
- expanding scope only when adjacent work is required for coherence or correctness

## Dishonest Interface Patterns

These interfaces hide reality and make failures harder to reason about:

- return types that imply success when failure is common
- optional values without explaining why absence is valid
- booleans where richer domain states are required
- broad `unknown` or weak map shapes at important boundaries
- functions that both fetch and silently normalize broken data

Questions to ask:
- Does the type reflect actual runtime possibilities?
- Can callers distinguish missing, invalid, and failed states?
- Is this function doing more than its name suggests?

Prefer:
- explicit result/state modeling
- narrower function contracts
- validation near boundaries
- naming that matches behavior

## Architecture Smells During Cleanup

Cleanup work often drifts when it becomes architecture theater:

- replacing one abstraction layer with another abstraction layer
- moving files across folders without reducing complexity
- renaming boundaries without changing behavior or dependency shape
- centralizing logic into a shared service that becomes a bottleneck
- introducing patterns before proving they help this repository

Questions to ask:
- What concrete pain is this cleanup removing?
- What got deleted?
- Is the resulting dependency graph simpler?
- Is ownership clearer after the change?

Prefer:
- deletion before redesign
- narrower boundaries
- clearer ownership
- behavior-preserving simplification

## Consumerless Side Effects

These changes are risky because they make the system look more complete while adding behavior nobody uses:

- creating notifications that no surface displays
- preserving writes only because they already exist
- adding emitted fields that no reader checks
- keeping integration hooks alive without any active caller

Questions to ask:
- Where is the consumer?
- Is it live, tested, and user-visible?
- If the consumer does not exist, should this behavior be removed instead of extended?

Prefer:
- tracing side effects to their reader before changing them
- skipping non-critical side effects on uncertainty
- fail-closed behavior when user preferences or permissions cannot be trusted
