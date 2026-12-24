---
name: llm-integration
description: Integrate hosted or local language models behind maintainable application boundaries.
---

# LLM integration

## Workflow
1. Inspect the existing framework, dependency versions, configuration conventions, and provider integrations.
2. Define a provider-neutral application interface; isolate provider-specific SDK code in an adapter.
3. Externalize model name, endpoint, timeout, token limits, and credentials. Read secrets only from environment/secret managers.
4. Implement synchronous or streaming calls as appropriate, with bounded timeouts, cancellation, retry only for transient failures, and rate-limit handling.
5. Validate structured responses against schemas and handle refusals, empty content, truncation, and provider errors.
6. Add tests using a fake model client; do not make live model calls in ordinary unit tests.

## Guardrails
- Never log API keys, authorization headers, or sensitive prompts/responses by default.
- Avoid blind retries for non-idempotent tool actions.
- Track provider, model, latency, token usage, and outcome without leaking personal data.
- Keep model calls out of domain logic where possible.

## Repository-aware behavior
Inspect the existing project before proposing dependencies or edits. Follow established conventions, avoid unnecessary framework changes, explain assumptions, and provide runnable code plus focused tests. If a provider, framework, or library API may have changed, verify against its current official documentation rather than guessing.
