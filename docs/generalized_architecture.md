# Generic architecture

![Generic architecture](../results/figures/fig01_generalized_architecture.png)

This page describes functional modules at textbook level only. It does not describe the product's structure, measurement paths, interfaces or parameters.

| Module | Function | Origin |
|---|---|---|
| Sensors | Camera, inertial and satellite-positioning inputs | Employer's hardware |
| Visual-inertial odometry | Estimates motion from camera and inertial data | Open-source VIO base (VINS-Mono lineage) with experimental changes |
| Multi-sensor state estimation | Combines the available sources into one navigation solution | Employer's existing navigation firmware, with experimental extensions |
| Navigation output | Position, velocity and attitude | — |
| Evaluation and latency harness | Offline replay, GNSS-denied scoring, embedded latency measurement | Project tooling |

The public theory behind these modules is standard: Kalman filtering, bundle adjustment, IMU preintegration and sliding-window marginalisation. How the product applies or modifies that theory is not described here.
