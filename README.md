<p align="center">
  <img src="branding/canto_banner.gif" width="768"
       alt="Tercet, a small orange gecko, hangs the letters C, A, N, T, O on a wire in the dark">
</p>

# Canto: code and result tables for "Generalizing graph neural network tracking to displaced particles"

Graph neural network (GNN) trackers learn what a track looks like from simulated Standard Model events, in which
almost every track starts at the collision point, and they can miss the displaced tracks of long-lived particles.
In a uniform magnetic field a displaced track has the same shape as a prompt track and differs in where it starts.
Canto is a GNN tracker that recognizes a track by its shape: it is trained on Standard Model top-quark pair
(ttbar) events only and tested on a public benchmark of heavy neutral lepton (HNL) decays.

This repository holds code, configurations, the event lists of the splits and result tables of the analysis
reported in the paper "Generalizing graph neural network tracking to displaced particles" (J. Zhang and
A. Frankenthal). The analysis was run on the HPC3 cluster of the Research Cyberinfrastructure Center at the
University of California, Irvine (UCI). The repository is at
https://github.com/powerofjinbo/GNN-for-displaced-track and was previously named CANTO.

## Results

All numbers are for the HNL test sets (6999 events). The measure is the efficiency for the 5013 displaced
muons, the muons from an HNL decay with |d0| >= 10 mm or decay radius r_v >= 100 mm. Every number is the mean
of three trainings with different seeds; the uncertainty combines an event bootstrap with the spread of the seeds.
Differences are in percentage points.

| Result of Canto | Value | Baseline |
|---|---|---|
| Efficiency of Canto (ttbar) | 98.82 ± 0.14 % | standard tracker, acorn (ttbar) with CC: 89.74 ± 0.40 % |
| Lead over the tracker trained on the signal | 4.96 ± 0.33 points | acorn (HNL) with CC: 93.86 ± 0.34 % |
| Lead over the same tracker with the builder of Canto | 1.30 ± 0.23 points | acorn (HNL) with LM: 97.53 ± 0.24 % |
| Gain of Canto from training on the signal | 0.36 ± 0.14 points | Canto (HNL), 99.18 ± 0.12 %, against Canto (ttbar) |

The fake rate of Canto (ttbar) is 1.00 ± 0.02 %, against 2.97 ± 0.05 % for the standard tracker.

Here acorn is the Exa.TrkX pipeline in its acorn implementation, trained on the ttbar sample or on the two primary
HNL samples (those that record the parent of each particle). CC is the connected-components track builder, and LM is the builder of Canto (a mutex watershed with
same-layer repulsion, followed by learned merging of track fragments). The standard tracker is acorn (ttbar) with
CC.

Every tracker is taken at a working point chosen on the HNL validation events with a fake rate of at most
FR* = 3.09 %. For CC this is the most efficient cut on the edge score within the limit, as in Table IV of the paper.
With the cut rule fixed in advance in `docs/preregistration.md` (the cut whose fake rate is the largest within the
limit; Appendix B and Table V of the paper), acorn (ttbar) with CC reaches 89.75 ± 0.39 % at a fake rate of
3.02 ± 0.05 %, and acorn (HNL) with CC reaches 91.66 ± 1.52 %, so that Canto leads it by 7.16 ± 1.52 points.

The benchmark has no pileup, a fast detector simulation and a uniform magnetic field. It holds 620 HNL muons
with |d0| >= 100 mm in the test sets, and for these the lead of Canto over acorn (HNL) with LM is not established.

## Layout

| Path | Content |
|---|---|
| `src/hnl/` | The Python package `hnl` (see below) |
| `configs/baseline/` | acorn configurations of the graph (metric learning) and of the edge classifier |
| `configs/stage1/` | Configurations of the edge classifiers trained for this work; `triplet_symregion_trunc.yaml` is the Canto classifier |
| `splits/` | Event identifiers of every split; `ttbar_*`, `hnl10_100_*`, `hnl15_200_*` and `hnl15_100_external` are the splits of the paper, and the other lists are not used in it |
| `patches/acorn/` | Seven patches to acorn at its pinned commit, applied at install time; `patches/acts_v15/` holds two patches to ACTS that the results of the paper do not need |
| `env/` | Scripts that build and activate the environment, and its lock file |
| `slurm/hpc3/`, `scripts/hpc3/` | Part of the job chain used on the cluster |
| `scripts/diagnostics/` | Three checks of the samples (truth, overlap between samples) |
| `analysis/paper1/` | Validation read-outs behind Fig. 3(a) |
| `tests/` | Unit tests |
| `docs/` | The metric definitions (`definitions.md`), the rules fixed in advance (`preregistration.md`) and the list of dropped events |
| `results/` | Result tables of the analysis; `results/README.md` names the files behind Tables I to V and Figs. 2, 3 and 5 and behind other numbers of the text, and lists the numbers that have no file |
| `figures/paper1/` | The five figures of the paper as PNG files |

Inside `src/hnl/`:

