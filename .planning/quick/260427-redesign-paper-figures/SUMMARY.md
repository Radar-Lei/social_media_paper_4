---
phase: quick-redesign
plan: 01
status: complete
completed_date: 2026-04-27
---

# Redesign Paper Figures — Summary

## Completed Tasks

### Fig4: Event Study Comparison (NEW — matplotlib)
- Dual-panel: Original classifier (P=0.625) vs Improved (P=0.794)
- Side-by-side coefficient plots with 95% CI bands
- Day 0 annotations, pre-trend test boxes
- Script: `scripts/gen_fig4_event_study_comparison.py`
- Output: `paper/figures/fig4_event_study_comparison.pdf`

### Fig5: Robustness Dashboard (NEW — matplotlib)
- 2x2 multi-panel: (a) Permutation, (b) Leave-one-city-out, (c) Window sensitivity, (d) Non-transit placebos
- Script: `scripts/gen_fig5_robustness_dashboard.py`
- Output: `paper/figures/fig5_robustness_dashboard.pdf`

### Fig2: Error Diagnosis TikZ Fix
- Fixed FP/FN sub-branch overlap by widening horizontal separation
- Increased sub-node text width to prevent label truncation
- Source: `paper/figures/tikz/fig_error_diagnosis.tex`

### Fig1 & Fig3: TikZ (kept existing)
- Fig1 (workflow) and Fig3 (event study design) quality confirmed, no changes needed

### Integration
- Updated `paper/sections/4_results.tex`: replaced old single-panel figure with Fig4, added Fig5
- Paper compiles zero-error: 25 pages, 693K

## Final Figure Set
| Figure | Type | File | Location in Paper |
|--------|------|------|-------------------|
| Fig 1 | TikZ | fig_workflow.pdf | Introduction |
| Fig 2 | TikZ | fig_error_diagnosis.pdf | Methods §3.1 |
| Fig 3 | TikZ | fig_event_study_design.pdf | Methods §3.3 |
| Fig 4 | matplotlib | fig4_event_study_comparison.pdf | Results §4.1 |
| Fig 5 | matplotlib | fig5_robustness_dashboard.pdf | Results §4.2 |
