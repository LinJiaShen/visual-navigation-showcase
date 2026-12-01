# Evaluation methodology

## Data roles
| Set | Use |
|---|---|
| D1–D5 (five development drives) | All tuning and diagnosis |
| Held-back recordings | Run once, only after a configuration was frozen; never used for tuning |
| R1 (drive on new hardware) | Development on the new hardware |
| Acceptance drive (new hardware) | Reserved; results are not read before the configuration is frozen |

## Reference
The reference trajectory is a GNSS-aided inertial solution, not RTK or motion capture, so it is not an independent ground truth. Claims that depend on the reference at its weakest operating points are cross-checked with independent quantities where possible.

## Primary metric
- **Metric.** GNSS-denied accuracy is horizontal RMSE divided by reference path length, from the cut time to the end of the drive.
- **Cut times.** Cut times are chosen after convergence and repeated at several offsets.
- **Leakage.** The protocol ensures that no GNSS-derived information reaches the estimator after the cut.
- **Failures.** A failed run counts as a failure, not as a missing result.

## Comparison rules
- **Paired A/B.** Same inputs, and the same build except for the change under test. A summary table only mixes results that share parameters.
- **Pre-registration.** Criteria and predictions are written down before the runs. Choices made after looking at results are labelled post-hoc and reported separately.
- **Bit-identical off-switch.** An experimental change, when switched off, must reproduce the baseline bit-for-bit.
- **Statistics.** Independent samples are counted as windows, not epochs. Confidence intervals come from bootstrapping over offsets.
- **Consistency statistics.** NIS and NEES are used to find problems, not to set values.

## Run provenance
- Each run is registered in a shared log with build identity, input identity (checked by hash) and an integrity check.
- Batch replays are checked for silent truncation.

## Evidence labels
- **M**: measured on real recordings.
- **I**: implemented but not measured.
- **D**: derived.
- **H**: hypothesis.
- **U**: unverified.
- **S**: synthetic.
