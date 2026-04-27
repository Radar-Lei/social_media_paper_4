---
phase: 90-panel-rebuild
plan: 02
status: done
completed: 2026-04-27
---

## Summary

Phase 90 Plan 02 executed successfully. Four capabilities added to `scripts/event_study_main.py`:

### 1. `--panel PATH` argument
- Added `--panel` CLI flag that overrides the hardcoded `PANEL_PATH`
- `load_data()` now accepts optional `panel_path` parameter; defaults to `PANEL_PATH` when `--panel` not provided
- Logs the panel path at startup for traceability

### 2. `--output-suffix SUFFIX` argument
- Added `--output-suffix` CLI flag that appends a suffix to all output filenames
- Results JSON path: `event_study_main_results{ suffix}.json`
- All 6 figure paths use the suffix: `event_study_primary`, `event_study_dow_comparison`, `permutation_distribution`, `its_forest_plot`, `leave_one_city_out`, `window_sensitivity`

### 3. Leave-one-event-out (LOO) analysis
- New function `leave_one_event_out_event_study()` iterates through N events, runs stacked event study N-1 times excluding one event each time
- Returns per-event Day 0 coefficients (beta, SE, p-value) and summary statistics (min/max/mean/std of Day 0 betas, all_positive flag, interpretation)
- Integrated into the robustness section (5d) and summary report
- Handles edge cases: < 3 events returns `{"status": "insufficient_events"}`, skipped events logged

### 4. Share decomposition
- Added `SHARE_DECOMPOSITION_OUTCOMES = ["traffic_posts", "total_posts"]` constant
- `traffic_posts` (numerator) and `total_posts` (denominator) added to default outcomes list
- Summary report includes "Share Decomposition (PNL-08)" section comparing traffic_posts, total_posts, and traffic_share Day 0 effects

### Backward compatibility
All existing analyses continue working with default arguments. No flags = original behavior (reads from `city_day_panel_topics.csv`, outputs to `event_study_main_results.json`).

### Verification results
- `--help` shows both `--panel PANEL` and `--output-suffix OUTPUT_SUFFIX`
- `leave_one_event_out_event_study` function defined with correct signature
- `SHARE_DECOMPOSITION_OUTCOMES` defined as `["traffic_posts", "total_posts"]`
- All grep checks pass acceptance criteria thresholds
