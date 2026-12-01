# Angular-motion bias in monocular VIO

**In one line:** Identified systematic angular-motion estimation bias and evaluated calibration-based compensation through controlled experiments.

## Engineering problem
- **Why it matters.** Once GNSS is lost, any systematic error in the visual-inertial odometry (VIO) turns directly into position error.
- **What was seen.** On a long validation drive, the VIO's estimated motion was consistently biased against the reference: turn angles were over-reported and translation under-reported.

## My contribution
- Directed the investigation and authorised each experiment.
- Reviewed the evidence and decided which explanations to keep, which to reject, and what to adopt.

## Evaluation method
- **Hypotheses.** Inertial-side explanations were tested first and refuted.
- **Independent measurement.** A separate measurement on the same turns located the bias in the estimated angular motion.
- **Controlled experiment.** The estimator was left unchanged and only a calibration-based compensation was applied. This isolates the suspected factor.
- **Metric.** Median ratio of estimated to reference turn angle over the drive's turns, where 1.0 means unbiased.

## Results
<img src="../../results/figures/fig02_angular_motion_bias.png" alt="Median turn-angle ratio 1.008 before and 0.999 after calibration-based compensation" width="560">

| | Turn-angle ratio (median) |
|---|---|
| Before compensation | **1.008** |
| After calibration-based compensation | **0.999** |

- The translation shortfall shrank in the same controlled experiment.
- A configuration that won on one evaluation-window length lost on another and was not adopted.

## Limitations
- One recording.
- The compensation does not explain every remaining speed shortfall. The rest is unexplained.
