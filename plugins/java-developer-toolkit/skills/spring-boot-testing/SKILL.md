---
name: spring-boot-testing
description: Design and implement automated tests for Spring Boot applications using the test libraries already present in the project. Use when adding tests, improving coverage, or diagnosing flaky backend tests.
---

# Spring Boot Testing

## First inspect the project

Determine:
- JUnit version and test engine
- Mockito usage and conventions
- Spring Boot test version
- Whether Testcontainers is already used
- Database used by tests (MySQL, containerized MySQL, or an explicitly configured alternative)
- Existing test naming, fixtures, builders, and test profiles

Do not add a new testing framework unless needed and approved.

## Choose the right test

- **Plain unit test:** pure Java logic with no Spring context.
- **Mockito service test:** isolate service collaborators and verify business outcomes.
- **`@WebMvcTest`:** controller binding, validation, status codes, and JSON contract.
- **`@DataJpaTest`:** repository mappings and query behavior.
- **`@SpringBootTest`:** end-to-end application wiring when narrower tests are insufficient.
- **Testcontainers MySQL:** use when MySQL-specific SQL, collation, JSON, constraints, indexes, or dialect behavior matters.

Do not use H2 as proof that MySQL-specific behavior works.

## Test design

- Use Arrange / Act / Assert.
- Give tests behavior-focused names.
- Cover success, not-found, invalid input, conflict, authorization, and boundary conditions as relevant.
- Verify observable behavior; avoid over-mocking internals.
- Keep test data minimal and deterministic.
- Avoid dependence on test execution order or shared mutable state.
- Ensure cleanup and isolation.
- Do not assert incidental implementation details.

## Spring-specific checks

- Validate transaction behavior where it matters.
- Test serialization/deserialization of API DTOs.
- Test validation error response shape.
- Test security rules and ownership checks.
- Test repository queries against the real database engine when semantics are vendor-specific.

## Example service test

```java
@ExtendWith(MockitoExtension.class)
class CustomerServiceTest {
    @Mock CustomerRepository customerRepository;
    @InjectMocks CustomerService customerService;

    @Test
    void getCustomer_returnsCustomer_whenItExists() {
        var customer = new Customer(42L, "Asha", "Rao", "asha@example.test");
        when(customerRepository.findById(42L)).thenReturn(Optional.of(customer));

        var result = customerService.getCustomer(42L);

        assertEquals(42L, result.id());
        assertEquals("Asha", result.firstName());
    }

    @Test
    void getCustomer_throwsNotFound_whenMissing() {
        when(customerRepository.findById(42L)).thenReturn(Optional.empty());

        assertThrows(
            CustomerNotFoundException.class,
            () -> customerService.getCustomer(42L)
        );
    }
}
```

This example assumes constructor/field shapes that may differ in the project. Adapt it; do not create test-only production APIs just to fit the example.

## Completion report

List tests added, test command executed, actual pass/fail result, and any tests not run. Never claim a test passed without running it.
