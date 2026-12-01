# Prior-map relocalisation (study, deferred)

**In one line:** Relocalising against a map from an earlier drive cut GNSS-denied error by about 60 % on two segments, under narrow conditions; the line was deferred.

## Engineering problem
Over long GNSS-denied intervals, drift accumulates in quantities that relative sensors cannot observe. The question was whether a map built on an earlier drive could bound that drift.

## My contribution
- Proposed the prior-map idea.
- Required the wrong-match rate to be reported next to any accuracy gain.
- Deferred the line in favour of stabilising the VIO first.

## Evaluation method
- **Data.** Maps were built from earlier drives on the same day, driven in the same direction.
- **Metric.** GNSS-denied RMSE / path length, averaged over 7 cut times per segment.
- **Statistics.** Paired differences, and bootstrap confidence intervals over cut times.

## Results
<img src="../../results/figures/fig06_prior_map_relocalization.png" alt="Denied RMSE: D4 2.05 to 0.82 and 0.71 %, D3 2.46 to 0.89 and 0.93 %" width="660">

| Segment | No map | First study | Frozen version |
|---|---|---|---|
| D3 | 2.455 | **0.891** (−63.7 %, 95 % CI 60.6–66.9 %, 7/7 cut times better) | 0.925 |
| D4 | 2.046 | **0.818** (−60.0 %, 7/7 better) | 0.707 |

- **Embedded query time:** P95 0.30 s per query.
- **Calibration sensitivity:** heading results from matching were sensitive to camera calibration. The cause of the observed offset was not fully isolated.

## Limitations
- Same day, same direction, same lighting. Not an independent test.
- Robustness to wrong matches that look plausible is not established.
- Deferred and not part of the current configuration.
