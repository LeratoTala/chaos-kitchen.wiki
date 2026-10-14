# Monitoring and Metrics

## Purpose

Monitoring should help answer three questions:

1. What failed?
2. How badly did it affect the application?
3. How long did recovery take?

## Recommended Measurements

| Metric | Meaning |
|---|---|
| Request count | Number of requests observed |
| Success rate | Successful requests divided by all completed requests |
| Error rate | Failed requests divided by all completed requests |
| Response latency | Time taken to complete a request |
| p95 latency | Latency at or below which 95% of measured requests complete |
| Failed request count | Number of unsuccessful requests |
| Availability window | Period during which the health check succeeds |
| Recovery time | Time from fault restoration to verified successful operation |

Define which HTTP status codes count as success or failure before comparing experiments. Avoid calculating a success rate when no requests were attempted.

## Data Collection

For each request or observation, capture as applicable:

- Timestamp
- Experiment ID (or `baseline`)
- Endpoint or operation
- HTTP status code or error category
- Response latency in milliseconds
- Success/failure result

Possible initial storage formats are CSV or a separate SQLite database. Keep monitoring storage independent of the API's primary database where practical, so a database outage does not erase the evidence.

## Dashboard

A Streamlit dashboard can display:
- Success and error rates over time
- Average and p95 latency
- Fault start and end markers
- Recovery time by experiment
- Baseline-versus-fault comparisons

## Interpreting Results

Compare like with like: use a similar request workload, duration, and environment for the baseline and fault run. Record the sample size and any limitations. Do not report example or simulated numbers as real measurements.

## Data Quality Checks

- Ensure timestamps are present and consistently formatted.
- Check for missing latency values.
- Ensure each experiment has a unique ID.
- Distinguish a request failure from a monitoring-collector failure.
- Verify the dashboard handles empty datasets gracefully.