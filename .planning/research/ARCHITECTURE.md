# Architecture Patterns: Classification Error Analysis, Improvement, and Causal Sensitivity

**Domain:** Keyword/regex classifier for Reddit transit post identification, used as outcome variable in stacked event study
**Researched:** 2026-04-27

## Recommended Architecture

The improvement effort follows a three-workstream architecture that is iterative (not linear) at the micro level but sequential at the macro level:

```
Workstream 1: ERROR DIAGNOSIS (Phase A)
========================================
[Manual]  FP taxonomy annotation (72 posts)
  + [Automated] Per-keyword precision report
  + [Automated] FN taxonomy annotation (29 posts)
  + [Automated] Embedding-space error visualization
  + [Automated] Confidence-conditioned error analysis
  + [Automated] Keyword overlap analysis
  |
  v
error_diagnosis.json --> GUIDES Workstream 2 strategy

Workstream 2: CLASSIFIER IMPROVEMENT (Phase B)
==============================================
Decision gate: keyword tuning vs glass-box ML vs SetFit
  |
  v
Improved classifier --> Implemented as classify_topics_improved.py
  |                     Same input/output contract as original
  v
validation_results_v2.json --> MEETS target? (precision >= 0.75)

Workstream 3: CAUSAL RE-VALIDATION (Phase C)
=============================================
Bootstrapped CIs --> Cross-validation --> Tier comparison
  |
  v
Outcome-error sensitivity for event study (FEATURES 3.5)
Non-transit placebo test (FEATURES 3.6)
Hausman-style misclassification correction (FEATURES 3.7)
  |
  v
causal_robustness_report.json --> "Does improved classifier change paper's conclusions?"
```

## Component Boundaries

### Workstream 1: Error Diagnosis Components

| Component | Responsibility | Communicates With |
|-----------|---------------|-------------------|
| FP Taxonomy (manual) | Categorize each FP by error type (topic-adjacent, ambiguous keyword, generic vocab, entity match, compound meaning) | Produces structured error categorization dict |
| Per-Keyword Precision Report (automated) | For each keyword in dictionary: total FP fires, total TP fires, estimated precision, primary error type | Reads annotation_labels.csv; feeds into improvement decision |
| Embedding Visualization (automated) | 2D UMAP of TP/FP/FN/TN in semantic space | sentence-transformers + umap-learn; output is diagnostic figure |
| Confidence Analysis (automated) | Stratify FP/FN rates by annotator confidence (1-5) | Reads annotation_labels.csv confidence column |
| Keyword Overlap Analysis (automated) | Count distinct keywords per TP/FP post; test if FPs have fewer keyword hits | Reads classification output + annotation labels |

### Workstream 2: Classification Improvement Components

| Component | Responsibility | Communicates With |
|-----------|---------------|-------------------|
| Threshold Tuning (FEATURES 2.1) | Evaluate precision at N=1..5 keyword hits on all 3 annotation tiers | Reads annotation_labels.csv, _strict, _core |
| Keyword Removal (FEATURES 2.2) | Remove/add context restrictions for toxic keywords | Reads per-keyword precision report from WS1 |
| Glass-Box Logistic Regression (FEATURES 2.5) | Train L1-regularized LR on keyword hit features | Reads annotation_labels.csv; produces model coefficients |
| SetFit (FEATURES 2.4) | Fine-tune sentence transformer on 600 labeled posts | Reads annotation_labels.csv; produces probability scores |
| Decision Gate (FEATURES 2.3) | Pre-specified rule: new precision >= 0.75, recall >= 0.70, F1 >= current | Evaluates output of any classifier candidate |

### Workstream 3: Re-validation Components

| Component | Responsibility | Communicates With |
|-----------|---------------|-------------------|
| Bootstrap CI (3.1) | Non-parametric bootstrap of precision/recall/F1 | Reads annotation labels + classifier predictions |
| Tier Comparison (3.2) | Report metrics separately on full/strict/core subsets | Reads all 3 annotation CSV files |
| Calibration (3.3) | Expected Calibration Error, Brier score | Only if classifier produces probabilities |
| Cross-validation (3.4) | 5-fold stratified CV with mean +/- SD | Reads annotation labels + classifier |
| Outcome-Error Sensitivity (3.5) | Simulate misclassification's effect on event study estimates | Reads annotation labels + event_study_main.py output |
| Non-Transit Placebo (3.6) | Event study on non-transit topic shares | Requires non-transit classification pipeline |
| Hausman Correction (3.7) | Misclassification-adjusted treatment effect estimate | Uses p10, p01 from validation data + event study output |

