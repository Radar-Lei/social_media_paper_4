# Architecture

**Analysis Date:** 2026-04-23

## Pattern Overview

**Overall:** Linear data pipeline with sequential stages: raw data ingestion, panel construction, topic classification, causal analysis (event study + RDD), heterogeneity analysis, and LaTeX paper compilation.

**Key Characteristics:**
- Pipeline-of-scripts architecture: each Python script is a standalone module with a `main()` entry point, reading from `data/` and writing back to `data/`
- Strict one-directional data flow: scripts consume upstream outputs and produce downstream inputs; no circular dependencies
- Dual analysis strategy: the project evolved from RDD (demoted to supplementary) to a stacked event study as the primary identification strategy
- Configuration centralised in `scripts/pmfi_config.py` (regex patterns, city specs, ACS variables)
- Publication-quality plotting abstracted into `scripts/paper_plot_style.py` with consistent styling

## Layers

**Data Ingestion Layer:**
- Purpose: Fetch external data (Census ACS, EPA Walkability Index, NTD transit metrics)
- Location: `scripts/fetch_acs_city_metrics.py`, `scripts/fetch_epa_cbsa_metrics.py`, `scripts/ntd_city_metrics.py`
- Contains: API clients for US Census Bureau, EPA ArcGIS REST, and data.transportation.gov
- Depends on: `scripts/pmfi_config.py` for city specs and variable codes
- Used by: `scripts/analyze_pmfi_structure.py`, `scripts/heterogeneity_analysis.py`

**Panel Construction Layer:**
- Purpose: Transform raw Reddit posts into structured city-day and city-month panels
- Location: `scripts/build_city_day_panel.py`, `scripts/build_pmfi_panel.py`, `scripts/classify_topics.py`
- Contains: Data aggregation, date filtering, keyword-based classification, LDA topic modelling
- Depends on: `data/raw/reddit_merged.parquet` (symlink to external file), `scripts/pmfi_config.py`
- Used by: All downstream analysis scripts

**Causal Analysis Layer:**
- Purpose: Implement identification strategies (stacked event study primary, RDD supplementary)
- Location: `scripts/event_study_main.py`, `scripts/rdd_main_analysis.py`
- Contains: OLS with clustered SEs, Conley SEs, permutation inference, ITS, wild cluster bootstrap, rdrobust
- Depends on: `data/derived/city_day_panel_topics.csv`, `data/derived/disruption_events.csv`
- Used by: Robustness and heterogeneity scripts

**Robustness Layer:**
- Purpose: Validate main findings with sensitivity checks
- Location: `scripts/rdd_robustness.py`, `scripts/robustness_checks.py`, `scripts/changepoint_detection.py`
- Contains: Bandwidth sensitivity, donut-hole RDD, polynomial order tests, PELT changepoint detection
- Depends on: Output of causal analysis layer plus upstream panel data
- Used by: Paper writing and reporting

**Heterogeneity Layer:**
- Purpose: Examine moderation effects across event and city characteristics
- Location: `scripts/heterogeneity_analysis.py`, `scripts/analyze_pmfi_structure.py`
- Contains: WLS moderation regressions, attention crowding analysis, perceived vs objective mismatch
- Depends on: Panel data, event-level RDD results, ACS/EPA/NTD metrics
- Used by: Paper writing

**Visualisation Layer:**
- Purpose: Generate publication-quality figures
- Location: `scripts/paper_plot_style.py`, `scripts/make_publication_figures.py`
- Contains: Shared style configuration, scatter plots, city maps, correlation heatmaps
- Depends on: Output CSV/JSON from analysis scripts
- Used by: LaTeX paper (figures copied to `paper/figures/`)

**Paper Layer:**
- Purpose: Compile the academic paper using Sage journal LaTeX template
- Location: `paper/main.tex`, `paper/sections/*.tex`, `paper/figures/latex_includes.tex`
- Contains: Document structure, academic prose, figure includes, bibliography
- Depends on: PNG figures in `paper/figures/`
- Used by: Final PDF output

## Data Flow

**Primary Pipeline:**

1. Raw data already exists at `data/raw/reddit_merged.parquet` (symlink to `social_media_paper_2/data/processed/reddit_merged.parquet`)
2. `scripts/build_city_day_panel.py` reads `reddit_merged.parquet` and produces `data/derived/city_day_panel.csv` (5,180 rows, city x date aggregation with traffic_share, day_of_week, is_holiday)
3. `scripts/classify_topics.py` reads `reddit_merged.parquet` + `city_day_panel.csv` and produces `data/derived/city_day_panel_topics.csv` (adds topic sub-category columns: delay_reliability, crowding_comfort, safety_concern, fare_cost, etc.)
4. `scripts/event_study_main.py` reads `city_day_panel_topics.csv` + `data/derived/disruption_events.csv` and produces `data/outputs/event_study_main_results.json` plus 6 figures
5. Selected figures are copied to `paper/figures/` and referenced via `paper/figures/latex_includes.tex`
6. `paper/main.tex` compiles the final PDF

**PMFI (Perceived Mobility Friction Index) Sub-Pipeline:**

1. `scripts/build_pmfi_panel.py` reads `reddit_merged.parquet` and produces `data/derived/reddit_post_labels.parquet` + `data/derived/city_month_pmfi.csv`
2. `scripts/fetch_acs_city_metrics.py`, `scripts/fetch_epa_cbsa_metrics.py`, `scripts/fetch_ntd_city_metrics.py` each produce a CSV in `data/derived/`
3. `scripts/analyze_pmfi_structure.py` correlates PMFI with ACS/EPA/NTD metrics
4. `scripts/robustness_checks.py` validates PMFI correlations with permutation tests
5. `scripts/make_publication_figures.py` generates figures for the PMFI analysis

