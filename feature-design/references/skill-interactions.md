# Skill Interactions

Use this file when `$feature-design` is active alongside exploration, architecture, or implementation-discipline skills.

## Paired With `$feature-exploration`

Role split:
- `$feature-exploration` finds and ranks candidates
- `$feature-design` converges on one selected candidate and turns it into a bounded plan

Guardrail:
- do not redo broad feature ideation once a candidate is selected

## Paired With `$agent-drift-guard`

Role split:
- `$feature-design` defines the feature shape, slices, and scope
- `$agent-drift-guard` constrains implementation scope, contract truth, and failure-policy choices

Guardrail:
- if there is tension, keep the feature design but let `$agent-drift-guard` narrow the execution plan

## Paired With `$improve-codebase-architecture`

Role split:
- `$feature-design` owns the user-facing feature plan
- `$improve-codebase-architecture` helps only when the feature depends on a deeper boundary or cleaner module interface

Guardrail:
- architecture exploration should support the feature design, not replace it with a broader refactor proposal
