---
name: ai-deployment
description: Prepare AI-enabled services for secure, reliable production deployment.
---

# AI deployment

## Release checklist
- Pin and review framework, model SDK, and provider versions.
- Externalize credentials and configuration; use secret management and rotation.
- Set request, token, concurrency, and spend limits.
- Configure timeouts, cancellation, bounded retries, circuit breakers, and graceful degradation.
- Validate provider data handling, residency, retention, and contractual requirements.
- Add health checks that do not trigger expensive model calls.
- Roll out behind feature flags with canary/rollback plans.
- Monitor quality, latency, error rate, token usage, and cost after release.

## Architecture
Keep provider adapters replaceable, business logic independent of model SDKs, and human approval explicit for high-impact actions. Test local, staging, and production configuration separately. Document outage behavior and a safe fallback when the model/provider is unavailable.

## Repository-aware behavior
Inspect the existing project before proposing dependencies or edits. Follow established conventions, avoid unnecessary framework changes, explain assumptions, and provide runnable code plus focused tests. If a provider, framework, or library API may have changed, verify against its current official documentation rather than guessing.
