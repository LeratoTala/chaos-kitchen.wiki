# Resilience and Testing

## Purpose

Chaos experiments are useful only when their results can guide improvements. This page describes resilience mechanisms to evaluate and tests to verify them.

## Resilience Techniques

### Timeouts

Set finite connection and request timeouts for dependency calls. A failed dependency should not cause requests to hang indefinitely.

### Bounded Retries

Retry only appropriate transient failures. Use a small retry limit and backoff. Avoid retrying non-idempotent order creation unless duplicate protection, such as an idempotency key, is implemented.

### Graceful Error Handling

Return predictable error responses when a dependency is unavailable. Do not expose stack traces, passwords, or internal connection details to API clients.

### Health Checks

Consider separate checks for:
- **Liveness:** whether the application process is running.
- **Readiness:** whether the application is ready to serve requests, including required dependencies.

Do not make a dependency outage cause an endless restart loop without understanding the consequences.

### Circuit Breaker

A circuit breaker may be added after the basic timeout and retry behavior works. It temporarily stops calls to a repeatedly failing dependency and allows controlled recovery attempts.

## Testing Strategy

### Unit Tests

Test request validation, metric calculations, and experiment configuration without requiring live services where possible.

### API Tests

Test health checks, order creation, order retrieval, and invalid input.

### Integration Tests

Test the API with a disposable test database.

### Resilience Tests

Verify behavior when the database is slow or unavailable, and when the application restarts.

## Acceptance Criteria

- Tests run with documented commands.
- Failures produce predictable results.
- Timeouts prevent indefinite waits.
- Retries are bounded.
- Repeated order requests do not create duplicates when retrying is supported.
- The application resumes normal behavior after a dependency is restored.
- Test cleanup leaves the local environment in a known state.