# Paper outline and evidence plan

## Working title and scope

**Relational Feature Transferability for Tabular Foundation Models: Do We Need Model-Specific Search?**

An empirical characterization paper in ICML style. The final version is designed around A–F, with **E completed before the final claims are written**. G (independent screening confirmation) and H (independent agent-search repeats) are optional extensions.

This revision contains a revised abstract, introduction, related work, and manuscript skeleton. Feature transferability is the central scientific theme; preference agreement provides explanatory evidence, and search is the practical implication. E has no results inserted here. Existing observations remain provisional; planned completion does not imply a positive outcome.

## Core storyline

1. TFMs can exploit relational harnesses, but cross-family feature utility and transferability remain open empirical questions. Preference differences need not imply meaningful transfer loss, and transfer loss need not require a full new search.
2. Replacing the final predictor and changing feature-search feedback are different interventions.
3. Archived end-to-end comparisons show transfer and task-dependent adaptation but mix feature, configuration, and search effects.
4. Fixed-evaluator cross-evaluation tests whether the resulting programs are broadly stronger or compatible with a particular evaluator.
5. Common-pool experiments examine utility agreement alongside repeat reliability and practical effect sizes.
6. Low screening regret matters only relative to simple cost-matched alternatives. F cannot establish independent generalization or online-agent gains.

**Current bounded answer:** existing evidence has not established a general requirement for TFM-specific relational feature search. This does not demonstrate universal interchangeability or prove adaptation unnecessary. Update the synthesis after E, retaining null or conflicting outcomes.

“Model-specific search” uses the intended downstream evaluator as candidate-selection feedback. Practical necessity concerns reliable gains beyond transfer under stated conditions and budgets, not impossibility of every alternative strategy.

Use **feature utility agreement** for score/ranking comparisons. Reserve “feature similarity” for explicitly defined semantic or numerical overlap.

## Section plan

Approximate allocations target an 8-page main body for editorial planning only. Follow the selected venue's actual rules.

| Section | Pages | Role / evidence |
| --- | ---: | --- |
| 1. Introduction | 1.25 | Practical choice, precise question, confounders, bounded contributions |
| 2. Related Work | 0.5 | Relational feature agents; TFMs; evaluator transfer and multi-fidelity selection |
| 3. Problem and Study Design | 1.0 | Notation, research questions, protocol/evidence table |
| 4. Feature Transfer and Target-Model Adaptation | 1.0 | A system-level comparison, B descriptive program differences |
| 5. Controlled Cross-Evaluation | 1.25 | E matrix, paired deltas, interaction, legality/cohort handling |
| 6. Common-Pool Utility Agreement and Screening | 1.75 | C agreement/reliability, D focused diagnostic, F cost–regret |
| 7. Discussion and Limitations | 0.75 | Synthesis, limits, future G/H |
| 8. Conclusion | 0.25 | Direct qualified answer after E |

For a shorter workshop paper, move most B/D detail and extended F curves to the appendix. Keep A, E, and C as the central evidence chain.

## Stable experiment identifiers

| ID | Experiment | Evidence status | Supported scope |
| --- | --- | --- | --- |
| A | Thomas's three-pipeline comparison, 21 tasks | Historical completed evidence | System-level transfer/adaptation, not a feature-only causal effect |
| B | Structural comparison of archived programs | Completed descriptive analysis | Program size/windows/types, not causes of performance |
| C | Six tasks, four databases, 30 subsets, three trees, three TFMs, three repeats | Completed development evidence | Finite-pool agreement and reliable-conflict coverage |
| D | Activity coverage, global/top-subset ranks, repeat diagnostics | Completed post-hoc analysis | Possible explanations, not independent causal confirmation |
| E | Two frozen programs × fixed LightGBM/Kumo, paired seeds | Required; results pending | Evaluator–program interaction under a common downstream protocol |
| F | Retrospective Tree Top-K → TFM screening | Summary published; detailed artifact verification pending | Validation regret and modeled cost |
| G | Frozen policy on an independent temporal partition | Optional future extension | Generalization of candidate selection |
| H | Independent matched agent-search repeats | Optional future extension | Search variability and stronger feedback attribution |

## Research questions

- **RQ1:** How well do tree-searched programs transfer to a TFM, and what extra value is observed after TFM-feedback search? (A/B)
- **RQ2:** With downstream settings fixed, does the utility difference between archived programs depend on the evaluator? (E)
- **RQ3:** How reliable is common-pool utility agreement, and can tree screening retain strong TFM candidates at lower modeled cost? (C/D/F)

## A/B: end-to-end observations

Keep the original Tree pipeline, Tree-searched features + Kumo, and Kumo-feedback pipeline separate. Report classification/regression separately, task-level effects, means/medians, and large losses.

