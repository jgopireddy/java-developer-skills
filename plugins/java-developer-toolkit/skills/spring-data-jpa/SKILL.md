---
name: spring-data-jpa
description: Work with Spring Data JPA and Hibernate, including entity mappings, repositories, JPQL, projections, pagination, transactions, and persistence performance. Use when changing database-backed Java persistence code.
---

# Spring Data JPA

## Inspect first

Find the project's Spring Boot, Spring Data, and Hibernate versions; entity conventions; naming strategy; ID generation strategy; transaction model; and migration tool. Use APIs supported by those versions.

## Entity design

- Model entities around persistence and domain invariants, not API response shapes.
- Use explicit table/column names when required by existing schema conventions.
- Match Java and database types deliberately (precision, scale, length, nullability, timezone semantics).
- Use `BigDecimal` for monetary/precision-sensitive values.
- Define ownership of bidirectional relationships and keep both sides consistent.
- Avoid automatically serializing entities with bidirectional relationships.
- Avoid `CascadeType.ALL` and `orphanRemoval=true` unless lifecycle ownership clearly requires them.
- Prefer lazy relationships by default, then fetch deliberately for each use case.
- Do not use Lombok `@Data` on entities; generated `equals`, `hashCode`, and `toString` can cause proxy, recursion, and lazy-loading problems.
- Choose `equals`/`hashCode` strategy carefully, especially with generated IDs.

## Repository and query design

- Prefer derived methods for simple queries.
- Use JPQL/native SQL only when justified by query complexity or database-specific needs.
- Use projections when loading only a subset of columns.
- Add pagination and stable sorting for potentially large result sets.
- Review generated SQL for important paths.
- Avoid N+1 queries; consider entity graphs, fetch joins, batch fetching, or projections.
- Do not fetch-join multiple collection relationships blindly; it can multiply rows or cause pagination problems.
- Bind query parameters; never concatenate user input into SQL.
- For dynamic sorting/filters, allowlist permitted fields.

## Transactions

- Put transaction boundaries around coherent service operations.
- Use `readOnly = true` for read-only service methods when appropriate.
- Understand Spring proxy behavior: self-invocation does not trigger proxy-based transactional advice.
- Keep external network calls out of long-running database transactions when possible.
- Consider optimistic locking (`@Version`) for concurrent updates.
- Use database constraints as the final enforcement for uniqueness and referential integrity.

## Common traps to inspect

- LazyInitializationException
- N+1 selects
- accidental eager loading
- lost updates / race conditions
- incorrect cascade behavior
- bulk JPQL update bypassing persistence-context state
- pagination with collection fetch joins
- timezone and decimal precision mismatches
- relying on `ddl-auto=update` for production schema management

## Deliverables

Explain query behavior and transaction assumptions. For performance-sensitive changes, inspect generated SQL and recommend an execution-plan review. Schema changes must go through the project's migration process.
