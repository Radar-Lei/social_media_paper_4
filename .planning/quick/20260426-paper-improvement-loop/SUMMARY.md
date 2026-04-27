---
name: auto-paper-improvement-loop
type: quick
status: complete
created: 2026-04-26
completed: 2026-04-26
---

# Auto Paper Improvement Loop - Summary

## Task
Run 2 rounds of autonomous paper improvement via external review → implement fixes → recompile.

## Results

### Round 1: R5 Review → Fixes
- **R5 Score**: 6.4/10 (Major Revision)
- Implemented fixes for 7 CRITICAL/HIGH issues and 6 MEDIUM issues
- Key changes:
  - **C1**: Expanded keyword dictionary validation discussion (proxy measure, sensitivity analysis, bias directions)
  - **C2**: Appendix Table A1 already had italicized excluded events + footnote (confirmed adequate)
  - **C3**: Extensively expanded parallel trends defense (weather, system age, maintenance, political attention; balancing test as future direction)
  - **H1**: Bootstrap vs conventional p-value discrepancy already well-discussed (confirmed adequate)
  - **H2**: All appendix RDD tables labeled "(RDD Specification — Supplementary)"
  - **H3**: Unified terminology: `traffic_share` → `transit_share`, `traffic_posts` → `transit_posts`
  - **H4**: Added Spearman ρ=0.52 for share-based vs count-based consistency
  - **M1**: Added MDE formula and estimate (~2.5-3.0 pp) with power implications
  - **M4**: Added geographic external validity discussion
  - **M5**: Added Spearman consistency argument for duration moderation
  - M2: Expanded permutation test exclusion window discussion
  - M3: Added non-transit topic falsification as future direction
  - Causal language softened in introduction and discussion

### Round 2: R6 Review → Minor Fixes
- **R6 Score**: 7.1/10 (Minor Revision) — up from 6.4
- Score improvements: Research Design 7.5, Robustness 7.0, Results 7.5, Contribution 7.5, Presentation 7.5
- Remaining suggestions are empirical (human-coded validation, placebo outcome test) — not text edits
- Additional text fixes:
  - Table 1 note now includes baseline mean and bootstrap/permutation p-values
  - Bootstrap established as primary inference method (G=9 context)
  - Methodological contribution separated into standalone paragraph in Discussion

## Files Modified
- `paper/sections/3_method.tex` — terminology, parallel trends, MDE, permutation, falsification
- `paper/sections/4_results.tex` — bootstrap framing, Spearman for duration, Table 1, share/count
- `paper/sections/5_discussion.tex` — causal language, measurement validity, geographic external validity, methodological contribution
- `paper/sections/6_conclusion.tex` — MDE, practical implications
- `paper/sections/1_introduction.tex` — causal language softening
- `paper/supplementary/appendix.tex` — RDD supplementary labels on Tables A2-A4
- `paper/references.bib` — added bloom1995minimum citation

## Remaining Items (require empirical work, not text edits)
1. Human-coded keyword dictionary validation (precision/recall)
2. Non-transit topic placebo outcome event study
3. Wider permutation test exclusion window [−14,+14] with more iterations
4. City×DOW interaction robustness check