Historical search/configuration and information-boundary differences limit attribution. Descriptive SQL/column/window differences are hypotheses, not proof of model-specific requirements. Reconcile declared versus materialized column counts.

## E: required bridge, outcome open

Follow Rella issue #19 and record actual execution amendments. Fixed model identities across tasks; shared settings and legal labeled contexts across feature sources within each evaluator. Planned Kumo policy: large checkpoint, 16 members, random context capped at 8,192 rows, median regression output; seeds 42/43/44. These are protocol choices, not completed metadata.

Report unchanged-source and availability/PIT-normalized cohorts separately. Preserve archival sources; block invalid full-program comparisons rather than substituting local blocks.

For each evaluator M, delta_M = Q_M(F_tfm) - Q_M(F_tree). The interaction is delta_Kumo - delta_LightGBM.

| Outcome | Interpretation |
| --- | --- |
| Both deltas practically positive | Broadly stronger frozen programs under these conditions |
| Kumo positive / LightGBM negative, meaningful and stable | More direct evidence of evaluator-specific compatibility |
| Positive interaction with both deltas positive | Relative advantage, not opposite preference |
| Small/noisy deltas | Limited discrimination, not proof of equivalence |
| Task/cohort-dependent effects | Heterogeneity; retain rather than force a universal answer |

E compares historical products under controlled evaluation. It cannot show that changing feedback causally or reliably produces specialization; H would address that stronger claim. Do not directly subtract A/E scores across different contexts/configurations.

## C/D: agreement needs a reliability reference

Report task-level Spearman alongside within-model repeat reliability. Define thresholds and reliable-reversal coverage. Zero reversals among 1,231 jointly reliable comparisons, with only 5.24% reliable coverage, leaves substantial uncertainty. Model pairs, overlapping subsets, and seeds are not independent task replications.

Label Stack coverage and selected-top-subset diagnostics post hoc. Range restriction and fine-ranking noise remain alternative explanations.

## F: practical analysis with a strong random control

The published K=5 summary reports database-weighted regret:
- Classification: tree 0.00047 AUROC versus same-cost random 0.00048.
- Regression: tree 0.00034 NMAE versus same-cost random 0.00107.

Treat these as exploratory until scripts and per-task artifacts are verified. Small regret alone is weak evidence when random search already meets practical tolerances. Do not merge metric units, select task-specific winners after inspection, or imply independent generalization.

Distinguish near-optimal candidate recall from obtaining at least one near-optimal candidate. Check all denominators and aggregation.

Recorded serial model-time sums exclude shared preparation/scheduling; they are not full end-to-end agent-search cost. Seed rotations still reuse validation labels.

## Planned visuals

1. Study-design figure: A's three pipelines and E's controlled 2×2 matrix.
2. Protocol table: sources, task/database counts, model settings, contexts, repeated unit, split boundaries.
3. A paired-effect panels: predictor replacement and additional adaptation, all tasks, metrics separate.
4. E paired-delta/interaction plot: per-task evaluator deltas, seed spread, source-normalization markers.
5. C agreement–reliability panels: cross-model agreement, repeat reliability, reliable coverage.
6. F cost–regret curves: screening versus random, same-K and same-cost, metrics separate.
7. Appendix: complete scores/configs, B structure, D diagnostics, exclusions, hashes, temporal audits.

## Claim and release checklist

- Complete and audit E before finalizing abstract/contributions/conclusion.
- Verify F artifacts before final numerical claims.
- No equivalence/noninferiority claim from small differences or absent reversals alone.
- No synthetic-pretraining causal explanation without the relevant intervention.
- No online-agent, beam-search, or independent screening claim without new evidence.
- Account for reused validation, shared databases, overlapping subsets, and paired seeds.
- Expand verified primary references for exact model/checkpoint versions and adjacent systems.
- The 2025 TabPFN reference is background, not a citation for the exact v3 checkpoint.
- Remove visible draft notes and identifying links from anonymous submission files.
- Update AI disclosure to reflect actual assistance and completed author verification.

## Evidence entry points (author planning only)

- A/B: https://github.com/layer6ai-labs/rella/blob/thomas/relagent-kumo/notebooks/relagent_tfm_summary.ipynb
- C: https://github.com/layer6ai-labs/rella/issues/12#issuecomment-6982862901
- D: https://github.com/layer6ai-labs/rella/issues/12#issuecomment-6984748569
- E: https://github.com/layer6ai-labs/rella/issues/19
- F: https://github.com/layer6ai-labs/rella/issues/12#issuecomment-7202398883

Pin immutable artifact versions in the final manifest; branch links are navigation aids.
