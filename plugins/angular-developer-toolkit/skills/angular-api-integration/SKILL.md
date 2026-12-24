---
name: angular-api-integration
description: Integrate Angular applications with HTTP APIs, including typed clients, interceptors, authentication boundaries, error handling, retries, and cancellation.
---

# Angular API Integration

## Objective
Build reliable, typed API integration that respects backend contracts, security boundaries, and user experience.

## Workflow
1. Inspect Angular version, `provideHttpClient` setup, existing API services, interceptors, environment/config strategy, generated clients, DTOs, and test utilities.
2. Read the actual API contract or backend implementation. Confirm methods, paths, payloads, response envelopes, pagination, errors, auth, and idempotency expectations.
3. Define typed request/response models and a service boundary. Keep HTTP details out of presentation components.
4. Implement cancellation, error mapping, loading states, and tests for success and failure paths.

## Implementation guidance
- Use `HttpClient` through injectable API services. In modern standalone applications, configure it with `provideHttpClient()` while preserving existing provider/interceptor setup.
- Use typed DTOs and explicit mapping to view/domain models. Remember that `HttpClient` generic types are compile-time declarations, not runtime validation.
- Prefer functional interceptors when consistent with the project and supported by its Angular version. Keep interceptors focused on cross-cutting concerns such as correlation IDs, auth token attachment, and normalized error handling.
- Never hardcode credentials, client secrets, private keys, or privileged tokens in frontend code. Browser applications are public clients.
- Do not store tokens in local storage/session storage by default. Follow the application's approved auth architecture, typically a secure backend session/BFF or carefully reviewed OIDC flow.
- Do not assume CORS or client-side guards provide authorization. The backend must enforce permissions.
- Use `switchMap` for cancellable latest-query workflows; choose other RxJS flattening operators when writes or concurrency require different semantics.
- Retry only transient failures and only when safe. Do not automatically retry non-idempotent writes without an idempotency strategy.
- Normalize errors into user-safe messages while retaining diagnostic context without leaking PII, tokens, or server internals.
- Handle 401, 403, 404, 409, 422, 429, and 5xx according to the API's documented semantics.
- Support pagination, sorting, filtering, and request cancellation according to the actual API contract.
- Keep environment configuration public and non-secret. Validate required config at startup where practical.

## Verification
- Test HTTP method, URL, params, headers, body, mapping, cancellation, error cases, and interceptor behavior.
- Use the project's HTTP testing utilities and avoid live network calls in unit tests.
- Confirm loading, empty, retry, and error UX in consuming components.

Report API assumptions, security considerations, files changed, and commands/tests actually executed.
