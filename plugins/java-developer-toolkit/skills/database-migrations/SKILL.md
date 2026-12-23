---
name: database-migrations
description: Create and review versioned database schema/data migrations using the migration tool already adopted by the project, especially Flyway with MySQL. Use when a feature requires DDL or controlled data changes.
---

# Database Migration Engineering

## Discover the project's migration setup

- Determine whether Flyway, Liquibase, or another tool is used.
- Inspect existing migration naming and ordering.
- Confirm MySQL version, schema, deployment topology, and table sizes.
- Check whether migrations run automatically at application startup or through a deployment pipeline.
- Follow the project's existing approach; do not introduce a second migration tool.

## Migration requirements

- Make each migration deterministic and reviewable.
- Use the repository's version naming convention (for example, Flyway `V###__description.sql`).
- Do not edit an already-applied migration; create a new forward migration.
- Include constraints and indexes that support the feature.
- Consider compatibility with the currently deployed application and rolling deployments.
- Separate schema expansion, application rollout, data backfill, and contract/removal steps for risky changes.
- Consider MySQL DDL implicit commits and metadata/table locks; do not assume all DDL can be rolled back.
- For large tables, assess online DDL support, lock duration, replication impact, and a phased migration strategy.
- Do not place secrets or production data in migration files.

## Data migrations

- Make updates bounded and restartable where possible.
- Define batching and progress strategy for large backfills.
- Preserve audit/history requirements.
- Check nulls, duplicates, and referential integrity before adding constraints.
- Provide pre-check and post-check SQL.
- Explain whether rollback is possible or whether a forward-fix is safer.

## Safety

Never apply a migration to production or a shared database without explicit approval and an approved deployment/backup plan. Do not run destructive SQL as part of routine verification.

## Example: add a nullable column

```sql
-- V042__add_application_source.sql
ALTER TABLE loan_application
    ADD COLUMN application_source VARCHAR(40) NULL;
```

This is only a simple illustration. Confirm column type, naming, table size, default/backfill needs, application compatibility, and MySQL DDL behavior before using it.

## Completion report

Provide migration filename, purpose, preconditions, expected lock/impact, validation SQL, deployment sequence, rollback/forward-fix strategy, and whether it was merely generated or actually executed.
