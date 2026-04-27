# Technology Stack

**Analysis Date:** 2026-04-23

## Languages

**Primary:**
- Python 3.14 - Data pipeline, statistical analysis, figure generation (all scripts in `scripts/`)
- LaTeX - Paper composition and typesetting (all files in `paper/`)

**Secondary:**
- BibTeX - Bibliography management (`paper/references.bib`)

## Runtime

**Environment:**
- Python 3.14.3 (system Python on macOS Darwin 24.6.0)
- No virtual environment or conda environment detected
- No `.python-version` or `pyproject.toml` configuration

**Package Manager:**
- pip (implicit, via system Python)
- `requirements.txt` present at project root (6 packages listed)
- No lockfile present

## Frameworks

**Core:**
- No web/application framework - this is a batch data analysis project

**Data Analysis:**
- pandas + numpy - Core data manipulation
- scipy - Statistical tests (gaussian_kde, stats module)
- statsmodels - OLS regression, WLS with triangular kernel, Newey-West SEs (optional import in `scripts/event_study_main.py`, `scripts/rdd_main_analysis.py`)
- rdrobust - RDD estimation with IK optimal bandwidth and CCT robust inference (optional import in `scripts/rdd_main_analysis.py`, `scripts/rdd_robustness.py`)
- scikit-learn - LDA topic modeling via `LatentDirichletAllocation` and `CountVectorizer` (`scripts/classify_topics.py`)
- nltk - Text processing: tokenization, stopwords, lemmatization (`scripts/classify_topics.py`)
- ruptures - PELT changepoint detection (`scripts/changepoint_detection.py`)

**Visualization:**
- matplotlib - All figure generation (used across nearly every script)
- seaborn - Statistical visualization themes and plots (`scripts/analyze_pmfi_structure.py`, `scripts/make_publication_figures.py`, `scripts/paper_plot_style.py`)
- contextily - Basemap tiles for geographic figures (`scripts/make_publication_figures.py`)
- geopandas - Geographic data handling (`scripts/make_publication_figures.py`)

**LaTeX:**
- SAGE journal class (`paper/sagej.cls`) - Document class for SAGE Publications submission
- SageH bibliography style (`paper/SageH.bst`) - Harvard author-date citation format
- latexmk - Build automation (detected at `/Library/TeX/texbin/latexmk`)
- pdflatex - PDF compilation (detected at `/Library/TeX/texbin/pdflatex`)

## Key Dependencies

**Critical (declared in `requirements.txt`):**
- pandas - DataFrame-based data pipeline
- numpy - Numerical computation
- pyarrow - Parquet file I/O for Reddit data
- requests - HTTP client for Census API, EPA API, NTD API
- matplotlib - Figure generation
- seaborn - Plot styling

**Critical (NOT in requirements.txt but imported):**
- scipy - Statistical inference, KDE, meta-analysis
- statsmodels - Regression models (OLS, WLS), robust standard errors
- rdrobust - Regression discontinuity estimation
- scikit-learn - LDA topic modeling
- nltk - NLP preprocessing
- ruptures - Changepoint detection
- geopandas - Geographic data for map figures
- contextily - Basemap tiles

## Configuration

**Environment:**
- No `.env` files detected
- API calls use public government APIs that do not require authentication (Census, EPA, NTD)
- Configuration is hardcoded in scripts via constants (paths, URLs, parameters)

**Build:**
- `requirements.txt` at project root (incomplete - missing several runtime dependencies)
- `scripts/pmfi_config.py` - Central configuration: regex patterns for mobility dimensions, city-to-FIPS mappings, ACS variable codes
- `scripts/paper_plot_style.py` - Centralized matplotlib style configuration for publication figures

**LaTeX Build:**
- `paper/main.tex` - Root document, includes all sections via `\input{sections/...}`
- `paper/math_commands.tex` - Shared math notation macros
- `paper/references.bib` - Bibliography database
- `paper/figures/` - Publication figures (PNG format)
- `paper/figures/latex_includes.tex` - Auto-generated figure `\begin{figure}` environments
- Compile with: `latexmk -pdf paper/main.tex` or `pdflatex + bibtex` cycle

## Platform Requirements

**Development:**
- macOS (Darwin 24.6.0)
- TeX Live or MacTeX distribution with latexmk
- Python 3.14+
- Internet access for API data fetching (Census, EPA, NTD)

**Production:**
- Not applicable - this is a research project, not a deployed application
- Final output: PDF paper via LaTeX compilation

---

*Stack analysis: 2026-04-23*
