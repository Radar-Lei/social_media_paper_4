# Domain Pitfalls: Classification Error Analysis for Causal Inference

**Domain:** Classification error analysis and improvement for text classifier used as outcome variable in causal inference event study
**Researched:** 2026-04-27
**Current state:** precision=0.63, recall=0.81, F1=0.71 on 600 labeled posts. Target precision >= 0.75.
**Overall confidence:** HIGH (multi-source verified against existing project data and academic literature)

---

## Critical Pitfalls

### Pitfall 1: Non-Random Error Patterns Contaminate the Event Study (Differential Misclassification)

**What goes wrong:** The classifier's false positive rate differs systematically between disruption days and non-disruption days. The measurement error is correlated with the treatment variable, producing a spurious causal effect or masking a real one.

**Why it happens:** Transit disruptions change the language people use. Posts on disruption days may use more urgent or transit-adjacent language that the classifier picks up differently. A post saying "the power is out at Union Station" is correctly classified as transit on a disruption day, but "power out at the stadium" (same keywords, different context) would be a false positive on a non-disruption day. The event study's identification relies on comparing pre- and post-disruption outcomes, and if the classifier error rate shifts systematically around events, this comparison is contaminated.

**Consequences:** The paper's central causal claim could be:
- An artifact of the classifier misclassifying more non-transit posts as transit on disruption days
- Masked if the classifier misses more true transit posts on disruption days (because they use unusual language)

**Prevention:**
- Test for differential misclassification directly: compare classifier precision on event-day posts vs non-event-day posts within the labeled sample. Report both with confidence intervals.
- If the annotated 600 have few event-day posts, label an additional batch of Day 0 and Day+1 posts specifically.
- Use the misclassification estimates to bound the true treatment effect (FEATURES 3.5, 3.7).
- Require multi-keyword evidence for event-window classification to reduce disruption-adjacent language triggering single-keyword matches.

**Detection:** Compare precision(event window) vs precision(non-event window). A statistically significant difference indicates differential misclassification.

### Pitfall 2: Holding Out a Test Set Too Late

**What goes wrong:** All 600 labeled posts are used for error analysis and improvement. By the time the final classifier is evaluated, every post has been inspected, discussed, or used in feature engineering. There is no unbiased test set remaining.

**Why it happens:** The natural workflow is: look at all 600 posts to understand errors, modify the classifier based on that understanding, then compute precision on the same 600. But any design decision informed by looking at a post means that post is no longer an unbiased test case. The classifier has been "fit" to that post's characteristics, even if not to its label directly.

**Consequences:** Reported precision of 0.75 is optimistic. The true precision on unseen data may be 0.68-0.70. The paper reports measurement quality that does not hold on fresh data.

**Prevention:**
- Before ANY analysis, hold out 150 posts as a fixed test set. These posts must never be:
  - Read individually for error taxonomy
  - Used in feature engineering decisions
  - Used to set thresholds
  - Inspected for any purpose
- The held-out set is only touched ONCE: to compute the final precision/recall/F1.
- Report test-set metrics as the primary validation result. Report training-set metrics as "development set performance" for comparison.

### Pitfall 3: Temporally Biased Validation Sample

**What goes wrong:** The 600 labeled posts are not temporally representative of the full corpus. Classifier performance on the labeled posts does not generalize to the full time series.

**Why it happens:** The annotation sample was stratified by city and event windows. If event-window posts are overrepresented, and those posts use different language (more disruption-related vocabulary), the classifier's performance on event-window posts may not reflect its performance on the majority of days (non-event days).

**Consequences:** The classifier appears well-calibrated on the 600 labeled posts but performs worse on the full panel. The event study's results are based on misclassified outcomes for non-event days, which constitute the bulk of the panel.

**Prevention:**
- Compute precision separately for event-window vs non-event-window posts in the validation set.
- If event-window posts are overrepresented, compute a weighted precision that rebalances to match the full corpus temporal distribution.
- Report both unweighted and weighted metrics; if they differ substantially, the validation sample is biased.

