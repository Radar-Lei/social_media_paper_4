# Codebase Structure

**Analysis Date:** 2026-04-23

## Directory Layout

```
social_media_paper_4/
├── .claude/                    # Claude Code project settings
├── .planning/                  # GSD planning documents (codebase maps)
│   └── codebase/               #   This analysis output
├── data/                       # All data files (raw, derived, outputs)
│   ├── raw/                    #   Source data (symlinked)
│   ├── derived/                #   Intermediate processed datasets
│   └── outputs/                #   Analysis results + figures
│       └── figures/            #     27 PNG figures from analyses
├── idea-stage/                 # Research ideation and design documents
│   └── topic_mining_tmp/       #   Temporary NMF topic mining artifacts
├── paper/                      # LaTeX paper (Sage journal template)
│   ├── figures/                #   8 selected figures for paper
│   └── sections/               #   Section .tex files (0-6)
├── refine-logs/                # Experiment tracking and refinement logs
├── review-stage/               # Auto-generated review reports
├── sage_latex_template/        # Original Sage LaTeX template files
├── scripts/                    # All Python analysis scripts (19 files)
└── tools/                      # Shell utility scripts
    └── meta_opt/               #   Meta-analysis optimisation helpers
```

## Directory Purposes

**`data/raw/`:**
- Purpose: Contains the source Reddit dataset
- Contains: `reddit_merged.parquet` (symlink to `/Users/leida/Cline/social_media_paper_2/data/processed/reddit_merged.parquet`)
- Key detail: The raw data is shared with another project (`social_media_paper_2`); this project consumes it via symlink
- Size: Not directly accessible but referenced by all panel-building scripts

**`data/derived/`:**
- Purpose: Intermediate processed datasets produced by pipeline scripts
- Contains: CSV and Parquet files that serve as inputs to downstream analyses
- Key files:
  - `city_day_panel.csv` (5,180 rows): Base panel with city x date aggregation, traffic_share, calendar variables
  - `city_day_panel_topics.csv` (5,180 rows): Enriched panel with topic sub-category shares (delay_reliability, mode_shift, etc.)
  - `disruption_events.csv` (20 events): Curated transit disruption events with city, date, type, severity
  - `city_month_pmfi.csv`: Monthly Perceived Mobility Friction Index panel
  - `reddit_post_labels.parquet`: Individual post-level labels for PMFI dimensions
  - `acs_city_metrics.csv`: Census ACS commute-mode shares per city
  - `epa_cbsa_metrics.csv`: EPA walkability index and built environment metrics per CBSA
  - `ntd_city_metrics.csv`: National Transit Database service metrics per city

**`data/outputs/`:**
- Purpose: Final analysis results and figures
- Contains: JSON results files, CSV summary tables, PNG figures
- Key files:
  - `event_study_main_results.json`: Primary analysis output (stacked ES coefficients, permutation p-values, ITS results, robustness checks)
  - `rdd_meta_analysis_results.json`: RDD meta-analysis results
  - `rdd_event_level_results.csv`: Per-event RDD estimates
  - `heterogeneity_results.json`: Moderation analysis results
  - `robustness_checks.json` / `robustness_summary.csv`: PMFI robustness checks
  - `figures/`: 27 PNG figures from all analyses (320 DPI, serif font style)

**`data/outputs/figures/`:**
- Purpose: All generated figures (27 total)
- Contains: PNG files named by analysis type
- Naming pattern: `{analysis_type}_{description}.png` (e.g., `event_study_primary.png`, `rdd_forest_plot.png`, `duration_moderation.png`)
- Note: 8 selected figures are copied to `paper/figures/` for inclusion in the paper

**`idea-stage/`:**
- Purpose: Research ideation artifacts from the project's early phase
- Contains: Markdown documents covering literature landscape, idea generation, novelty checks, causal design
- Key files:
  - `MANIFEST.md`: Project manifest
  - `LITERATURE_LANDSCAPE.md`: Literature review notes
  - `IDEA_SHORTLIST.md`: Candidate research ideas
  - `SCHEME_A_B_DESIGN.md`: Comparison of two research design approaches
  - `CAUSAL_IDEA_REPORT.md`: Finalised causal research design

**`paper/`:**
- Purpose: LaTeX source for the academic paper
- Contains: Main document, section files, figures, bibliography, Sage template class file
- Key files: See "Paper Structure" section below

**`paper/figures/`:**
- Purpose: Figures selected for inclusion in the paper (8 PNG files)
- Contains: The paper's figures plus `latex_includes.tex` which defines figure environments
- Figures: `event_study_dow_comparison.png`, `event_study_primary.png`, `permutation_distribution.png`, `leave_one_city_out.png`, `window_sensitivity.png`, `event_type_heterogeneity.png`, `duration_moderation.png`, `attention_crowding.png`

**`paper/sections/`:**
- Purpose: Individual LaTeX section files
- Contains: 7 `.tex` files numbered by section order

