# Agent architecture patterns

Prefer the least autonomous pattern that works:
- Direct LLM call for one-shot generation or extraction.
- Deterministic workflow for known business steps.
- Tool-using agent for bounded adaptive tool selection.
- Human-in-the-loop workflow for consequential decisions.

A production agent needs a narrow objective, explicit tool allowlist, typed schemas, authorization outside the model, bounded steps/time/cost, durable state, idempotency, audit trail, approval gates, and safe stop conditions.