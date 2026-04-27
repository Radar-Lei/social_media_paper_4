# Codebase Concerns

**Analysis Date:** 2026-04-23

## Data Concerns

### External Data Dependency via Symlink

- Issue: The primary data file `data/raw/reddit_merged.parquet` is a symlink pointing to `/Users/leida/Cline/social_media_paper_2/data/processed/reddit_merged.parquet` -- an entirely separate project directory. If that directory is moved, deleted, or its data format changes, the entire pipeline breaks silently or crashes.
- Files: `README.md` (documents the symlink), `data/raw/reddit_merged.parquet` (symlink target)
- Impact: Complete pipeline failure on any machine where the symlink target does not exist. No validation that the target file matches expected schema.
- Fix approach: Copy the parquet file into this project's `data/raw/` as a regular file, or implement a checksum-verified download step. Add schema validation at the top of `build_pmfi_panel.py` to fail early with a clear error message if columns are missing.

### No Data Schema Validation

- Issue: None of the scripts validate that input parquet files have the expected columns before processing. If the upstream data format changes (e.g., column rename from `subreddit` to `community`), scripts will fail deep in processing with cryptic KeyErrors.
- Files: `scripts/build_pmfi_panel.py` (line ~130, reads parquet directly), `scripts/classify_topics.py`, `scripts/sample_pmfi_posts.py`
- Impact: Silent data corruption or late-stage crashes that waste compute time.
- Fix approach: Add a `validate_schema()` function in `pmfi_config.py` that checks required columns exist and have expected dtypes. Call it at the start of every script that reads the parquet file.

### Hardcoded Census Year

- Issue: `fetch_acs_city_metrics.py` hardcodes `YEAR = "2023"` at module level. If ACS data for 2023 is revised or the user needs a different year, it requires editing the source file.
- Files: `scripts/fetch_acs_city_metrics.py` (line ~25)
- Impact: Inflexible for longitudinal studies or data updates. No argparse override.
- Fix approach: Add `--year` argument via argparse with default "2023", matching the pattern used in `build_city_day_panel.py`.

### API Calls Without Rate Limiting

- Issue: `fetch_epa_cbsa_metrics.py` and `fetch_ntd_city_metrics.py` make HTTP requests to federal APIs with no retry logic, no rate limiting, no timeout, and no exponential backoff. If the API is slow or returns 429/503, the script will fail or hang indefinitely.
- Files: `scripts/fetch_epa_cbsa_metrics.py` (line ~13, API call section), `scripts/fetch_ntd_city_metrics.py` (line ~11)
- Impact: Scripts crash on transient network errors. No automatic recovery.
- Fix approach: Wrap `requests.get()` calls in a retry helper using `tenacity` or a manual loop with `time.sleep()` and status code checking. Add explicit `timeout=30` to all `requests.get()` calls.

---

## Reproducibility Concerns

### Hardcoded Absolute Paths in 10+ Scripts

- Issue: The majority of scripts use `ROOT = Path("/Users/leida/Cline/social_media_paper_4")` as a hardcoded absolute path. This makes the project non-portable: it cannot run on any other machine or in any other directory without editing every script.
- Files with hardcoded paths:
  - `scripts/build_pmfi_panel.py` (line 12)
  - `scripts/fetch_acs_city_metrics.py` (line 13)
  - `scripts/fetch_epa_cbsa_metrics.py` (line 13)
  - `scripts/fetch_ntd_city_metrics.py` (line 11)
  - `scripts/analyze_pmfi_structure.py` (line 13)
  - `scripts/sample_pmfi_posts.py` (line 12)
  - `scripts/paper_plot_style.py` (line 12)
  - `scripts/robustness_checks.py` (line ~12)
  - `scripts/analyze_relocation_subset.py` (line ~12)
- Files with portable paths (correct pattern):
  - `scripts/build_city_day_panel.py` (line 25): `ROOT = Path(__file__).resolve().parent.parent`
  - `scripts/classify_topics.py` (line 55): same portable pattern
  - `scripts/changepoint_detection.py` (line 33): same portable pattern
  - `scripts/rdd_main_analysis.py`, `scripts/event_study_main.py`, `scripts/heterogeneity_analysis.py`: same portable pattern
- Impact: Project is tied to one user's machine. Other researchers cannot reproduce results without modifying source files.
- Fix approach: Replace all `ROOT = Path("/Users/...")` with `ROOT = Path(__file__).resolve().parent.parent`. This is already the pattern used in newer scripts. Alternatively, use a `.env` file with `PROJECT_ROOT` and load it via `python-dotenv`.

### Unpinned Dependencies in requirements.txt

