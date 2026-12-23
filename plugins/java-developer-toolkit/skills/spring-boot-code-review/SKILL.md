---
name: spring-boot-code-review
description: Review Java and Spring Boot changes for correctness, security, maintainability, performance, transaction behavior, API compatibility, and test coverage. Use for pull-request reviews or before merging backend changes.
---

# Spring Boot Code Review

Review the actual diff and relevant surrounding code. Do not review only isolated snippets when repository context is available.

## Review priorities

1. **Correctness and business behavior**
   - Does the code satisfy the stated requirements?
   - Are null, empty, boundary, duplicate, and concurrent cases handled?
   - Are state transitions and invariants preserved?

2. **Security and privacy**
   - Check authentication and authorization at the correct boundary.
   - Check object-level access (a user must not access another user's resource by changing an ID).
   - Check input validation, injection risks, mass assignment, sensitive logging, and secrets.
   - Never recommend logging full request/response payloads containing sensitive data.

3. **Spring and transaction behavior**
   - Check transaction boundaries and propagation.
   - Check read-only transaction use where suitable.
   - Watch for self-invocation/proxy pitfalls, lazy-loading outside transactions, and long-running transactions.
   - Check exception translation and consistent error responses.

4. **Persistence and performance**
   - Look for N+1 queries, unbounded reads, missing pagination, inefficient loops, unnecessary eager relationships, and missing indexes.
   - Check whether database constraints enforce important invariants.
   - Check connection/resource handling.

5. **API compatibility**
   - Check HTTP method/status semantics, validation, serialization, backward compatibility, and error contract.
   - Flag accidental response-field or enum changes.

6. **Maintainability**
   - Check naming, cohesion, duplication, complexity, layering, and unnecessary abstractions.
   - Prefer project conventions over personal stylistic preferences.

7. **Tests**
   - Identify missing tests for success, failure, validation, authorization, and edge cases.
   - Check whether tests assert meaningful behavior rather than implementation details.

## Output format

Start with a concise verdict: `Approve`, `Approve with suggestions`, or `Request changes`.

For each finding include:
- Severity: Critical / High / Medium / Low
- File and line (when available)
- Problem and impact
- Concrete suggested fix

Separate blocking defects from optional improvements. Do not invent findings. If no issue is found, say what areas were reviewed and mention any verification limitations. Do not modify files unless the user asks you to fix the findings.
