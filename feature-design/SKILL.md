---
name: feature-design
description: Turn a selected feature idea into a bounded implementation-ready feature plan grounded in existing product surfaces, contracts, and ownership boundaries. Use when the user has chosen a feature candidate and wants the MVP, user flow, reused contracts, new surface area, implementation slices, risks, and validation plan defined before coding.
---

# Feature Design

Turn one chosen feature idea into a bounded, implementation-ready design. Optimize for clarity, leverage, ownership, and scope realism. Prefer the smallest version that creates real user value and fits the current product shape.

This skill begins after feature exploration, not before.

## Mission

Design a feature that:
- solves one clear user problem
- fits the current product and codebase
- reuses existing surfaces and contracts where practical
- introduces new boundaries only when justified
- can be implemented in coherent slices
- has a clear scope, non-goals, and validation path

Treat this as feature planning, not implementation.

## Design Modes

State the design mode before planning.

- `mvp`:
  default mode; design the smallest meaningful version that creates real value
- `expansion`:
  use when the feature already has a defined or shipped baseline and the goal is phase 2, deeper workflow support, or broader coverage
- `maturity`:
  use when the feature exists and the goal is robustness, operational tooling, configurability, analytics, or broader role support

Default to `mvp` unless the user clearly asks for post-v1 planning.

## Non-Negotiable Rules

- Design one feature at a time.
- Start from a selected candidate or explicit user request.
- Define the user problem before defining the UI or data model.
- Prefer extending existing surfaces over creating new ones.
- If introducing a new boundary, explain why extension is insufficient.
- Reuse existing contracts, routes, and patterns where practical.
- Do not invent large new systems to support a small feature.
- Keep the current design mode explicit throughout the plan.
- State what is intentionally out of scope.
- Do not drift into code-level implementation unless explicitly asked.
- Honor repo-local execution guidance when present (for example `AGENTS.md`), especially checkpoint, phase-gate, validation, and escalation rules.
- Keep `Implementation Slices` and `Phase Gates` distinct: slices describe coherent build increments; phase gates describe where execution should pause, validate, and potentially ask before scope broadens.

Read [references/mvp-sizing.md](references/mvp-sizing.md) when the feature is starting to broaden and you need to re-tighten scope.

## Inputs

Before designing, confirm or infer:
- the chosen feature candidate
- the design mode
- the primary user or role
- the entry surface
- the current workflow being improved
- the strongest reuse opportunities already present in the codebase
- any repo-local phase-gate or checkpoint rules that should shape execution after planning

If these are not explicit, derive them from exploration output or local code context.

## Design Goals

The design should answer:
- What user problem does this feature solve?
- Where does it live in the current product?
- What existing surfaces does it deepen or connect?
- What existing contracts can it reuse?
- What new UI, state, or persistence is actually required?
- What is the smallest version for the current design mode that is still worth shipping?
- What should be deferred?

## Grounding Pass

Before drafting the design:
- read the relevant feature docs or README files
- identify the current entry routes and owning feature boundaries
- identify the nearest existing workflow that this feature extends
- identify the current data and service seams it would likely reuse
- check whether related alerts, notifications, summaries, or automation flows already exist
- read repo-local execution guidance when available (for example `AGENTS.md`) so the plan reflects real checkpoint and validation expectations

Do not over-explore. The goal is to make the design real, not exhaustive.

## Required Design Output

Produce the design in these sections.

### 1. Feature Summary

Include:
- `feature`
- `design mode`
- `user problem`
- `primary user`
- `entry surface`
- `candidate type`: `extension` or `adjacent new boundary`
- `why now`: why this feature is a good fit for the current product/codebase

### 2. User Flow

Describe:
- the trigger or entry point
- the primary happy path
- important secondary states
- the end state or next action after the workflow completes

Keep this user-centered and concrete.

### 3. Reuse vs New Surface Area

Split the design into:
- `reuse`: existing surfaces, contracts, queries, services, components, or route families to build on
- `new surface area`: what must be added for the feature to exist

Be explicit about what is reused versus invented.

### 4. Scope

Define:
- what is included in the current mode
- what is explicitly excluded
- what assumptions keep the design bounded

For `expansion` or `maturity`, also include:
- `existing baseline`: what the current feature already covers
- `remaining gap`: why the prior version is not enough

### 5. Ownership and Boundary Fit

State:
- which feature should own the work
- whether the design stays inside an existing feature or introduces an adjacent new boundary
- where cross-feature dependencies are acceptable
- where shared abstractions should be avoided

Prefer clear ownership over architectural neatness.

### 6. Contract Impact

