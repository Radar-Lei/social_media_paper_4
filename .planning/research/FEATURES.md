# Feature Landscape: Classification Error Analysis and Improvement

**Domain:** Keyword/regex-based text classifier for Reddit posts (transit vs non-transit), used as outcome variable in causal inference (event study of transit disruptions)
**Researched:** 2026-04-27
**Current state:** precision=0.63, recall=0.81, F1=0.71 on 600 labeled posts. Target precision >= 0.75.
**Primary threat:** False positives (72/600 = 12% of sample) contaminate the outcome variable, threatening the validity of the causal claim about transit disruptions' effect on online discussion.

---

## Overview: The Three-Phase Challenge

The classifier improvement effort breaks into three sequential but distinct workstreams:

1. **Error Diagnosis** -- Understand what kinds of errors the current classifier makes, and why. This is diagnostic, not corrective.
2. **Classification Improvement** -- Use error diagnosis to build a better classifier. Multiple possible approaches.
3. **Re-validation and Sensitivity Analysis** -- Quantify how classifier uncertainty affects downstream causal estimates.

Each has different table stakes, differentiators, and anti-features. They are listed separately below but must be treated as a dependency chain: (1) -> (2) -> (3).

---

## Workstream 1: Error Diagnosis Workflow

### Table Stakes

Features that must exist for the error diagnosis to be credible and useful for guiding improvement.

#### 1.1 Structured False Positive Taxonomy (Complexity: Medium)
**What:** Categorize every false positive into an error type explaining WHY the keyword match fired incorrectly. This is the single most important diagnostic output.

**Minimum required categories:**
| Error Type | Expected Prevalence (based on data) | Description |
|------------|--------------------------------------|-------------|
| **Topic-adjacent mention** | HIGH | Post mentions transit but is not ABOUT transit (e.g., "I parked my car and took the train to the game" in a post about sports). Keyword hits "car", "train", "parking" but the topic is entertainment. |
| **Ambiguous keyword** | HIGH | Keyword with multiple meanings. "Delay" in shipping/package context, "late" in general time context, "walk" in route/general sense, "car" in non-transit context. |
| **Generic vocabulary** | MEDIUM | Common words in the dictionary that appear frequently in all text ("free", "great", "love", "good", "better"). These are positive_experience keywords that fire on any positive sentiment. |
| **False name/entity match** | LOW | "Metro" matching as transit when referring to a newspaper/movie/area name. |
| **Compound meaning** | LOW | Multi-word expression where individual keywords fire but the phrase means something else. |

**Output format:** A table cross-referencing error type against the keyword that fired (which topic, which specific word). This directly shows where dictionary changes will have the most impact.

**Dependency:** Requires manual inspection of every FP (72 in the full set, potentially fewer in core=432). This is the bottleneck: ~2-5 minutes per post for careful annotation = 2-6 hours of work for 72 FPs.

#### 1.2 Structured False Negative Taxonomy (Complexity: Low)
**What:** Categorize every false negative into an error type explaining why the keyword dictionary missed a transit post.

**Minimum required categories:**
| Error Type | Expected Prevalence | Description |
|------------|---------------------|-------------|
| **Missing keyword** | HIGH | Post uses transit vocabulary not in the dictionary (e.g., "commute", "carpool", "transit pass", specific route numbers). |
| **Indirect/implicit reference** | MEDIUM | Post is about transit but uses no explicit transit keywords ("The train was so late I missed my meeting" -- "late" might not fire). |
| **Abbreviation/jargon** | LOW | Local transit abbreviations not captured (NYC: "MTA", "LIRR"; DC: "WMATA"). |
| **Negated/anecdotal** | MEDIUM | Post references transit concepts but in a way the regex doesn't capture (e.g., "I don't usually take the bus but..."). |

**Dependency:** 29 FNs to review. Less work than FP analysis (~1-2 hours).

