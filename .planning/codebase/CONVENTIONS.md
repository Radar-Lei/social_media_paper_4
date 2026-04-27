# Coding Conventions

**Analysis Date:** 2026-04-23

## Naming Patterns

**Files:**
- Python scripts: `snake_case.py` (e.g. `event_study_main.py`, `rdd_main_analysis.py`, `classify_topics.py`)
- Configuration modules: `snake_case.py` ending in `_config` (e.g. `pmfi_config.py`)
- Style modules: `snake_case.py` ending in `_style` (e.g. `paper_plot_style.py`)
- LaTeX sections: numbered `snake_case` (e.g. `sections/0_abstract.tex`, `sections/1_introduction.tex`, `sections/3_method.tex`)
- LaTeX shared macros: descriptive noun (e.g. `math_commands.tex`)
- Figure includes: descriptive noun (e.g. `figures/latex_includes.tex`)

**Functions:**
- Public functions: `snake_case` (e.g. `stacked_event_study()`, `permutation_inference()`, `wild_cluster_bootstrap_full()`)
- Internal/private helpers: leading underscore + `snake_case` (e.g. `_nan_to_serializable()`, `_apply_plot_style()`, `_triangular_kernel()`, `_llr_triangular()`, `_joint_pretrend_test()`)
- Type-annotated return values: `def main() -> None`, `def stacked_event_study(...) -> tuple[dict, pd.DataFrame]`

**Variables:**
- Module-level constants: `UPPER_CASE` (e.g. `ROOT`, `ALPHA = 0.05`, `SEED = 42`, `FIG_DPI = 320`, `MIN_OBS_PER_SIDE = 5`)
- Local variables: `snake_case` (e.g. `city_day`, `event_date`, `traffic_share`)
- DataFrame columns: `snake_case` (e.g. `traffic_share`, `total_posts`, `event_time`)
- Dictionary keys: `snake_case` strings (e.g. `"coefficients"`, `"p_value"`, `"method"`)

**Types:**
- No custom type aliases or TypedDict definitions observed
- Return types use built-in and standard library types: `dict`, `tuple`, `list`, `pd.DataFrame`
- Use `from __future__ import annotations` to enable modern type hint syntax

## Code Style

**Formatting:**
- No formal formatter configured (no `black`, `autopep8`, `yapf`, or `.editorconfig`)
- Indentation: 4 spaces (consistent across all scripts)
- Line length: varies, some lines exceed 120 characters
- String quotes: mixed single and double quotes across scripts
- Trailing commas: not consistently used

**Linting:**
- No linter configured (no `flake8`, `pylint`, `ruff`, or `pyright`)
- No pre-commit hooks
- No CI/CD pipeline for code quality enforcement

**Type Checking:**
- Type hints present on some function signatures but not enforced
- No `mypy` or `pyright` configuration

## Import Organization

**Order:**
1. `from __future__ import annotations` (when used, always first)
2. Standard library: `import json`, `import logging`, `import argparse`, `from pathlib import Path`, `from collections import Counter`
3. Third-party data: `import numpy as np`, `import pandas as pd`, `from scipy import stats`
4. Third-party visualization: `import matplotlib.pyplot as plt`, `import seaborn as sns`
5. Specialized third-party: `from sklearn.feature_extraction.text import CountVectorizer`, `import ruptures as rpt`
6. Optional dependencies: `try: import rdrobust` with `HAS_RDROBUST` flag pattern
7. Local modules: `from pmfi_config import DIMENSION_PATTERNS`, `from paper_plot_style import apply_publication_style`

**Path Aliases:**
- `numpy` always imported as `np`
- `pandas` always imported as `pd`
- `matplotlib.pyplot` always imported as `plt`
- `seaborn` always imported as `sns`
- `ruptures` imported as `rpt`

**Script-relative imports:**
- No `__init__.py` or package structure; scripts import sibling modules directly
- Example from `scripts/build_pmfi_panel.py`: `from pmfi_config import DIMENSION_PATTERNS, MOBILITY_PATTERN`
- Scripts are run from the `scripts/` directory or with appropriate PYTHONPATH

## Error Handling

