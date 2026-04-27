# Phase 90-04 SUMMARY: Classifier and Event Study Comparison Tables

**Status**: COMPLETE
**Date**: 2026-04-27
**Phase**: 90-panel-rebuild, Plan 04
**Type**: execute

## What was done

Created `scripts/compare_classifiers.py` and generated four comparison output files comparing the original vs improved (Phase 82) classifier:

1. **`data/outputs/classifier_comparison.json`** -- Classifier-level metrics (precision, recall, F1, N transit posts, transit share %)
2. **`data/outputs/event_study_comparison.json`** -- Event study results (Day 0 beta, SE, p-values, N events)
3. **`data/outputs/classifier_comparison.csv`** -- CSV version of classifier comparison
4. **`data/outputs/event_study_comparison.csv`** -- CSV version of event study comparison

## Key results

### Classifier comparison

| Metric | Original | Improved |
|--------|----------|----------|
| Precision | 0.625 | 0.7941 |
| Recall | 0.7895 | 0.7105 |
| F1 | 0.6977 | 0.75 |
| N Transit Posts | 79,908 | 41,077 |
| Transit Share | 19.28% | 9.91% |

### Event study comparison

| Metric | Original | Improved |
|--------|----------|----------|
| Day 0 beta | +0.0298 | -0.0013 |
| Day 0 SE | 0.0173 | 0.0124 |
| Day 0 p | 0.0846 | 0.9132 |
| Bootstrap p | 0.009 | 0.994 |
| Permutation p | 0.024 | 0.994 |
| Pre-trend Wald p | 0.917 | 0.222 |
| N events | 18 | 18 |

## Interpretation

The improved classifier (higher precision, slightly lower recall, higher F1) produces a smaller, cleaner set of transit posts (41K vs 80K). The event study results differ dramatically: the original classifier shows a marginally significant Day 0 increase (p=0.085) with significant bootstrap/permutation p-values, while the improved classifier shows a null effect (beta approx -0.001, all p-values > 0.22). This is descriptive only -- no formal difference tests between classifiers were performed.

## Files modified/created

- `scripts/compare_classifiers.py` -- Created (standalone comparison script)
- `data/outputs/classifier_comparison.json` -- Created
- `data/outputs/event_study_comparison.json` -- Created
- `data/outputs/classifier_comparison.csv` -- Created
- `data/outputs/event_study_comparison.csv` -- Created

## Verification

All automated checks passed:
- Both JSON files exist, valid JSON, contain "original" and "improved" keys
- Classifier comparison has all 5 required metrics (precision, recall, F1, n_transit_posts, transit_share_pct)
- Event study comparison has all 7 required metrics (day_0_beta, day_0_se, day_0_p, bootstrap_p, permutation_p, pretrend_wald_p, n_events)
- All numeric values are finite (no NaN/None)
- Original and improved metrics differ (classifier had an effect)
- CSV files generated
- `python scripts/compare_classifiers.py --help` works
- No `scipy.stats` import (descriptive only, no statistical difference tests)
