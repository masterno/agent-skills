# Cleanup Examples

Use this file in `cleanup` mode to make refactors reduce real complexity rather than rearrange it.

## Example 1: Over-Abstracted Service Layer

Scenario:
A feature has accumulated thin wrapper services that mostly pass data through.

Bad cleanup:
- replace the old wrappers with a new manager abstraction
- move more logic into shared infrastructure
- keep every legacy layer to avoid making a decision

Better approach:
- identify which layer adds no real transformation or boundary value
- delete pass-through wrappers
- keep domain logic close to the owning feature
- preserve behavior while shortening the call chain

Pre-change output example:
- `mode`: `cleanup`
- `target`: remove pass-through data wrappers in the progress feature
- `existing pattern`: use direct feature-local data modules already present elsewhere in the repo
- `complexity budget`: delete layers only, no new shared abstractions
- `failure plan`: existing errors continue surfacing at the feature boundary
- `non-goals`: no new service manager, no repo-wide architecture standardization

## Example 2: Premature Shared Utility

Scenario:
A shared utility exists for behavior only used by one feature.

Bad cleanup:
- keep the shared utility and build more around it
- introduce an interface to make it more reusable

Better approach:
- move the logic back into the feature if reuse is not real
- simplify the function shape to the actual use case
- reduce the public/shared surface area

Questions to ask:
- Does anything else actually depend on this?
- Would locality be clearer if this moved back?
- Is the shared location creating false importance?

## Example 3: State Ownership Is Too Broad

Scenario:
A Zustand store contains state only used by one page flow.

Bad cleanup:
- split it into multiple shared stores
- add selectors and helpers around the same unnecessary global state

Better approach:
- move state closer to the feature or component tree if cross-route persistence is not needed
- keep global state only for truly shared concerns
- reduce mutation paths and hidden coupling

Questions to ask:
- Does this state need to survive route boundaries?
- How many consumers truly need shared access?
- Would local ownership make the flow easier to reason about?

## Example 4: Architecture Decision Review

Scenario:
A proposed refactor introduces new boundaries and modules.

Bad cleanup:
- choose the option that looks most formal
- reward additional layering as a sign of rigor
- accept generic interfaces without current pressure

Better approach:
- compare options on failure visibility, ownership clarity, number of concepts, and deletion cost
- prefer the option with fewer moving parts
- require evidence for every new public boundary

Decision questions:
- Which option leaves the dependency graph simpler?
- Which option is easier to undo later?
- Which option makes failures louder?
- Which option best matches repository conventions?

## Example 4A: Settings Surface Cleanup

Scenario:
A settings surface feels uneven, and there is a temptation to refactor multiple tabs, controllers, and services for consistency.

Bad cleanup:
- propose a broad cleanup across the whole settings feature
- split or move modules before naming one concrete defect
- standardize structure across tabs even when ownership is already clear

Better approach:
- identify one seam with a real mismatch, failure mode, or ownership leak
- refactor only that seam first
- defer broader cleanup unless the first seam proves the same defect repeats materially

Questions to ask:
- Which exact settings seam is broken?
- What would improve if only that seam changed?
- Would a broader cleanup reduce complexity, or mostly spread it out?

## Example 5: Docs, Tests, and Runtime Drift

Scenario:
A feature has docs that describe behavior, tests that enforce different behavior, and runtime code with a dead branch that suggests a third behavior.

Bad cleanup:
- trust the docs immediately and implement to match them
- trust the passing tests immediately and ignore the docs
- broaden the system by wiring new side effects before confirming any consumer exists

Better approach:
- identify the live runtime behavior first
- identify what tests actually enforce
- identify whether docs describe intended or stale behavior
- confirm the real consumer path before preserving or adding side effects
- make the smallest change that reconciles the contract

Pre-change output example:
- `mode`: `cleanup`
- `target`: reconcile client notification preference behavior between docs, tests, and messaging runtime
- `existing pattern`: keep preference ownership local and update the messaging writer directly
- `contract status`: docs claim client message notifications are gated by preference, tests currently assert no client notification is created, runtime computes a client branch but does not use it
- `source of truth`: runtime plus active consumer paths first, then align tests/docs to the chosen behavior
- `consumer path`: confirm which client surface actually reads `message_received` notifications before adding or preserving them
- `complexity budget`: no new notification framework, no shared abstraction
- `failure plan`: primary user action succeeds; non-critical side effect is skipped if preference state cannot be trusted
- `non-goals`: no broad notification routing cleanup

## Cleanup Checklist

Before coding:
- name the concrete pain being removed
- name what should be deleted or collapsed
- forbid replacement abstractions unless evidence appears
- preserve behavior unless behavior change is part of the scoped goal

After coding:
- count what was deleted
- count what new layers were added
- verify the call path or ownership model is simpler
- confirm the result reduced conceptual load, not just redistributed it
