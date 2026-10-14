# System Architecture

## Overview

Chaos Kitchen consists of a toy order API, a database, a chaos controller, and a monitoring component. Docker Compose is planned to run the application and database in an isolated environment.

## Logical Components

```mermaid
flowchart TD
    Client[HTTP Client] --> API[FastAPI Order API]
    API --> DB[(PostgreSQL)]
    Client --> Monitor[Metrics Collector]
    API -. request outcomes / latency .-> Monitor
    Chaos[Chaos Controller] -. controlled faults .-> API
    Chaos -. controlled faults .-> DB
    Chaos -. isolated DNS fault .-> DNS[Test Dependency / DNS]
    Monitor --> Store[(CSV or SQLite Metrics)]
    Store --> Dashboard[Optional Streamlit Dashboard]
```

The diagram is a planned logical design. The exact method used to collect request metrics should be confirmed during implementation.

## Components

### Order API

Responsibilities:
- Expose health and order endpoints.
- Validate request data.
- Store and retrieve orders.
- Handle dependency errors without exposing internal details.
- Use finite timeouts for operations that could otherwise hang.

### PostgreSQL

Responsibilities:
- Persist order records.
- Provide a realistic dependency for latency and availability experiments.
- Use environment-based configuration and non-production credentials.

### Chaos Controller

Responsibilities:
- Run one experiment at a time.
- Record an experiment ID, fault type, start time, and duration.
- Apply a controlled fault to a designated test component.
- Restore the environment in a cleanup step.
- Enforce a maximum experiment duration.

### Metrics Collector

Responsibilities:
- Record timestamps, request outcomes, status codes, and latency.
- Associate observations with an experiment when possible.
- Continue preserving observations when the API is unavailable.

The collector should not depend exclusively on the API being tested; otherwise, a crash of the API could also stop the collection of evidence.

### Dashboard

An optional Streamlit dashboard can show request success/failure, latency over time, and recovery behavior from recorded data.

## Design Principles

- Keep the lab isolated from production.
- Keep the first implementation simple.
- Use bounded timeouts and retries.
- Make experiments repeatable and observable.
- Avoid placing database passwords or other secrets in source control.
- Separate experiment execution from metrics collection.

## Failure Flow

1. Record baseline behavior.
2. Start an experiment and record its ID.
3. Apply one controlled fault.
4. Send test requests and record outcomes.
5. Restore the dependency or service.
6. Verify successful operation resumes.
7. Compare measurements and document findings.