### Pitfall 4: Ignoring the Causal Impact of Precision Change

**What goes wrong:** The classifier precision improves from 0.63 to 0.75, but the event study treatment effect estimate does not change. The team celebrates "better measurement" but cannot explain why the causal results are unchanged.

**Why it happens:** Measurement error in the outcome variable causes attenuation bias toward zero (for non-differential misclassification). If the current classifier's FPs are random with respect to treatment, the event study already underestimates the true effect. Improving precision reduces the attenuation but moves the estimate away from zero. If the "improved" classifier also reduces recall (which is likely), it may select a different subset of transit posts, and the composition change may offset the de-attenuation.

**Consequences:** The improved classifier may change the event study results in unexpected ways:
- Estimate moves toward zero (if the new classifier reduces recall more than it improves precision)
- Estimate stays the same (composition effects cancel out)
- Estimate becomes larger (de-attenuation dominates)
- Without understanding which channel dominates, the team cannot interpret the change

**Prevention:**
- Decompose the expected impact: `bias_in_panel = (1-precision) * non_transit_count - (1-recall) * transit_count`. Compute this for old and new classifiers.
- Pre-register the expected direction of change in the event study estimates before running the improved classifier.
- If the event study results change in an unexpected direction, investigate which posts were reclassified and why.

---

## Moderate Pitfalls

### Pitfall 5: Precision Fixation at the Expense of Recall

**What goes wrong:** The target precision=0.75 is achieved by making the classifier more conservative, but recall drops below 0.60. The event study's Day 0 estimate is now based on fewer, higher-quality transit posts. If the excluded posts are systematically different (e.g., shorter posts, less common vocabulary), the estimate is biased.

**Prevention:**
- Never optimize precision alone. Use F1 score or precision-at-fixed-recall as the optimization target.
- Run the event study with multiple recall levels (threshold sweep) and report a sensitivity curve.
- Report precision AND recall jointly at every validation step.

### Pitfall 6: Treating All False Positives as Equal Severity

**What goes wrong:** The 72 FPs are averaged into a single precision metric, but FPs from different keyword categories have different implications for the event study. A mode_shift FP (post about Uber that fires "car" keyword) on a disruption day is far more damaging than a positive_experience FP (post about a restaurant that uses "great") on a quiet day.

**Prevention:**
- Weight FP severity by: (a) proximity to event day, (b) city size (more posts = more influence), (c) the specific keyword that fired.
- Report high-severity FP rate separately from total FP rate.
- Prioritize fixing keywords that produce high-severity FPs first.

### Pitfall 7: The 600-Post Sample Is Too Small for ML Feature Space

**What goes wrong:** A TF-IDF + logistic regression pipeline produces thousands of features from 600 documents. Even with L1 regularization, the feature-to-sample ratio is ~8:1. Cross-validation performance is unstable (high variance across folds).

**Prevention:**
- Restrict feature space severely: max 300 features (not 5000).
- Use keyword hit features (50 binary features) instead of TF-IDF -- this is the glass-box approach (FEATURES 2.5).
- Report repeated 5-fold CV results (10 repeats) as mean +/- SD. If SD > 0.03, the model is unstable.
- Compare against keyword baseline on the same folds. If ML does not significantly outperform keyword tuning, do not use it.

### Pitfall 8: Annotation Uncertainty Ignored

**What goes wrong:** The 600 labeled posts are treated as perfect ground truth. But single-annotator labeling of "is this transit-related?" involves genuine ambiguity. A post like "I saw three people fight on the bus, the driver just kept driving" could be safety, transit, or both.