- Issue: `requirements.txt` lists only 7 packages with zero version pins: `pandas`, `numpy`, `pyarrow`, `requests`, `matplotlib`, `seaborn`. No `==` or `>=` constraints. A future `pip install -r requirements.txt` could install incompatible major versions.
- Files: `requirements.txt`
- Impact: Reproducibility breaks over time as packages release breaking changes. The project uses numpy APIs that changed between 1.x and 2.x (e.g., `np.float_` deprecation), scipy functions, statsmodels, sklearn, and others.
- Fix approach: Run `pip freeze > requirements.txt` on the working environment, then trim to only direct dependencies. Pin all versions with `==`. Alternatively, use `pip-compile` from `pip-tools` for a maintained lockfile.

### Missing Dependencies in requirements.txt

- Issue: The following packages are imported by scripts but NOT listed in `requirements.txt`:
  - `scipy` -- used in `rdd_main_analysis.py`, `event_study_main.py`, `changepoint_detection.py`
  - `statsmodels` -- used in `event_study_main.py` (WLS regression)
  - `scikit-learn` (`sklearn`) -- used in `classify_topics.py` (LDA via CountVectorizer, LatentDirichletAllocation)
  - `nltk` -- used in `classify_topics.py` (tokenization, stopwords)
  - `ruptures` -- used in `changepoint_detection.py` (PELT algorithm)
  - `rdrobust` -- used in `rdd_main_analysis.py`
  - `rddensity` -- used in `rdd_main_analysis.py`
  - `contextily` -- used in `make_publication_figures.py`
  - `geopandas` -- used in `make_publication_figures.py`
  - `wordcloud` -- potentially used in `classify_topics.py`
- Files: `requirements.txt`, multiple scripts as listed above
- Impact: A fresh environment setup will fail at import time. Error messages will be opaque ("ModuleNotFoundError: No module named 'ruptures'").
- Fix approach: Add all missing direct dependencies with pinned versions to `requirements.txt`.

### No Random Seed Standardization

- Issue: Some scripts use `np.random.seed(42)` (legacy global seed), while `robustness_checks.py` uses `np.random.default_rng(42)` (modern per-instance RNG). Mixing these approaches means seed control is inconsistent and not thread-safe.
- Files: `scripts/robustness_checks.py` (uses `default_rng`), `scripts/event_study_main.py`, `scripts/rdd_main_analysis.py`, `scripts/heterogeneity_analysis.py` (use `np.random.seed`)
- Impact: Results may not be exactly reproducible across different numpy versions or execution orders. The legacy `np.random.seed` affects global state.
- Fix approach: Standardize on `np.random.default_rng(SEED)` everywhere. Pass the RNG instance as a parameter to any function that uses randomness.

### Implicit Script Execution Order

- Issue: The README documents the run order for only the first 3 scripts. The full pipeline has 15+ scripts with undocumented interdependencies. For example, `rdd_main_analysis.py` requires output from `build_pmfi_panel.py` and `build_city_day_panel.py`, but this is not documented anywhere.
- Files: `README.md`, all scripts in `scripts/`
- Impact: A new researcher cannot determine the correct execution order without reading every script's input/output paths.
- Fix approach: Create a `scripts/PIPELINE.md` or `Makefile` that documents the full DAG of script dependencies. At minimum, add header comments to each script listing its prerequisites.

### No `.gitignore` File

- Issue: The project has no `.gitignore`. This means `__pycache__/`, `.DS_Store`, derived parquet files, generated figures, and potentially large data files could be committed to version control.
- Files: Project root (missing file)
- Impact: Repository bloat, accidental commitment of derived data or OS artifacts, potential data leakage.
- Fix approach: Add a `.gitignore` excluding `__pycache__/`, `*.pyc`, `.DS_Store`, `data/`, `output/`, `figures/`, `*.parquet`, `*.csv` (except small reference files).

---

## Code Quality Concerns

### Massive Code Duplication Across Analysis Scripts

- Issue: The following utility functions are copy-pasted across multiple scripts instead of being extracted into a shared module:
  - `_triangular_kernel()` -- duplicated in `rdd_main_analysis.py`, `heterogeneity_analysis.py`, `event_study_main.py`, `changepoint_detection.py`
  - `_llr_triangular()` (triangular kernel local linear regression) -- duplicated in `rdd_main_analysis.py`, `heterogeneity_analysis.py`, `event_study_main.py`
  - `_nan_to_serializable()` -- duplicated in `rdd_main_analysis.py`, `heterogeneity_analysis.py`, `event_study_main.py`
  - `_apply_plot_style()` -- duplicated in `rdd_main_analysis.py`, `heterogeneity_analysis.py`, `event_study_main.py`, `changepoint_detection.py`
  - `_wls_regression()` -- duplicated in `event_study_main.py`, `heterogeneity_analysis.py`
  - `CITY_NAME_MAP` dictionary -- duplicated in at least 4 scripts (`changepoint_detection.py`, `rdd_main_analysis.py`, `event_study_main.py`, `heterogeneity_analysis.py`)
