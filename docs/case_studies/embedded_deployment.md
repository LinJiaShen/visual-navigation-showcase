# All components at once on an embedded board

**In one line:** All navigation components and recording ran concurrently on one embedded Linux board with zero dropped frames, and the output matched offline replay bit for bit (replay harness).

## Engineering problem
Could one embedded Linux board, with no hardware change, run every navigation component and data recording at the same time within a latency budget?
- **VIO alone:** P95 latency 156–165 ms (from frame arrival) and 0.12–0.15 % dropped frames.
- **Full load, unchanged:** **5.9 %** dropped frames and P95 **966 ms**. The queue fell into a backlog it never recovered from.

## My contribution
- Set the goal of running every component together on the existing hardware.
- Reviewed and accepted the results.

A single dropped frame was shown to cause a VIO divergence of tens of metres. Zero drops therefore became a hard requirement.

## Evaluation method
- **End-to-end latency.** From camera exposure timestamp to pose output, including a measured 19 ms from exposure to frame arrival. The VIO-alone figure above is measured from frame arrival.
- **Drop.** A frame discarded because of a queue limit, as a share of frames offered to the VIO.
- **Scope.** One 330 s segment, replayed from recorded files on one board. Live sensors were not used. Interface latencies a replay cannot see were not measured.
- **Accuracy guard.**
  - Every frame-rate reduction was A/B tested against pre-registered accuracy criteria, and all failed.
  - Code changes had to give bit-identical output.
- **Contention test.** A control with artificial memory load raised VIO solve time by 22 % with one load process and by 56 % with three.

## Results
<img src="../../results/figures/fig07_embedded_latency.png" alt="P95 latency 313 to 457 ms and P99 655 to 731 ms across three runs, under the 500 and 800 ms limits" width="600">

| | run 1 | run 2 | run 3 | limit |
|---|---|---|---|---|
| Dropped frames | 0 | 0 | 0 | 0 |
| Latency P95 | 332 ms | 313 ms | 457 ms | ≤ 500 |
| Latency P99 | 658 ms | 655 ms | 731 ms | ≤ 800 |

- **Bit-identical output.** The trajectory matched offline replay exactly: 2852 of 2852 rows.
- **Output-neutral speed-up.** Two code changes cut the wall-clock time of a full-length offline replay by 6.7 % (1351 → 1260 s). Output was bit-identical on five drives.
- **Thermals.** No thermal throttling.

## Limitations
- One segment. The formal runs were not blind, because exploration runs with the same configuration came first.
- Replay harness, not live sensors. The system is not hard real-time.
- P99 has the thinnest margin.
