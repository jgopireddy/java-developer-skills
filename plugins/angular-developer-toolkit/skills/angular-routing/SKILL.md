---
name: angular-routing
description: Design, implement, review, or troubleshoot Angular routes, lazy loading, guards, resolvers, navigation, and route-level data loading.
---

# Angular Routing

## Objective
Implement predictable, secure, maintainable navigation using the repository's Angular Router setup.

## Workflow
1. Inspect installed Angular version, current route definitions, application bootstrap/providers, route naming, layout composition, and existing guards/resolvers.
2. Clarify URL shape, route parameters, query parameters, deep-link behavior, authorization requirements, loading behavior, and fallback routes.
3. Propose the smallest route-tree change consistent with existing conventions.
4. Implement and test direct URL navigation, refresh/deep links, parameter handling, redirects, errors, and unauthorized states.

## Modern routing guidance
- Prefer standalone route configuration and `provideRouter()` in modern applications; preserve the project's existing bootstrap architecture.
- Lazy-load feature route trees with `loadChildren` or standalone components with `loadComponent` when it provides a meaningful bundle boundary.
- Use functional guards (`CanActivateFn`, `CanMatchFn`, etc.) and `inject()` where appropriate and supported.
- Treat guards as client-side navigation controls, never as security enforcement. The API/backend must authorize every protected operation.
- Use resolvers only when data is genuinely required before route activation. For progressive page rendering, prefer service/signal/RxJS loading states where appropriate.
- Use typed route parameters and validate/coerce untrusted URL values. Handle missing, malformed, and out-of-range values.
- Preserve query parameters and fragments intentionally; avoid accidental navigation state loss.
- Prefer route-level providers for feature-scoped dependencies when appropriate. Avoid root-scoping feature-only services without reason.
- Use route titles and accessible navigation patterns. Ensure active navigation state is communicated appropriately.
- Avoid broad wildcard routes that shadow valid routes; place fallback routes deliberately.
- Avoid subscribing manually to route observables without teardown. Use signals or lifecycle-safe subscriptions where useful.

## Verification checklist
- Existing URLs remain compatible unless change is requested.
- Direct entry, browser refresh, back/forward, and nested routes work.
- Guard allow/deny paths and redirect destinations are tested.
- Resolver success/error behavior is handled.
- Lazy-loaded routes do not introduce circular imports or duplicate providers.
- 404 and not-authorized experiences are distinct where required.

Report routes changed, URL examples, guard/resolver behavior, tests run, and migration/compatibility concerns.
