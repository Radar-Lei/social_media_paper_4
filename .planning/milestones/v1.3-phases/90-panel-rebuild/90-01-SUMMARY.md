# Phase 90 Plan 01 SUMMARY: --classifier flag for classify_topics.py

## Status: COMPLETE

## Changes Made

### File modified: `scripts/classify_topics.py`

**1. Added import (line 54)**
```python
from pmfi_config import is_transit_post_improved
```

**2. Added --classifier argument in parse_args() (line 151)**
```python
parser.add_argument(
    "--classifier", type=str, choices=["original", "improved"], default="original",
    help="Transit 帖子分类器: 'original' 使用 MOBILITY_PATTERN 正则, "
         "'improved' 使用 is_transit_post_improved() (P=0.794, Phase 82)",
)
```

**3. Added output panel path override in main() (lines 513-517)**
When `--classifier improved` and user did not explicitly set `--output-panel`, defaults to `city_day_panel_topics_improved.csv`.

**4. Added conditional transit classification in main() (lines 545-553)**
- `--classifier original` (default): uses pre-computed `is_traffic_post` column from raw parquet (unchanged behavior)
- `--classifier improved`: re-computes `is_traffic_post` on-the-fly using `is_transit_post_improved()` from `pmfi_config.py`, applies to `combined_text` column, drops temporary column afterward

## Verification Results

| Check | Result |
|-------|--------|
| `grep -c "is_transit_post_improved" scripts/classify_topics.py` | 4 (import + help + log + apply) |
| `grep -c "classifier" scripts/classify_topics.py` | 5 (argparse + 2x conditional + improved_name + output path) |
| `grep -c "MOBILITY_PATTERN" scripts/classify_topics.py` | 1 (referenced in help text) |
| `python scripts/classify_topics.py --help` shows `--classifier {original,improved}` | PASS |
| `city_day_panel_topics_improved.csv` in output path logic | PASS |
| `is_traffic_post_improved` temporary column in improved branch only | PASS |

## What changes between modes

**Only the transit binary classification** (one block in `main()`) differs:
- `original`: reads pre-computed `df_all["is_traffic_post"]` column from parquet
- `improved`: re-evaluates every post using `is_transit_post_improved()` and creates a temporary `is_traffic_post_improved` column

**All of these remain identical:**
- `classify_by_keywords()` - 8 non-transit topic keyword rules
- `run_lda()` - LDA topic modeling
- `build_topic_panel()` - panel construction
- `plot_topic_distribution()` - plotting
- `preprocess_for_lda()` - text preprocessing
- `compute_coherence()` - coherence calculation
- `extract_topic_words()` - topic word extraction

**Output panel path:**
- `--classifier original`: `data/derived/city_day_panel_topics.csv`
- `--classifier improved`: `data/derived/city_day_panel_topics_improved.csv`
- `--classifier improved --output-panel <path>`: explicit path takes precedence

## Threat model

| Threat | Disposition |
|--------|-------------|
| T-90-01: Tampering of --classifier arg | Mitigated by `choices=["original", "improved"]` |
| T-90-02: is_transit_post_improved import integrity | Accepted (validated in Phase 82: P=0.794, kappa=0.945) |
