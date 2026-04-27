# Testing Patterns

**Analysis Date:** 2026-04-23

## Test Framework

**Runner:**
- No formal test framework configured
- No test runner (no `pytest`, `unittest`, `nosetests`, or similar)
- No test configuration files (`pytest.ini`, `setup.cfg`, `pyproject.toml` test section)

**Assertion Library:**
- Standard Python `assert` statements used inline within analysis scripts
- `numpy.testing.assert_allclose` not observed
- No dedicated assertion patterns

**Run Commands:**
```bash
# No test commands exist
# Scripts are validated by running them directly:
python scripts/event_study_main.py
python scripts/rdd_main_analysis.py
python scripts/robustness_checks.py
```

## Test File Organization

**Location:**
- No test files exist anywhere in the project
- No `tests/`, `test/`, `__tests__/`, or `spec/` directories
- No co-located test files (e.g. `test_event_study.py` alongside `event_study_main.py`)

**Naming:**
- Not applicable -- no test files

**Structure:**
```
scripts/           # Analysis scripts (no test counterparts)
paper/             # LaTeX paper source
data/              # Data files
output/            # Analysis outputs (JSON, CSV)
paper/figures/     # Generated figures
```

## Test Structure

**Suite Organization:**
- Not applicable -- no formal test suites

**Patterns:**
- Validation is embedded within analysis scripts as statistical robustness checks
- Results are validated by comparing against expected statistical properties (e.g. pre-trend coefficients should be zero, permutation p-values should reflect true null distribution)
- Output JSON files serve as checkpoints for manual review

## Mocking

**Framework:** None

**Patterns:**
- No mocking framework used
- No test doubles, fixtures, or mocks
- Analysis scripts operate on real data files

**What to Mock:**
- Not applicable

**What NOT to Mock:**
- Not applicable

## Fixtures and Factories

**Test Data:**
- `scripts/sample_pmfi_posts.py` generates validation samples: 25 posts per mobility dimension for manual review
- Data located in `data/` directory (CSV, Parquet formats)
- Event definitions in JSON format within analysis scripts

**Location:**
- `data/` -- input datasets
- `output/` -- analysis results (JSON, CSV, PNG)
- No dedicated test fixtures directory

## Coverage

**Requirements:** None enforced. No coverage tooling configured.

**View Coverage:**
```bash
# Not applicable -- no coverage tooling
```

## Test Types

**Unit Tests:**
- Not present. No individual function-level tests exist.
- Functions like `_triangular_kernel()`, `_compute_ik_bandwidth()`, `_llr_triangular()`, `spearman_corr()`, `permutation_pvalue()` have no unit tests.

**Integration Tests:**
- Not present in formal sense. End-to-end script execution serves as integration validation.

**E2E Tests:**
- Not used. Each script is run manually to regenerate outputs.

## Validation Approaches

### Statistical Robustness Checks

The project relies entirely on statistical validation methods embedded within analysis scripts, rather than traditional software tests.

**Permutation Inference:**
- `scripts/event_study_main.py`: `permutation_inference()` runs 500 placebo-date permutations
- Randomly reassigns event dates within each city's time series (excluding +/-7 day windows)
- Computes permutation p-value as fraction of placebo estimates exceeding actual estimate
- Seeds fixed at `SEED = 42` for reproducibility

**Wild Cluster Bootstrap:**
- `scripts/event_study_main.py`: `wild_cluster_bootstrap_full()` implements Webb (2023) six-point distribution
- 1,000 bootstrap replications resampling at city-cluster level
- Specifically designed for few-cluster setting (G=9 cities)

**Pre-Trend Falsification:**
- `scripts/event_study_main.py`: `_joint_pretrend_test()` -- binomial sign test + joint Wald test
- Tests that all pre-event coefficients are jointly zero
- `scripts/heterogeneity_analysis.py`: `joint_pretrend_test()` -- duplicated implementation

**Leave-One-Out Sensitivity:**
- `scripts/event_study_main.py`: `leave_one_city_out_event_study()` -- sequentially excludes each city
- Verifies effect is not driven by a single influential city
- Reports Day-0 coefficient and p-value for each exclusion

**Window Sensitivity:**
- `scripts/event_study_main.py`: `window_sensitivity()` -- tests four event windows
- Windows: [-14,+14], [-21,+21], [-28,+28], [-35,+35]
- Verifies Day-0 coefficient stability across window choices

**McCrary Density Test:**
- `scripts/rdd_main_analysis.py`: `mccrary_density_test()` -- checks for manipulation of forcing variable
- Validates that event dates are not strategically selected

**Placebo Cutoff Test:**
- `scripts/rdd_main_analysis.py`: `placebo_cutoff_test()` -- tests fake cutoffs at shifted dates
- `scripts/heterogeneity_analysis.py`: `placebo_event_study()` -- falsification with shifted cutoffs

**Covariate Continuity Test:**
- `scripts/rdd_main_analysis.py`: `covariate_continuity_test()` -- verifies pre-treatment covariate balance

**Changepoint Detection Cross-Validation:**
- `scripts/changepoint_detection.py`: `match_changepoints_to_events()` -- validates PELT-detected changepoints against known events
- Computes hit rate and false positive rate
- Tests multiple penalty selection methods (BIC, AIC, manual)

