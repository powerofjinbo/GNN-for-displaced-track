# Result tables

These are result tables of the analysis reported in the paper, which was run on the UCI HPC3 cluster. Each file is
a copy of an output of that analysis. The files listed under "Files added for the final version of the paper" differ
from the outputs in two respects: absolute cluster paths inside them were replaced by the placeholders `<hpc3_v1>`
(the output directory of the analysis) and `<work>` (a work directory of the paper), and `model_table_v1_excerpt.md`
and `hit_labels_val_v1.txt` are excerpts whose lines are unchanged. All other files are unedited copies.

## The two cuts of CC

The acorn models with CC appear at two cuts on the edge score. The main text of the paper (Tables II to IV, Figs. 3(a)
and 5) takes for each training the most efficient cut within the fake-rate limit FR*. Appendix B and Table V take the
cut rule fixed in advance (`../docs/preregistration.md`), the cut whose fake rate is the largest within FR*.

- In `bootstrap_v1.csv` the rows `acorn (ttbar) CC*` and `acorn (HNL) CC*` are at the most efficient cut, and the rows
  `acorn (ttbar) CC` and `acorn (HNL) CC` at the cut rule.
- A file with `bestcut` in its name is at the most efficient cuts. Where a file of the same name without `bestcut`
  exists, it is at the cut rule: `claims_test_v1.json`, `working_points_v1.json`, `paper1_headroom_val_v1_*.csv` and
  `figures/fig03_bars.csv`. The `val_bestcut_v1` files have no such counterpart and hold both cuts.
- Labels inside the files call the cut rule "preregistered cut" or "prereg. cut rule" and the most efficient cut
  "best cut <= FR*" or "val-best cut". For acorn (ttbar) some files label the cut-rule row "preregistered cut
  (= best cut)"; `val_bestcut_v1.md` lists the two cuts as the separate rows `i_s4` (cut rule) and `i_best`.

`claims_test_v1.json` is the outcome file of the comparisons fixed in advance and holds the outcome at the cut rule.
`claims_test_bestcut_v1.json` and the series of acorn (ttbar) with CC in `fig5_rebin_v4_ccwalk.csv` were produced
after the first use of the test sets, from stored outputs; for three of the six trainings of the acorn models the
most efficient cut was applied to the stored test scores (marked "post-freeze" in the column `working_points` of
`bootstrap_v1.csv`).

## Tables and figures

