# Skill Interactions

Use this file when `$feature-exploration` is active alongside other planning, architecture, or implementation skills.

## Paired With `$feature-design`

Role split:
- `$feature-exploration` finds and ranks candidates
- `$feature-design` turns one chosen candidate into a bounded feature plan

Handoff:
- stop after ranking and recommendation
- do not drift into MVP breakdowns or implementation slices until one candidate is selected

## Paired With `$improve-codebase-architecture`

Role split:
- `$feature-exploration` identifies user-facing feature opportunities
- `$improve-codebase-architecture` evaluates whether any candidate depends on a deeper boundary redesign

Guardrail:
- do not turn architecture friction into a feature idea unless it creates clear user value

## Paired With `$agent-drift-guard`

Role split:
- `$feature-exploration` widens the option space
- `$agent-drift-guard` narrows scope before implementation or detailed planning

Guardrail:
- do not let a good feature candidate automatically justify a broad refactor
