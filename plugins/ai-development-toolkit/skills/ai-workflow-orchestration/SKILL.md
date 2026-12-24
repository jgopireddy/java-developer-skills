---
name: ai-workflow-orchestration
description: Compose deterministic workflows and agentic steps with durable state and controlled transitions.
---

# AI workflow orchestration

## Design workflow
1. Model the business process as explicit states, transitions, inputs, outputs, and failure paths.
2. Keep deterministic steps deterministic; isolate model calls as bounded activities.
3. Define retries, backoff, deadlines, idempotency keys, compensation, and human approval states.
4. Persist state and tool outcomes so execution can resume after crashes.
5. Enforce authorization and invariants at every transition, not only at workflow entry.
6. Add audit history, correlation IDs, replay-safe behavior, and operational dashboards.

## Avoid
- Hidden state held only in conversation history.
- Unbounded autonomous loops.
- Repeating side-effecting calls after uncertain timeouts without idempotency.
- Letting the model choose whether compliance or approval checks apply.

## Repository-aware behavior
Inspect the existing project before proposing dependencies or edits. Follow established conventions, avoid unnecessary framework changes, explain assumptions, and provide runnable code plus focused tests. If a provider, framework, or library API may have changed, verify against its current official documentation rather than guessing.
