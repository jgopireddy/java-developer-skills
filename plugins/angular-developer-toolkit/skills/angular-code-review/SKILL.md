---
name: angular-code-review
description: Review Angular code for correctness, security, accessibility, maintainability, performance, and modern Angular best practices. Use when reviewing a diff, pull request, component, service, or frontend architecture.
---

# Angular Code Review

## Review objective
Find actionable defects and risks, prioritizing correctness and user impact over stylistic preferences. Review the actual diff and its surrounding context.

## Review workflow
1. Inspect repository Angular/TypeScript versions, lint rules, architecture, and test conventions.
2. Read the complete changed files and relevant callers, templates, services, routes, and tests. Do not infer behavior from filenames alone.
3. Trace important flows: input -> validation -> state -> API -> rendering -> error handling. Check subscription lifetimes and navigation behavior.
4. Report findings first, ordered by severity, with file and line references. Explain the concrete failure scenario and a practical fix. Avoid speculative findings.
5. If no material findings exist, say so and list residual test or verification gaps.

## Review checklist

### Correctness and state
- Are signals/computed values used without duplicated or stale derived state?
- Are async streams composed correctly (including cancellation, race conditions, duplicate requests, and teardown)?
- Are `effect()` calls reserved for synchronizing with imperative APIs rather than deriving state?
- Are inputs, outputs, models, and component lifecycle assumptions correct?
- Are loading, empty, error, retry, and success states handled?

### Angular and TypeScript
- Are standalone components and built-in control flow used consistently with the project version?
- Are templates type-safe and list loops tracked by stable identity?
- Are dependency injection, providers, route configuration, and lazy boundaries correct?
- Are strict typing and nullability preserved without `any` or unsafe casts?
- Are subscriptions cleaned up (e.g. `takeUntilDestroyed`) or avoided through `async` pipe/signals?

### Security and privacy
- Check unsafe HTML/DOM APIs, bypassed sanitization, URL trust shortcuts, and unsafe external links.
- Check XSS risks, exposed secrets, sensitive browser storage, logging of personal data, and client-only authorization assumptions.
- Check that route guards are not treated as the sole authorization boundary; backend authorization must enforce access.

### Accessibility and UX
- Check semantic controls, labels, keyboard interaction, focus management, contrast assumptions, error announcements, and responsive behavior.
- Check that custom widgets implement expected keyboard and ARIA behavior.

### Performance and maintainability
- Check unnecessary change detection, expensive template expressions, unstable object/function creation, unbounded rendering, and repeated API calls.
- Check lazy loading, image optimization, bundle growth, and SSR/hydration implications where relevant.
- Check component responsibility, duplication, coupling, and whether abstractions are justified.

### Tests
- Check meaningful assertions for success, failure, boundaries, and interactions.
- Check brittle tests, missing async cleanup, and tests coupled to implementation details.

## Finding format
For each finding provide:
- **[Severity] Short title**
- `path/to/file.ts:line`
- What is wrong and the concrete impact
- A recommended correction

Severity: Critical (security/data loss/outage), High (major feature failure), Medium (common incorrect behavior), Low (limited impact or maintainability). Do not invent line numbers. Separate findings from optional suggestions.
