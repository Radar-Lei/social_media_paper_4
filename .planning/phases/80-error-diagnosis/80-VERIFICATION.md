---
phase: 80
status: passed
timestamp: 2026-04-27T17:26:00
---

# Phase 80 Verification: Error Diagnosis

## Must-Have Criteria

| # | Criterion | Status |
|---|-----------|--------|
| 1 | All 72 FPs categorized into structured error types | PASS |
| 2 | All 29 FNs categorized into structured error types | PASS |
| 3 | Per-keyword precision report with KEEP/MODIFY/REMOVE | PASS |
| 4 | Error distribution summary + stacked bar charts + fix ranking | PASS |
| 5 | 150-post hold-out set reserved and locked | PASS |

## Results Summary

- **ERR-01**: 72 FPs → 4 error types (generic_vocabulary: 41, topic_adjacent: 29, ambiguous_keyword: 1, false_entity_match: 1)
- **ERR-02**: 29 FNs → 3 error types (implicit_reference: 26, abbreviation_jargon: 2, missing_keyword: 1)
- **ERR-03**: 90 keywords analyzed → 80 KEEP, 7 MODIFY, 3 REMOVE
- **ERR-04**: 10 fix candidates ranked by impact/effort ratio
- **ERR-05**: 150 posts reserved (112 non-transit, 38 transit) in hold_out_set.csv

## Key Finding

**Generic vocabulary is the dominant FP source.** 41/72 FPs (57%) come from semantically weak keywords ("love", "great", "car", "walk", etc.) that fire broadly. The classifier can achieve precision >= 0.75 primarily by removing/restricting these high-FP generic keywords.

## Output Files
- data/outputs/error_diagnosis_report.json
- data/outputs/figures/error_distribution.png
- data/outputs/figures/per_keyword_precision.png
- data/derived/hold_out_set.csv
