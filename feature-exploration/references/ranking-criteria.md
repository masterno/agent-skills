# Ranking Criteria

Use this file when several candidates look plausible and you need to separate the strongest opportunities from the merely interesting ones.

## Core Questions

Score each candidate informally against these questions:

- How much real user value does this add?
- How much existing system leverage does it get from current contracts or surfaces?
- How naturally does it fit the product as it exists today?
- How bounded is the MVP?
- How clear is the owning feature boundary?
- How much new data modeling is required?
- How likely is it to trigger cross-feature churn?
- Is this actually unstarted, or is it already partially or fully implemented?
- Is the perceived gap coming from the live code, or from stale documentation?

Prefer candidates that are:
- immediately useful
- obviously grounded in current workflows
- implementable without major product invention
- easy to hand off into a feature-design phase
- genuinely open, not merely under-documented

## Trade-Off Patterns

Common ranking trade-offs:

- High value, low leverage:
  attractive, but often too early if it needs many new contracts

- High leverage, low value:
  easy to build, but may not justify itself as a real feature

- Medium value, high adjacency:
  often a strong first choice because it deepens the current product coherently

- High novelty, low boundary clarity:
  interesting, but risky unless the user explicitly wants more exploratory product expansion

- High apparent value, already implemented:
  not a net-new feature candidate; either treat it as doc drift or reframe it as expansion/maturity work

- Docs say gap, code says shipped:
  trust the code, lower ranking confidence for the candidate, and call out documentation drift explicitly

## Tie-Breakers

When two candidates are both strong:
- prefer the one that expands an existing successful workflow
- prefer the one with clearer ownership
- prefer the one with less cross-cutting churn
- prefer the one that can produce learning fastest if shipped as an MVP
- prefer the one that is genuinely unstarted over one that is already materially implemented
