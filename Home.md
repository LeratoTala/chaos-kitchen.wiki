Welcome to the chaos-kitchen wiki!

## Project Overview

Chaos Kitchen is a small, isolated chaos-engineering lab. It runs a toy order application and introduces controlled failures so we can observe how the application degrades and recovers.

The project is intended for learning and experimentation. All destructive experiments must run only against the local test environment—not production systems.

## Goals

- Build a small HTTP API for creating and listing food orders.
- Store orders in PostgreSQL.
- Run the application and database using Docker Compose.
- Record request outcomes, latency, errors, and recovery time.
- Introduce controlled faults such as an application crash, database slowdown, and DNS/dependency failure.
- Compare baseline behavior with behavior during and after faults.
- Document findings and resilience improvements using measured results.

## Planned Technology Stack

- **Python** — application and experiment scripts
- **FastAPI** — HTTP API
- **PostgreSQL** — order storage
- **Docker and Docker Compose** — isolated services and repeatable environments
- **pytest** — automated tests
- **Streamlit** — optional monitoring dashboard
- **CSV or SQLite** — initial storage for monitoring observations

The exact stack may be adjusted during implementation. This page describes the intended design, not a claim that every component is already implemented.

## Planned API

| Endpoint | Purpose |
|---|---|
| `GET /health` | Check whether the API process is responding |
| `POST /orders` | Validate and create an order |
| `GET /orders` | Retrieve saved orders |
| `GET /metrics` | Expose basic metrics, if implemented |

## Wiki Navigation

- [System Architecture](System-Architecture)
- [Installation and Setup](Installation-and-Setup)
- [Chaos Experiments](Chaos-Experiments)
- [Monitoring and Metrics](Monitoring-and-Metrics)
- [Resilience and Testing](Resilience-and-Testing)
- [Results and Lessons Learned](Results-and-Lessons-Learned)

## Project Status

This wiki is a starting point. Update the documentation as features are implemented and replace planned behavior with verified details and actual experiment results.

## Safety Rules

1. Run experiments only in the dedicated local Docker environment.
2. Never target production services, shared databases, or networks you do not own.
3. Give every experiment a maximum duration and a cleanup/recovery step.
4. Capture baseline measurements before introducing faults.
5. Stop the experiment if the environment behaves unexpectedly.
