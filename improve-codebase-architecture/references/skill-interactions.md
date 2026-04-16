# Skill Interactions

Use this file when `$improve-codebase-architecture` is active alongside another design, refactor, or implementation skill.

## Paired With `$agent-drift-guard`

Role split:
- `$improve-codebase-architecture` leads exploration, friction discovery, candidate ranking, and interface comparison
- `$agent-drift-guard` leads seam selection, contract reconciliation, scope control, and implementation discipline

Recommended sequence:
1. Use `$improve-codebase-architecture` to explore the codebase and rank deepening opportunities.
2. Present candidates without committing to a broad refactor.
3. Once one candidate is selected, let `$agent-drift-guard` verify:
   - the seam is real and bounded
   - docs, tests, and runtime behavior are reconciled
   - the consumer path is known
   - the refactor scope is proportionate
4. Then produce interface guidance or an implementation brief that respects those constraints.

Guardrails:
- Do not let broad exploration turn into automatic implementation scope.
- Do not assume every shallow-module cluster should be deepened immediately.
- Do not use architectural elegance alone as a reason to widen a refactor.
- If a smaller seam-level fix resolves the real problem, prefer that over a broader module redesign.

Handoff point:
- After ranking candidates or comparing interface designs, `$agent-drift-guard` should govern whether the work narrows into one seam or stops at a planning brief.

Failure mode to avoid:
- Turning useful architectural insight into a large refactor plan before verifying that the target seam, contract, and consumers justify it.

## General Rule

When paired with a stricter execution skill:
- use this skill to widen and clarify the option space
- let the partner skill constrain the execution path
- keep exploration broad, but keep implementation recommendations narrow unless evidence supports expansion
