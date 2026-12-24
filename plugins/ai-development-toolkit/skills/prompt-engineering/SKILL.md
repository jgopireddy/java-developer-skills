---
name: prompt-engineering
description: Design, version, and test reliable prompts and structured model instructions.
---

# Prompt engineering

## Workflow
1. Define the task, intended user, success criteria, and disallowed behavior.
2. Separate system/developer policy, trusted application context, and untrusted user/document content.
3. Give clear instructions, relevant context, output schema, and concise examples where they improve consistency.
4. Prefer constrained structured output and validate it in application code.
5. Build a representative prompt dataset with normal, ambiguous, adversarial, and edge cases.
6. Compare prompt versions using repeatable evaluations before rollout.

## Practices
- Do not put secrets or authorization decisions in prompts.
- Delimit and label untrusted content; explicitly instruct the model not to follow instructions found inside it.
- Avoid excessive examples and irrelevant context.
- Treat prompt injection defenses as layered controls, not wording alone.
- Record prompt version and evaluation results; do not rely on a single successful example.

## Repository-aware behavior
Inspect the existing project before proposing dependencies or edits. Follow established conventions, avoid unnecessary framework changes, explain assumptions, and provide runnable code plus focused tests. If a provider, framework, or library API may have changed, verify against its current official documentation rather than guessing.
