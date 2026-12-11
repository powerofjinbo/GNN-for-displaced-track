# Dense truncation probe: depths m = 0-4 (val; `python -m hnl.eval.probe_dense_report`)

- Jobs: slurm/stage1/probe_dense.sbatch (hnl.eval.probe_outer, modes inner and outer, depths 0, 1, 2, 3, 4); per-edge outputs in `<hpc3_v1>/runs/feedback_v1/probe_dense_v1/<model>/edges.parquet`, or in the jobs a model was split into (one mode per job, <model>_inner and <model>_outer). No (mode, depth) taken from probe_outer_v1. The first author asked on 2026-11-06 for more depths than m = 0, 2, 4 in Fig. 3(b),(c) of paper 1.
- Particles, events and edits as results/probe_outer_v3 (300 HNL val events, prompt particles with truth |d0| < 1 mm, >= 8 hits, pT >= 2 GeV, at most 5 per event; particles per job: [1145]). Edge TPR at the score cut 0.35 of the chain-true edges whose two hits survive at every depth (largest depth 4: the same edges at every depth); dT_mK = TPR(m=K) - TPR(m=0) in points; +- = event-bootstrap sd (B = 2000, seed 20261005, the resamples of probe_outer_v3).
- Reproduction: depths 0, 2, 4 equal probe_outer_v1 (same measured edges; max abs TPR difference 0.0e+00 over 8 model-mode pairs) and results/probe_outer_v3.csv.

| model | mode | edges | dT m=1 | dT m=2 | dT m=3 | dT m=4 [points] |
|---|---|---|---|---|---|---|
| acorn (ttbar) s0 | inner | 8261 | -1.36 +- 0.17 | -4.65 +- 0.35 | -7.41 +- 0.43 | -8.82 +- 0.50 |
| acorn (ttbar) s0 | outer | 8267 | +0.01 +- 0.01 | +0.00 +- 0.02 | -0.02 +- 0.02 | -0.07 +- 0.03 |
| acorn (ttbar) s1 | inner | 8261 | -1.04 +- 0.15 | -3.98 +- 0.28 | -6.60 +- 0.39 | -8.03 +- 0.45 |
| acorn (ttbar) s1 | outer | 8267 | +0.00 +- 0.00 | -0.01 +- 0.01 | -0.04 +- 0.02 | -0.11 +- 0.04 |
| acorn (ttbar) s2 | inner | 8261 | -1.54 +- 0.18 | -4.10 +- 0.30 | -6.11 +- 0.39 | -7.25 +- 0.46 |
| acorn (ttbar) s2 | outer | 8267 | +0.00 +- 0.00 | -0.02 +- 0.02 | -0.07 +- 0.04 | -0.10 +- 0.05 |
| acorn (HNL) s0 | inner | 8261 | -0.04 +- 0.02 | -0.10 +- 0.04 | -0.17 +- 0.06 | -0.29 +- 0.07 |
| acorn (HNL) s0 | outer | 8267 | +0.00 +- 0.00 | +0.00 +- 0.00 | -0.05 +- 0.03 | -0.10 +- 0.04 |
| acorn (HNL) s1 | inner | 8261 | +0.00 +- 0.00 | +0.00 +- 0.00 | -0.04 +- 0.03 | -0.05 +- 0.04 |
| acorn (HNL) s1 | outer | 8267 | +0.00 +- 0.00 | -0.02 +- 0.02 | -0.04 +- 0.03 | -0.10 +- 0.04 |
| acorn (HNL) s2 | inner | 8261 | -0.04 +- 0.03 | -0.04 +- 0.03 | -0.04 +- 0.04 | -0.11 +- 0.05 |
| acorn (HNL) s2 | outer | 8267 | +0.00 +- 0.00 | +0.00 +- 0.02 | -0.04 +- 0.02 | -0.08 +- 0.03 |
| acorn (ttbar), mean of seeds 0-2 | inner | 8261 | -1.31 +- 0.14 (seed sd 0.25) | -4.24 +- 0.28 (seed sd 0.35) | -6.71 +- 0.38 (seed sd 0.65) | -8.03 +- 0.45 (seed sd 0.79) |
| acorn (ttbar), mean of seeds 0-2 | outer | 8267 | +0.00 +- 0.00 (seed sd 0.01) | -0.01 +- 0.01 (seed sd 0.01) | -0.04 +- 0.02 (seed sd 0.03) | -0.09 +- 0.03 (seed sd 0.02) |
| acorn (HNL), mean of seeds 0-2 | inner | 8261 | -0.02 +- 0.01 (seed sd 0.02) | -0.04 +- 0.02 (seed sd 0.05) | -0.08 +- 0.03 (seed sd 0.08) | -0.15 +- 0.04 (seed sd 0.13) |
| acorn (HNL), mean of seeds 0-2 | outer | 8267 | +0.00 +- 0.00 (seed sd 0.00) | -0.01 +- 0.01 (seed sd 0.01) | -0.04 +- 0.02 (seed sd 0.01) | -0.09 +- 0.03 (seed sd 0.01) |

