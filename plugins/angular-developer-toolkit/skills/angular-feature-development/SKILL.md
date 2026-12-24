---
name: angular-feature-development
description: Build or modify a complete Angular feature using the target repository's conventions and modern Angular patterns. Use when implementing components, services, pages, feature areas, or end-to-end frontend functionality.
---

# Angular Feature Development

## Objective
Deliver a cohesive, accessible, maintainable Angular feature while preserving the application's architecture, UX, API contracts, and existing conventions.

## Required workflow
1. **Inspect before editing**
   - Read `package.json`, lockfile, `angular.json`, `tsconfig*.json`, project README, and relevant source files.
   - Run or inspect `ng version` when available. Identify the installed Angular, CLI, TypeScript, Node.js, RxJS, test runner, styling system, and workspace layout.
   - Treat the repository's installed versions as authoritative. This skill targets the latest stable Angular (currently the Angular 22 line as of December 2026), but never upgrade dependencies just to match the target.
   - Inspect a comparable feature, routing setup, shared UI components, API services, and tests before choosing a design.
2. **Clarify the feature contract**
   - Identify user flows, route, data model, loading/empty/error/success states, authorization, validation, accessibility, responsive behavior, and API dependencies.
   - Ask focused questions when business rules, API shape, or destructive behavior are genuinely unclear; do not invent them.
3. **Design using modern Angular**
   - Prefer standalone components and feature-level composition; do not introduce NgModules in new code unless the project requires them.
   - Use signals for local synchronous UI state and derived state (`signal`, `computed`, `input`, `output`, `model` where appropriate).
   - Use RxJS for asynchronous streams, cancellation, event composition, and HTTP workflows. Bridge with `toSignal`/`toObservable` only when it improves clarity.
   - Use `inject()` where consistent with project style, typed models, strict TypeScript, and explicit template control flow (`@if`, `@for`, `@switch`).
   - Keep components focused. Move domain logic and API orchestration into services/facades where useful; avoid abstraction for its own sake.
4. **Implement**
   - Follow existing naming, folder, styling, and component-library conventions.
   - Prefer `ChangeDetectionStrategy.OnPush` where appropriate; signals and immutable updates should make state transitions explicit.
   - Track list identity with stable `track` expressions in `@for`.
   - Avoid `any`, unsafe casts, duplicated state, manual subscriptions without cleanup, and direct DOM manipulation unless necessary.
   - Use semantic HTML, keyboard support, visible focus, labels, and appropriate ARIA only where native semantics are insufficient.
   - Do not expose secrets or place credentials in frontend code. Respect authentication and authorization boundaries enforced by the backend.
5. **Test and verify**
   - Add tests for behavior, interactions, state transitions, accessibility-sensitive flows, and error states using the repository's test stack.
   - Run focused tests, lint, type checks, and build where practical. Report exact commands and results.
6. **Report**
   - Summarize behavior, files changed, important design choices, tests run, and remaining risks or assumptions.

## Guardrails
- Do not assume a particular CSS framework, component library, state library, or SSR setup; inspect first.
- Do not add NgRx, a global store, or a new dependency for trivial local state.
- Do not change public routes, API contracts, browser support, or package versions without explicit need and approval.
- Do not claim tests/build passed unless they were actually run.
