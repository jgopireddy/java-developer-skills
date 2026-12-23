---
name: mysql-schema-and-sql
description: Design and review MySQL schemas, write safe SQL, analyze indexes and query plans, and troubleshoot database performance. Use for MySQL DDL, DML, reporting queries, and database tuning.
---

# MySQL Schema and SQL Engineering

## Inspect context

Before proposing SQL, establish:
- MySQL server version and storage engine (normally InnoDB)
- Table definitions, indexes, constraints, row volume, and query frequency
- Character set and collation
- Transaction/isolation expectations
- Whether this is local, test, staging, or production

If schema or `EXPLAIN` output is not available, state assumptions and ask for it when needed.

## Schema design

- Use InnoDB unless the project has a documented reason otherwise.
- Choose types based on domain and range; avoid oversized generic columns.
- Use `DECIMAL(p,s)` for money and exact decimal values, not `FLOAT`/`DOUBLE`.
- Define primary keys, foreign keys, unique constraints, and `NOT NULL` constraints intentionally.
- Store timestamps consistently; document whether values represent UTC instants or local business time.
- Choose `utf8mb4` and a suitable collation unless compatibility requires otherwise.
- Avoid reserved words and ambiguous names.
- Consider row growth, index size, write volume, and future migrations.

## Query safety

- Use prepared statements / bound parameters.
- Never build SQL by concatenating untrusted values.
- Allowlist dynamic column names and sort directions; SQL identifiers cannot generally be bound like values.
- Use explicit column lists instead of `SELECT *` in application queries.
- Add deterministic ordering when pagination is used.
- Prefer keyset pagination for very large, frequently changing result sets when suitable.
- Review locking behavior for `UPDATE`, `DELETE`, and `SELECT ... FOR UPDATE`.

## Index review

For each candidate index, identify:
- Query pattern it supports
- Equality, range, sort, and join columns
- Column order and selectivity
- Whether an existing index already covers the query
- Write/storage overhead

Do not recommend an index just because a column appears in a WHERE clause. Consider composite index leftmost-prefix behavior and the actual query workload.

## Query diagnosis

1. Ask for the exact SQL and table/index definitions.
2. Request representative row counts and `EXPLAIN` or `EXPLAIN ANALYZE` output where supported.
3. Identify full scans, poor join order, temporary tables, filesorts, cardinality-estimation issues, and rows examined.
4. Suggest the smallest safe change.
5. Compare expected trade-offs and ask the user to measure before/after.

Do not run `EXPLAIN ANALYZE` casually on expensive production queries because it executes the statement.

## Destructive operation policy

Treat `DROP`, `TRUNCATE`, broad `DELETE`, mass `UPDATE`, table rebuilds, and constraint changes as high risk. Explain impact, require explicit approval, and insist on backup/restore and deployment planning for shared or production systems.

## Example

Query:

```sql
SELECT id, status, created_at
FROM loan_application
WHERE customer_id = ?
  AND status = ?
ORDER BY created_at DESC
LIMIT 50;
```

Possible index to evaluate (not automatically apply):

```sql
CREATE INDEX idx_loan_app_customer_status_created
    ON loan_application (customer_id, status, created_at DESC);
```

Validate with real data, `EXPLAIN`, selectivity, write workload, and MySQL version before adopting. Descending index behavior and optimizer choices depend on version and query shape.
