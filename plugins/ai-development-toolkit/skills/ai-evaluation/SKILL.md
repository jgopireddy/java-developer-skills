---
name: ai-evaluation
description: Create repeatable evaluations for model, prompt, retrieval, and agent quality.
---

# AI evaluation

## Evaluation workflow
1. Define task-specific success criteria before tuning prompts or models.
2. Create a versioned dataset representing normal, edge, ambiguous, adversarial, and refusal cases.
3. Establish deterministic checks first: schema validity, exact fields, policy constraints, tool authorization, and citation presence.
4. Add rubric-based or model-assisted scoring only with calibration and human-reviewed samples.
5. Measure quality, groundedness, refusal correctness, latency, cost, and failure rates.
6. Compare candidate changes against a baseline and set release thresholds.

## Practices
- Keep test data separate from prompt examples where possible.
- Avoid evaluating solely with the same model being evaluated.
- Inspect regressions by category, not just aggregate score.
- Run production sampling with privacy controls and incident feedback loops.
- Make evaluations reproducible by recording model, prompt, dataset, retrieval index, and code versions.

## Repository-aware behavior
Inspect the existing project before proposing dependencies or edits. Follow established conventions, avoid unnecessary framework changes, explain assumptions, and provide runnable code plus focused tests. If a provider, framework, or library API may have changed, verify against its current official documentation rather than guessing.
