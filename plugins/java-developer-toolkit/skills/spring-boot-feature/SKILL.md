---
name: spring-boot-feature
description: Implement or modify a Spring Boot backend feature end-to-end, including REST endpoints, DTOs, validation, service logic, persistence, error handling, and tests. Use when adding or changing Java Spring Boot API functionality.
---

# Spring Boot Feature Development

## Objective

Implement a maintainable, production-conscious Spring Boot feature while preserving the repository's established architecture and behavior.

## Required workflow

1. **Inspect before editing**
   - Identify build tool, Java version, Spring Boot version, modules, package structure, and existing conventions.
   - Inspect a comparable endpoint and its tests.
   - Read project documentation and relevant configuration.
   - Do not assume Maven, Gradle, JPA, Lombok, MapStruct, or a particular response envelope; detect what the project uses.

2. **Clarify the contract**
   - Identify endpoint, HTTP method, path, request/response fields, validation, authorization, error cases, pagination, and compatibility requirements.
   - If essential business rules or field definitions are missing, ask before inventing them.
   - Prefer versioned, resource-oriented REST paths when consistent with the project.

3. **Design the smallest coherent change**
   - Follow the existing layering and package structure.
   - Common separation: controller, request/response DTO, service, repository, entity, mapper.
   - Keep business decisions in the service/domain layer, not controllers.
   - Keep controllers thin: HTTP binding, validation trigger, and response mapping.
   - Do not expose persistence entities directly from public APIs.
   - Use constructor injection; avoid field injection.
   - Use Java records for immutable DTOs when appropriate and compatible with project conventions.

4. **Implement safely**
   - Validate external input using the project's established validation approach (often Jakarta Bean Validation).
   - Use explicit mapping between API models and persistence models.
   - Use transactions at appropriate service boundaries.
   - Handle not-found and conflict cases consistently with existing exception handling.
   - Avoid broad `catch (Exception)` blocks and swallowed exceptions.
   - Do not log secrets, access tokens, payment details, or unnecessary personal data.
   - Avoid N+1 queries and unbounded collection loading.
   - Preserve existing API behavior unless the request explicitly changes it.

5. **Test**
   - Add focused service tests for business rules.
   - Add controller/API tests for HTTP contract, validation, and error mapping.
   - Add persistence/integration tests when query behavior, mappings, or transactions matter.
   - Cover success, not-found, invalid input, boundary cases, and relevant authorization.
   - Use the repository's existing test libraries and patterns.

6. **Verify and report**
   - Run the narrowest relevant test first, then the broader build/test command when practical.
   - Inspect command output and report exactly what ran and whether it passed.
   - Summarize files changed, behavior, assumptions, tests, and unresolved risks.
   - Do not claim successful verification if commands were not run.

## Database and schema changes

- Do not silently modify the schema.
- If a schema change is needed, propose the migration and use the repository's migration tool (prefer existing Flyway/Liquibase conventions).
- Make migrations safe for the deployment model; consider large-table locking, backfills, rollback/forward-fix strategy, and compatibility with old application versions.
- Never execute destructive or production-impacting database operations without explicit user approval.

## Java 25 guidance

- Use Java 25 language/runtime features only when they improve clarity and are supported by the project's compiler and build configuration.
- Do not upgrade Java, Spring Boot, or dependencies as an incidental part of a feature.
- Avoid preview features unless the project explicitly enables and accepts them.

## Deliverable format

At completion, provide:
- What changed and why
- API contract/example request and response if applicable
- Files created/modified
- Tests run and actual results
- Migration or deployment notes
- Assumptions and follow-up decisions
