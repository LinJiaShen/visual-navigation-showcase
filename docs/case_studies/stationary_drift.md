# Drift at stops, low speed and hover

**In one line:** Investigated stationary position drift and improved motion-state estimation through additional visual constraints and sensor-fusion refinements.

## Engineering problem
- **Why stops are hard.** When a car stops or a UAV hovers, the camera sees little parallax, and monocular VIO loses its motion information.
- **Example.** On one validation drive the VIO reported **12.5 m/s** while the vehicle was stopped, then jumped **46.6 m** in one second.
- **Requirement.** The target platform is a UAV, and a hovering UAV is never exactly still. The problem was therefore defined as low speed *and* stops, not only full stops.

## My contribution
- Set the requirement that hovering is not standing still, which redirected the work away from treating stops as a special case.
- Decided that vehicle-specific constraints belong only to the ground-vehicle tests. This defines the UAV-like profile.
- Reviewed the results and decided adoption, including accepting stops with a blocked view as a design limit.

## Evaluation method
- **Data.** Five development drives with 35 scored stops.
- **Setup.** GNSS was cut, and the full navigation chain ran in two profiles: ground vehicle, and UAV-like without vehicle-specific constraints.
- **Metrics.** Stop drift, scored against the reference displacement, and whole-drive GNSS-denied RMSE / path length.
- **Pre-registration.** Criteria were written down before each run. Held-back recordings were run once, after the configuration was frozen.

## Results
<img src="../../results/figures/fig03_stationary_drift.png" alt="Stops over 0.5 m fall from 3 to 1 and 7 to 0; whole-drive RMSE worsens for the ground-vehicle profile" width="780">

| | Ground vehicle | UAV-like |
|---|---|---|
| Stops with > 0.5 m drift (of 35) | 3 → **1** | 7 → **0** |
| Worst stop drift | 3.38 → **0.56 m** | 18.63 → **0.44 m** |
| Mean RMSE / path, 5 drives | 1.81 → **1.97 %** (worse) | 3.50 → **2.58 %** |

- **Ground-vehicle residual.** The remaining 0.56 m stop is one where a vehicle ahead blocked the view.
- **Held-back recordings.** These showed no regression (stops ≤ 0.13 m), but they contain too few hard stops to confirm the gain.
- **Robustness.** In a robustness study, three of four pre-registered predictions **failed**.
- **Early failure.** The first version of the approach made median stop drift worse, until its uncertainty model was corrected.

## Limitations
- UAV hover was never recorded, so hover performance is unverified.
- Exclusion rules were set after seeing three of the five drives.
- Whole-drive accuracy did not improve in every profile.
