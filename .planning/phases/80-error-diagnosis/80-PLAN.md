---
phase: 80
wave: 1
depends_on: []
files_modified:
  - scripts/error_diagnosis.py
  - data/outputs/error_diagnosis_report.json
  - data/outputs/figures/error_distribution.png
  - data/outputs/figures/per_keyword_precision.png
  - data/derived/hold_out_set.csv
requirements:
  - ERR-01
  - ERR-02
  - ERR-03
  - ERR-04
  - ERR-05
autonomous: true
---

# Plan 80-01: Error Diagnosis Script

## Objective
Create and run a comprehensive error diagnosis script that categorizes all FP/FN errors, generates per-keyword precision reports, and reserves the hold-out set.

## Tasks

### Task 1: Write error_diagnosis.py
- **Action:** Write `scripts/error_diagnosis.py` that:
  1. Loads annotation_labels.csv and applies keyword predictions
  2. For each of 72 FPs: identifies which keywords fired, categorizes error types (topic-adjacent, ambiguous keyword, generic vocabulary, false entity match, compound meaning)
  3. For each of 29 FNs: reads text, categorizes (missing keyword, implicit reference, abbreviation/jargon, negated/anecdotal)
  4. Generates per-keyword precision report with KEEP/MODIFY/REMOVE severity based on FP/TP ratio
  5. Reserves 150-post hold-out set (stratified sample, never inspected during improvement)
  6. Outputs error_diagnosis_report.json and publication-quality figures
- **read_first:** scripts/validate_dictionary.py, scripts/classify_topics.py, scripts/paper_plot_style.py, data/derived/annotation_labels.csv

### Task 2: Run diagnosis and verify outputs
- **Action:** Execute `python scripts/error_diagnosis.py` and verify all outputs exist
- **acceptance_criteria:**
  - data/outputs/error_diagnosis_report.json exists with ERR-01 through ERR-05 data
  - data/outputs/figures/error_distribution.png exists
  - data/outputs/figures/per_keyword_precision.png exists
  - data/derived/hold_out_set.csv exists with exactly 150 post_ids
