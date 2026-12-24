---
name: vector-databases
description: Choose and operate vector storage and similarity search for embedding workloads.
---

# Vector databases

## Selection workflow
1. Gather scale, latency, freshness, filtering, tenancy, durability, hosting, compliance, and budget requirements.
2. Compare managed vector services, relational extensions, and search engines against those requirements.
3. Define embedding model/version, vector dimension, distance metric, metadata schema, and index strategy.
4. Implement tenant-aware metadata filters and access checks before returning matches.
5. Benchmark representative queries and data distributions; tune recall/latency trade-offs empirically.
6. Plan re-embedding, index rebuilds, backups, deletion, and rollback.

## Operational rules
- Do not compare vectors produced by incompatible embedding models or dimensions.
- Keep source-of-truth documents outside the vector index and preserve stable source references.
- Handle stale vectors and deleted source records.
- Monitor index health, query latency, result quality, and storage cost.

## Repository-aware behavior
Inspect the existing project before proposing dependencies or edits. Follow established conventions, avoid unnecessary framework changes, explain assumptions, and provide runnable code plus focused tests. If a provider, framework, or library API may have changed, verify against its current official documentation rather than guessing.
