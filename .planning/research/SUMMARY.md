# Research Summary: Classification Error Analysis and Improvement

**Domain:** Keyword/regex classifier for Reddit transit post identification, used as outcome variable in a causal inference event study
**Researched:** 2026-04-27
**Overall confidence:** HIGH (project data well understood, external literature corroborates patterns)

## Executive Summary

The existing keyword-dictionary classifier achieves precision=0.63, recall=0.81, F1=0.71 against 600 hand-labeled Reddit posts. The primary failure mode is false positives (72 vs 29 false negatives), with the majority of FPs traced to two topic categories: mode_shift (keywords like "car", "uber", "walk" -- 54% of FPs) and positive_experience (keywords like "love", "great", "amazing" -- 24% of FPs). The paper's causal claim depends on classifier precision because FPs contaminate the outcome variable (non-transit posts labeled as transit), and the current 0.63 precision means ~37% of "transit posts" are actually non-transit.

The improvement effort breaks into three workstreams: (1) structured error diagnosis (FP taxonomy, per-keyword precision, FN analysis), (2) classifier improvement (threshold tuning, keyword removal, or a glass-box ML hybrid), and (3) re-validation with causal sensitivity analysis. Workstreams are sequential -- diagnosis must precede improvement, and improvement must precede causal robustness checks.

Three mutually exclusive improvement strategies exist: conservative keyword tuning (thresholds + keyword removal), glass-box logistic regression on keyword features (Dobbrick et al. 2022 hybrid approach), and SetFit sentence transformer fine-tuning. The glass-box approach offers the best risk/reward tradeoff -- it is fully interpretable, appropriate for the 600-label sample size, and directly addresses the "all keywords equally weighted" flaw in the current dictionary. SetFit is higher-risk due to black-box nature and reproducibility concerns. The conservative keyword approach is safest but likely insufficient to reach precision >= 0.75 alone.

The most impactful re-validation step is the outcome-error sensitivity analysis for the event study -- directly simulating how classification errors propagate to treatment effect estimates. This connects the classifier validation to the paper's causal claim, which is methodologically novel.

## Key Findings

**Stack:** Improved classifier should either (a) threshold-tuned keyword dictionary with per-keyword precision weights, or (b) logistic regression on keyword hit features (glass-box hybrid). SetFit is a last-resort option but carries reproducibility risk.

**Architecture:** The classifier improvement must integrate into the existing pipeline at `scripts/classify_topics.py`, upstream of `scripts/build_city_day_panel.py` and `scripts/event_study_main.py`. The output schema must remain frozen to avoid breaking downstream consumers.

**Critical pitfall:** The paper's event study estimates become unverifiable if classifier improvements are not validated on causal robustness (not just precision/recall). A classifier that achieves precision=0.75 on the 600 labeled posts but has non-random error patterns (e.g., more FPs on certain days or cities) could still bias the event study.

## Implications for Roadmap

Based on research, the following phase structure is recommended:

1. **Phase A: Error Diagnosis** -- Manual FP taxonomy annotation (72 posts, ~3 hours), automated per-keyword precision report, FN taxonomy annotation (29 posts, ~1 hour). No code changes to pipeline. Output: error diagnosis report guiding improvement strategy.
   - Avoids: Pitfall 10 (score-fixing without understanding error sources)
   - Addresses: FEATURES.md 1.1, 1.2, 1.3, 1.4

2. **Phase B: Classifier Improvement** -- Implement chosen strategy. Recommended order: threshold tuning (FEATURES 2.1) first, if insufficient then glass-box logistic regression (FEATURES 2.5). If still insufficient, SetFit (FEATURES 2.4) as last resort. Decision gate at start: commit to acceptance criteria (FEATURES 2.3).
   - Avoids: Pitfall 4 (overfitting complex model to 600 posts), Pitfall 13 (over-engineering)
   - Addresses: FEATURES.md 2.1, 2.2, 2.3, 2.5

3. **Phase C: Re-validation and Causal Robustness** -- Tier comparison (FEATURES 3.2), bootstrapped CIs (FEATURES 3.1), cross-validation (FEATURES 3.4). Then outcome-error sensitivity for event study (FEATURES 3.5) and non-transit placebo test (FEATURES 3.6). Hausman correction (FEATURES 3.7) if feasible.
   - Avoids: Pitfall 3 (differential misclassification), Pitfall 5 (precision fixation at recall's expense)
   - Addresses: FEATURES.md 3.1-3.7

**Phase ordering rationale:**
- Diagnosis must precede improvement (no point changing a classifier without knowing what is wrong)
- Improvement must precede causal robustness (error sensitivity requires the improved classifier's error rates)
- Causal robustness is the final deliverable (it answers "does the improved classifier change the paper's conclusions?")

**Research flags for phases:**
- Phase B: The glass-box logistic regression (2.5) needs deeper research on optimal regularization strength and feature engineering for the keyword hit vectors. The current 8 topics can be expanded to ~50 individual keyword features. Need to verify that logistic regression with L1 penalty handles the feature imbalance (some keywords fire in <1% of posts).
- Phase C: The outcome-error sensitivity (3.5) may encounter unresolved design questions about how measurement error on the 600 labeled posts generalizes to the full 1.5M post dataset. If the 600 annotated posts are not representative of the full distribution (e.g., oversampled for certain cities or time periods), the error estimates may not apply.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Error taxonomy | HIGH | Based on actual validation data (72 FPs, 29 FNs). Error types derived from known keyword patterns. |
| Improvement strategies | HIGH | All three approaches (keyword tuning, glass-box regression, SetFit) have strong literature support and are appropriate for the sample size. |
| Causal robustness | MEDIUM | The outcome-error sensitivity approach is novel in this context. While the simulation method is sound, the generalizability from 600 posts to 1.5M is an open question. |
| Pitfalls | HIGH | The FP-to-event-study contamination channel is clear. Non-random error patterns are the primary threat to validity. |

## Gaps to Address

- The per-keyword feature engineering for the glass-box approach (2.5) has not been prototyped. The current data structure tracks 8 topic-level binary features but not individual keyword-level features. A feature extraction script is needed.
- The non-transit topic classification (needed for placebo test 3.6) does not currently exist in the pipeline. `classify_topics.py` only classifies transit subcategories. Non-transit placeholder categories exist in the annotation data (entertainment, housing, safety, education) but are not in the pipeline.
- The Hausman correction (3.7) assumes non-differential misclassification. Need to verify whether misclassification rates differ by city or time period before applying the correction. If differential, more complex methods (ATE.ERROR R package) are needed.
- The annotation data does not yet have intra-annotator reliability (Cohen's kappa was not computed because re-annotations were not completed). This is a gap for reporting the validation rigor.
