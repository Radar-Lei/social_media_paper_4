# External Integrations

**Analysis Date:** 2026-04-23

## APIs & External Services

**U.S. Census Bureau - ACS 5-Year Estimates:**
- Purpose: Fetch commute-mode-share and household vehicle ownership for 10 U.S. cities
- Endpoint: `https://api.census.gov/data/2023/acs/acs5`
- Client: `requests` library
- Auth: None required (public API)
- Script: `scripts/fetch_acs_city_metrics.py`
- Variables fetched: `B08201_001E`, `B08201_002E`, `B08301_001E`, `B08301_003E`, `B08301_010E`, `B08301_018E`, `B08301_019E` (defined in `scripts/pmfi_config.py` lines 32-40)
- Output: `data/derived/acs_city_metrics.csv`

**EPA Walkability Index (ArcGIS REST Service):**
- Purpose: Fetch walkability index, intersection density, employment mix, zero-auto share, jobs per household per CBSA
- Endpoint: `https://geodata.epa.gov/arcgis/rest/services/OA/WalkabilityIndex/MapServer/0/query`
- Client: `requests` library
- Auth: None required (public API)
- Script: `scripts/fetch_epa_cbsa_metrics.py`
- Fields: `NatWalkInd`, `D1A`, `D2B_E8MIXA`, `Pct_AO0`, `D2A_JPHH` (defined in `scripts/fetch_epa_cbsa_metrics.py` lines 29-35)
- Output: `data/derived/epa_cbsa_metrics.csv`

**U.S. DOT National Transit Database (NTD) via Socrata API:**
- Purpose: Fetch transit service metrics (revenue hours, revenue miles, service area population) per city
- Endpoint: `https://data.transportation.gov/resource/wwdp-t4re.json`
- Client: `requests` library
- Auth: None required (public API)
- Script: `scripts/fetch_ntd_city_metrics.py`
- Output: `data/derived/ntd_city_metrics.csv`

## Data Storage

**Databases:**
- None. All data is file-based (CSV, Parquet).

**Primary Data Source:**
- `data/raw/reddit_merged.parquet` - Symlink to `/Users/leida/Cline/social_media_paper_2/data/processed/reddit_merged.parquet`
  - Contains Reddit posts from 10 U.S. city subreddits with columns: `id`, `city`, `combined_text`, `created_datetime`, `is_traffic_post`, `score`, `num_comments`
  - This is a cross-project dependency: the raw data originates from `social_media_paper_2`

**Derived Data (pipeline intermediates):**
- `data/derived/reddit_post_labels.parquet` (~65 MB) - Per-post PMFI dimension labels
- `data/derived/city_month_pmfi.csv` - Monthly city-level PMFI panel
- `data/derived/city_day_panel.csv` - Daily city-level aggregated panel
- `data/derived/city_day_panel_topics.csv` - Daily city-level panel with topic dimensions
- `data/derived/acs_city_metrics.csv` - ACS commute metrics per city
- `data/derived/epa_cbsa_metrics.csv` - EPA walkability metrics per CBSA
- `data/derived/ntd_city_metrics.csv` - NTD transit service metrics per city
- `data/derived/disruption_events.csv` - Hand-curated transit disruption events (18 events across 10 cities, 2024-2025)

**Output Data (analysis results):**
- `data/outputs/` - JSON results files, CSV summary tables, PNG figures
- `data/outputs/figures/` - 27+ PNG figures from analysis scripts
- `paper/figures/` - Subset of selected publication figures (8 PNGs + `latex_includes.tex`)

**File Storage:**
- Local filesystem only. No cloud storage.

**Caching:**
- None. Scripts recompute from source data each run.

## Authentication & Identity

**Auth Provider:**
- None required. All APIs used are public U.S. government data endpoints.

## Monitoring & Observability

**Error Tracking:**
- None. Scripts use print statements and try/except blocks.

**Logs:**
- Console output (print statements) during script execution
- JSON summary files written to `data/outputs/` after each pipeline step

## CI/CD & Deployment

**Hosting:**
- Not applicable. Local development only.

**CI Pipeline:**
- None.

## Environment Configuration

**Required env vars:**
- None. All configuration is hardcoded in Python scripts.

**Secrets location:**
- No secrets needed. All APIs are public.

## Webhooks & Callbacks

**Incoming:**
- None.

**Outgoing:**
- None.

## Data Pipeline Flow

The project follows a linear batch pipeline with 8 stages. Each stage reads inputs and writes outputs to the `data/` directory tree.

### Stage 1: Data Acquisition (External APIs)

Three scripts fetch external data independently:

```
scripts/fetch_acs_city_metrics.py   --> data/derived/acs_city_metrics.csv
scripts/fetch_epa_cbsa_metrics.py   --> data/derived/epa_cbsa_metrics.csv
scripts/fetch_ntd_city_metrics.py   --> data/derived/ntd_city_metrics.csv
```

All three use the `requests` library to call public government APIs. City specifications are defined in `scripts/pmfi_config.py` (CITY_SPECS dict, lines 19-30).

### Stage 2: PMFI Panel Construction

```
data/raw/reddit_merged.parquet
    --> scripts/build_pmfi_panel.py
    --> data/derived/reddit_post_labels.parquet  (per-post labels)
    --> data/derived/city_month_pmfi.csv         (monthly city panel)
```

Reads the symlinked Reddit data, applies regex-based PMFI dimension classification (6 dimensions defined in `scripts/pmfi_config.py`), outputs labeled posts and aggregated panel.

### Stage 3: City-Day Panel Construction

```
data/raw/reddit_merged.parquet
    --> scripts/build_city_day_panel.py
    --> data/derived/city_day_panel.csv
```

Aggregates Reddit posts to city x day level, fills missing dates, adds time variables (day-of-week, month, holiday flags).

### Stage 4: Topic Classification

```
data/raw/reddit_merged.parquet + data/derived/city_day_panel.csv
    --> scripts/classify_topics.py
    --> data/derived/city_day_panel_topics.csv
    --> data/outputs/lda_model_summary.json
    --> data/outputs/lda_topic_words.csv
```

Combines keyword-based classification with LDA topic modeling (scikit-learn). Extends city-day panel with topic dimensions.

### Stage 5: PMFI vs. Structure Analysis

```
data/derived/city_month_pmfi.csv
  + data/derived/acs_city_metrics.csv
  + data/derived/epa_cbsa_metrics.csv
  + data/derived/ntd_city_metrics.csv
    --> scripts/analyze_pmfi_structure.py
    --> data/outputs/city_level_pmfi_vs_*.csv
    --> data/outputs/pmfi_*_correlations.json
```

Cross-references perceived mobility friction with objective urban structure metrics. Correlation analysis across 10 cities.

### Stage 6: Changepoint Detection

```
data/derived/city_day_panel_topics.csv
  + data/derived/disruption_events.csv
    --> scripts/changepoint_detection.py
    --> data/outputs/changepoint_results.csv
    --> data/outputs/changepoint_event_matching.json
    --> data/outputs/figures/changepoint_by_city.png
```

PELT/Binary Segmentation changepoint detection to validate that structural breaks in Reddit discussion align with known transit disruption events.

### Stage 7: Primary Analysis (Event Study + RDD)

```
data/derived/city_day_panel_topics.csv
  + data/derived/disruption_events.csv
  + data/derived/acs_city_metrics.csv
    --> scripts/event_study_main.py        (primary identification)
    --> scripts/rdd_main_analysis.py       (RDD supplementary)
    --> scripts/rdd_robustness.py          (robustness checks)
    --> scripts/heterogeneity_analysis.py  (moderator analysis)
    --> data/outputs/event_study_main_results.json
    --> data/outputs/rdd_event_level_results.csv
    --> data/outputs/rdd_meta_analysis_results.json
    --> data/outputs/heterogeneity_results.json
    --> data/outputs/robustness_results.json
    --> data/outputs/figures/*.png         (20+ figures)
```

The core econometric analysis. The event study design is the primary identification strategy (stacked events, city-clustered SEs). RDD serves as supplementary falsification. Both produce per-event estimates then aggregate via random-effects meta-analysis.

### Stage 8: Publication Figures + Paper

```
data/outputs/*.csv + data/outputs/*.json
    --> scripts/make_publication_figures.py
    --> paper/figures/*.png
    --> paper/figures/latex_includes.tex
    --> (LaTeX compilation)
    --> paper/main.pdf
```

Generates publication-ready figures using `scripts/paper_plot_style.py` for consistent styling (serif fonts, specific DPI, color palettes). Figures are copied to `paper/figures/` and referenced via `\includegraphics` in the LaTeX paper.

### External Data: Transit Disruption Events

`data/derived/disruption_events.csv` is a hand-curated dataset of 18 transit disruption events (2024-2025) across 10 U.S. cities. Columns: `event_date`, `city`, `transit_system`, `event_type`, `duration_hours`, `affected_lines`, `severity_score`, `description`, `source_url`. This is a project-specific dataset, not fetched from any API.

## Cities Studied

All 10 cities are defined in `scripts/pmfi_config.py` (CITY_SPECS dict, lines 19-30):
Atlanta, Boston, Chicago, Los Angeles, New York City, Philadelphia, Portland, San Francisco, Seattle, Washington DC.

---

*Integration audit: 2026-04-23*
