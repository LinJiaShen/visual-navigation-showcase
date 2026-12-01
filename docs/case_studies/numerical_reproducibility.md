# Making multithreaded optimisation reproducible

**In one line:** Multithreaded optimisation went from 0 of 15 to 8 of 8 bit-identical repeat sets.

## Engineering problem
- **Symptom.** The VIO's non-linear optimiser was bit-identical when single-threaded, but multithreaded runs gave a different trajectory every time.
- **Size.** Differences were millimetres on easy segments and **tens to hundreds of metres** on hard ones.
- **Impact.** A/B comparisons on hard segments meant nothing while this persisted.

## My contribution
- Rejected "the library just does that" as an explanation, and required the cause to be found and fixed.
- Reviewed and accepted the result.

## Evaluation method
- **Repeat sets.** Repeated runs at different thread counts, compared by file hash, on two platforms.
- **Tracing.** A trace of solver internals located the first divergence.
- **Cause.** Parallel floating-point reductions whose summation order depended on thread scheduling. Floating-point addition is not associative.

## Results
<img src="../../results/figures/fig05_numerical_reproducibility.png" alt="Bit-identical repeat sets: 5/5 single-threaded, 0/15 multithreaded before correction, 8/8 after" width="660">

| | Bit-identical repeat sets |
|---|---|
| Single-threaded | 5 / 5 |
| Multithreaded, before correction | **0 / 15** |
| Multithreaded, after correction | **8 / 8** |

- Corrected single-threaded output was bit-identical to the earlier single-threaded output, so earlier results stayed valid.
- No speed-up was observed in this test.

## Limitations
- Verified on one PC platform and two segments.
- Different platforms are not bit-identical to each other.
