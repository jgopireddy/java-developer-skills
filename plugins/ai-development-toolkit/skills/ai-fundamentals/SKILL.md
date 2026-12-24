---
name: ai-fundamentals
description: Teach and implement core AI concepts in the current application.
---

# AI fundamentals

## Workflow
1. Identify the task: classification, extraction, generation, summarization, retrieval, or action.
2. Explain the minimum concepts needed: tokens, context windows, inference, embeddings, sampling, structured output, and model limitations.
3. Map the concept to a small runnable example in the repository language and framework.
4. Separate deterministic business rules from probabilistic model behavior.
5. Add tests for normal, boundary, malformed, and uncertain outputs.

## Engineering rules
- Never describe an LLM as a database or source of truth.
- Treat outputs as untrusted, even when they are valid JSON.
- Make latency, token usage, cost, and failure modes visible.
- Prefer the smallest model and simplest architecture that meets measured requirements.
- Explain trade-offs in beginner-friendly language, then implement a hands-on example.

## Repository-aware behavior
Inspect the existing project before proposing dependencies or edits. Follow established conventions, avoid unnecessary framework changes, explain assumptions, and provide runnable code plus focused tests. If a provider, framework, or library API may have changed, verify against its current official documentation rather than guessing.
