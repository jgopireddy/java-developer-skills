# Spring AI implementation guide

Use the Spring AI version compatible with the project Spring Boot baseline. Verify current official documentation and dependency coordinates before editing builds.

Recommended layering:
1. Controller/API layer validates user input and authorization.
2. Application service orchestrates use cases.
3. AI gateway/adapter wraps ChatClient or provider-specific clients.
4. Tool methods are small, typed, authorized application services.
5. Persistence stores domain state and audit records; vector storage is an index, not the source of truth.

Use configuration properties for model settings, test doubles for unit tests, and integration tests for provider wiring. Add bounded timeouts, structured output validation, tracing, and cost controls.