**Patterns:**
- Optional dependency pattern: `try: import rdrobust; HAS_RDROBUST = True except ImportError: HAS_RDROBUST = False` (see `scripts/rdd_main_analysis.py`)
- File existence checks: `if not path.exists()` with descriptive error messages and early return
- Null result pattern: `_null_result()` returns standardized empty dict with `"status": "insufficient_data"` (see `scripts/rdd_main_analysis.py`)
- NaN serialization: `_nan_to_serializable()` recursive helper converts numpy types to native Python for JSON output (see `scripts/rdd_main_analysis.py`, `scripts/event_study_main.py`, `scripts/heterogeneity_analysis.py` -- **duplicated across files**)
- No try/except around I/O operations in most scripts
- No custom exception classes defined

**What to avoid:**
- Bare `except:` clauses not used
- Silent failures avoided through null result pattern

## Logging

**Framework:** Mixed -- `logging` module and `print()` statements

**Patterns:**
- Complex scripts (`scripts/rdd_main_analysis.py`, `scripts/event_study_main.py`): use `logging` module with `logger = logging.getLogger(__name__)` and `logger.info()`, `logger.warning()`
- Simpler scripts (`scripts/build_pmfi_panel.py`, `scripts/robustness_checks.py`): use `print()` statements
- Logging configuration set at `__main__` entry: `logging.basicConfig(level=logging.INFO, format="...")`
- Progress reporting: `print(f"Processing event {i+1}/{n}...")` pattern for iteration progress

**When to log:**
- Data loading completion: report shape and date range
- Analysis start/end: report parameters and key results
- Warnings: insufficient data, missing files, skipped analyses
- Errors: failed imports of optional dependencies

## Comments

**When to Comment:**
- Chinese comments in several scripts: `scripts/rdd_main_analysis.py`, `scripts/classify_topics.py`, `scripts/changepoint_detection.py`
- English comments in: `scripts/event_study_main.py`, `scripts/heterogeneity_analysis.py`, `scripts/paper_plot_style.py`
- Mixed within single files is common
- Docstrings present on major functions but not on all helpers

**JSDoc/TSDoc:**
- Python docstrings: Google-style with brief description + parameter list
- Example from `scripts/event_study_main.py`:
  ```python
  def stacked_event_study(panel, dow_controls=True):
      """Run stacked event study with event and city fixed effects.
      
      Args:
          panel: DataFrame with city-day observations and event_time column
          dow_controls: whether to include day-of-week dummies
      Returns:
          tuple of (results_dict, coefficients_DataFrame)
      """
  ```
- Some scripts use Chinese docstrings (e.g. `scripts/classify_topics.py`)
- Private helper functions (`_apply_plot_style`, `_nan_to_serializable`) generally lack docstrings

## Function Design

**Size:** Functions range from 3-line helpers to 200+ line analysis functions. No enforced limit.

**Parameters:** 
- DataFrames as primary data argument (not file paths for analysis functions)
- Configuration via module-level constants rather than function parameters
- Optional behavior via boolean flags (e.g. `dow_controls=True`, `skip_plots=False`)
- CLI arguments via `argparse` in `__main__` blocks

**Return Values:**
- Analysis functions return `tuple[dict, pd.DataFrame]` -- dict for JSON-serializable results, DataFrame for coefficient tables
- Standardized result dict keys: `"coefficients"`, `"p_value"`, `"n_obs"`, `"method"`, `"status"`
- Null result pattern: `{"status": "insufficient_data", ...}` when analysis cannot proceed
- JSON output files always generated alongside analysis results

## Module Design

**Exports:**
- Each script is a standalone executable with `if __name__ == "__main__": main()`
- Some scripts double as importable modules (e.g. `paper_plot_style.py`, `pmfi_config.py`)
- No `__all__` declarations

**Barrel Files:**
- Not used -- no `__init__.py` files
- Scripts import directly from sibling modules

**Script Structure Template:**
```python
#!/usr/bin/env python3
"""Module docstring (Chinese or English)."""
from __future__ import annotations

# Standard library imports
import json
import logging
from pathlib import Path

# Third-party imports
import numpy as np
import pandas as pd

# Local imports
from pmfi_config import SOME_CONSTANT

# Module-level constants
ROOT = Path(__file__).resolve().parent.parent
SEED = 42
ALPHA = 0.05

logger = logging.getLogger(__name__)

def _helper_function():
    """Private helper."""
    ...

def public_analysis_function(data, option=True):
    """Main analysis function."""
    ...

def main() -> None:
    """Entry point."""
    logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")
    ...

if __name__ == "__main__":
    main()
```

