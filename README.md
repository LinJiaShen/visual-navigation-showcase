# Visual Navigation and Multi-Sensor Fusion

An engineering showcase of about five months of research on monocular visual-inertial odometry (VIO) and multi-sensor navigation that keeps working when satellite positioning (GNSS) is lost. The test platform was a ground vehicle; the intended target was a small UAV. Seven case studies describe the engineering problem, my contribution, how it was evaluated, the measured results (including the negative ones) and the limits.

> This repository contains **no source code, parameters, recordings or internal documents**. The figures were redrawn from numbers in internal experiment reports. Methods that belong to the rights holder are described only at the level of the problem and the result.

<img src="results/figures/fig08_fusion_denied_accuracy.png" alt="GNSS-denied RMSE per segment for two candidate configurations against a 1.5 % goal" width="780">

## Key engineering findings

| Finding | Case study |
|---|---|
| Under GNSS denial, the latest candidate configuration kept error within the **1.5 % of distance** goal on **3 of 5** goal segments (worst **1.646 %**); the acceptance drive has not been run | [Sensor fusion](docs/case_studies/sensor_fusion.md) |
| Stops with more than 0.5 m of drift fell from **7 to 0** (of 35) in the UAV-like profile, but whole-drive error got **worse** in the ground-vehicle profile (**1.81 → 1.97 %**) | [Stationary drift](docs/case_studies/stationary_drift.md) |
| A systematic angular-motion bias was found: turn-angle ratio **1.008 → 0.999** after calibration-based compensation in a controlled experiment | [VIO](docs/case_studies/visual_inertial_odometry.md) |
| On the hardest long stop, baseline speed reached **40.9 m/s**; of four estimator variants, the only one that passed was **not adopted** for robustness reasons | [Sliding window](docs/case_studies/sliding_window.md) |
| Prior-map relocalisation cut denied error by **−63.7 %** and **−60.0 %** on two segments, under same-day conditions; the line was deferred | [Prior map](docs/case_studies/visual_mapping.md) |
| All components ran concurrently on one embedded board with **0 dropped frames**, P95 latency **313–457 ms**, output bit-identical to offline replay | [Embedded](docs/case_studies/embedded_deployment.md) |
| Multithreaded optimisation went from **0/15** to **8/8** bit-identical repeat sets | [Reproducibility](docs/case_studies/numerical_reproducibility.md) |
| Statistical consistency was **not established** under the evaluated experimental conditions | [Sensor fusion](docs/case_studies/sensor_fusion.md) |

## Architecture (generic)

<img src="results/figures/fig01_generalized_architecture.png" alt="Generic four-block diagram: sensors, visual-inertial odometry, multi-sensor state estimation, navigation output" width="780">

A textbook-level functional view, not the product design. The VIO is built on an open-source base, and the state estimation builds on the employer's existing navigation system. [Architecture](docs/generalized_architecture.md) · [Attribution](ATTRIBUTION.md)

## Motion-estimation bias

<img src="results/figures/fig02_angular_motion_bias.png" alt="Turn-angle ratio 1.008 before and 0.999 after calibration-based compensation" width="520">

On a long validation drive, the VIO over-reported turn angles and under-reported translation. Inertial-side explanations were refuted. An independent measurement located the bias in the estimated angular motion, and a controlled experiment that changed only a calibration-based compensation brought the median turn-angle ratio from 1.008 to 0.999. This is one recording, and the remaining speed shortfall is unexplained. [Case study](docs/case_studies/visual_inertial_odometry.md)

## Drift at stops and low speed

<img src="results/figures/fig03_stationary_drift.png" alt="Stops over 0.5 m and whole-drive RMSE, baseline against after refinement, for two profiles" width="780">

A hovering UAV is never exactly still, so stops and low speed were treated as one problem. Across 35 stops in five drives, the worst stop drift fell from 3.38 to 0.56 m (ground vehicle) and from 18.63 to 0.44 m (UAV-like). Whole-drive error improved for the UAV-like profile (3.50 → 2.58 %) but **worsened** for the ground-vehicle profile (1.81 → 1.97 %). Three of four pre-registered robustness predictions failed, and hover itself was never recorded. [Case study](docs/case_studies/stationary_drift.md)

## Long stops in a sliding-window estimator

<img src="results/figures/fig04_sliding_window_long_stop.png" alt="Peak speed during the hardest stop for the baseline and four variants" width="720">