- `data/` reads the samples and writes the splits; `truth/` fits helices to the true hits and computes d0 and r_v.
- `graphs/learned_triplet_filter.py` adds the triplet legs to the acorn graph.
- `models/triplet_gnn.py` is the edge classifier with triplet messages, and `models/augment.py` the inner-hit
  truncation used in its training.
- `trackbuild/mutex_ws.py` and `trackbuild/learned_merge.py` are the two stages of LM; `trackbuild/acorn_walk.py`
  is the CC+walk builder of acorn on our graphs.
- `train/` runs the acorn stages; `eval/` holds the matching, the bootstrap (`eval/bootstrap.py`), the working
  points, the truncation experiment and the read-outs, with the comparisons fixed in advance in `eval/claims.py`.
- `plots/` holds helpers for validation and comparison plots. The scripts that draw the five figures of the paper
  are not in this snapshot.
- Not every module is used by the paper, and some modules need files that are not in this snapshot.

Names in the code and in the tables differ from those of the paper: Canto appears as `Canto-L` or `new`
(pipeline `l1tl`), acorn (ttbar) as arm (i), acorn (HNL) as arm (ii) or `ref`, CC+walk as `acwalk`, and LM as
`mwslmerge`.

## About this snapshot

This snapshot was prepared for release with the paper. It holds code of the analysis, the rules fixed in advance and
the result tables behind the paper. In preparing it, cluster paths were partly replaced by placeholders, comments were edited,
and modules, checks and job scripts that the paper does not use were left out. The code was not run end to end in
this form, and the tables under `results/` were produced before these edits. Only the unit tests under `tests/` were
run on the code in this form (see Installation). Tables behind the final version of the paper were added to
`results/` afterwards; `results/README.md` names them.

Some code that produced tables of the paper is also absent. The chain definitions in `scripts/hpc3/` call the modules
`hnl.eval.acorn_long_lm` (behind `results/acorn_long_60ep_lm_val.*`) and `hnl.eval.probe_dense_report` (behind
`results/probe_dense_v1.csv`), which are not in this snapshot, and the scripts that draw the figures are not here
either.

## Installation

The environment of the analysis was built on HPC3 with an earlier form of `env/make_env.sh`, and `env/lock.txt`
records it: Python 3.12, PyTorch 2.11.0 with CUDA 12.6, PyTorch Geometric 2.7.0, Lightning 2.6.1, acorn at commit
`99d15341` with the patches of `patches/acorn/`, and FRNN at a pinned commit. The build needs Linux, GCC 9 to 13
and an NVIDIA GPU. The script here differs from the one that was run: site paths were replaced, and the pip
constraints are now read from `env/lock.txt` by default (or from the file named by `HNL_PIP_CONSTRAINTS`), where the
script that was run read a pip freeze that is not in this snapshot. In this form the script has not been run.

```bash
export HNL_ROOT=/path/to/work       # environment, caches and logs; must not lie under the home directory
export HNL_DATA=/path/to/data       # samples and outputs
bash env/make_env.sh --stage deps            # needs internet access, no GPU
bash env/make_env.sh --stage build,smoke     # on a GPU node
source env/activate.sh
python -m pytest tests -k "not gpu"
```

Notes:

- The default locations in `env/env.sh` and `src/hnl/paths.py` are those used on the cluster; set `HNL_ROOT` and
  `HNL_DATA` to your own. The job scripts of `slurm/hpc3/` expect this repository at `$HNL_ROOT/hnl-displaced`.
  They and the scripts of `scripts/hpc3/` also contain fixed cluster paths (the log directory in the `#SBATCH -o`
  lines, a `cd` in `progress.sbatch`, a path to figure code in `install_tex.sbatch`) and a Slurm account name,
  which these two variables do not change. A few constants in the code are placeholders (`/path/to/...`,
  `PARTITION`, `EXCLUDED_NODES`) that must be set before the code that uses them can run.
- The chain definitions `scripts/hpc3/defs_*.sh` submit job scripts under `slurm/stage1/`, `slurm/feedback/`,
  `slurm/paper1/` and `slurm/diagnostics/`, `slurm/run_py.sbatch` and `analysis/paper1/model_table.py`. None of
  these is in this snapshot, so the job chain cannot be started from it.
- The comments of `env/make_env.sh` name two job scripts that are not in this snapshot; start the stages directly
  as above. The `smoke` stage reads one unpacked HNL event under `$HNL_DATA/unpacked` and writes `env/lock.txt` anew.
- The `From:` line of each file in `patches/acorn/` was replaced for this release, so the SHA-256 sums in
  `patches/acorn/SHA256SUMS` differ from those listed in `env/lock.txt`; the other lines of the patches are those
  that were applied.