- Files: `scripts/rdd_main_analysis.py`, `scripts/event_study_main.py`, `scripts/heterogeneity_analysis.py`, `scripts/changepoint_detection.py`
- Impact: Bug fixes must be applied in 3-4 places. Behavior can silently diverge between copies. Increases maintenance burden by 3-4x for these utilities.
- Fix approach: Create `scripts/_utils.py` (or `scripts/shared/`) containing all shared functions. Import from the shared module in each script. The `CITY_NAME_MAP` should live in `pmfi_config.py` and be imported everywhere.

### Regex Pattern Duplication

- Issue: `analyze_relocation_subset.py` duplicates regex patterns from `pmfi_config.py` inline instead of importing them. This means if patterns are updated in `pmfi_config.py`, the relocation analysis will use stale patterns.
- Files: `scripts/analyze_relocation_subset.py`, `scripts/pmfi_config.py`
- Impact: Analyses can produce inconsistent results if patterns are updated in one place but not the other.
- Fix approach: Import `DIMENSION_PATTERNS` and `MOBILITY_PATTERN` from `pmfi_config.py` in `analyze_relocation_subset.py`.

### Monolithic Script Sizes

- Issue: Three scripts are extremely large, each containing multiple distinct analyses that should be separate modules:
  - `scripts/event_study_main.py`: ~2418 lines (stacked event study + permutation inference + ITS + RDD falsification + leave-one-out + window sensitivity + wild bootstrap)
  - `scripts/heterogeneity_analysis.py`: ~2049 lines (7 distinct heterogeneity analyses each with their own plotting)
  - `scripts/rdd_main_analysis.py`: ~1797 lines (RDD + McCrary test + bandwidth selection + placebo tests + sensitivity)
  - `scripts/rdd_robustness.py`: very large (could not be fully read, estimated 3000+ lines)
- Files: As listed above
- Impact: Difficult to navigate, test, or review. High cognitive load for any modification. Merge conflicts are likely if multiple people work on the project.
- Fix approach: Break each monolith into a package. For example, `scripts/rdd/` with `__init__.py`, `bandwidth.py`, `estimation.py`, `plotting.py`, `robustness.py`. The main script would become a thin CLI entry point importing from the package.

### Stub Function in Production Code

- Issue: `wild_cluster_bootstrap()` in `event_study_main.py` is a documented stub that prints a warning and returns `None`, directing users to call `wild_cluster_bootstrap_full()` instead. If any code path calls the stub, it will silently produce no results.
- Files: `scripts/event_study_main.py` (stub function location)
- Impact: Silent failure if the stub is called. Downstream code that expects a result dict gets `None`, potentially causing confusing errors later.
- Fix approach: Either remove the stub entirely and rename `wild_cluster_bootstrap_full()` to `wild_cluster_bootstrap()`, or raise `NotImplementedError` instead of returning `None`.

### NLTK Downloads at Import Time

- Issue: `classify_topics.py` runs `nltk.download('punkt')` and `nltk.download('stopwords')` at module level (lines 42-46). This means simply importing the module triggers network downloads, which will fail in offline environments or CI pipelines.
- Files: `scripts/classify_topics.py` (lines 42-46)
- Impact: Script fails in air-gapped environments. Download prompts can interfere with automated runs. Re-downloads on every import even if data already exists.
- Fix approach: Move NLTK downloads into a `setup_nltk()` function called explicitly from `main()`, with a `try/except` that checks if data already exists before downloading. Add a `--skip-download` flag.

### Inconsistent CLI Interface Design

- Issue: Scripts have inconsistent CLI patterns. Some use argparse with `--start`, `--end`, `--input`, `--output` flags (e.g., `build_city_day_panel.py`). Others use argparse with minimal flags. Many have no argparse at all and rely on editing hardcoded constants in the source file (e.g., `build_pmfi_panel.py`, `fetch_acs_city_metrics.py`, `analyze_pmfi_structure.py`).
- Files: All scripts in `scripts/`
- Impact: Users must read source code to know how to configure each script. No consistent interface for pipeline automation.
- Fix approach: Establish a standard CLI pattern: every script should accept `--input`, `--output`, and analysis-specific flags via argparse. Use `pmfi_config.py` for defaults but allow CLI overrides.

