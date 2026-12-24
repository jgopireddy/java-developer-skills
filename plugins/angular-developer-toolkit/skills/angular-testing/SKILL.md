---
name: angular-testing
description: Create, improve, or troubleshoot Angular unit, component, integration, and end-to-end tests using the repository's actual test stack.
---

# Angular Testing

## Objective
Create reliable tests that verify observable behavior and protect important user and business flows.

## Workflow
1. Inspect Angular version, test scripts, test runner, existing test utilities, setup files, and nearby specs. Do not assume Jasmine/Karma, Jest, or Vitest.
2. Identify the behavior contract and choose the narrowest useful test level: pure unit, service/HTTP, component, router integration, or end-to-end.
3. Reuse the repository's testing conventions and helpers. Avoid adding a new test framework unless explicitly requested.
4. Write tests that arrange realistic inputs, exercise public behavior, and assert user-visible or contract-level outcomes.
5. Run focused tests first, then relevant broader checks. Report exact results.

## Angular testing practices
- Use `TestBed` for Angular DI, component fixtures, providers, and template integration when needed; keep pure TypeScript logic in simple unit tests.
- For components, test rendered output, user events, input/output behavior, accessibility semantics, and state transitions rather than private fields.
- Prefer modern test APIs supported by the installed Angular version. Avoid relying on deprecated testing patterns when a supported alternative exists.
- For HTTP services, use `provideHttpClient()` with `provideHttpClientTesting()` and `HttpTestingController` where compatible with the project version. Assert method, URL, parameters, headers, body, response mapping, and error behavior.
- For routing, test route configuration, guards, resolvers, lazy loading behavior, and navigation outcomes using the project's router testing approach.
- For RxJS, use deterministic schedulers/marble tests only when timing or complex stream composition is central; otherwise test emitted values and teardown behavior simply.
- For signals, assert observable rendered/derived behavior after updates. Avoid testing signal internals unnecessarily.
- For async behavior, use the runner's supported async utilities and avoid arbitrary sleeps or flaky timing assumptions.
- Mock external boundaries, not every internal method. Keep test doubles typed and realistic.
- Cover success, empty, loading, failure, retry, validation, boundary values, and cleanup where applicable.
- Keep tests isolated; restore spies, timers, mocks, and providers between tests.

## Accessibility and regression checks
- Query elements by role, label, or accessible name when the project's tools support it.
- Verify keyboard behavior and focus transitions for custom interactive controls.
- Include regressions for reported bugs before or alongside the fix.

## Deliverable
Summarize tests added/changed, behaviors covered, commands executed, pass/fail counts, and any untested risk. Never claim a test passed if it was not run.