**`refine-logs/`:**
- Purpose: Experiment tracking during paper refinement
- Contains: Plans and trackers for iterative improvements
- Key files: `EXPERIMENT_PLAN.md`, `EXPERIMENT_TRACKER.md`, `FINAL_PROPOSAL.md`

**`review-stage/`:**
- Purpose: Auto-generated peer review simulations
- Contains: 4 review reports (AUTO_REVIEW.md, AUTO_REVIEW_R2.md through R4.md)

**`scripts/`:**
- Purpose: All Python analysis scripts
- Contains: 19 `.py` files forming the data-to-results pipeline
- Naming: Descriptive snake_case names indicating the analysis module

**`sage_latex_template/`:**
- Purpose: Original Sage Publications LaTeX template (reference copy)
- Contains: `sagej.cls`, `SageH.bst`, `SageV.bst`, guidelines

**`tools/meta_opt/`:**
- Purpose: Shell helper scripts for meta-analysis workflow
- Contains: `check_ready.sh`, `log_event.sh`

## Key File Locations

**Entry Points:**
- `scripts/build_city_day_panel.py`: Panel construction (Module 2) -- reads raw Reddit data, outputs city-day panel
- `scripts/classify_topics.py`: Topic classification (Module 3) -- adds topic dimensions to panel
- `scripts/event_study_main.py`: Primary analysis -- stacked event study with all validation checks
- `scripts/rdd_main_analysis.py`: Supplementary analysis -- RDD with meta-analysis and validity tests

**Configuration:**
- `scripts/pmfi_config.py`: Central configuration -- regex patterns for topic classification, city specs, ACS variable codes
- `requirements.txt`: Python dependencies (pandas, numpy, pyarrow, requests, matplotlib, seaborn)
- `paper/main.tex`: LaTeX document root

**Core Data:**
- `data/raw/reddit_merged.parquet`: Source Reddit dataset (symlink)
- `data/derived/disruption_events.csv`: Treatment assignment (20 curated transit disruption events)
- `data/derived/city_day_panel_topics.csv`: Enriched panel for all causal analyses

**Results:**
- `data/outputs/event_study_main_results.json`: Primary findings (stacked ES, permutation, ITS, bootstrap)
- `data/outputs/rdd_meta_analysis_results.json`: RDD findings
- `data/outputs/rdd_event_level_results.csv`: Per-event RDD estimates

**Paper Sections:**
- `paper/sections/0_abstract.tex`: Paper abstract (~200 words)
- `paper/sections/1_introduction.tex`: Introduction
- `paper/sections/2_literature_review.tex`: Literature review
- `paper/sections/3_method.tex`: Data and methods (stacked event study, RDD, inference)
- `paper/sections/4_results.tex`: Results
- `paper/sections/5_discussion.tex`: Discussion
- `paper/sections/6_conclusion.tex`: Conclusion

## Naming Conventions

**Files:**
- Python scripts: `snake_case.py` (e.g., `event_study_main.py`, `build_city_day_panel.py`)
- Data files: `snake_case.csv` or `snake_case.parquet` (e.g., `city_day_panel_topics.csv`)
- Result files: `snake_case.json` or `snake_case.csv` (e.g., `event_study_main_results.json`)
- Figure files: `snake_case.png` (e.g., `event_study_dow_comparison.png`)
- LaTeX sections: `{number}_{section_name}.tex` (e.g., `3_method.tex`)

**Script module numbering:**
- Scripts are implicitly numbered by their pipeline stage:
  - Module 2: `build_city_day_panel.py`
  - Module 3: `classify_topics.py`
  - Module 4: `rdd_main_analysis.py`
  - Module 5: `changepoint_detection.py`
  - Module 6: `rdd_robustness.py`
  - Module 7: `heterogeneity_analysis.py`
  - Event study is unnumbered (added later, became primary analysis)

**Directories:**
- `data/raw/`, `data/derived/`, `data/outputs/`: Three-stage data hierarchy
- `paper/sections/`: Section `.tex` files
- `paper/figures/`: Paper-ready figures

## Where to Add New Code

**New Analysis Script:**
- Place in `scripts/`
- Follow existing pattern: `#!/usr/bin/env python3`, `from __future__ import annotations`, `ROOT = Path(...)`, `def main() -> None`, `if __name__ == "__main__": main()`
- Read inputs from `data/derived/` or `data/outputs/`
- Write outputs to `data/outputs/` (JSON results, CSV tables)
- Write figures to `data/outputs/figures/`

**New Data Source:**
- Raw data goes in `data/raw/` (if local) or is fetched by a `fetch_*.py` script
- Derived/processed data goes in `data/derived/`
- Data fetching scripts follow `scripts/fetch_*_metrics.py` pattern

**New Paper Figure:**
1. Generate PNG in `data/outputs/figures/` from analysis script
2. Copy selected PNG to `paper/figures/`
3. Add `\begin{figure}` block to `paper/figures/latex_includes.tex`
4. Reference `\label` in section `.tex` files as needed

