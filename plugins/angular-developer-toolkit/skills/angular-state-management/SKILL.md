---
name: angular-state-management
description: Choose, implement, or refactor Angular state management using signals, RxJS, or an existing store such as NgRx.
---

# Angular State Management

## Objective
Choose the simplest state model that safely handles the application's state lifetime, concurrency, and sharing needs.

## Workflow
1. Inspect Angular/RxJS versions, current state patterns, existing NgRx or other store dependencies, feature boundaries, and data-fetching services.
2. Classify state: ephemeral component UI state, shared feature state, server/cache state, URL state, or durable persisted state.
3. Define ownership, lifetime, source of truth, loading/error semantics, and update flows before implementation.
4. Implement with the smallest suitable mechanism and test transitions, concurrency, and cleanup.

## Selection guidance
- **Component-local synchronous state:** prefer `signal()` and `computed()`.
- **Derived state:** use `computed()` for synchronous derivation. Do not mirror derived values into separate writable signals.
- **Async/event streams:** use RxJS for debounce, cancellation, combination, retries, and stream composition. Use `switchMap` for latest-request-wins reads when appropriate; choose `concatMap`, `mergeMap`, or `exhaustMap` based on required concurrency semantics.
- **Signal/RxJS interop:** use `toSignal` and `toObservable` deliberately, with correct injection context and lifecycle ownership.
- **Shared feature state:** use a feature-scoped service/facade with signals or observables when it provides clear ownership and reuse.
- **Application-wide complex state:** retain or introduce NgRx only when there are genuine needs for centralized event history, complex cross-feature workflows, effects, entity normalization, or established project standards.
- **URL-driven state:** use route/query parameters for shareable, navigable filters and selections.
- **Server state:** avoid treating a global client store as an automatic replacement for API/cache semantics. Define refresh, invalidation, and stale-data behavior.

## Signal best practices
- Keep signals private and expose read-only views where possible.
- Use `computed()` for pure derivation; avoid side effects in computed functions.
- Use `effect()` only to synchronize with imperative APIs or external systems, not to copy one piece of application state into another.
- Update state immutably and avoid mutating objects/arrays held by signals.
- Avoid overly broad root-scoped stores that retain feature state after navigation unnecessarily.

## RxJS best practices
- Choose flattening operators by business semantics, not habit.
- Handle errors at the correct boundary so one failed request does not unintentionally terminate a long-lived stream.
- Avoid nested subscriptions; compose streams.
- Ensure teardown via `async` pipe, `takeUntilDestroyed`, or explicit ownership.
- Avoid unnecessary `shareReplay` caches; specify ref-count and invalidation semantics when used.

## Guardrails
- Do not add NgRx or another dependency for a small feature.
- Do not maintain duplicate sources of truth.
- Do not persist state containing secrets or sensitive data without explicit security review.
- Test stale responses, rapid user input, duplicate actions, navigation, and error recovery where relevant.

Report the chosen state boundary, why it fits, concurrency semantics, and verification results.
