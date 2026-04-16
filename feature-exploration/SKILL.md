---
name: feature-exploration
description: Explore a codebase to identify high-leverage feature opportunities grounded in existing product surfaces, data contracts, user flows, and reusable capabilities. Use when the user wants feature ideas, asks what to build next, wants features that expand current surfaces or introduce adjacent new feature boundaries, or wants a ranked list of realistic additions before committing to feature design or implementation.
---

# Feature Exploration

Explore the codebase to find realistic feature opportunities. Optimize for leverage, reuse, product fit, and implementation plausibility. Prefer expansion of existing surfaces, but do not suppress adjacent new feature directions when they are strongly justified by current workflows, data, or product gaps.

Treat this as exploration, not commitment.

## Mission

Find feature ideas that:
- build on existing surfaces where possible
- reuse current data contracts, workflows, and UI patterns when practical
- create clear user value
- are sized realistically for the current product and codebase
- can be handed off cleanly into feature design
- occasionally introduce an adjacent new feature boundary when extension is no longer the clearest product move

## Non-Negotiable Rules

- Ground every feature candidate in actual codebase evidence.
- Check whether a candidate is already implemented, partially shipped, or only documented before treating it as a new opportunity.
- Prefer expanding existing surfaces over introducing entirely new product areas.
- Allow adjacent new boundaries when they are strongly supported by current workflows, existing data, or a clear product gap.
- If proposing a new boundary, explain why extending an existing surface is insufficient.
- Do not propose features mainly because they are common, trendy, or easy to imagine.
- Do not drift into architecture redesign while exploring features.
- Do not write implementation plans yet.
- Name both the user value and the codebase leverage for every candidate.

Read [references/ranking-criteria.md](references/ranking-criteria.md) when several candidates look good and you need a more explicit way to rank them.

## Grounding Pass

Before proposing ideas:
- read relevant feature docs or READMEs if present
- identify the main routes, top-level pages, or runtime entry points in the area
- note major ownership boundaries
- note the obvious user roles and recurring workflows
- identify the important existing data sources and contracts
- run a short implementation-status check for the strongest candidates:
  - look for owning route/page files
  - look for owning hooks/services/utilities
  - look for tests or implementation docs
  - compare docs claims against the current code

If docs and code disagree, trust the code and call out documentation drift explicitly.

Do not over-explore. The goal is to avoid proposing features disconnected from the real codebase.

## Discovery Heuristics

Look for opportunities in these categories.

### 1. Surface Expansion

Ask:
- Which existing pages or tabs stop one step too early?
- Where does the user likely need a follow-up action that does not exist?
- Which surfaces already have enough data to support a stronger workflow?

### 2. Contract Reuse

Ask:
- Which existing data contracts could support a new feature with little or no schema change?
- Which events, documents, or derived metrics are already available but underused?
- Where could a feature be added by reusing existing hooks, services, or feature-local data modules?

### 3. Workflow Completion

Ask:
- Where does the product capture information but not help the user act on it?
- Which user journeys have a clear missing next step?
- Where does the user bounce between multiple surfaces to complete one task?

### 4. Cross-Surface Leverage

Ask:
- Which features would become more valuable if connected?
- What data from one surface should inform another?
- Where is there clear product value in joining already-related concepts?

### 5. Operational Relief

Ask:
- What repetitive work is currently manual?
- Which tasks are predictable enough to support reminders, summaries, suggestions, or shortcuts?
- What user effort could be reduced without adding a large new system?

### 6. Adjacent New Boundaries

Ask:
- What meaningful user job is implied by the current product but not yet given its own surface?
- Where is extension no longer enough, and a distinct feature boundary would clarify the workflow?
- What new surface would still feel native to the current product rather than bolted on?
- What adjacent feature could be added without requiring a mostly new platform underneath it?

Read [references/feature-patterns.md](references/feature-patterns.md) when you need examples of good candidate types and common failure modes.

## Evaluation Criteria

Rank candidates using these factors:
- `user value`: how meaningful the feature is to a real user workflow
- `codebase leverage`: how much it reuses existing surfaces, contracts, or logic
- `workflow fit`: how naturally it fits the current product
- `scope realism`: how bounded the MVP is
- `boundary fit`: whether ownership is clear within the current feature structure
- `data readiness`: whether the required data already exists or is close
- `implementation risk`: how likely the feature is to require cross-cutting churn
- `adjacency`: how close the feature is to something users already do
- `boundary justification`: if it creates a new surface, why that is better than extending an existing one
- `implementation status`: whether the idea is actually unstarted versus partially or fully shipped
- `docs drift`: whether the opportunity is real or only appears open because docs lag the code

Prefer ideas with high leverage and clear fit over ideas that are merely ambitious.
Do not rank a candidate first if core UI plus service or model seams already exist, unless you explicitly reframe it as an `expansion` or `maturity` opportunity.

## Candidate Types

Classify each candidate as one of:
- `extension`: expands an existing surface or workflow
- `adjacent new boundary`: introduces a new but closely related feature surface justified by current product shape

Default to `extension`. Use `adjacent new boundary` only when the added boundary is clearly earned.

## Red Flags

Stop and justify the candidate if any of these appear:
- the idea requires a mostly new product area
- the idea depends on many new contracts with little reuse
- the idea is valuable only after several other features exist
- the candidate is really an architecture refactor, not a feature
- the proposal is mostly UI polish disguised as a feature
- the proposal is broad because the underlying user problem is still vague
- there is no clear owner feature or user flow
- a new boundary is proposed mainly because it feels cleaner or more exciting
- the candidate looks attractive mainly because a doc or design note is stale while live implementation already exists
- the codebase already has route, service, and test coverage for the candidate but the output still treats it as net-new work

## Candidate Output Format

Present candidates in two buckets when useful:
- `net-new or materially open opportunities`
- `already-started, partial, or maturity opportunities`

Present a numbered list of feature candidates. For each candidate, include:
- `feature`: a short name
- `candidate type`: `extension` or `adjacent new boundary`
- `implementation status`: `unstarted`, `partial`, `implemented`, or `maturity follow-up`
- `user problem`: what user need or gap it addresses
- `entry surface`: where it would likely live
- `evidence`: the specific files or runtime seams that prove the gap is real
- `reuse`: which existing surfaces, contracts, or capabilities it builds on
- `new surface area`: what would likely need to be added
- `scope`: small, medium, or large
- `expected payoff`: what becomes easier, clearer, or more useful
- `main risk`: what could make the feature less attractive than it seems
- `docs drift`: include only when docs and code disagree in a way that affects confidence
- `boundary justification`: required if this is an `adjacent new boundary`

Keep each candidate concrete and evidence-based.

## Recommendation

After listing candidates:
- rank them strongest to weakest
- prefer net-new or materially open opportunities over already-implemented ones
- give a clear recommendation for which one to pursue first
- explain why that candidate has the best mix of value, leverage, and realism

If the strongest-seeming idea is already implemented, say so directly and either:
- reframe it as a follow-up expansion or maturity pass, or
- recommend the next strongest genuinely open candidate instead

Do not design the feature in detail yet.

## Handoff

End by asking which candidate should move into feature design.

If a future `$feature-design` skill is available:
- exploration ends once one candidate is selected
- feature design should then define the MVP, user flow, reused contracts, new contracts, implementation slices, and validation plan

If this skill is paired with architecture or scope-control skills, read [references/skill-interactions.md](references/skill-interactions.md) before widening the analysis or turning a candidate into a refactor.
