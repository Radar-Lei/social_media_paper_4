---
phase: quick-redesign
plan: 01
subsystem: paper-figures
tags: [figures, tikz, matplotlib, paper]
depends_on: []
requires: [data/outputs/event_study_main_results*.json, data/outputs/robustness_extended_results.json]
provides: [fig4_event_study_comparison, fig5_robustness_dashboard]
affects: [paper-compilation, paper-visuals]
---

# Redesign Paper Figures

Redesign all paper figures with the following strategy:
- Fig1/Fig2/Fig3: TikZ (existing, with Fig2 layout fix)
- Fig4: New dual-panel event study comparison (matplotlib)
- Fig5: New 2x2 robustness dashboard (matplotlib)

## Tasks

1. Generate Fig4: Event study comparison (original vs improved classifier)
2. Generate Fig5: Robustness dashboard (permutation, LOO, window, placebo)
3. Fix Fig2 TikZ error diagnosis layout overlap
4. Integrate all figures into paper and compile
