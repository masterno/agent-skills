# Skill Interactions

Use this file when `$agent-drift-guard` is active alongside another refactor, architecture, or planning skill.

## Paired With `$improve-codebase-architecture`

Role split:
- `$improve-codebase-architecture` leads broad exploration, candidate ranking, coupling analysis, and deep-module interface design
- `$agent-drift-guard` leads seam selection, contract reconciliation, scope control, failure-policy decisions, and implementation discipline

Recommended sequence:
1. Let `$improve-codebase-architecture` identify and rank candidates.
2. Pick one candidate or seam.
3. Switch to `$agent-drift-guard` for:
   - checking whether the candidate is a real defect or ownership problem
   - deciding whether docs, tests, and runtime agree
   - tracing the actual consumer path
   - setting a narrow complexity budget
4. Only then implement or produce an implementation-ready recommendation.

Guardrails:
- Do not broaden implementation scope just because architecture exploration surfaced multiple opportunities.
- Do not treat every shallow cluster as requiring immediate consolidation.
- Do not accept a deeper module proposal unless it solves a concrete seam-level problem in the current phase.
- Prefer one surgical refactor over a surface-wide cleanup campaign.

Handoff point:
- After candidate ranking or interface comparison, `$agent-drift-guard` should take over if the task is moving toward execution, validation, or final recommendation.

Failure mode to avoid:
- Using architecture exploration as justification for a broad refactor that increases fragmentation or introduces speculative boundaries.

## General Rule

When paired with any broader exploration skill:
- let the partner skill widen the option space
- let `$agent-drift-guard` narrow to the smallest justified change
- if there is tension, prefer the narrower seam unless broader scope is required for coherence or correctness
