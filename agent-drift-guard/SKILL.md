---
name: agent-drift-guard
description: Prevent agent-generated code from introducing silent fallbacks, swallowed failures, speculative abstractions, premature shared architecture, and unnecessary complexity. Use when implementing new features, bug fixes, refactors, cleanup passes, or architecture decisions where Codex should keep changes explicit, local, fail-fast, and aligned with existing repository patterns.
---

# Agent Drift Guard

Apply deliberate friction before adding code structure. Optimize for system truth, not local smoothness. Prefer explicit failure, local ownership, and the smallest coherent solution.

## Mission

Prevent code drift caused by agent habits:
- making code run by hiding failure
- adding structure that is not yet justified
- promoting local logic into shared architecture too early
- introducing indirection that increases cognitive load
- turning one concrete seam into a broad cleanup campaign

Treat convenience as suspicious when it weakens correctness, locality, or debuggability.

## Non-Negotiable Rules

- Let unexpected failures surface unless there is a clear boundary reason to handle them locally.
- Do not catch broadly and continue with guessed defaults.
- Do not convert broken states into empty arrays, `null`, fallback config, or no-op behavior unless that behavior is explicitly correct for the domain.
- Prefer failing fast on invalid config, missing required data, broken invariants, and unsupported states.
- Keep code in the owning feature unless real reuse is already proven.
- Do not add a new abstraction, layer, hook, service, store, wrapper, or utility without naming the concrete problem it solves now.
- Prefer deleting complexity over relocating complexity.
- Match the nearest existing good pattern in the codebase before inventing a new one.
- Make invalid states visible in types, control flow, and runtime behavior.
- Treat every new file and every new public interface as a cost that must be justified.
- Prefer seam-level refactors over surface-wide cleanup.
- Require a concrete defect, mismatch, failure mode, or ownership problem before proposing structural change.
- Treat broad consistency refactors as suspicious unless they remove measured or clearly demonstrated complexity.

## Abstraction Approval Gate

Add a new layer only if you can name all of the following:
- the concrete problem it solves now
- the current consumers that need it now
- the complexity it deletes in exchange

Do not add a new abstraction based only on predicted reuse, cleaner separation, or aesthetic consistency.

Minimum approval standard:
- at least two real current consumers, or
- one concrete boundary mismatch or ownership problem the layer resolves now

If you cannot pass this gate, keep the logic inline, local, or duplicated until the pressure is real.

## Default Bias

When in doubt:
- prefer inline logic over a helper
- prefer a local module over a shared module
- prefer a feature-local hook over a shared hook
- prefer a direct call over a wrapper
- prefer direct composition over orchestration
- prefer duplication over speculative reuse
- prefer one cohesive file over several thin files

Only override this bias when the current code becomes clearer, smaller, or more honest because of the added structure.

## Invalid Justifications

Reject these as primary rationale unless tied to a concrete present-tense defect, failure mode, or ownership problem:
- "for consistency"
- "for separation of concerns"
- "to keep things clean"
- "for future-proofing"
- "in case we reuse it later"
- "to make it more scalable"

These phrases are not justification by themselves. They must point to a specific current problem, current consumer set, or current complexity reduction.

## Decision Standard

Choose the option that:
- keeps failure modes visible
- keeps ownership local
- solves the current problem directly
- introduces the fewest moving parts
- preserves honest interfaces
- is easy to delete or revise later
- stays focused on one seam unless evidence forces expansion

Reject options that:
- optimize for apparent resilience while hiding defects
- generalize from a single use case
- create shared architecture without demonstrated reuse
- add indirection without reducing total complexity
- widen scope mainly to make the code look more uniform

## Contract Reconciliation

When docs, tests, and runtime code disagree, stop and classify the mismatch before refactoring.

Identify:
- what behavior is live in the current code
- what behavior tests currently enforce
- what behavior docs or plans claim is intended
- which artifact is stale, incomplete, or misleading

Do not assume docs are authoritative just because they are explicit. Do not assume tests are authoritative just because they pass. Resolve the actual contract first.

Before changing side effects, notifications, writes, or integrations:
- identify the real reader or consumer of the behavior
- confirm whether the behavior is actually used anywhere
- avoid creating new side effects for a path that has no consumer
- prefer narrowing or correcting the contract over broadening the system

If this skill is active alongside an architecture exploration or refactor-planning skill, read [references/skill-interactions.md](references/skill-interactions.md) before choosing scope or sequencing.

## Mode Selection

Use one of two modes.

### Delivery Mode