**State Management:**
- No database; all intermediate state stored as CSV, Parquet, or JSON files in `data/derived/` and `data/outputs/`
- Scripts are idempotent: re-running overwrites outputs
- File paths are hardcoded using `ROOT = Path("/Users/leida/Cline/social_media_paper_4")` in most scripts, or `ROOT = Path(__file__).resolve().parent.parent` in later modules

## Key Abstractions

**City-Day Panel:**
- Purpose: The fundamental data structure for all causal analyses
- Examples: `data/derived/city_day_panel.csv` (base), `data/derived/city_day_panel_topics.csv` (enriched with topic shares)
- Pattern: Fixed-width panel with `city` x `date` index, zero-filled for days with no posts

**Disruption Events:**
- Purpose: Curated list of 20 transit disruption events (18 analysed)
- Examples: `data/derived/disruption_events.csv`
- Pattern: Each event has city, date, type, duration, severity, affected lines; serves as the treatment assignment

**Stacked Event Study:**
- Purpose: Primary causal identification strategy
- Implementation: `scripts/event_study_main.py` (lines 191-542)
- Pattern: For each event, extract a [-21, +21] day window around the event date; stack all event windows; run OLS with event FE and day-of-week FE; cluster SEs at event level

**Random Effects Meta-Analysis:**
- Purpose: Pool event-level RDD estimates with DerSimonian-Laird method
- Implementation: `scripts/rdd_main_analysis.py` (lines 577-693), `scripts/event_study_main.py` (lines 1149-1186)
- Pattern: Takes a list of (tau, SE) pairs, computes I-squared and tau-squared, produces pooled estimate with RE weights

**Publication Style:**
- Purpose: Consistent figure appearance across all scripts
- Implementation: `scripts/paper_plot_style.py` (lines 65-88: `apply_publication_style()`)
- Pattern: Serif fonts (STIX Two Text), 320 DPI, specific color palette (#c0392b red, #3498db blue, #2c3e50 dark blue)

## Entry Points

**`scripts/build_city_day_panel.py`:**
- Location: `scripts/build_city_day_panel.py`
- Triggers: Manual execution (`python scripts/build_city_day_panel.py`)
- Responsibilities: Reads raw Reddit data, aggregates by city x date, adds calendar variables

**`scripts/classify_topics.py`:**
- Location: `scripts/classify_topics.py`
- Triggers: Manual execution (`python scripts/classify_topics.py`)
- Responsibilities: Classifies posts into 8 topic categories, enriches city-day panel with topic shares

**`scripts/event_study_main.py` (PRIMARY ANALYSIS):**
- Location: `scripts/event_study_main.py`
- Triggers: Manual execution (`python scripts/event_study_main.py`)
- Responsibilities: Runs stacked event study, permutation inference, ITS, RDD falsification, leave-one-city-out, window sensitivity, wild cluster bootstrap; generates 6 figures; saves results JSON

**`scripts/rdd_main_analysis.py` (SUPPLEMENTARY):**
- Location: `scripts/rdd_main_analysis.py`
- Triggers: Manual execution (`python scripts/rdd_main_analysis.py`)
- Responsibilities: Per-event RDD with rdrobust/manual LLR, meta-analysis, validity tests (McCrary density, covariate continuity, placebo cutoffs), bandwidth sensitivity; generates 4 figures

**`paper/main.tex`:**
- Location: `paper/main.tex`
- Triggers: `latexmk paper/main.tex` or `pdflatex` + `bibtex` cycle
- Responsibilities: Compiles the Sage journal-format paper from section files

## Error Handling

**Strategy:** Defensive with fallbacks

**Patterns:**
- Optional dependency handling: `rdrobust` and `rddensity` are wrapped in try/except blocks; if unavailable, scripts fall back to manual implementations (`_llr_triangular`, `_compute_ik_bandwidth`, manual McCrary density test)
- NaN propagation: Extensive use of `_nan_to_serializable()` to convert numpy NaN to JSON-compatible None before writing results
- Graceful degradation: If statsmodels is missing, event_study_main.py falls back to manual OLS with hand-coded cluster-robust SEs
- Data validation: `build_city_day_panel.py` validates required columns (`city`, `created_datetime`, `is_traffic_post`) and raises ValueError on missing fields
- City name mapping: `CITY_NAME_MAP` dictionaries map between event data names (e.g., "New York") and panel data names (e.g., "New York City")

## Cross-Cutting Concerns

**Logging:** Python `logging` module with `%(asctime)s [%(levelname)s]` format in analysis scripts. Level set to INFO. Progress reported at key milestones (e.g., permutation counts, bootstrap iterations).

**Validation:** Multiple built-in validation mechanisms:
- Pre-trend tests in event study (joint Wald, binomial)
- Permutation inference for Day 0 coefficient
- McCrary density test for RDD (manipulation check)
- Covariate continuity tests at RDD cutoff
- Placebo cutoff tests at fake event dates
- Leave-one-city-out sensitivity
- Window sensitivity across [-14,+14] to [-35,+35]

**Reproducibility:** Fixed random seeds (`SEED = 42`) in all scripts. Deterministic keyword-based classification (no ML model training). Version-controlled disruption event list in CSV.

**Plot Style:** Centralised in `scripts/paper_plot_style.py`. All analysis scripts duplicate a `_apply_plot_style()` function inline with the same settings (serif fonts, 320 DPI). The PMFI figures use the shared `apply_publication_style()` from the style module.
