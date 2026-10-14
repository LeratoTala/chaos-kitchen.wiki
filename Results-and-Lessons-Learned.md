# Results and Lessons Learned

## Purpose

Use this page to document findings from actual experiments. Complete the tables after running the experiments; do not fill them with invented measurements.

## Experiment Summary

| Experiment | Baseline result | Fault result | Recovery time | Conclusion |
|---|---|---|---|---|
| Application crash | To be measured | To be measured | To be measured | Pending |
| Database latency | To be measured | To be measured | To be measured | Pending |
| Database unavailable | To be measured | To be measured | To be measured | Pending |
| DNS/dependency failure | To be measured | To be measured | To be measured | Pending |

## Findings Template

For each experiment, record:

- **Hypothesis:** What did you expect to happen?
- **Setup:** What services, workload, and duration were used?
- **Fault:** What was changed?
- **Observations:** What errors, latency changes, or service degradation occurred?
- **Recovery:** How was the fault removed, and when did normal behavior resume?
- **Root cause:** What explains the observed behavior?
- **Improvement:** What change could make the system more resilient?
- **Retest:** Did the improvement change the measured outcome?

## Lessons Learned

### What worked well?
_To be completed after experiments._

### What failed unexpectedly?
_To be completed after experiments._

### Which improvement had the greatest effect?
_To be completed after comparative tests._

### Limitations
Document limitations such as small workloads, local-machine performance, simulated faults, or measurements that were not collected.

## Future Improvements

Potential future work:
- Add automated experiment scheduling.
- Compare several retry and timeout configurations.
- Add a circuit breaker and evaluate it.
- Improve dashboard filtering by experiment.
- Add continuous integration for tests.