**Prevention:**
- The annotation data has a confidence column (1-5). Use it. Report precision separately for high-confidence (4-5) and low-confidence (1-2) labels.
- If resources permit, have a second annotator label 100 random posts. Report inter-rater agreement (Cohen's kappa). This is standard practice in computational social science.
- Flag boundary cases explicitly. A post that the annotator marks as 50/50 should not penalize the classifier as heavily as a clear case.

### Pitfall 9: Breaking the Placebo Tests

**What goes wrong:** The improved classifier's changes to the keyword dictionary inadvertently affect non-transit topic classification. The non-transit placebo event study (a key robustness test) now shows a significant Day 0 effect because the category composition changed.

**Prevention:**
- Use two-stage classification: binary transit gate first, then apply sub-topic keywords only to transit posts. This isolates changes.
- Version-control ALL classification changes. The old dictionary must be fully reproducible.
- Re-run all placebo tests before and after any classifier change. Document any differences.

---

## Minor Pitfalls

### Pitfall 10: Score-Fixing Without Understanding Error Sources
**Prevention:** Complete systematic error diagnosis (FP taxonomy, FN taxonomy, per-keyword precision) before ANY classifier changes.

### Pitfall 11: Not Checking Whether Annotation Tiers Tell Different Stories
**Prevention:** Run validation metrics on all three annotation tiers (full 600, strict 554, core 432). If precision differs substantially between tiers, the difference is informative about what types of errors dominate.

### Pitfall 12: Failing to Document What Changed
**Prevention:** Every keyword modification, threshold change, or model parameter must be documented with: (a) what changed, (b) why, (c) what the expected impact on FP/FN rates is, (d) whether the change was validated against the held-out test set.

### Pitfall 13: Over-Engineering the Improvement
**Prevention:** The top 2 FP sources (mode_shift with 39/72 FPs, positive_experience with 17/72 FPs) account for 78% of all false positives. Fixing these two categories alone could bring precision from 0.63 to ~0.78. Reach for keyword refinement before ML.

---

## Phase-Specific Warnings

| Phase | Topic | Likely Pitfall | Mitigation |
|-------|-------|---------------|------------|
| Diagnosis | FP taxonomy | Pitfall 6 (treating all FPs as equal) | Severity-weight by downstream event study impact |
| Diagnosis | Test set allocation | Pitfall 2 (no held-out set) | Hold out 150 posts before ANY analysis |
| Improvement | Keyword tuning | Pitfall 10 (fixing without understanding) | Complete full error diagnosis first |
| Improvement | ML training | Pitfall 7 (too many features for 600 posts) | Use keyword hit features (50), not TF-IDF (5000) |
| Validation | Precision measurement | Pitfall 1 (differential misclassification) | Test precision(event day) vs precision(non-event day) |
| Validation | Recall | Pitfall 5 (precision fixation ignoring recall) | Report F1; never optimize single metric |
| Integration | Placebo tests | Pitfall 9 (breaking non-transit categories) | Two-stage classification; re-run placebos after change |
| Paper | Section 3.1 | Pitfall 14 (outdated narrative) | Full pipeline re-run after classifier is frozen |

---

## Sources

- TeBlunthuis, Hase, & Chan (2023). "Misclassification in Automated Content Analysis Causes Bias in Regression." arXiv:2307.06483. (MEDIUM confidence -- preprint, but multiple follow-up sources cite it)
- Hausman, J., Abrevaya, J., & Scott-Morton, F. M. (1998). "Misclassification of the dependent variable in a discrete-response setting." *Journal of Econometrics*. (HIGH confidence -- seminal reference, verified)
- Dobbrick et al. (2022). "Enhancing Theory-Informed Dictionary Approaches with Glass-box Machine Learning." *Communication Methods & Measures*. (HIGH confidence -- peer-reviewed)
- Existing project validation data: `data/outputs/validation_results.json` (600 posts, binary precision=0.63, 72 FP, 29 FN). (HIGH confidence -- actual project data)
- Existing annotation data: `data/derived/annotation_labels.csv` (600 labeled posts with confidence scores). (HIGH confidence -- actual project data)
- All three annotation tiers confirmed: `annotation_labels.csv` (661 lines=600+header), `annotation_labels_strict.csv` (609 lines=554+header+duplicates), `annotation_labels_core.csv` (474 lines=432+header+duplicates). (HIGH confidence -- file system verified)