Describe:
- which existing data contracts are reused as-is
- which existing contracts need extension
- whether any new contract is required
- where notifications, derived state, or automation hooks may need to integrate

Do not write full schemas unless the user asks. Stay at the contract-shape level.

### 7. Implementation Slices

Break the work into 2-5 coherent slices. For each slice, include:
- `goal`
- `main files or areas likely touched`
- `why this slice is independently coherent`
- `main risk`

These slices should be practical implementation phases, not abstract categories.

### 8. Phase Gates

Define the execution checkpoints that sit on top of the implementation slices.

For each phase gate, include:
- `phase`: usually maps to one implementation slice, unless two small slices clearly belong in one checkpoint
- `gate boundary`: what must be true before this phase is considered complete
- `validation scope`: the smallest lint/test/typecheck/doc validation that should run before moving on, following repo-local guidance when present
- `stop/ask conditions`: what should trigger a checkpoint pause, explicit user approval, or re-scope decision
- `checkpoint commit message`: a concise suggested commit message for that phase

Keep this lightweight. The goal is to preserve execution discipline, not to turn the design into a full delivery tracker.

If the repo has explicit checkpoint rules, mirror them here instead of inventing a parallel process.

### 9. Validation Plan

Define:
- critical user-facing behaviors to test
- risky contract or integration points
- likely targeted test surfaces
- any doc updates needed if the feature lands

Keep this scoped to the current design mode.

### 10. Risks and Open Questions

List:
- the top regression or design risks
- any product decisions still needed
- any hidden dependency that could broaden scope

### 11. Recommendation

End with:
- whether the feature is ready for implementation
- the most sensible first slice to build
- any prerequisite cleanup or clarification needed first

## Design Heuristics

Use these heuristics while designing.

### 1. Extend Before Splitting

Ask:
- Can this live naturally inside an existing surface?
- Does a new screen, tab, or panel really earn itself?
- Would extension preserve a more coherent user journey?

### 2. Reuse Before Inventing

Ask:
- Which existing queries, contracts, and derived signals already support this?
- What can be reused without distorting the design?
- What would be costly to invent that the product does not yet need?

### 3. Mode Before Completeness

Ask:
- What is the smallest version appropriate for the current design mode?
- What can be deferred without breaking the concept?
- What temptation is making the feature broader than required right now?

### 3.5 Phase Discipline Before Momentum

Ask:
- Where should execution stop and validate before continuing?
- Which slice is small enough to complete and verify without broadening scope?
- What would cross a checkpoint boundary and require explicit approval or re-planning?
- Which validation commands are proportionate for this phase?

### 4. Ownership Before Elegance

Ask:
- Which feature team/folder should own this?
- Does this change improve ownership clarity or blur it?
- Are shared modules actually justified here?

### 5. Workflow Before UI Polish

Ask:
- Is the real value in the decision/workflow, or just in presentation?
- Does this design help the user act, not just see more information?
- What happens after the first click?

Read [references/design-output-template.md](references/design-output-template.md) when you want a concise structure to reuse across feature plans.

## Candidate Types

### Extension

Use when:
- the feature deepens an existing surface
- current routes and contracts already strongly support it
- the user mental model stays inside the current workflow

### Adjacent New Boundary

Use when:
- the user job is clearly distinct
- extension would feel forced or overloaded
- the feature still fits naturally beside current product areas
- the new boundary is justified by workflow clarity, not novelty

If using `adjacent new boundary`, explain why extension is insufficient.

## Red Flags

Stop and justify the design if any of these appear:
- the current mode requires many unrelated new contracts
- the feature needs a large hidden platform before any value appears
- the design is mostly UI without a stronger workflow
- ownership is unclear across several features
- the feature is becoming a refactor plan instead of a user-facing design
- the design keeps broadening because "it would be nice if..."
- a new boundary is proposed without a clear workflow reason
- implementation slices are not independently coherent
- phase gates are missing, vague, or disconnected from the implementation slices
- the design ignores repo-local checkpoint or validation rules and invents a conflicting workflow

## Handoff

If this skill is paired with `$feature-exploration`:
- treat exploration output as input, not something to redo
- choose one candidate and converge on a bounded design

If this skill is paired with `$agent-drift-guard`:
- let `$agent-drift-guard` constrain scope before implementation
- verify contracts, consumers, and failure policies before coding

If this skill is paired with `$improve-codebase-architecture`:
- use that skill only when the feature truly needs a deeper module boundary
- do not let architecture exploration broaden the feature scope by default

If this skill is paired with another planning skill, read [references/skill-interactions.md](references/skill-interactions.md) before widening scope or moving from design into implementation.