#### 1.3 Per-Keyword Precision Report (Complexity: Low)
**What:** For each keyword in the dictionary (not just each topic), compute: how many times did this keyword fire in FP posts? How many times did it fire in TP posts? This gives a per-keyword precision estimate.

**Why this is different from what exists:** The current `validate_dictionary.py` reports per-topic keyword hit counts aggregated (e.g., "mode_shift had 39 FP hits"). But within a topic, not all keywords are equal. "Car" might generate 25 FPs while "rideshare" generates 1. The per-keyword precision pinpoints which specific words are toxic.

**Required fields per keyword:**
- Total FP fires
- Total TP fires  
- Estimated precision (FP/(FP+TP))
- Primary error type (from taxonomy above)
- Severity classification: KEEP / MODIFY (add context restriction) / REMOVE

**Dependency:** Builds on 1.1 (needs FP taxonomy to classify each keyword's error pattern).

#### 1.4 Error Distribution Summary (Complexity: Low)
**What:** Summary statistics that answer the question "If I fix error type X, how many FPs go away?"

**Minimum outputs:**
- FP count by error type (stacked bar chart)
- FP count by triggering keyword (sorted bar, top 10 most harmful keywords)
- FP count by topic category (already exist in validation_results.json, but needs visual format)
- FN count by error type
- "Lowest effort, highest impact" ranking: for each keyword or pattern change, estimated FP reduction vs risk of creating new FNs

**Dependency:** Builds on 1.1 and 1.3.

### Differentiators

Features that distinguish a thorough error analysis from a superficial one. Not strictly required, but they enable faster or more principled classifier improvement.

#### 1.5 Confidence-Conditioned Error Analysis (Complexity: Low)
**What:** Stratify FP/FN rates by the annotator's confidence score (available as a 1-5 field in the annotation data). Are FPs concentrated in low-confidence annotations?

**Why valuable:** If most FPs are in confidence-3-and-below posts, then the "core" (432-post) subset may already be cleaner than full set. Conversely, if FPs are in confidence-5 posts, the errors are clear and the classifier is genuinely wrong about obvious cases -- a worse sign.

**Implementation:** Simple cross-tabulation of fp/fn by confidence bin.

#### 1.6 Embedding-Space Error Visualization (Complexity: Medium)
**What:** Use sentence embeddings (e.g., all-MiniLM-L6-v2 from sentence-transformers) to embed all 600 labeled posts. Plot TP/FP/FN/TN in 2D (UMAP or PCA). Inspect whether FPs cluster in specific regions of semantic space.

**Why valuable:** If FPs form a semantic cluster, that cluster tells you what kind of content is systematically misclassified. If they are diffuse, errors are idiosyncratic and harder to fix with dictionary changes alone.

**Implementation:** Offline, single script. Uses `sentence-transformers` ~300MB model. UMAP for dimensionality reduction. Color by true/pred label.

#### 1.7 Keyword Overlap Analysis (Complexity: Low)
**What:** For each post flagged as transit, count how many distinct keywords/topics fired. Do FPs tend to be posts where only 1 keyword fired (weak signal) while TPs tend to have multiple keyword hits?

**Hypothesis:** Posts where "car" fires alone are often FPs (generic mention). Posts where "car" + "traffic" + "commute" fire together are more likely TPs.

**Implementation:** Already computable from existing data (combine `classify_topics.py` keyword matching logic with annotation labels).

### Anti-Features

Features that should NOT be included in the error diagnosis phase.

#### Full LDA Topic Model Re-fit
**Why avoid:** LDA is already in the pipeline (`classify_topics.py --skip-lda`) and has been run (K=11 best topic model exists). The LDA topics (Topic 6 = transit, Topic 11 = car+traffic) are useful as a cross-check but re-running LDA on the 600 labeled posts will not produce actionable error categories. LDA generates coarse themes, not error taxonomies. Error diagnosis requires human judgment, not another unsupervised model.

#### Automated FP Classification via Another ML Model
**Why avoid:** Using a second classifier to predict "is this FP?" creates a circular dependency -- the new classifier would have the same weaknesses as the original one. FP categorization requires human reasoning about intent and context (Is this post ABOUT transit or just MENTIONING transit?). That is a semantic judgment, not a pattern-matching task.

#### Full Re-annotation of All Errors by Multiple Annotators
**Why avoid:** Single-annotator FP categorization is sufficient for diagnosis. The goal is to find systematic error patterns, not to produce publishable inter-rater reliability. Multiple annotators on FP types would be a Phase 2 (improvement) concern if the improvement strategy involves training a supervised model.

---

## Workstream 2: Classification Improvement Pipeline

### Strategic Context

The current dictionary makes 72 FPs and 29 FNs on 600 posts. The improvement strategy must navigate a fundamental tradeoff:

- **Improving precision** (reducing FPs) will almost certainly reduce recall (increase FNs) -- the question is by how much.
- The paper needs precision >= 0.75. It currently only needs recall >= 0.75 (target met at 0.81, some room to sacrifice).
- Loss of 0.06 recall = approximately 9% of transit posts lost. Loss of 0.12 precision = 12 fewer FPs per 100 predicted transit posts.

**Key decision point:** Which improvement approach to take. The three options below are mutually exclusive at the pipeline level but could be combined at the decision level (e.g., use approach A for the main analysis, approach B for robustness).

### Table Stakes

#### 2.1 Decision: Threshold Tuning on Keyword Count or Score (Complexity: Low)
**What:** Instead of "any keyword hit = transit", require N keyword hits across topics, or a weighted sum of keyword hits.

**Key decision point:** What threshold?
- N=1 (current): recall=0.81, precision=0.63
- N=2 (requires at least 2 keywords): Will improve precision but hurt recall
- Weighted: Some keywords count 1, others 0.5 (for generic words like "car", "good")

**Implementation:** Add a `--min-keywords N` parameter to the classification pipeline. Evaluate all N=1..5 on the 600 labeled posts. Produce a precision-recall curve with Wilson CIs.

**Estimated impact:** N=2 might push precision to ~0.70-0.73 but drop recall to ~0.65-0.70. Likely insufficient to reach target 0.75 alone.

**Dependency:** Needs per-keyword precision estimates (1.3) to decide which keywords to downweight vs keep.

#### 2.2 Decision: Keyword Removal or Modification (Complexity: Low-Medium)
**What:** Remove or add context restrictions for the most toxic keywords identified in 1.3.

**Approach types:**
- **Remove keyword entirely:** Only for keywords that are nearly all FP (e.g., if "positive_experience" keywords like "love", "great", "amazing" fire almost exclusively in non-transit posts)
- **Add context pattern:** E.g., change "car" to only match as `\bcar\b` within N words of a transit keyword, or negate the match if preceded by "parked my", "wash my", "fix my"
- **Add exclusion pattern:** E.g., a list of phrases that, if present, override the keyword match ("car wash", "car repair", "parking spot")

**Key decision point:** How to balance reduced FPs against risk of creating new FNs. Every keyword removal or restriction must be validated against the 29 existing FNs to ensure no currently-correct transit post becomes an FN.

**Dependency:** Heavily depends on per-keyword FP precision (1.3). The FP taxonomy (1.1) determines WHICH keywords are toxic. The FN analysis (1.2) determines whether removing a keyword would create new FNs.

#### 2.3 Decision Rule for Improvement Acceptance (Complexity: Low)
**What:** A pre-specified decision rule that determines when a proposed change is accepted. Without this, iteration could continue indefinitely.

**Minimum rule:**
1. New precision >= 0.75 (primary target)
2. New recall >= 0.70 (secondary, must not collapse)
3. Wilson CI lower bound on precision >= 0.65
4. F1 >= current F1 (0.71) -- prevents precision improvement that destroys recall
5. All improvements validated on the SAME annotation set (3 tiers can be compared, but one set must be the "official" benchmark)

### Differentiators

#### 2.4 SetFit / Sentence Transformer Fine-Tuning (Complexity: High)
**What:** Replace or augment the keyword classifier with a lightweight supervised model trained on the 600 labeled posts.

**Why this is a differentiator vs table stakes:** The keyword-tweaking approach (2.1, 2.2) is the conservative path -- it maintains interpretability and doesn't introduce new dependencies. SetFit is higher-risk but offers better potential precision.

**Evidence:** SetFit achieves ~63% accuracy with 20 samples/class (Toward Data Science, 2025). With 600 posts (~150 transit, ~450 non-transit), it would likely outperform both the keyword approach and standard BERT fine-tuning.

**Implementation path:**
```
pip install setfit
from setfit import SetFitModel
model = SetFitModel.from_pretrained("sentence-transformers/paraphrase-mpnet-base-v2")
# Train on 500 posts, test on 100 held-out
# Evaluate precision/recall/F1 on hold-out
# If meets target, integrate into pipeline
```

**Key decision point:** Train/test split on the 600 labeled posts. With only 600, every split choice matters:
- 80/20 split = 480 train, 120 test. Transit posts in test set = ~30. Wilson CI on precision becomes wide (+/- 0.12).
- Alternative: 5-fold cross-validation and report mean +/- SD.

**Risks:**
- Small training set + high-dimensional model = overfitting risk
- SetFit is a black box -- losing the "why" of individual classifications harms the paper's narrative about measurement
- Requires adding `setfit`, `sentence-transformers`, `datasets` to requirements.txt
- Inference on the full 1.5M+ post dataset may be slow (SetFit includes a transformer)

**Mitigations:**
- Use SetFit ONLY as a robustness check / supplementary classifier. Keep the (improved) keyword classifier as the primary analysis.
- Report keyword-setfit agreement rate. If both agree, claim is strengthened.
- Pre-compute embeddings for all posts, train only the classification head.

#### 2.5 Hybrid "Glass-Box" Classifier (Complexity: Medium)
**What:** Following Dobbrick et al. (2022): use keyword hit vectors as features for a logistic regression, learned from the 600 labeled posts.

**Why this is attractive for this specific problem:**
- The keyword dictionary already defines the feature space (8 topic categories, expanded to 50+ individual keyword features).
- Logistic regression assigns learned weights to each keyword, addressing the "additivity assumption" flaw (all keywords weighted equally currently).
- The model is fully interpretable: coefficients directly tell you which keywords are predictive of transit and which are noise.
- 600 labeled posts is ample for a logistic regression with ~50 binary features (rule of thumb: 10-20 observations per feature).
- Can be trained as a simple scikit-learn pipeline.

**Implementation:**
```
1. For each of 600 posts, compute binary keyword hit vector (50+ features)
2. Train LogisticRegression(C=1.0, penalty='l1') on 480 posts
3. L1 regularization drives useless keywords to zero coefficient
4. Evaluate on 120 test posts
5. If precision >= 0.75, the learned keyword weights REPLACE the current binary matching
6. Fully interpretable: the paper can report "keyword X had odds ratio Y"
```

**Risk profile:** LOWER than SetFit. Logistic regression is stable with small N, has closed-form confidence intervals, and the feature space is already human-curated. The only failure mode is if the 600 labeled posts are not representative of the full 1.5M population -- but this is equally a problem for all approaches.

**Integration:** More complex than SetFit because the pipeline currently applies keyword matching at scale (all 1.5M posts) and the logistic regression would need to be applied identically at scale.

#### 2.6 Confidence-Weighted Classification (Complexity: Low)
**What:** Instead of binary predictions, produce a continuous score or probability. The city-day panel outcome variable switches from "count of transit posts" to "sum of transit probabilities" or "weighted count".

**Why valuable for the causal analysis:**
- Reducing a continuous outcome to binary at the post level throws away information.
- An average probability of 0.7 across 10 posts = 7 expected transit posts.
- This reduces the impact of individual misclassifications on the panel-level outcome.

**Implementation:** Use the logistic regression (2.5) or SetFit (2.4) probability output instead of thresholded binary predictions. The event study outcome becomes `sum(transit_probability)` rather than `count(is_transit=1)`.

**Impact on target:** The precision target becomes a calibration target -- does the model's probability output match the empirical transit rate? Requires calibration check (Expected Calibration Error).

**Risk:** Changes the interpretation of the outcome variable. Paper currently uses `transit_share` = transit_posts / total_posts. A probability-weighted version would need careful justification.

### Anti-Features

#### Full Neural Network / Deep Learning Classifier
**Why avoid:** With 600 labeled posts, a deep learning model (BERT-base, RoBERTa, etc.) has too many parameters and will severely overfit. Standard fine-tuning of DistilBERT/RoBERTa with <600 samples underperforms SetFit (47% accuracy vs 63% per benchmarks). The complexity of GPU-dependent training, long inference times on the full dataset, and the black-box nature make this inappropriate for a project where interpretability matters for the paper's narrative about measurement.

#### Active Learning Loop (Iterative Re-annotation)
**Why avoid:** Active learning (train classifier -> find uncertain posts -> annotate more -> retrain) would produce a better classifier, but it requires the annotator to re-engage and label additional posts. The annotation task (600 posts) is already done. A new round of annotation means 2-4 more hours of human labeling. The improvement needs should be achievable with the existing 600 labels. Active learning is a Phase-40 (post-review response) option if reviewers request improved classification.

#### Multi-label Classification for All 8 Transit Subcategories
**Why avoid:** The core problem is binary (transit vs non-transit). The per-category classification precision is extremely low (micro F1=0.21) and fixing all 8 categories would require category-specific improvements that are out of scope. The subcategories are used only for the attention_reallocation_index, which is a secondary outcome. Improve binary first, then consider improving subcategories.

#### LLM-based Classification (GPT-4, Claude, etc.)
**Why avoid:** While an LLM could likely classify these posts with high accuracy, this creates a reproducibility crisis for the paper. LLM API calls are non-deterministic, expensive at scale (1.5M posts), and the model may be updated/deprecated. The paper's methodological contribution (keyword-dictionary-based measurement) would be undermined. LLM-as-judge could be a robustness check (small scale, 600 posts) but should not replace the primary classifier.

---

## Workstream 3: Re-validation Framework

### Table Stakes

#### 3.1 Standard Metrics with Appropriate Confidence Intervals (Complexity: Low)
**What Exists:** Wilson CI for precision, recall, F1. This is already computed in `validate_dictionary.py`.

**What's Needed (additions):**
- **Bootstrapped CIs** (in addition to Wilson). The non-parametric bootstrap (1000 resamples of the 600 labeled posts, recompute metrics each time) gives a distribution that doesn't rely on asymptotic normality. Report 2.5th and 97.5th percentiles.
- **Stratified bootstrap** by city or by annotation tier. Some cities may have different error rates.

#### 3.2 Performance on All Three Annotation Tiers (Complexity: Low)
**What:** Report precision/recall/F1 separately on the full 600, the strict 554, and the core 432.

**Why this matters:**
- If precision is 0.63 on full but 0.71 on core, the low-confidence posts are driving the poor performance. This suggests focusing improvements on clear-cut cases is the right strategy.
- If precision is similar across all three tiers, the errors are "real" -- even confident annotations disagree with the classifier. This favors a more aggressive improvement approach (e.g., SetFit rather than keyword tweaks).

**Implementation:** Run `validate_dictionary.py --labels annotation_labels_strict.csv` and `validate_dictionary.py --labels annotation_labels_core.csv`. Already-structured pipeline supports this.

#### 3.3 Calibration Assessment (Complexity: Low-Medium)
**What:** If the improved classifier outputs probabilities (2.6), assess calibration: do posts with probability 0.7 indeed have a ~70% chance of being transit?

**Metrics:**
- **Expected Calibration Error (ECE):** Binned calibration curve (10 bins). ECE < 0.05 is good.
- **Brier score:** Mean squared error between predicted probability and binary label.

**Dependency:** Only relevant if improvement approach produces probabilities (SetFit 2.4, Logistic Regression 2.5). Not relevant for threshold-tuned keyword classifiers (2.1, 2.2).

#### 3.4 Cross-Validation Metrics with Stability Bounds (Complexity: Low)
**What:** 5-fold stratified cross-validation of the improved classifier on the 600 labeled posts. Report mean +/- SD of precision, recall, F1 across folds.

**Why this matters more than a single train/test split:** With 600 posts, the specific 80/20 split can produce misleadingly optimistic or pessimistic results. Cross-validation gives a distribution of performance estimates.

### Differentiators

#### 3.5 Outcome Error Sensitivity for the Event Study (Complexity: High)
**What:** Directly quantify how classifier errors propagate to the event study treatment effect estimates. This is the most impactful robustness check because it speaks directly to the paper's causal claim.

**Approach:** Simulate the effect of measurement error on the event study estimates using the labeled data as ground truth.

**Implementation path:**
1. On the 600 labeled posts, compute both the "true" transit share and the "predicted" transit share per city-day (where data allows aggregation).
2. Compute the measurement error: `error = predicted_share - true_share` for each city-day.
3. Run the event study with the currently measured outcome (already done).
4. Run the event study with a **corrected** outcome: `transit_share - average_error` (bias-corrected estimate).
5. If the event study treatment effect is robust to this correction, classifier errors are not driving the results.
6. Additional sensitivity: adjust the correction by +/- 1 SD of the error distribution.

**Alternative (more tractable):** Monte Carlo sensitivity analysis.
1. Bootstrap the 600 labeled posts 1000 times.
2. For each bootstrap sample, compute precision/recall.
3. Simulate the effect on the city-day panel: add random noise to the transit count proportional to 1-precision of the bootstrap sample.
4. Re-run the event study with each simulated panel.
5. Report the distribution of treatment effect estimates across simulations.

**This is a differentiator because:** Most papers either validate the classifier OR run the causal analysis. Connecting the two -- showing how classification error bounds map to causal effect bounds -- is methodologically novel and strengthens the paper's contribution.

**Implementation complexity:** High. Requires the `scripts/event_study_main.py` to accept alternative outcome variables. Current architecture hardcodes the outcome column name. The simulation adds significant compute (1000 x event study). But the core logic is sound and the data exists.

#### 3.6 Non-Transit Placebo Outcome Test (Complexity: Medium)
**What:** Run the event study using non-transit topic counts as the outcome. If the classifier errors are random with respect to the event, FPs (which are non-transit posts) should show no event study effect.

**Why this works:** FPs in the transit category are actually non-transit posts (entertainment, housing, education, safety). If we measure the event study using, say, `entertainment_posts / total_posts` as the outcome, the classifier's FPs will follow the non-transit pattern.

**Expected result:** If classifier FPs are contaminating the transit outcome, the non-transit placebo outcomes should show either (a) no effect, or (b) an effect in the opposite direction (if transit discussion crowds out non-transit discussion).

**This connects to:** The R5 review feedback already requested a non-transit placebo outcome test (listed as a "remaining item requiring empirical work" in the Auto Paper Improvement Loop).

**Implementation:** Already partially feasible. `classify_topics.py` produces topic shares for all 8 transit categories but non-transit categories are not in the panel. Would need to add non-transit topic classification to the pipeline.

#### 3.7 Hausman-Style Misclassification Test (Complexity: High)
**What:** Adapt the Hausman et al. (1998) test for misclassification in binary dependent variables to the event study context.

**Theory:** If misclassification is non-differential (independent of treatment), the event study estimates are attenuated toward zero. If the observed estimate is significant despite attenuation, the true effect is likely larger.

**Practical implementation:**
1. Estimate the event study with the observed (error-prone) outcome.
2. Estimate the misclassification probabilities from the validation data: `p10 = FP/(FP+TN)` = probability a non-transit post is labeled transit (0.16 from current data), `p01 = FN/(FN+TP)` = probability a transit post is labeled non-transit (0.19).
3. Apply the correction: `true_effect = observed_effect / (1 - p10 - p01)`. This is a simplified version under the non-differential assumption.
4. Use the delta method or bootstrap to get corrected standard errors.

**Caveats:** This correction assumes misclassification is non-differential (same p10/p01 for all cities and time periods). If misclassification varies by city (e.g., transit vocabulary differs between NYC and Atlanta), the correction is too simple.

### Anti-Features

#### Learning Curve Analysis (Precision vs Training Set Size)
**Why avoid:** Only relevant if using SetFit/a supervised approach. Even then, with a fixed 600 labeled posts, a learning curve (showing performance at 100, 200, 300, 400, 500 samples) is informative for the method but does not change the actual performance. It is a pedagogical tool, not a validation output. Skip unless the paper needs an explicit argument for "more annotation would help."

#### Per-Category Precision Targets
**Why avoid:** The primary target is binary precision >= 0.75. The subcategories (delay_reliability, crowding_comfort, etc.) have F1 scores ranging from 0.04 to 0.35. Improving them to any meaningful level would require at least 10x more labeled data per category (the rare ones have N=1 or N=2 in the annotation set). The paper's causal claim depends on the binary outcome, not subcategory accuracy.

#### Formal Hypothesis Test Comparing Old vs New Classifier
**Why avoid:** A McNemar test (comparing paired binary predictions) or similar test would show whether the new classifier is "significantly better" than the old one. But with N=600, statistical significance does not equal practical importance. A precision improvement from 0.63 to 0.75 is practically important regardless of the p-value. Conversely, a "significant" improvement from 0.63 to 0.64 is not worth the pipeline change. Report effect sizes (delta precision, delta recall), not p-values.

---

## Feature Dependencies

```
1. Error Diagnosis (Workstream 1)
   ├── 1.1 FP Taxonomy ─────────← requires manual review of 72 FPs
   ├── 1.2 FN Taxonomy ─────────← requires manual review of 29 FNs
   ├── 1.3 Per-Keyword Precision ← depends on 1.1
   ├── 1.4 Error Distribution ──← depends on 1.3
   ├── 1.5 Confidence Analysis  ← independent (existing data)
   ├── 1.6 Embedding Viz ───────← independent (existing data)
   └── 1.7 Keyword Overlap ─────← independent (existing data)

2. Classification Improvement (Workstream 2)
   ├── 2.1 Threshold Tuning ────← depends on 1.3 (which keywords to weigh)
   ├── 2.2 Keyword Removal ─────← depends on 1.1, 1.3
   ├── 2.3 Decision Rule ───────← independent (pre-commit decision)
   ├── 2.4 SetFit ──────────────← independent (uses raw text)
   ├── 2.5 Glass-Box Hybrid ────← uses same feature space as 1.3
   └── 2.6 Probabilistic Output ← depends on 2.4 or 2.5

   ── Decision gate ──
   Choose: (2.1+2.2 = keyword improvement) OR (2.4 = SetFit) OR (2.5 = glass-box)
   These are MUTUALLY EXCLUSIVE primary strategies.
   2.6 is additive on top of any strategy.

3. Re-validation (Workstream 3)
   ├── 3.1 Bootstrapped CIs ────← independent
   ├── 3.2 Tier Comparison ─────← independent (data exists)
   ├── 3.3 Calibration ─────────← depends on 2.4/2.5 (requires probabilities)
   ├── 3.4 Cross-validation ────← independent
   ├── 3.5 Error Sensitivity ───← depends on improved classifier (from 2.x)
   ├── 3.6 Placebo Test ────────← depends on non-transit topic classification
   └── 3.7 Hausman Correction ──← depends on precision/recall of improved classifier
```

---

## Recommended MVP Sequence

Based on value-to-effort ratio:

**Phase A: Error Diagnosis (immediate, ~2-3 hours of work)**
1. 1.1 FP taxonomy (manual review of 72 FPs, ~2-4 hours)
2. 1.2 FN taxonomy (manual review of 29 FNs, ~1 hour)
3. 1.3 Per-keyword precision report (automated after taxonomy)
4. 1.5 + 1.6 + 1.7 (automated, no manual work)

**Phase B: Quick Improvement (decision within 1 day)**
5. Run 3.2 (tier comparison) to determine if full or core annotation set gives best signal
6. Implement 2.1 (threshold tuning): evaluate N=1..5 on all 3 annotation tiers
7. If threshold tuning does not reach precision >= 0.75, implement 2.5 (glass-box logistic regression)
8. Implement 2.3 (decision rule) and formally accept/reject the improved classifier

**Phase C: Causal Robustness (1-2 days of engineering)**
9. 3.5 (error sensitivity for event study): the most important robustness check
10. 3.6 (non-transit placebo test): requested by reviewers
11. 3.7 (Hausman correction): if feasible, strengthens the methodological contribution

**Defer indefinitely:**
- 2.4 SetFit (high complexity, black box, reproducibility concerns)
- Full re-annotation for active learning
- Per-category improvement for all 8 subcategories

---

## Sources

- Dobbrick et al. (2022). "Enhancing Theory-Informed Dictionary Approaches with Glass-box Machine Learning." *Communication Methods & Measures*. [DOI link](https://www.tandfonline.com/doi/full/10.1080/19312458.2021.1999913) (HIGH confidence)
- Halterman, A. "Simple political actor classification with soft dictionaries." [Blog post](https://andrewhalterman.com/post/soft-dictionaries/) (MEDIUM confidence -- blog source, verified against implementation)
- Hausman, J., Abrevaya, J., & Scott-Morton, F. M. (1998). "Misclassification of the dependent variable in a discrete-response setting." *Journal of Econometrics*. (HIGH confidence -- seminal reference)
- SetFit framework (HuggingFace). Documentation and benchmarks from [Towards Data Science](https://towardsdatascience.com/small-training-dataset-you-need-setfit-61d43c7d92f2/) (MEDIUM confidence, verified against HuggingFace docs)
- Shu, D. & Yi, G.Y. (2019). "Weighted causal inference methods with mismeasured covariates and misclassified outcomes." *Statistics in Medicine*, 38, 1835-1854. (MEDIUM confidence)
- ATE.ERROR R package. CRAN. Documentation for misclassification correction in causal inference. (MEDIUM confidence)
- Yacouby, R. & Axman, D. (2020). "Probabilistic Extension of Precision, Recall, and F1." *Eval4NLP Workshop @ ACL 2020*. [ACL Anthology](https://aclanthology.org/2020.eval4nlp-1.9/) (MEDIUM confidence)
- South et al. (2010). "Analysis of False Positive Errors of an Acute Respiratory Infection Text Classifier due to Contextual Features." *PMC*. [PMC link](https://pmc.ncbi.nlm.nih.gov/articles/PMC3041533/) (MEDIUM confidence -- clinical NLP domain, generalizable error taxonomy)
- Existing project validation results: `data/outputs/validation_results.json` (HIGH confidence -- actual project data)
- Existing annotation data: `data/derived/annotation_labels.csv` and subsets (HIGH confidence -- actual project data)
