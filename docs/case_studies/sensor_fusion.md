# Multi-sensor navigation under GNSS denial

**In one line:** Investigated measurement uncertainty, inter-sensor correlation, and estimator consistency in multi-sensor navigation systems under challenging operating conditions.

## Engineering problem
- **Goal.** Keep horizontal error within **1.5 % of distance travelled** over GNSS-denied intervals, on every development segment, with **one frozen configuration**.
- **Constraint.** The sensors share error sources, so their errors are correlated. This had to be handled as a modelling question, not ignored.
- **New hardware.** A configuration frozen on the original hardware did not carry over to a drive on new hardware.

## My contribution
- Set the accuracy goal, the single-frozen-configuration rule, and the separation between development and acceptance data.
- Required root-cause fixes rather than patches.
- Raised the concern that mechanisms might be added only to hit the target.
- Required every mechanism to be verified before a configuration is frozen. Under that rule, a candidate that met the goal was not frozen.

## Evaluation method
- **Protocol.** GNSS-denied protocol with several cut times per drive. No GNSS-derived information reaches the estimator after the cut.
  - The protocol was fixed first. Early numbers were inflated by information leakage and were used only to measure the leak.
- **Component checks.** Closed-loop synthetic tests and sign-flipped controls confirmed that each component behaved as intended.
- **Consistency.** Measured separately with NIS/NEES statistics, which were used to find problems rather than to tune values.
- **Overfitting audit.** Every tuned constant was perturbed by ×0.5 and ×2. The largest change in any cell was **0.27 percentage points**.

## Results
<img src="../../results/figures/fig08_fusion_denied_accuracy.png" alt="GNSS-denied RMSE per segment for two candidates; candidate B exceeds 1.5 % on D2 and R1" width="780">

| Segment | Candidate A | Candidate B |
|---|---|---|
| D1 | 0.838 | **0.496** |
| D2 | 0.890 | **1.535** |
| D3\* | 1.808 | 1.557 |
| D4 | 0.343 | 0.464 |
| D5 | 1.313 | 1.331 |
| R1 (new hardware) | 1.324 | **1.646** |

GNSS-denied RMSE / path length (%). \* D3 was removed from the goal set because of a suspected data problem.

- **Candidate B** is within 1.5 % on three of five goal segments.
- **Candidate A** met all five but failed the component-verification audit, so it was not frozen.
- **Consistency.** Statistical consistency was not established under the evaluated experimental conditions.
- **Acceptance drive.** Not yet run.

## Limitations
- Removing D3 changed the evaluation set.
- Some choices were made per segment after seeing results.
- The reference is GNSS-aided, not an independent ground truth.