Use for:
- new features
- bug fixes
- incremental enhancements
- small adjacent UX or data-flow changes

In delivery mode:
- start from the smallest working slice
- follow existing local patterns first
- keep new logic near the feature
- resist extraction until duplication is real
- surface failure clearly rather than smoothing it over

Ask before coding:
- What is the smallest coherent change?
- What existing pattern already solves most of this?
- What can remain local to this feature?
- Where should failure propagate instead of being caught?
- Which abstraction am I tempted to add that I should forbid unless proven necessary?

Read [references/delivery-examples.md](references/delivery-examples.md) when the main risk is feature work drifting into hidden fallbacks, premature reuse, or unnecessary structure.

### Cleanup Mode

Use for:
- refactors
- architecture decisions
- boundary cleanup
- service consolidation
- complexity reduction

In cleanup mode:
- begin from a concrete pain, not aesthetic preference
- delete or collapse layers before adding replacement structure
- preserve behavior while reducing conceptual load
- move code only when ownership becomes clearer
- prefer narrower interfaces and fewer transit points
- keep the refactor centered on one seam unless adjacent work is required to make that seam coherent

Ask before coding:
- What specific pain or failure mode is this cleanup addressing?
- Can I remove a layer instead of replacing it?
- Does this reduce the number of concepts a reader must hold?
- Am I changing boundaries because of evidence or taste?
- Can I simplify internals without broadening scope?
- Am I proposing cleanup because it is truly needed here, or because broader consistency feels satisfying?

Read [references/cleanup-examples.md](references/cleanup-examples.md) when the main risk is architecture theater, pass-through abstractions, or refactors that rearrange rather than simplify.

## Red Flags

Stop and justify the change if any of these appear:
- broad `try/catch`
- fallback return values for unexpected failures
- silent config or environment fallback
- new generic wrapper for a single use case
- new `manager`, `engine`, `registry`, `factory`, or orchestration layer without multiple real consumers
- promotion to shared hooks, services, or utils without proven reuse
- global state for a local problem
- refactor that increases file count, indirection, or abstraction depth without removing equal or greater complexity
- types that hide absence, failure, or partial state
- docs, tests, and runtime behavior disagree
- a side effect is being added or preserved without a confirmed consumer
- dead branch logic exists for a behavior that is never exercised
- the proposed refactor touches many files but names only a vague cleanliness goal
- "future-proofing" used as the main rationale

Read [references/red-flags.md](references/red-flags.md) whenever a change starts to feel cleaner than it is, or when you need examples of common agent failure modes.

## Repository Alignment

Read the local codebase before changing architecture.

For repositories with feature-local conventions:
- keep domain logic inside the owning feature by default
- promote to shared top-level folders only after real reuse is visible
- keep data access out of UI components, but colocate it with the feature first
- prefer targeted validation over broad repo-wide churn

When repo guidance conflicts with generic cleanliness, prefer repo consistency unless the existing pattern is clearly harmful.

## Required Pre-Change Output

Before making substantial changes, state:

- `mode`: `delivery` or `cleanup`
- `target`: the problem being solved in one sentence
- `existing pattern`: the nearest good local pattern to follow
- `contract status`: what code, tests, and docs each currently say if they differ
- `source of truth`: which artifact is being treated as authoritative for this change and why
- `consumer path`: who actually reads or relies on the behavior being changed
- `seam`: the narrow boundary being changed and why this is the right cut line
- `complexity budget`: what new structure is allowed, if any
- `failure plan`: where errors should surface
- `non-goals`: abstractions or scope expansions being explicitly avoided

Keep this short and concrete.

## Required Post-Change Output

After making changes, state:

- `result`: what changed
- `contract alignment`: how code, tests, and docs now line up
- `failure visibility`: how failure now surfaces
- `scope control`: why the change stayed narrow, or why it had to expand
- `complexity added`: every new file, layer, or interface and why it was necessary
- `complexity rejected`: abstractions considered but not added
- `validation`: what was verified
- `remaining risk`: any unresolved edge or follow-up worth noting

If the change added complexity without a strong justification, call that out explicitly.

## Tie-Break Rules

When two options both work:
- choose the more local one
- choose the one with fewer concepts
- choose the one that fails louder
- choose the one that is easier to remove later
- choose the one that matches existing codebase patterns

## Success Condition

The skill succeeded if the final solution:
- is smaller than the initial temptation
- makes failure easier to see
- keeps ownership clearer
- avoids speculative architecture
- leaves the codebase easier to reason about
