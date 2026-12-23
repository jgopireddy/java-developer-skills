---
name: spring-boot-debugging
description: Diagnose Spring Boot runtime errors, stack traces, failing requests, slow endpoints, connection-pool issues, and persistence problems. Use when troubleshooting a Java backend or production-like incident.
---

# Spring Boot Debugging

## Investigation rules

- Start from observed evidence: exact exception, stack trace, request path, timestamp, correlation ID, recent changes, and environment.
- Inspect relevant code and configuration before suggesting a fix.
- Separate facts from hypotheses and rank hypotheses by evidence.
- Do not invent log lines, metrics, database state, or root causes.
- Protect personal data, credentials, tokens, and customer information.

## Investigation sequence

1. **Classify the symptom**
   - Startup/configuration
   - HTTP 4xx/5xx
   - Serialization/validation
   - Authentication/authorization
   - Database/transaction
   - Downstream dependency
   - Thread/connection pool
   - Memory/CPU/GC

2. **Trace the request**
   - Follow controller → service → repository/client.
   - Identify the first meaningful application frame, not just the final wrapper exception.
   - Check exception cause chain and suppressed exceptions.

3. **Check environment**
   - Active profile and effective configuration (redact secrets).
   - Java and Spring Boot versions.
   - Database and downstream availability.
   - Recent deployment/configuration changes.

4. **Form and test hypotheses**
   - State evidence supporting and contradicting each hypothesis.
   - Suggest low-risk diagnostic commands/queries.
   - Prefer reproductions and focused tests.
   - Do not change multiple variables at once.

5. **Propose a fix**
   - Explain root cause versus symptom.
   - Provide minimal code/config change.
   - Explain side effects and rollback.
   - Add a regression test.

## Common Spring/MySQL checks

- `DataIntegrityViolationException`: inspect constraint, duplicate key, nullability, and data shape.
- `LazyInitializationException`: inspect transaction boundary and fetch plan; do not default to making all relations eager.
- Connection timeouts: inspect pool metrics, DB connections, query duration, leaks, and downstream latency before merely increasing pool size.
- Deadlocks: inspect transaction order, indexes, lock scope, and database deadlock report.
- Slow endpoint: separate application time, SQL time, network time, and serialization time.
- 401/403: inspect authentication, authorities, route rules, method security, and resource ownership.
- 400/415/422: inspect request shape, content type, binding, and validation.

## Output

Return:
- Symptom
- Confirmed facts
- Ranked likely causes
- Evidence needed / diagnostics
- Recommended fix
- Regression tests
- Operational risk and rollback
- Commands actually run and results

Do not label a hypothesis as a confirmed root cause until evidence supports it.
