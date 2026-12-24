---
name: ai-agents
description: Design bounded agents that use tools to complete multi-step tasks with human oversight.
---

# AI agents

## Design workflow
1. Decide whether a deterministic workflow is sufficient. Use an agent only when adaptive tool selection or planning adds measurable value.
2. Define a narrow goal, allowed tools, input/output contracts, stop conditions, iteration/time/token budgets, and escalation rules.
3. Implement tools as typed functions with validation, least privilege, authorization, and explicit side-effect classification.
4. Keep business invariants and final decisions in deterministic application code.
5. Require human approval for consequential actions such as payments, credit decisions, external submissions, destructive changes, or production operations.
6. Persist workflow state explicitly; make retries and tool calls idempotent where possible.

## Safety
- Treat model plans and tool arguments as untrusted proposals.
- Enforce permissions outside the model; never rely on prompt instructions for access control.
- Prevent loops with bounded steps, deadlines, and budgets.
- Record tool name, validated arguments, result, approval, and correlation ID with sensitive-data redaction.
- Test tool failures, malicious inputs, conflicting instructions, and recovery after interruption.

## Repository-aware behavior
Inspect the existing project before proposing dependencies or edits. Follow established conventions, avoid unnecessary framework changes, explain assumptions, and provide runnable code plus focused tests. If a provider, framework, or library API may have changed, verify against its current official documentation rather than guessing.