- These steps have not been tried from this snapshot, on HPC3 or on another system.
- Tests marked `data` need the unpacked samples and are skipped without them. The tests of `tests/` were run for this
  snapshot on a CPU node of HPC3, from the root of the snapshot, in the environment of the analysis (activated with
  the `env/activate.sh` of the working copy of the analysis, not with the one here) and with `HNL_ROOT` and
  `HNL_DATA` at their cluster defaults. The command was

  ```bash
  PYTHONPATH=$PWD/src PYTHONPYCACHEPREFIX=<directory outside the snapshot> \
      python -m pytest -q $PWD/tests -k "not gpu" -p no:cacheprovider --basetemp=<directory outside the snapshot>
  ```

  457 tests passed, 8 were skipped, 6 failed and 18 were deselected by `-k "not gpu"`. Two of the failures read a
  table under `$HNL_RESULTS` that is neither there nor in this snapshot, one expects three acorn arms where
  `env/env.sh` sets two, and three come from tests that are out of step with the code or with the headers of the
  split lists.

The samples are public ("Large Radius Tracking Events in pp collisions with a Generic detector",
doi:10.5281/zenodo.6812533) and are not included; `NOTICE` gives the full reference.

## Rules fixed in advance and their outcome

`docs/definitions.md` holds the metric definitions. `docs/preregistration.md` holds the bins, the rules for the
working points, the statistics and the three comparisons of Canto with the acorn models under CC; its header states
that it was committed on 3 October 2026, before the first evaluation on a test split. In these two documents "the
paper" means the publication of the acorn pipeline on these samples, not the Canto paper. The preregistration cites
the definitions at a development commit (`89eb354`), and both files name documents such as `DECISIONS.md`,
`RESULTS.md` and `docs/paper_facts.md`. Neither the development history nor these documents are part of this
repository, and `docs/definitions.md` has not been compared with that commit for this release.

`results/claims_test_v1.json` is the outcome file of the three comparisons on the test sets (`primary`, `S1` and
`S1b`), written by `python -m hnl.eval.claims`, with the acorn models at the cut rule (Appendix B and Table V of the
paper). It records each difference with its bootstrap and seed terms, and whether each requirement is met.
`results/claims_test_bestcut_v1.json` holds the same three comparisons with both acorn models at their most
efficient cuts within FR*, the working points of Table IV. It was produced later from stored outputs and is not the
outcome file of the preregistration. The requirements of the three comparisons are met in both files.

The reported analysis and the preregistration differ in these points:

- The preregistration lists three acorn arms and takes the reference baseline from among them. Arm (iii), trained
  on ttbar and HNL events together, is not part of the reported analysis, and the tables here hold arms (i) and
  (ii) only.
- The comparisons fixed in advance name CC only. The rows of the tables with CC+walk or LM as the builder of the
  acorn models are not among them, and `results/strong_baselines_v3.csv` marks the working points that were
  evaluated after the freeze on the stored test scores ("post-freeze").
- Section 4 of the preregistration fixes the cut of CC for each training as the cut whose fake rate is the largest
  within FR* (the cut rule). The CC rows of the main tables of the paper (Tables II to IV) and the CC curve of
  Fig. 5 take the most efficient cut within FR* instead (rows `acorn (ttbar) CC*` and `acorn (HNL) CC*` of
  `results/bootstrap_v1.csv`). For three of the six trainings this cut was applied to the stored test scores after
  the first use of the test sets (marked "post-freeze" in that file). The results at the cut rule are in
  Appendix B and Table V of the paper, in the rows `acorn (ttbar) CC` and `acorn (HNL) CC` of
  `results/bootstrap_v1.csv` and in `results/claims_test_v1.json`.
- Section 4 also defines for each acorn model the cut s* at which it finds the most targets, and Section 6c keeps
  arm (i) at that cut. In `results/claims_test_v1.json` the reference of the primary comparison and arm (i) of the
  third comparison are at the cut rule (the cuts of each training are in its `result.models` block, s* in
  `results/working_points_v1.json`), as Appendix B of the paper states.
- Fig. 5 of the paper is drawn in four bins per panel, with a last bin from 100 mm on
  (`results/fig5_rebin_v4_ccwalk.csv`, binnings `rv_4` and `d0_4`, six trackers; `results/fig5_rebin_v2.csv` holds
  the four trackers with LM only). These bins are coarser than those of Section 2 of the
  preregistration. `results/test_binned_v1.csv` holds the bins of Section 2, and `results/fig5_rebin_v1.csv` holds
  an intermediate choice with a last bin from 200 mm on, which the paper does not use.
- Section 7 of the preregistration states that every final model is evaluated on each test set once. This snapshot
  does not document the uses of the test sets.

## What is not in this snapshot

Model checkpoints, simulated events, the log of the job chain and other provenance files are not included, and the
job chain used on the cluster is included only in part. The tables in `results/` therefore cannot be regenerated
from this repository alone. Files in `results/`, files in `docs/` and comments in the code may name files that are
absent. Some numbers of the paper have no table here; `results/README.md` lists them.

## Licence

The code is under the MIT License (see `LICENSE`). Third-party material, among it the acorn patches under the
Apache License 2.0, is listed in `NOTICE`.

The mascot in the banner is Tercet, a small gecko; it is drawn in code in `branding/`.
