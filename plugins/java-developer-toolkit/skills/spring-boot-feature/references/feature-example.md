# Example: customer lookup endpoint

Use this as a shape example, not a mandate to replace an existing project's conventions.

## Request

`GET /api/v1/customers/{customerId}`

## Response DTO

```java
public record CustomerResponse(
    Long id,
    String firstName,
    String lastName,
    String email
) {}
```

## Controller

```java
@RestController
@RequestMapping("/api/v1/customers")
@RequiredArgsConstructor
class CustomerController {
    private final CustomerService customerService;

    @GetMapping("/{customerId}")
    ResponseEntity<CustomerResponse> getCustomer(
            @PathVariable @Positive Long customerId) {
        return ResponseEntity.ok(customerService.getCustomer(customerId));
    }
}
```

## Service

```java
@Service
@RequiredArgsConstructor
class CustomerService {
    private final CustomerRepository customerRepository;

    @Transactional(readOnly = true)
    public CustomerResponse getCustomer(Long customerId) {
        Customer customer = customerRepository.findById(customerId)
            .orElseThrow(() -> new CustomerNotFoundException(customerId));

        return new CustomerResponse(
            customer.getId(),
            customer.getFirstName(),
            customer.getLastName(),
            customer.getEmail()
        );
    }
}
```

## Repository

```java
public interface CustomerRepository extends JpaRepository<Customer, Long> {
}
```

The actual implementation must adapt constructor injection, annotations, visibility, mapping, error response, and validation to the repository's conventions.