## Plot and Figure Styling

**Centralized Style Module:** `scripts/paper_plot_style.py`

**Settings:**
- DPI: `FIG_DPI = 320`
- Fonts: serif family `["STIX Two Text", "STIXGeneral", "Times New Roman", "DejaVu Serif"]`
- Font sizes: title 14, axes 12, tick 10
- Theme: `seaborn-v0_8-whitegrid`
- Figure size: typically `(10, 6)` for single-panel, `(12, 8)` for multi-panel
- Save format: PNG only

**Saving:**
- `save_figure(fig, filename)` handles `savefig` with standardized settings
- Output directory: `ROOT / "paper" / "figures"`
- All figures use `bbox_inches="tight"`, `dpi=FIG_DPI`

**LaTeX Figure Pattern:**
```latex
\begin{figure}[tbp]
\centering
\includegraphics[width=\textwidth]{filename.png}
\caption{Detailed caption including statistics and sample sizes.}
\label{fig:descriptive_label}
\end{figure}
```
- All figures use `[tbp]` placement, `\textwidth` width, PNG format
- Captions include specific statistics: coefficients, p-values, sample sizes
- Labels follow `fig:snake_case` convention

## LaTeX Writing Conventions

**Document Structure:**
- Main file: `paper/main.tex` uses `\input{sections/N_name}` for each section
- Sections numbered by order: `0_abstract.tex` through `6_conclusion.tex`
- Shared macros: `paper/math_commands.tex` for `\newcommand` and `\DeclareMathOperator`
- Figure includes consolidated in `paper/figures/latex_includes.tex`

**Citations:**
- Author-date style: `\citet{key}` for textual citations, `\citep{key}` for parenthetical
- Bibliography file: `paper/references.bib`
- Style: `SageH` (Harvard author-date via SAGE journal template)

**Math:**
- Shared notation via `math_commands.tex`: `\trafficshare`, `\betau`, `\betauno`, `\Var`, `\Cov`, `\SE`
- Equations use `equation` environment with `\label{eq:name}`
- Cross-references: `\eqref{eq:name}`, `Section~N`, `Figure~N`, `Table~N`

**Template:** SAGE journal template (`sagej.cls`)

## Key Duplication Issues

**Functions duplicated across scripts:**
- `_nan_to_serializable()` -- in `scripts/rdd_main_analysis.py`, `scripts/event_study_main.py`, `scripts/heterogeneity_analysis.py`
- `_apply_plot_style()` -- in `scripts/rdd_main_analysis.py`, `scripts/event_study_main.py`, `scripts/heterogeneity_analysis.py` (despite `paper_plot_style.py` existing)
- `_llr_triangular()` -- in `scripts/rdd_main_analysis.py`, `scripts/heterogeneity_analysis.py`
- `_triangular_kernel()` -- in `scripts/rdd_main_analysis.py`, `scripts/heterogeneity_analysis.py`
- `joint_pretrend_test()` -- in `scripts/event_study_main.py`, `scripts/heterogeneity_analysis.py`
- `_random_effects_meta()` / `random_effects_meta()` -- in `scripts/rdd_main_analysis.py`, `scripts/heterogeneity_analysis.py`
- `z()` / `zscore()` standardization helpers -- in `scripts/robustness_checks.py`, `scripts/analyze_pmfi_structure.py`

**Root path inconsistency:**
- Hardcoded: `ROOT = Path("/Users/leida/Cline/social_media_paper_4")` in `scripts/paper_plot_style.py`
- Relative: `ROOT = Path(__file__).resolve().parent.parent` in most other scripts

**Missing from requirements.txt:**
- `scipy`, `statsmodels`, `geopandas`, `contextily`, `ruptures`, `nltk`, `scikit-learn`, `rdrobust` (optional) are all imported by scripts but not listed in `requirements.txt`

---

*Convention analysis: 2026-04-23*