| Table or figure of the paper | Files |
|---|---|
| Table I (events in each split) | no file here; the numbers are the lengths of the lists in `../splits/` |
| Table II (loss budget of the acorn models with CC, HNL validation events) | `paper1_headroom_val_bestcut_v1_losses.csv`, rows with arm `i` and `ii`, population `primary`, variable `all`: columns `ceiling`, `connected` and `actual` for the three efficiencies and `loss_graph_conn`, `loss_classifier_conn` and `loss_trackbuilding_conn` for the three losses; the cuts are `cuts_at_FR_star` in `working_points_bestcut_v1.json`. The uncertainties of the graph ceilings quoted in the text are in `ceiling_table2_v1.md` |
| Table III (the effect of each change of Canto, HNL validation events) | rows 1 to 4 (acorn graph, CC) in `ablation_inputs_truncation_hpc3_cc_v1.csv`, with the run directories in `ablation_inputs_truncation_hpc3_cc_v1_meta.json`; rows 5 to 7 (LM) in `strong_baselines_v3_differences.csv` and `bootstrap_v1.csv`. `val_bestcut_v1.md` holds the rows and the paired differences quoted in Sec. IV D, with the same content as tables in `val_bestcut_v1_rows.csv`, `val_bestcut_v1_differences.csv` and `val_bestcut_v1_entries.csv` |
| Table IV (HNL test sets) | `bootstrap_v1.csv` (scope `test`; the CC rows are `acorn (ttbar) CC*` and `acorn (HNL) CC*`), `strong_baselines_v3_differences.csv` and `bootstrap_ts_test_3seed_v1.csv`, with `training_sample_paired_test_3seed_v1.csv` for the comparisons between training samples. The leads of Canto over the two CC rows are `result.S1.vs_arm_i` and `result.primary.difference` of `claims_test_bestcut_v1.json` |
| Table V (the two acorn models with CC at the cut rule, HNL test sets; Appendix B) | `bootstrap_v1.csv` (scope `test`, rows `acorn (ttbar) CC` and `acorn (HNL) CC`); the leads are `result.S1.vs_arm_i` and `result.primary.difference` of `claims_test_v1.json`, the outcome file of the comparisons fixed in advance (`../docs/preregistration.md`) |
| Fig. 1 (event displays) | no file here |
| Fig. 2 (displacement of the tracks) | the drawn points in `figures/fig02_d0_labeled.csv`; the histograms in `sample_truth_v1_hist.csv`, the counts and the quoted fractions in `sample_truth_v1.md`. The two HNL series are counted over all events of the two primary HNL samples (column `n_total`), and the series `w_muons_hnl` is in the file but not drawn |
| Fig. 3 (losses of the standard tracker, truncation experiment) | the drawn points in `figures/fig03_bars_bestcut.csv`, with the key names Graph builder, Edge classifier and Track builder; panel (a) is read from `paper1_headroom_val_bestcut_v1_losses_per_seed.csv` (arm `i`, population `hnl_targets`, variable `d0`) and panels (b) and (c) from `probe_dense_v1.csv`. `probe_dense_v1.md` and `probe_dense_v1_meta.json` give the particle selection, the number of events and particles and the score cut of the experiment. `figures/fig03_bars.csv` and `paper1_headroom_val_v1_losses.csv` hold panel (a) at the cut rule, which the paper does not show |
| Fig. 4 (diagram of the pipeline) | no file here |
| Fig. 5 (efficiency in the HNL test sets, six trackers) | the drawn points in `figures/fig05_rv_d0_ge100_base6.csv`, read from `fig5_rebin_v4_ccwalk.csv` (four bins per panel, binnings `rv_4` and `d0_4`; the binning `d0_5b` in that file is not drawn). The series of acorn (ttbar) with CC is at the most efficient cut, and `fig5_rebin_v4_ccwalk_provenance.json` records its cuts and inputs. `fig5_rebin_v2.csv` and `figures/fig05_rv_d0_ge100_lines.csv` hold the four trackers with LM only, with their paired differences in `fig5_rebin_v2_differences.csv`. The efficiencies of three trackers with LM in the finer bins of `../docs/preregistration.md` are in `test_binned_v1.md` and `figures/fig08_test_rv_pts.csv`. `fig5_rebin_v1.csv`, `fig5_rebin_v1_differences.csv` and `figures/fig05_rv_d0_rebinned.csv` hold five bins per panel and are not used in the paper |

## Other numbers of the text

The abstract of the paper quotes no number. Other numbers of the text are read from these files:

- `working_points_v1.json`: the fake-rate limit FR* and the cut that defines it.
- `bootstrap_v1.csv`: the efficiencies 98.8 % and 89.7 % of Secs. I, V and VI (scope `test`, rows `Canto-L` and
  `acorn (ttbar) CC*`).
- `val_bestcut_v1.md`: the efficiency of the standard tracker in the HNL validation events (Sec. III) and the
  validation efficiencies at the two cuts (Appendix B).
- `paper1_headroom_val_bestcut_v1_losses.csv`: the efficiency of the standard tracker and the CC ceiling in bins of
  |d0| (Sec. III; arm `i`, population `hnl_targets`, variable `d0`).
- `ceiling_table2_v1.md`: the graph ceilings of acorn and of Canto (Secs. III A, IV A and V C).
- `model_table_v1_excerpt.md`: the number of parameters of the two classifiers (Sec. IV B) and the edges per ttbar
  validation event of each training (Sec. IV A).
- `training_sample_paired_test_3seed_v1.csv`: the effect of training on the signal (Sec. V C).
- `strong_baselines_v3_test_per_set.csv` and `sample_truth_v1.md`: the number of displaced muons in each test set.
- `acorn_long_60ep_lm_val.md`, with the cuts and efficiencies of the single trainings in `acorn_long_60ep_val.csv`:
  the check of 30 against 60 training epochs (Appendix C; at the cut rule in Appendix B). The paper has no table
  of this check.
