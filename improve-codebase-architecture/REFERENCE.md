# Reference

## Dependency Categories

When assessing a candidate for deepening, classify its dependencies:

### 1. In-process

Pure computation, in-memory state, no I/O. Always deepenable - just merge the modules and test directly.

### 2. Local-substitutable

Dependencies that have local test stand-ins (e.g., PGLite for Postgres, in-memory filesystem). Deepenable if the test substitute exists. The deepened module is tested with the local stand-in running in the test suite.

### 3. Remote but owned (Ports & Adapters)

Your own services across a network boundary (microservices, internal APIs). Define a port (interface) at the module boundary. The deep module owns the logic; the transport is injected. Tests use an in-memory adapter. Production uses the real HTTP/gRPC/queue adapter.

Recommendation shape: "Define a shared interface (port), implement an HTTP adapter for production and an in-memory adapter for testing, so the logic can be tested as one deep module even though it's deployed across a network boundary."

### 4. True external (Mock)

Third-party services (Stripe, Twilio, etc.) you don't control. Mock at the boundary. The deepened module takes the external dependency as an injected port, and tests provide a mock implementation.

## Testing Strategy

The core principle: **replace, don't layer.**

- Old unit tests on shallow modules are waste once boundary tests exist - delete them
- Write new tests at the deepened module's interface boundary
- Tests assert on observable outcomes through the public interface, not internal state
- Tests should survive internal refactors - they describe behavior, not implementation

## Implementation Brief Template

Use this after the user selects an interface.

<implementation-brief-template>

## Goal

Describe the architectural friction being addressed and the intended improvement.

## Chosen Interface

Describe the selected interface:

- Interface signature (types, methods, params)
- Usage example showing how callers use it
- What complexity it hides internally

## Module Boundary

- What the deepened module should own
- What it should hide
- What it should expose

## Affected Files and Modules

- Files/modules to change first
- Files/modules that should become thinner or disappear
- Any new module to create

## Dependency Strategy

Which category applies and how dependencies are handled:

- **In-process**: merged directly
- **Local-substitutable**: tested with [specific stand-in]
- **Ports & adapters**: port definition, production adapter, test adapter
- **Mock**: mock boundary for external services

## Migration Plan

- Which callers move first
- Whether the migration can be incremental
- Temporary compatibility layer, if any

## Testing Plan

- **New boundary tests to write**: behaviors to verify at the interface
- **Old tests to delete or rewrite**: shallow module tests that become redundant
- **Validation needs**: local stand-ins, adapters, smoke tests, or manual checks

## Risks

- Highest-probability regression points
- What to verify during rollout
- What would make this refactor too large for one phase

</implementation-brief-template>
