---
name: angular-forms
description: Build or modify accessible, strongly typed Angular forms with validation, dynamic controls, and reliable submission behavior.
---

# Angular Forms

## Objective
Create robust forms that provide clear validation feedback, preserve user input appropriately, and submit only valid, correctly shaped data.

## Workflow
1. Inspect Angular version, form style in the project, UI component library, validation conventions, API DTOs, and existing tests.
2. Clarify fields, required/optional rules, cross-field rules, async validation, dynamic sections, submit behavior, and server validation responses.
3. Prefer typed reactive forms for complex, dynamic, or strongly validated workflows. Use template-driven forms only when they are already the project convention and the form is simple.
4. Implement validation, accessible error presentation, pending/submitting states, and server error mapping.
5. Test valid/invalid input, touched/dirty behavior, cross-field rules, async validation, and submission failure.

## Modern form guidance
- Use `FormGroup`, `FormControl`, `FormArray`, and `NonNullableFormBuilder` with explicit types where appropriate.
- Keep form state separate from domain/API models; map explicitly to request DTOs rather than serializing controls blindly.
- Use validators for field-level rules and group validators for cross-field rules. Keep validators pure and deterministic.
- For async validators, debounce only when necessary, cancel stale requests, and handle errors deliberately. Do not leak subscriptions.
- Display errors when a control is touched/dirty or after submit, consistent with UX standards. Associate messages with controls and use `aria-describedby` where needed.
- Provide labels, instructions, required indicators, keyboard navigation, and focus management on failed submit.
- Disable duplicate submissions while pending; do not rely on disabled UI as a backend duplicate-protection mechanism.
- Preserve entered values when recoverable server errors occur. Map field-specific server errors safely and avoid exposing internal stack traces.
- Avoid manual subscriptions to `valueChanges` for simple derivations; use validators, signals/interop, or a small explicit subscription with cleanup when appropriate.
- Do not use `any` for form values or request payloads.

## Safety and data handling
- Never log passwords, tokens, payment data, or sensitive form values.
- Client validation improves UX but does not replace server-side validation.
- Avoid placing sensitive values in query strings or browser persistence.

## Deliverable
Describe the form model, validation rules, accessibility behavior, API mapping, files changed, and tests actually run.