## Data Flow

### Error Diagnosis Data Flow

```
annotation_labels.csv (600 rows)
  |
  +---> keyword_predict_transit() from validate_dictionary.py
  |       produces: pred_transit column
  |
  +---> is_transit_annotated (ground truth)
  |
  v
Compare pred vs true
  |
  +---> FP rows (pred=1, true=0) --> FP taxonomy (manual)
  |       |
  |       v
  |     Per-keyword FP hits --> keyword_toxicity_ranking
  |
  +---> FN rows (pred=0, true=1) --> FN taxonomy (manual)
  |
  +---> TP rows (pred=1, true=1) --> per-keyword TP hits
  |
  v
Aggregate:
  - Keyword precision = TP_hits / (TP_hits + FP_hits)
  - Keyword toxicity ranking (highest FP/TP ratio first)
  - Error type distribution (pie chart)
  - Annotation tier comparison (full vs strict vs core)
```

### Improvement Pipeline Data Flow

```
For threshold tuning (FEATURES 2.1):
  annotation_labels.csv --> keyword_predict_transit with N=1..5
    --> compute precision/recall/F1 for each N
    --> precision-recall curve
    --> best_N = highest precision >= 0.75

For keyword removal (FEATURES 2.2):
  per_keyword_report.json --> identify toxic keywords
    --> propose removal/context restriction
    --> validate against FN set: does removal create new FNs?
    --> re-run threshold tuning with modified dictionary

For glass-box logistic regression (FEATURES 2.5):
  annotation_labels.csv --> extract keyword hit vectors (50+ binary features)
    --> train_test_split (80/20 stratified)
    --> LogisticRegression(penalty='l1', C=CV-optimized)
    --> evaluate on test set
    --> if precision >= 0.75: freeze model coefficients
    --> apply to full corpus: predict_proba --> city_day_panel
```

### Causal Re-validation Data Flow

```
Improved classifier applied to full corpus:
  reddit_merged.parquet --> classify_topics_improved.py
    --> city_day_panel_topics_v2.csv

Outcome-error sensitivity (FEATURES 3.5):
  Step 1: On annotation_labels.csv, compute error = pred_share - true_share per city-day
  Step 2: Bootstrap 1000x: resample error distribution, apply to full panel
  Step 3: For each bootstrap sample:
    corrected_share = observed_share - mean(error)
    Run event_study_main.py with corrected_share
  Step 4: Report distribution of treatment effect estimates across bootstraps
    --> "95% CI for Day 0 coefficient accounting for measurement error: [lower, upper]"

Non-transit placebo (FEATURES 3.6):
  Step 1: Classify non-transit categories on full corpus
  Step 2: Run event_study_main.py with entertainment_posts as outcome
  Step 3: Verify no Day 0 effect on non-transit outcomes

Hausman correction (FEATURES 3.7):
  p10 = FP / (FP + TN)    # false positive rate
  p01 = FN / (FN + TP)    # false negative rate
  corrected_tau = observed_tau / (1 - p10 - p01)
  SE_corrected = SE_observed / (1 - p10 - p01)  # via delta method
  --> "After correcting for misclassification, the treatment effect is [tau_corrected]"
```

## Patterns to Follow

### Pattern 1: Frozen Downstream Contract
**What:** The `city_day_panel_topics.csv` schema is immutable. The improved classifier produces the same columns with better values.
**When:** Always. Breaking the schema breaks 10+ downstream scripts.
**Why:** The event study, RDD, heterogeneity, robustness, and figure generation scripts all depend on specific column names.