During a stop of about 216 s, the baseline's speed estimate reached 40.9 m/s. Three variants reduced the peak to 8–12 m/s and still failed the 0.5 m/s criterion. The fourth passed but was judged not robust for the target use and was not adopted. The primary test is a single stop. [Case study](docs/case_studies/sliding_window.md)

## Multi-sensor navigation under GNSS denial

The goal was ≤ 1.5 % of distance travelled on every development segment with one frozen configuration (figure at top).
- **Evaluation protocol.** It was fixed first, because information leakage had inflated early numbers.
- **Overfitting audit.** Perturbing every tuned constant by ×0.5 and ×2 moved no cell by more than 0.27 percentage points.
- **Candidate A.** It met all five segments but failed a component-verification audit, so it was not frozen.
- **Candidate B.** It is within the goal on three of five segments (D2 1.535 %, R1 1.646 %).

[Case study](docs/case_studies/sensor_fusion.md)

## Prior-map relocalisation

<img src="results/figures/fig06_prior_map_relocalization.png" alt="Denied RMSE without map, first study and frozen version on two segments" width="660">

Matching against a map from an earlier drive reduced denied error from 2.455 to 0.891 % (D3) and from 2.046 to 0.818 % (D4), mean of 7 cut times. The maps came from the same day and direction, so this is not an independent test. The line was deferred to stabilise the VIO first. [Case study](docs/case_studies/visual_mapping.md)

## Embedded deployment

<img src="results/figures/fig07_embedded_latency.png" alt="P95 and P99 latency for three runs under the 500 ms and 800 ms limits" width="600">

Unchanged, the full load dropped 5.9 % of frames, and P95 latency was 966 ms. A single dropped frame could cause a VIO divergence of tens of metres, so zero drops became a hard requirement. In three formal 330 s runs:
- no frame was dropped;
- P95 latency was 313–457 ms and P99 655–731 ms, measured from exposure to pose;
- the trajectory matched offline replay in 2852 of 2852 rows.

This is a file-replay harness on one segment, not live sensors, and not hard real-time. [Case study](docs/case_studies/embedded_deployment.md)

## Numerical reproducibility

<img src="results/figures/fig05_numerical_reproducibility.png" alt="Bit-identical repeat sets single-threaded, multithreaded before and after correction" width="660">

Multithreaded optimiser runs differed by up to hundreds of metres on hard segments, which made A/B tests meaningless. The cause was traced to floating-point reductions whose order depended on thread scheduling. After correction, 8 of 8 multithreaded repeat sets were bit-identical, and earlier single-threaded results were unchanged. [Case study](docs/case_studies/numerical_reproducibility.md)

## How results were evaluated
- **Data split.** Five development drives were used for all tuning. Held-back recordings were run only after a configuration was frozen.
- **Pre-registration.** Criteria were written down before each run, and later choices are labelled post-hoc.
- **Paired comparisons.** A/B tests used the same inputs.
- **Bit-identical off-switches.** Every experimental change had a switch that reproduces the baseline exactly when off.
- **Run provenance.** Every run was registered with its build and input identities.

[Evaluation methodology](docs/evaluation_methodology.md)

## Limitations
- **Reference.** It is GNSS-aided, not RTK or motion capture.
- **Data.** The development set is small and comes from one region.
- **Hover.** UAV hover was never recorded.
- **Post-hoc choices.** Some choices were made after seeing the data.
- **Open problems.**
  - The 1.5 % goal is not met on every segment.
  - Statistical consistency was not established.

[Full list](docs/limitations.md)

## Contribution and attribution
- **My focus:** research direction, system design, engineering problem formulation, experimental methodology, technical decision-making, debugging, performance evaluation and implementation validation.
- **Not from scratch:** the work builds on existing navigation systems, team-developed components and third-party software.
- **AI assistance:** AI-assisted development tools supported implementation, experimentation and documentation.

[ATTRIBUTION.md](ATTRIBUTION.md)

## Copyright and Usage Notice
- This repository exists only to present engineering experience, research results and technical capability.
- **No general open-source licence is granted.** No licence file is included, and none should be assumed.
- Intellectual property in each item remains with its respective rights holder. Work done in the course of employment belongs to the employer.
- Third-party content remains under its original licence terms.
- The author must not be described as the sole rights holder of all the research results and technologies described here.
