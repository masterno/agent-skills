# Delivery Examples

Use this file in `delivery` mode to keep implementation small, local, and honest.

## Example 1: New Feature With Data Fetching

Scenario:
A new feature needs to load user-specific records and render a list.

Bad drift:
- create a new global store immediately
- add a generic repository layer for one query
- catch fetch errors and return an empty array
- move logic into shared services before reuse exists

Better approach:
- keep query/data logic in the owning feature
- use the nearest existing pattern in the codebase
- let unexpected query failures surface to the calling boundary
- add a loading/error state instead of pretending the list is empty
- promote shared code only after a second real consumer exists

Pre-change output example:
- `mode`: `delivery`
- `target`: add record listing for the check-in history screen
- `existing pattern`: follow the nearest feature-local query module
- `complexity budget`: one feature-local data module and one UI update, no new shared services or stores
- `failure plan`: invalid auth/query failures surface to the screen boundary
- `non-goals`: no generic repository, no global cache/store, no fallback empty data on unknown failure

## Example 2: Form Submission Flow

Scenario:
A form submits data to Firebase and updates UI state.

Bad drift:
- wrap the whole submit function in broad `try/catch`
- show success even if normalization or write partially failed
- add reusable abstractions for one form
- push validation into a generic helper too early

Better approach:
- validate inputs explicitly with the existing schema approach
- keep submission logic feature-local
- catch only where user-facing error mapping is needed
- preserve domain-specific error states
- keep the submit path linear and inspectable

Questions to ask:
- What failure should the user actually see?
- What part of this is truly reusable today?
- Can the happy path stay obvious when read top to bottom?

## Example 3: Small UI Enhancement

Scenario:
A component needs extra derived display logic.

Bad drift:
- extract a new hook for a single component
- create a utility file for trivial formatting
- introduce memoization or indirection without a measured issue

Better approach:
- keep simple derivation inside the component or local module
- extract only if it improves readability materially
- prefer one obvious place to read the behavior

Questions to ask:
- Is this complexity paying rent today?
- Does extraction clarify behavior or merely relocate it?
- Can the next reader understand this faster in one file?

## Delivery Checklist

Before coding:
- identify the nearest good local pattern
- define the smallest coherent slice
- state what new structure is forbidden unless justified
- decide where errors should surface
- avoid designing for hypothetical reuse

After coding:
- confirm failure is visible
- confirm no silent fallback was added
- confirm new structure stayed within the complexity budget
- confirm the feature remains locally owned
