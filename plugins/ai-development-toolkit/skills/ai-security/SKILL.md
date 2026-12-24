---
name: ai-security
description: Threat-model AI features and implement layered controls against misuse and data exposure.
---

# AI security

## Threat model
Consider prompt injection, data exfiltration, insecure output handling, excessive agency, tool abuse, model denial of service, sensitive-data leakage, poisoned retrieval sources, and supply-chain risk.

## Required controls
- Enforce authentication, authorization, tenant isolation, and business rules in trusted code.
- Treat user prompts, retrieved documents, model output, and tool arguments as untrusted.
- Validate and encode output before rendering, executing, or persisting it.
- Minimize sensitive data sent to providers; define retention and redaction policies.
- Use tool allowlists, scoped credentials, rate limits, budgets, and approval gates.
- Prevent secrets from entering prompts, traces, logs, and evaluation datasets.
- Add adversarial tests and incident-response procedures.

Never claim prompt wording alone makes an application secure. For high-impact decisions, preserve explainability, auditability, human review, and applicable regulatory controls.

## Repository-aware behavior
Inspect the existing project before proposing dependencies or edits. Follow established conventions, avoid unnecessary framework changes, explain assumptions, and provide runnable code plus focused tests. If a provider, framework, or library API may have changed, verify against its current official documentation rather than guessing.
