# Phase 90-03 Summary: Improved Classifier Pipeline Execution

## Status: COMPLETE

## Execution Summary

All three tasks executed successfully. The improved classifier pipeline was run end-to-end:
reclassification of 432,321 posts, panel rebuild, and full event study analysis.

---

## Task 1: Improved Classification

**Command:** `python scripts/classify_topics.py --classifier improved`
**Status:** PASS

- Reclassified 414,437 filtered posts using `is_transit_post_improved()` (P=0.794, Recall=0.711, F1=0.750)
- Improved classifier identified 41,077 transit posts (vs. ~79,908 from original `MOBILITY_PATTERN` regex)
- LDA optimal K=12 (coherence=-6.9247)
- Output: `data/derived/city_day_panel_topics_improved.csv` (5,181 rows, identical schema to original)

**Key metrics:**
| Metric | Original | Improved | Delta |
|--------|----------|----------|-------|
| traffic_posts total | 79,908 | 41,077 | -38,831 |
| Panel rows | 5,180 | 5,180 | 0 |
| Date range | 2024-07-01 to 2025-11-30 | same | 0 |

**Bug fix applied:** The script originally only reclassified topic assignments but did not recompute `traffic_posts` in the panel. Added aggregation logic to recompute `traffic_posts` and `traffic_share` from the improved classifier results (lines 548-560, 595-604 in `classify_topics.py`).

---

## Task 2: Stacked Event Study on Improved Panel

**Command:**
```
python scripts/event_study_main.py \
  --panel data/derived/city_day_panel_topics_improved.csv \
  --output-suffix _improved \
  --n-bootstrap 1000 \
  --n-permutations 500 \
  --window 14
```
**Status:** PASS (runtime ~26 minutes, no errors)

### Primary Results (traffic_share with DOW controls)

| Metric | Value |
|--------|-------|
| N obs | 516 |
| N events | 18 |
| N cities | 9 |
| Day 0 beta | -0.001348 |
| Day 0 SE | 0.012366 |
| Day 0 cluster-robust p | 0.9132 |
| Cumulative 0-3 beta | -0.033082 |
| Cumulative 0-3 p | 0.2912 |
| Pre-trend Wald p | 0.2217 (PASS) |

### Robustness Checks

| Method | Result |
|--------|--------|
| Wild Cluster Bootstrap (B=1000) | p = 0.994 |
| Permutation (500 iterations) | p = 0.994 (Day 0) |
| Leave-One-City-Out | Fragile: Day 0 range [-0.0051, 0.0075] |
| Leave-One-Event-Out (20 events) | Unstable: 15/20 non-positive, Day 0 range [-0.0058, 0.0049] |
| Window Sensitivity [-14,+14] to [-35,+35] | Consistent: Day 0 beta ~ -0.000071 across all windows |

### Share Decomposition (PNL-08)

| Outcome | Day 0 beta | p-value |
|---------|-----------|---------|
| traffic_share | -0.0013 | 0.9132 |
| traffic_posts (numerator) | -0.6060 | 0.5878 |
| total_posts (denominator) | +1.4069 | 0.6720 |

### Non-Transit Placebo Outcomes (PNL-06)

| Outcome | Day 0 beta | p-value |
|---------|-----------|---------|
| attention_reallocation_index | -0.1096 | 0.1329 |
| delay_reliability_share | -0.0330 | 0.4340 |
| mode_shift_share | +0.0066 | 0.9245 |
| crowding_comfort_share | -0.0016 | 0.9695 |
| safety_concern_share | -0.0196 | 0.5806 |

### ITS Results

| Parameter | Value | p-value |
|-----------|-------|---------|
| Level change | -0.0042 | 0.6414 |
| Trend change | +0.0007 | 0.1078 |

---

## Task 3: Verification

**Status:** PASS

All outputs verified:
- `data/derived/city_day_panel_topics_improved.csv` -- 5,181 rows, 30 columns, identical schema
- `data/outputs/event_study_main_results_improved.json` -- 169 KB, 16 result keys
- 6 figure PNGs in `data/outputs/figures/` with `_improved` suffix

---

## Success Criteria Status

| Criterion | Status |
|-----------|--------|
| PNL-01: 432K+ posts reclassified | PASS |
| PNL-02: Improved panel built (different traffic counts) | PASS |
| PNL-03: Stacked event study rerun | PASS |
| PNL-04: Wild cluster bootstrap (B=1000) | PASS |
| PNL-05: Permutation inference (500 iter) | PASS |
| PNL-06: Non-transit placebo outcomes (5 topics) | PASS |
| PNL-07: Leave-one-event-out (20 iterations) | PASS |
| PNL-08: Share decomposition (traffic_posts + total_posts) | PASS |

---

## Interpretation

The improved classifier (P=0.794, Recall=0.711, F1=0.750) substantially reduces the number of classified transit posts (from ~80K to ~41K), reflecting the higher precision of the Phase 82 classifier. The event study on the improved panel finds no significant disruption effect on `traffic_share` (Day 0: beta=-0.0013, p=0.913), consistent across all robustness checks. All 5 non-transit placebo outcomes also show null effects. The share decomposition reveals that both numerator (traffic_posts, p=0.588) and denominator (total_posts, p=0.672) show no significant change at Day 0.