### Pattern 2: Two-Stage Classification
**What:** Stage 1 is the binary transit/non-transit gate (the improvement target). Stage 2 applies the existing keyword sub-topic classifier only to posts Stage 1 identifies as transit.
**When:** For any complete pipeline integration.
**Why:** Isolates the binary improvement from sub-topic classification. The non-transit placebo tests (FEATURES 3.6) use non-transit counts, which must not be affected by transit keyword changes.

### Pattern 3: Annotation Tier Comparison
**What:** Report metrics separately on all three tiers (full 600, strict 554, core 432). Use the tier that gives the clearest signal for decision-making.
**When:** At every validation step.
**Why:** The core subset (removing low-confidence and ambiguous annotations) provides the most reliable ground truth. If precision differs substantially between tiers, the improvement strategy should be informed by why.

### Pattern 4: Multi-Classifier Comparison for Event Study
**What:** Run the event study with multiple classifier versions: (a) current keyword (precision=0.63), (b) improved classifier (target 0.75+), (c) conservative subset (posts matching 2+ keywords, highest precision).
**When:** For final robustness assessment (Phase C).
**Why:** If all three produce directionally consistent Day 0 estimates, the causal result is robust to classification choices. This directly addresses reviewer concerns about measurement-driven results.

## Anti-Patterns to Avoid

### Anti-Pattern 1: Single-Classifier Causal Inference
**What:** Using only the improved classifier to produce the "final" event study results without showing sensitivity to classification choices.
**Why bad:** The reader cannot assess whether the causal result depends on specific classification decisions. A reviewer will ask "What if you used a different threshold?"
**Instead:** Report event study results for at least 3 classifier versions (generous, strict, improved).

### Anti-Pattern 2: Ignoring Annotation Ambiguity
**What:** Treating all 600 annotation labels as equally reliable ground truth.
**Why bad:** Low-confidence annotations (confidence 1-2) may be genuinely ambiguous. The classifier is penalized for disagreeing with labels that may themselves be wrong.
**Instead:** Use the three annotation tiers explicitly. Report "precision on core set = X, precision on full set = Y" and discuss the gap.

### Anti-Pattern 3: Tuning on Event-Window Data
**What:** Using the improved classifier's performance on event-window posts as evidence of overall improvement.
**Why bad:** If the validation sample oversamples event windows (which it likely does), the improved classifier may overfit to event-window language patterns and perform worse on non-event days (which constitute the majority of the panel).
**Instead:** Stratify validation by event-window proximity. Report precision(event window) vs precision(non-event window) separately.

## Scalability Considerations

| Concern | At 600 labeled posts | At full 1.5M corpus |
|---------|--------------|-------------|
| Glass-box logistic regression | 50 keyword features on 600 posts = 12:1 sample/feature ratio. L1 regularization prevents overfitting. | Same 50 features applied at scale. Inference is O(N*F) = 75M operations, trivial. |
| SetFit | Fine-tuning on 600 posts takes ~2 minutes on CPU. 5-fold CV adds ~10 min. | Inference on 1.5M posts: ~2-3 hours with paraphrase-mpnet-base-v2 (batch inference). |
| Threshold tuning | Immediate: compute keyword counts for 600 posts, evaluate thresholds. | Once threshold is chosen, application is O(N) via pandas vectorized operations. |
| Outcome-error sensitivity | Bootstrap on 600 posts for error distribution: instant. | Re-running event study 1000x: ~10-20 hours total. May need to reduce iterations to 100 or parallelize. |
| Non-transit placebo | Classification of non-transit categories on full corpus: ~30 min. | Event study on non-transit outcome: same runtime as main analysis (~5 min per outcome). |

## Sources

- Dobbrick et al. (2022). Glass-box dictionary + ML hybrid approach. *Communication Methods & Measures*. (HIGH confidence)
- Hausman, J., Abrevaya, J., & Scott-Morton, F. M. (1998). Misclassification correction for binary dependent variables. *Journal of Econometrics*. (HIGH confidence)
- Existing project data flow: `scripts/classify_topics.py`, `scripts/validate_dictionary.py`, `scripts/event_study_main.py` (HIGH confidence -- actual codebase)
- Annotation data: `data/derived/annotation_labels.csv` and subsets (HIGH confidence -- project data)
