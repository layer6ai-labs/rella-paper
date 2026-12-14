# Experiments for review

All runs below are proposed. Start with H and G, the two open studies in the outline. The current evidence covers frozen programs and retrospective screening.

## P0 · Main questions

### H — Does Kumo feedback improve discovery? (RQ2)

One archived pair per task cannot separate the effect of feedback from search randomness.

Use Amazon and H&M user churn, Avito user clicks, Event user attendance, F1 driver position and H&M item sales. Run three independent pairs per task, changing only the feedback model (LightGBM or Kumo). Fix the LLM snapshot, prompt, tools, starting state and 12 proposal attempts per search, including failures. Score proposals on the same feedback rows with seed 42. No model tuning. This gives 36 searches and at most 432 proposals.

Evaluate both winners with both predictors on a later period (216 scores over three evaluation seeds). Report each model's gain from switching programs and the difference between gains. Check whether gains persist across searches and whether both predictors benefit.

### G — Does screening help on later data? (RQ3)

The current replay selects and scores on the same labels. Random shortlists often suffice.

On the six tasks in Section 4, freeze 30 fresh subsets of 25 columns per task using the Section 4 design and a new draw seed. Compare LightGBM top five followed by Kumo reranking, five uniform random candidates reranked by Kumo, and direct random Kumo evaluation for the same total time. Charge all screening time. Replay both random controls over the same 10,000 orders.

Lock one winner per policy and order on feedback data. Evaluate it on the later period. Compute regret against the later full-pool best only after choices are locked. Report CPU and GPU seconds separately.

## P1 · Controls and extensions

| Question | Configuration | Readout |
| --- | --- | --- |
| Does the feature source matter? (RQ1) | Section 4 tasks and six models. Draw 30 subsets each from RelAgent, depth-two DFS and expert features. Match width using legal column counts before scoring. | Compare rank agreement, repeat reliability and reversal coverage by source. Flag pools too small to match. |
| Do wider programs or larger contexts drive gains? (RQ2) | Section 5 tasks. Compare full programs and five random draws of columns from the wider program to match the narrower one at nested context caps of 2,048 and 8,192. Reuse only exact matches. | Compare paired gains and interactions. Omit the context contrast when both samples coincide. |
| Can a proxy guide an online agent? (RQ3) | Repeat H with a common elapsed-time cap for tree, Kumo and hybrid feedback. In the hybrid, use Kumo to rerank the top two of each five tree-scored proposals and return both scores to the agent. Charge LLM, SQL, failures and model time. | Compare later Kumo utility at equal cost across three independent runs. Require this evidence for online search claims. |

## Shared controls

- Pin one RelBench v3 revision (proposed `21d7284d`) and checkpoint hashes. Keep Section 5's fixed LightGBM and Kumo settings. Use median TabPFN regression. Match up to 8,192 training rows, order and evaluation seeds 42–44 across arms.
- For H, G and online search, split training history chronologically into context, feedback and later assessment. Keep the assessment rows hidden from the agent. Purge labels that mature at or after the next cutoff. Audit field availability, class support and runtime before freezing dates and budgets. Keep test and leaderboard feedback out of development.
- Report failures, task-level AUROC and NMAE separately, seed variation and equal-database summaries. Check sensitivity to margins of 0.005 AUROC and 0.01 NMAE.
- Avoid pooling the historical pipeline scores across revisions. Revisit the six excluded program pairs only with defensible field histories. Align the introduction with completed studies before submission.