**New Paper Section Content:**
- Edit the appropriate file in `paper/sections/` (e.g., `4_results.tex` for new results)
- New sections would require updating `paper/main.tex` to add a new `\input{sections/N_name}` line

**New Topic or Classification:**
- Add patterns to `scripts/pmfi_config.py` in `DIMENSION_PATTERNS` dict
- Re-run `scripts/build_pmfi_panel.py` and `scripts/classify_topics.py`

**New Disruption Event:**
- Add row to `data/derived/disruption_events.csv` with required columns: event_date, city, transit_system, event_type, duration_hours, affected_lines, severity_score, description, source_url
- Re-run downstream analysis scripts

## Special Directories

**`data/raw/`:**
- Purpose: Source data storage
- Generated: No (symlinked from another project)
- Committed: Symlink only (not the data file itself)

**`data/outputs/figures/`:**
- Purpose: All generated analysis figures (27 files)
- Generated: Yes (by analysis scripts)
- Committed: Yes (PNG figures are tracked)

**`paper/figures/`:**
- Purpose: Paper-ready figures (subset of 8 from `data/outputs/figures/`)
- Generated: Partially (manually selected and copied)
- Committed: Yes

**`sage_latex_template/`:**
- Purpose: Reference copy of Sage journal template
- Generated: No
- Committed: Yes

**`__pycache__/` in scripts:**
- Purpose: Python bytecode cache
- Generated: Yes (automatically by Python)
- Committed: No (should be gitignored)

## Paper Structure

The paper is compiled from `paper/main.tex` which inputs 7 section files in order:

```
paper/main.tex                    # Document root (Sage sagej class)
├── paper/math_commands.tex       # Shared math notation macros
├── paper/sections/0_abstract.tex # Abstract + keywords
├── paper/sections/1_introduction.tex
├── paper/sections/2_literature_review.tex
├── paper/sections/3_method.tex   # Data, stacked ES design, RDD, inference
├── paper/sections/4_results.tex
├── paper/sections/5_discussion.tex
├── paper/sections/6_conclusion.tex
├── paper/references.bib          # Bibliography (auto-generated from DBLP/CrossRef/arXiv)
└── paper/figures/latex_includes.tex  # 8 figure environments with captions
```

**LaTeX template:** Sage Publications `sagej.cls` with Harvard author-date bibliography style (`SageH.bst`)

**Paper title:** "Transient Attention Bursts After Transit Disruptions: A Stacked Event Study of Reddit Discussion in U.S. Cities"

**Compilation:** Standard LaTeX workflow: `pdflatex main.tex` + `bibtex main` + `pdflatex main.tex` (twice)

## Script Dependency Graph

```
data/raw/reddit_merged.parquet
    |
    +---> build_city_day_panel.py ---> data/derived/city_day_panel.csv
    |                                         |
    +---> build_pmfi_panel.py -------+        +---> classify_topics.py ---> city_day_panel_topics.csv
    |         |                      |                                           |
    |         v                      |                  +------------------------+------------------------+
    |   reddit_post_labels.parquet   |                  |                        |                        |
    |         |                      |          event_study_main.py    rdd_main_analysis.py    changepoint_detection.py
    |   sample_pmfi_posts.py         |                  |                        |                        |
    |                                |                  +--- figures + JSON      +--- figures + JSON      +--- figures + CSV + JSON
    |                                |                  |                        |                        |
    |   fetch_acs_city_metrics.py ---+--> acs_city_metrics.csv                   |                        |
    |   fetch_epa_cbsa_metrics.py ---+--> epa_cbsa_metrics.csv                   |                        |
    |   fetch_ntd_city_metrics.py  ---+--> ntd_city_metrics.csv                  |                        |
    |                                |                                           v                        v
    |   analyze_pmfi_structure.py <--+                               rdd_event_level_results.csv
    |         |                      |                                           |
    |         v                      |                               rdd_robustness.py
    |   city_level_pmfi_vs_*.csv     |                                           |
    |         |                      |                                           v
    |   robustness_checks.py         |                               figures + JSON
    |         |                      |
    |         v                      +---> heterogeneity_analysis.py ---> figures + JSON
    |   robustness_*.json/csv
    |
    +---> analyze_relocation_subset.py ---> relocation_subset_summary.json

make_publication_figures.py <--- paper_plot_style.py + city_level_pmfi_vs_structure_enhanced.csv + correlation JSONs
```

**Key data flow chain for the paper's main findings:**
1. `reddit_merged.parquet` -> `build_city_day_panel.py` -> `city_day_panel.csv`
2. `city_day_panel.csv` + `reddit_merged.parquet` -> `classify_topics.py` -> `city_day_panel_topics.csv`
3. `city_day_panel_topics.csv` + `disruption_events.csv` -> `event_study_main.py` -> results JSON + 6 figures
4. Selected figures -> `paper/figures/` -> `main.tex` -> PDF

---

*Structure analysis: 2026-04-23*
