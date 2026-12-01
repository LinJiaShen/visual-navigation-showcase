# Known limitations

## Evaluation
- **Reference.** The reference is GNSS-aided, not an independent ground truth.
- **Data.** The development data is a small set of drives from one region, and the held-back recordings are few.
- **Post-hoc choices.** Some choices and exclusion rules were made after seeing development results. The case studies say where.
- **Evaluation set.** One development drive was removed from the goal set because of a suspected data problem. This changed the evaluation set, not the method.

## Results
- **Accuracy goal.** The ≤ 1.5 % goal is not met on every segment by the latest candidate, and the acceptance drive has not been run.
- **Consistency.** Statistical consistency was not established under the evaluated experimental conditions.

## Untested conditions
- **UAV flight and hover.** These were never recorded. Only a ground vehicle and a UAV-like software profile were evaluated.
- **Map relocalisation conditions.** Other times of day, lighting and driving direction were not tested.
- **Live sensors.** All embedded timing comes from a file-replay harness.