- `claims_test_v1.json`: the leads at the cut rule, the ratio of lost displaced daughters (`result.primary.ineff_ratio`)
  and the lead with the threshold of the builder chosen on ttbar validation events
  (`result.S1b.llp_blind_vs_arm_i`), all in Appendix B.
- `hit_labels_val_v1.txt`: the hit labels of Appendix A (see below).

## Numbers of the paper without a table here

- "18% more edges in ttbar validation events" (Sec. IV A): no file prints this ratio. `model_table_v1_excerpt.md`
  holds the edges per event of each training, from which it follows.
- "more than 95% of tracks matched to displaced HNL muons" have five hits (Sec. II D): no file.
- The checks of the rule that selects the HNL daughters in the external sample (Sec. II B: correct "in more than
  99% of events" of the primary HNL samples, a pair "found more than 99% of the time"): no file.
- Appendix A (hit labels): no result table. `hit_labels_val_v1.txt` is an excerpt of a printed read-out of stored
  tables, not an analysis table. It gives the share of two-hit modules with exchanged labels (in total and per
  detector region), the share of first hits with an exchanged label, and the change of the efficiency with CC when
  the labels are repaired, for each training and for two repair methods. The paper summarizes these changes in words.
- Figs. 1 and 4 have no file, as stated above.

## Files added for the final version of the paper

`paper1_headroom_val_bestcut_v1_losses.csv`, `paper1_headroom_val_bestcut_v1_losses_per_seed.csv`,
`paper1_headroom_val_bestcut_v1_pairs_per_seed.csv`, `working_points_bestcut_v1.json`,
`ablation_inputs_truncation_hpc3_cc_v1.csv`, `ablation_inputs_truncation_hpc3_cc_v1_meta.json`,
`claims_test_bestcut_v1.json`, `fig5_rebin_v4_ccwalk.csv`, `fig5_rebin_v4_ccwalk_provenance.json`,
`val_bestcut_v1.md`, `val_bestcut_v1_rows.csv`, `val_bestcut_v1_differences.csv`, `val_bestcut_v1_entries.csv`,
`probe_dense_v1.md`, `probe_dense_v1_meta.json`, `model_table_v1_excerpt.md`, `hit_labels_val_v1.txt`,
`figures/fig02_d0_labeled.csv`, `figures/fig03_bars_bestcut.csv` and `figures/fig05_rv_d0_ge100_base6.csv`.

`paper1_headroom_val_bestcut_v1_pairs_per_seed.csv` belongs to the same output as the two loss files and is not
used in the paper. Text written inside these files was not changed, so some of it does not match the names used
here:

- The column `source` of `figures/fig03_bars_bestcut.csv` names `results/paper1_headroom_val_v1_losses_per_seed.csv` and, in its `integrated` rows,
  `results/paper1_headroom_val_v1_losses.csv`;
  the values of its panel (a) are those of `paper1_headroom_val_bestcut_v1_losses_per_seed.csv`.
- The column `source` of `figures/fig05_rv_d0_ge100_base6.csv` names `results_fig5_rebin/fig5_rebin_v4_ccwalk.csv`,
  which is `fig5_rebin_v4_ccwalk.csv` here.
- The field `source_v4` of `fig5_rebin_v4_ccwalk_provenance.json` names a file of the same name with the series of
  acorn (ttbar) with CC at the cut rule. That file is not part of this snapshot.
- Table and draft numbers inside the files (for example "Table 2" in `ceiling_table2_v1.md` and "Table II" in
  `model_table_v1_excerpt.md`) are those of earlier drafts of the paper.

## Other files

The other files here are per-seed entries, selections, specifications and checks; `ranking/` holds the ranking tables of
the models on the validation events and on the test sets, with two plots of the validation ranking, and `probe_outer_v3.csv` a further read-out of
the truncation experiment. The paper does not use every file.

Paths written inside the files (`/pub/.../hpc3_v1/...`, or `<hpc3_v1>/...` and `<work>/...` in the added files) are
locations on the cluster and are not part of this repository. Some outputs and provenance files of the analysis are
not part of this snapshot, among them the log of the job chain and the reports that accompany several of these
tables, so a file here may name a file that is absent (for example a `.sha256` file without the file it hashes), and
this directory is not a complete record of the analysis.