---

## Security Concerns

### No Input Sanitization on File Paths

- Issue: Several scripts construct file paths from user input or data-derived strings (city names) without validation. While the risk is low in this research context, path traversal via crafted city names could write outside the project directory.
- Files: `scripts/build_pmfi_panel.py`, `scripts/analyze_pmfi_structure.py` (14 output path constants)
- Impact: Low in practice (city names come from a fixed config), but violates defense-in-depth.
- Fix approach: Validate that all constructed paths remain under the project root using `path.resolve().is_relative_to(ROOT)`.

### No Secrets Management Required

- Issue: The project uses only public APIs (Census ACS, EPA, NTD) that do not require API keys. No `.env` file or secrets are needed. This is acceptable for this project.
- Files: Not applicable
- Impact: None.
- Fix approach: No action needed. Note that if private APIs are added later, secrets must go in `.env` (which should be in `.gitignore`).

---

## Maintenance Concerns

### No Test Suite

- Issue: The project has zero test files. No `tests/` directory, no `*_test.py` files, no `test_*.py` files, no pytest or unittest configuration. Complex statistical functions (triangular kernel LLR, bandwidth selection, McCrary density test, DerSimonian-Laird meta-analysis) are verified only by visual inspection of outputs.
- Files: Entire project (missing `tests/` directory)
- Impact: Refactoring or fixing any of the duplicated utility functions risks introducing regressions that will not be caught automatically. Statistical correctness cannot be verified without tests against known values.
- Fix approach: Create `tests/` directory with:
  - `test_utils.py`: Unit tests for `_triangular_kernel`, `_llr_triangular`, `_nan_to_serializable` against known analytical values
  - `test_rdd.py`: Test RDD estimation against rdrobust package reference outputs
  - `test_pmfi.py`: Test PMFI classification logic against hand-labeled examples
  - `test_config.py`: Validate pmfi_config.py patterns match expected regex behavior

### No Version Control

- Issue: The project directory is not a git repository. There is no `.git/` directory, no commit history, no branching capability. All changes are irreversible.
- Files: Project root (missing `.git/`)
- Impact: No history of what changed when. No ability to revert broken changes. No collaboration capability. The `/gsd-plan-phase` system cannot create branches for implementation.
- Fix approach: `git init && git add -A && git commit -m "Initial commit: social media paper analysis pipeline"`. Add `.gitignore` first to exclude data files and derived outputs.

### Chinese Font Configuration in Classification Script

- Issue: `classify_topics.py` includes extra font configuration for Chinese character rendering (SimHei, Arial Unicode MS) that is unnecessary for English-language publication. This adds complexity and will fail on systems without those fonts.
- Files: `scripts/classify_topics.py` (font configuration section)
- Impact: Benign on most systems (falls back to default font), but adds unnecessary code and potential warning messages.
- Fix approach: Remove Chinese font configuration, or make it conditional on `--lang zh` flag.

### No Logging Framework

- Issue: All scripts use `print()` for status output. There is no logging framework, no log levels, no log file output. For long-running analyses (the event study and RDD scripts can take minutes to hours), there is no way to control verbosity or capture output for debugging.
- Files: All scripts in `scripts/`
- Impact: Difficult to debug production runs. Cannot distinguish between informational output and error messages programmatically.
- Fix approach: Replace `print()` calls with `logging.info()`, `logging.warning()`, `logging.error()`. Configure logging at the top of each script's `main()` function with `logging.basicConfig()`.

### Large Output Files Not Documented

- Issue: Scripts generate many intermediate and final output files (parquet, CSV, JSON, PNG, PDF) but there is no manifest or documentation of what each output contains, what script generates it, or whether it can be safely deleted and regenerated.
- Files: All scripts, `output/` and `figures/` directories
- Impact: Disk space grows without clear understanding of what can be cleaned. Difficult to know which outputs are final vs intermediate.
- Fix approach: Add an `OUTPUT_MANIFEST.md` listing each output file, its generating script, whether it is intermediate or final, and approximate size.

### rdd_robustness.py Not Fully Analyzed

- Issue: `scripts/rdd_robustness.py` was too large to read in full during this analysis (estimated 3000+ lines / 35000+ tokens). Its full contents and concerns are unknown. It likely shares the same duplication and monolith issues as the other large scripts.
- Files: `scripts/rdd_robustness.py`
- Impact: Unknown. May contain additional bugs, duplicated code, or undocumented dependencies.
- Fix approach: Read and analyze this file in a follow-up pass. Consider splitting into modules as recommended for other monolithic scripts.

---

*Concerns audit: 2026-04-23*
