---
name: ai-observability
description: Instrument AI calls, retrieval, agent tools, quality, latency, and cost without leaking data.
---

# AI observability

## Instrumentation
Capture correlation/trace IDs, provider and model identifiers, prompt/template version, retrieval source IDs, tool names, outcome categories, latency, token counts, and estimated cost where available.

## Privacy and reliability
- Redact secrets and sensitive personal data before telemetry is exported.
- Make prompt/response capture opt-in, access-controlled, and retention-limited.
- Use structured logs, metrics, and distributed traces; propagate context across tool calls.
- Monitor timeouts, rate limits, malformed outputs, refusal rates, retrieval misses, agent loops, and approval delays.
- Alert on cost spikes and abnormal tool usage.
- Provide dashboards that distinguish provider failures from application validation failures.

Do not log full prompts or responses by default. Document sampling, retention, access, and deletion policies.

## Repository-aware behavior
Inspect the existing project before proposing dependencies or edits. Follow established conventions, avoid unnecessary framework changes, explain assumptions, and provide runnable code plus focused tests. If a provider, framework, or library API may have changed, verify against its current official documentation rather than guessing.
