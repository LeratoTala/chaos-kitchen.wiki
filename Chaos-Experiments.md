# Chaos Experiments

## Purpose

These experiments introduce controlled faults in a local test environment. Each experiment should be bounded, observable, repeatable, and reversible.

## General Procedure

1. Confirm the environment is the dedicated local lab.
2. Check that the API and database are healthy.
3. Generate a baseline workload and save its metrics.
4. Assign an experiment ID and record the planned fault and duration.
5. Apply exactly one fault.
6. Continue sending test requests and recording observations.
7. Restore the service or dependency.
8. Verify recovery and save the final metrics.
9. Document unexpected behavior and lessons learned.

## Experiment 1: Application Service Crash

**Fault:** Stop the designated application container for a short, controlled period.

**Observe:**
- Number of failed requests
- Whether the client reports connection errors clearly
- How long it takes to restore successful requests after restart

**Recovery:** Restart the same test container and verify the health endpoint.

## Experiment 2: Database Latency

**Fault:** Introduce controlled latency using a test-only mechanism. Do not slow a shared or production database.

**Observe:**
- Average and p95 request latency
- Timeout and error counts
- Whether requests wait indefinitely
- Whether retries amplify load

**Recovery:** Remove the injected latency and verify normal query performance.

## Experiment 3: Database Unavailability

**Fault:** Make the test database unavailable or disconnect the application from it.

**Observe:**
- API error responses
- Whether health checks distinguish API process health from database readiness
- Whether the application recovers after the database returns

**Recovery:** Restore database connectivity and verify order operations work again.

## Experiment 4: DNS or Dependency Failure

**Fault:** Make a dedicated test dependency hostname unresolvable within the isolated test network.

**Observe:**
- DNS resolution errors
- Connection timeout behavior
- Whether errors are recorded
- Recovery after restoring the hostname or network configuration

**Recovery:** Restore the original test DNS configuration and verify the dependency is reachable.

## Experiment Safety

- Never run these experiments against production or shared services.
- Restrict the controller to named test containers and an isolated network.
- Use a maximum duration and guaranteed cleanup where possible.
- Do not randomly delete data or volumes.
- Do not run multiple faults simultaneously until single-fault experiments are reliable.
- Keep a manual stop procedure available.

## Experiment Record Template

| Field | Value |
|---|---|
| Experiment ID | |
| Date/time | |
| Fault type | |
| Duration | |
| Baseline success rate | |
| Success rate during fault | |
| Baseline p95 latency | |
| p95 latency during fault | |
| Recovery time | |
| Observations | |
| Follow-up improvement | |