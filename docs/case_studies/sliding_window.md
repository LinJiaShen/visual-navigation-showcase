# Sliding-window estimation during long stops

**In one line:** Evaluated sliding-window estimator behaviour during long stops; four variants were tested and none was adopted.

## Engineering problem
- **Background.** A sliding-window VIO keeps a fixed number of recent states and summarises older ones into a prior (marginalisation, standard theory).
- **What breaks.** During a stop lasting minutes, the window receives little new information. On the hardest stop in the development set, the baseline's speed estimate reached **40.9 m/s** before a failure was detected.

## My contribution
- Directed the investigation and authorised each experiment.
- Applied the requirement that hovering is not standing still. That requirement ruled out the one variant that passed.
- Reviewed the results and decided adoption. The stop problem continued in [stationary_drift.md](stationary_drift.md).

## Evaluation method
- **Test.** The hardest long stop (about 216 s) is the primary test. All stops and the moments the vehicle starts moving again are secondary criteria.
- **Criteria.** Registered before each run. The primary criterion is peak |velocity| below 0.5 m/s during the stop.

## Results
<img src="../../results/figures/fig04_sliding_window_long_stop.png" alt="Peak speed during the hardest stop: baseline 40.9, variants 8.19, 8.51, 11.9 and below 0.1 m/s" width="720">

| | Peak speed on the hard stop | Verdict |
|---|---|---|
| Baseline | 40.9 m/s | — |
| Variant 1 | 8.19 m/s | not adopted |
| Variant 2 | 8.51 m/s | not adopted |
| Variant 3 | 11.9 m/s | not adopted |
| Variant 4 | < 0.1 m/s | passed here; **not adopted** (not robust for the target use) |

The refuted variants were recorded so they would not be proposed again.

## Limitations
- The primary test is a single stop (n = 1).
- Part of the observed behaviour is still unexplained.
- Some timing measurements overlapped with other jobs and are confounded.