**LDA Topic Modeling Validation:**
- `scripts/classify_topics.py`: `compute_coherence()` -- UMass coherence score for topic quality
- Compares keyword-dictionary classification against unsupervised LDA topics

**Component Sensitivity:**
- `scripts/robustness_checks.py`: Tests alternative composite construction methods
- Year-split robustness: validates results hold across different time periods

**Multi-Bandwidth Robustness:**
- `scripts/rdd_main_analysis.py`: Tests RDD across multiple bandwidth specifications

### Data Quality Validation

**Panel Construction Validation:**
- `scripts/build_city_day_panel.py` (referenced in `scripts/event_study_main.py`): validates required columns, fills missing dates, generates summary JSON with data statistics
- Summary statistics output includes observation counts, date ranges, missingness reports

**Keyword Classification Validation:**
- `scripts/sample_pmfi_posts.py`: generates stratified random samples (25 per category) for manual coding verification
- `scripts/classify_topics.py`: keyword dictionary developed through iterative refinement on 500-post random sample

**Data Provenance:**
- JSON output files record analysis parameters alongside results
- `_null_result()` pattern ensures partial failures are documented rather than silently dropped

## Reproducibility Measures

**Random Seed Control:**
- `SEED = 42` defined as module-level constant in all stochastic scripts:
  - `scripts/event_study_main.py`
  - `scripts/rdd_main_analysis.py`
  - `scripts/heterogeneity_analysis.py`
  - `scripts/robustness_checks.py`
- Seeds set before every stochastic operation: `np.random.seed(SEED)`

**JSON Output Serialization:**
- All analysis scripts output structured JSON results to `output/` directory
- `_nan_to_serializable()` converts numpy types to native Python for JSON compatibility
- JSON outputs include: method name, parameters, coefficients, p-values, sample sizes, status flags
- Enables programmatic verification of results without re-running analysis

**Fixed Parameters:**
- `ALPHA = 0.05` -- significance level
- `MIN_OBS_PER_SIDE = 5` -- minimum observations for RDD estimation
- Bootstrap iterations: `B = 1000` (wild cluster bootstrap)
- Permutation iterations: `N = 500`

**CLI Arguments for Reproducibility:**
- `scripts/rdd_main_analysis.py` uses `argparse` with `--seed`, `--max-window`, `--outcomes`, `--method`, `--skip-plots`
- Allows controlled variation of parameters for sensitivity analysis

## Statistical Validation Pipeline

**Primary identification strategy validation (stacked event study):**
1. Pre-trend joint test (falsification) -- `scripts/event_study_main.py`
2. Permutation inference (500 iterations) -- `scripts/event_study_main.py`
3. Wild cluster bootstrap (1,000 iterations) -- `scripts/event_study_main.py`
4. Leave-one-city-out sensitivity -- `scripts/event_study_main.py`
5. Window sensitivity (4 windows) -- `scripts/event_study_main.py`
6. Conley spatial-temporal HAC standard errors -- `scripts/event_study_main.py`

**Supplementary strategy validation (RDD):**
1. McCrary density test -- `scripts/rdd_main_analysis.py`
2. Covariate continuity test -- `scripts/rdd_main_analysis.py`
3. Placebo cutoff test -- `scripts/rdd_main_analysis.py`
4. Multi-bandwidth robustness -- `scripts/rdd_main_analysis.py`
5. Donut-hole specification -- `scripts/rdd_main_analysis.py`
6. Random effects meta-analysis across events -- `scripts/rdd_main_analysis.py`

**Heterogeneity and moderation validation:**
1. WLS regression with inverse-variance weights -- `scripts/heterogeneity_analysis.py`
2. Spearman rank correlation (robust to outliers, N=18) -- `scripts/heterogeneity_analysis.py`
3. Event-type subgroup analysis -- `scripts/heterogeneity_analysis.py`
4. Attention crowding test (14/18 events show no total volume change) -- `scripts/heterogeneity_analysis.py`

**Robustness checks:**
1. Spearman correlations for composite validity -- `scripts/robustness_checks.py`
2. Permutation p-values for composite indices -- `scripts/robustness_checks.py`
3. Leave-one-out correlation analysis -- `scripts/robustness_checks.py`
4. Component sensitivity (alternative composite construction) -- `scripts/robustness_checks.py`
5. Year-split robustness -- `scripts/robustness_checks.py`

## Coverage Gaps

**Untested utility functions:**
- `_nan_to_serializable()` -- recursive type conversion, no unit test for edge cases (nested dicts, inf, -inf)
- `_triangular_kernel()` -- mathematical function, no test verifying output values
- `_compute_ik_bandwidth()` -- Imbens-Kalyanaraman bandwidth, no test against known result
- `_llr_triangular()` -- local linear regression, no test against benchmark dataset
- `scale_sizes()` in `paper_plot_style.py` -- normalization function, no test

**Untested data pipelines:**
- Data loading and cleaning steps in all scripts
- Keyword classification pipeline in `scripts/classify_topics.py` -- no automated validation against gold standard
- Panel construction -- no schema validation or assertion checks on output

**Missing validation:**
- No cross-validation between RDD and event study estimates
- No automated comparison of regenerated outputs against stored baselines
- No smoke tests to verify scripts run end-to-end without error
- No CI/CD to catch regressions when scripts or data change

---

*Testing analysis: 2026-04-23*
