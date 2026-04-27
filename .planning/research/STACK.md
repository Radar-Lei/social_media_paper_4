# Technology Stack: Classification Error Analysis and Improvement

**Project:** Social Media Paper 4 -- Classification Improvement
**Researched:** 2026-04-27

## Current Stack (will remain in place)

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Python | >=3.9 | All data processing and analysis | Existing codebase standard |
| pandas | >=1.5 | Data manipulation, panel construction | Existing pipeline standard |
| numpy | >=1.24 | Numerical operations | Existing pipeline standard |
| scikit-learn | >=1.2 | LDA topic modeling, evaluation metrics | Already in requirements.txt |
| scipy | >=1.10 | Statistical computations | Already in requirements.txt |
| matplotlib | >=3.7 | Visualization | Already in requirements.txt |
| nltk | >=3.8 | Text preprocessing | Already in requirements.txt |
| statsmodels | >=0.14 | OLS regression in event study | Already in requirements.txt |

## Improvement Stack -- Core

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| scikit-learn LogisticRegression | >=1.2 | Glass-box hybrid classifier (FEATURES 2.5) | L1 regularization for feature selection, predict_proba for continuous output, well-tested on binary features |
| sentence-transformers | >=2.2 | Embedding space visualization (FEATURES 1.6) and SetFit (FEATURES 2.4) | Best quality sentence embeddings for Reddit-style text; all-MiniLM-L6-v2 is fast and 80MB |

## Improvement Stack -- Optional

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| setfit | >=1.0 | Few-shot fine-tuning classifier (FEATURES 2.4) | Optimized for 100-1000 labeled samples, outperforms BERT fine-tuning in this regime |
| umap-learn | >=0.5 | Embedding visualization dimensionality reduction (FEATURES 1.6) | Better than PCA for text embedding visualization; preserves local structure |
| R + ATE.ERROR | >=1.0.0 | Hausman-style misclassification correction (FEATURES 3.7) | The only well-documented package for outcome misclassification correction in causal inference (CRAN) |
| R + COMBO | 2025 | Alternative misclassification correction (FEATURES 3.7) | Likelihood-based, does not require gold standard; arXiv 2025 |

## Yes/No/Maybe

| Approach | Decision | Rationale |
|----------|----------|-----------|
| Keyword threshold tuning (FEATURES 2.1) | YES -- Phase B | First thing to try; trivial implementation, immediate evaluation on existing data |
| Keyword removal/modification (FEATURES 2.2) | YES -- Phase B | Depends on per-keyword precision from Phase A; can be done in a few hours |
| Glass-box logistic regression (FEATURES 2.5) | YES -- Phase B if threshold tuning fails | Best risk/reward: interpretable, proper sample size, addresses the additivity assumption |
| SetFit fine-tuning (FEATURES 2.4) | MAYBE -- Phase B last resort | Higher complexity, black box, reproducibility concerns. Use only if glass-box fails to reach target |
| Deep learning (BERT, RoBERTa) | NO | Overfits on 600 samples; underperforms SetFit in this regime |
| Active learning loop | NO | Requires re-annotation effort; 600 labels should suffice |
| LLM-based classification | NO | Non-deterministic, expensive at 1.5M scale, reproducibility issues |
| Per-category improvement | NO | Binary precision is the priority; subcategories have 1-50 examples each |

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| ML approach | Glass-box logistic regression (FEATURES 2.5) | SetFit (FEATURES 2.4) | SetFit is a black box with no interpretable feature weights; key for the paper's measurement narrative |
| ML approach | Glass-box logistic regression (FEATURES 2.5) | Random Forest / XGBoost | No advantage over logistic regression for binary features; harder to interpret coefficients |
| Threshold tuning | Per-keyword weighted threshold | Global N-keyword threshold | Global threshold treats all keywords equally; per-keyword weights are more precise |
| Regression penalty | L1 (Lasso) | L2 (Ridge), ElasticNet | L1 drives useless keywords to zero coefficient, automatically performing keyword selection |
| Causal correction | Hausman-style with bootstrap SEs | ATE.ERROR R package | ATE.ERROR requires importing R into a Python pipeline; Hausman correction can be implemented in numpy/scipy directly |

## Installation

```bash
# Core additions for improvement pipeline
pip install scikit-learn>=1.2

# For visualization (Phase A)
pip install sentence-transformers>=2.2 umap-learn>=0.5

# Optional -- only if SetFit approach is chosen
pip install setfit>=1.0 datasets>=2.0

# The existing requirements.txt already covers pandas, numpy, scipy, matplotlib, nltk, statsmodels
```

## Sources

- SetFit benchmarks: "Small Training Dataset? You Need SetFit" (Towards Data Science, 2025) -- verified against HuggingFace SetFit documentation (MEDIUM confidence)
- scikit-learn LogisticRegression docs: L1 penalty supports binary features well with sample sizes > 10x feature count (HIGH confidence -- official docs pattern)
- ATE.ERROR CRAN package: v1.0.0, documentation covers outcome misclassification correction for ATE estimation (MEDIUM confidence)
- Dobbrick et al. (2022): Glass-box approach combining dictionary features with logistic regression (HIGH confidence -- peer-reviewed, Communication Methods & Measures)
