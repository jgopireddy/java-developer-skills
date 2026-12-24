---
name: angular-performance
description: Diagnose and improve Angular application performance, bundle size, rendering, network behavior, and Core Web Vitals.
---

# Angular Performance

## Objective
Measure first, identify the dominant bottleneck, make targeted improvements, and verify that the change improves real user experience without harming correctness or accessibility.

## Workflow
1. Inspect Angular version, build configuration, routing, SSR/hydration setup, dependencies, and current performance budgets.
2. Establish a baseline using available evidence: production build output, browser Performance panel, Angular DevTools, Lighthouse, Web Vitals/RUM, network waterfall, and bundle analysis.
3. Identify whether the issue is startup JavaScript, route loading, rendering/change detection, memory, network/API latency, images/fonts, or third-party code.
4. Prioritize the highest-impact bottleneck and implement a focused change.
5. Re-measure under comparable conditions and report the before/after evidence. If measurement tools are unavailable, state that clearly.

## Modern Angular optimization checklist

### Bundle and startup
- Lazy-load route-level features and defer non-critical UI where appropriate.
- Inspect dependency and chunk sizes before replacing libraries or adding build complexity.
- Remove unused imports/dependencies and avoid importing large libraries for small utilities.
- Use production build settings and configured budgets; do not compare dev-server performance to production output.

### Rendering and state
- Prefer signals/computed for clear reactive dependencies and immutable updates.
- Use `OnPush` where appropriate and avoid expensive template methods or repeated allocations in templates.
- Use stable `track` expressions in `@for` loops; avoid recreating large lists unnecessarily.
- Virtualize genuinely large collections and paginate/filter data when appropriate.
- Avoid effects that create feedback loops or repeatedly synchronize redundant state.

### Network and assets
- Reduce duplicate requests, over-fetching, waterfalls, and chatty endpoints.
- Cache only with explicit freshness/invalidation semantics; respect HTTP caching and auth boundaries.
- Optimize image formats, dimensions, responsive loading, and prioritization. Lazy-load below-the-fold media without delaying the main visual content.
- Preload only critical fonts/assets and avoid excessive preconnect/preload hints.

### SSR and hydration
- Inspect whether SSR, prerendering, and hydration are already configured before changing them.
- Avoid browser-only APIs during server rendering; use platform-aware patterns and defer DOM work appropriately.
- Prevent hydration mismatches and duplicate data fetching.

### Runtime and memory
- Clean up subscriptions, event listeners, observers, timers, and manually created resources.
- Investigate long tasks, layout thrashing, large DOM trees, memory leaks, and repeated change-triggering work.
- Keep third-party scripts minimal and load non-critical scripts deliberately.

## Guardrails
- Do not optimize based solely on intuition or microbenchmarks disconnected from user impact.
- Do not sacrifice accessibility, correctness, maintainability, or security for marginal speed.
- Do not change caching, SSR, hydration, or rendering semantics without regression tests.

## Deliverable
Provide baseline, diagnosed bottleneck, change made, measured outcome, commands/tools used, and remaining opportunities. Never invent performance numbers.
