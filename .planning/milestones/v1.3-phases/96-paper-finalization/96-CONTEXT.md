# Phase 96: Paper Finalization - Context

**Gathered:** 2026-04-27
**Status:** Ready for execution
**Framing:** Descriptive (decision gate: NO-GO)

<domain>
## Phase Boundary

Rewrite all paper sections with improved classifier results and descriptive framing. Update abstract, results, discussion, conclusion. Run improvement loop. Compile zero-error.

Key result: Improved classifier (P=0.794) shows null effect. Paper pivots from causal to descriptive/associational, framed as a measurement validation study.
</domain>

<decisions>
## Implementation Decisions

### Paper Framing
- Descriptive/associational, NOT causal
- Replaces "causal effect" → "association", "treatment effect" → "post-disruption change"
- Title stays but abstract reframed
- Core narrative: measurement quality matters — higher precision classifier eliminates the apparent effect

### Key Numbers to Update
- Classifier: P=0.625→0.794, κ=0.945
- N transit posts: 79,908→41,077
- Day 0: +0.030→-0.0013
- Bootstrap p: 0.009→0.994
- Permutation p: 0.024→0.994

### Sections to Update (ALL)
- 0_abstract.tex — complete rewrite with null results
- 1_introduction.tex — reframe as measurement validation
- 2_literature_review.tex — minor updates
- 3_method.tex — update §3.1 classifier metrics
- 4_results.tex — all results updated (§4.1-4.4)
- 5_discussion.tex — measurement sensitivity as key insight
- 6_conclusion.tex — descriptive framing

### Language Replacements (apply throughout)
| Causal | Descriptive |
|--------|-------------|
| causal effect | association |
| causes an increase | is followed by |
| treatment effect | post-disruption change |
| identification strategy | empirical design |
</decisions>

<code_context>
## Key Reference Files
- data/outputs/decision_gate_report.md — decision summary
- data/outputs/event_study_main_results_improved.json — new results (169 KB)
- data/outputs/event_study_comparison.json — old vs new comparison
- data/outputs/classifier_comparison.json — classifier metrics
- paper/main.tex — LaTeX entry
- paper/sections/*.tex — all 7 sections
- paper/figures/ — existing figures (keep, may need _improved versions)
- paper/references.bib — bibliography
- paper/PAPER_IMPROVEMENT_LOG.md — prior improvement history
</code_context>

<specifics>
## Phase 90 Key Results Summary

| Metric | Original | Improved |
|--------|----------|----------|
| Precision | 0.625 | 0.794 |
| Recall | 0.789 | 0.711 |
| N Transit Posts | 79,908 | 41,077 |
| Day 0 β (DOW) | +0.030 | -0.0013 |
| Day 0 SE | — | 0.0124 |
| Cluster-robust p | 0.085 | 0.913 |
| Bootstrap p (B=1000) | 0.009 | 0.994 |
| Permutation p | 0.024 | 0.994 |
| Pre-trend Wald p | 0.966 | 0.222 |
| LOO stable | — | No (15/20 non-positive) |
| Non-transit placebo | Pass | Pass (5 topics null) |
| Share decomp numerator | — | β=-0.606, p=0.588 |
| Share decomp denominator | — | β=+1.407, p=0.672 |

## New Paper Narrative

1. We measure transit discussion on Reddit before/after 18 disruptions across 9 US cities
2. Initial classifier (P=0.625) suggested a +3pp Day 0 increase with bootstrap p=0.009
3. We conducted systematic error diagnosis and built an improved classifier (P=0.794, κ=0.945)
4. With the improved classifier, the Day 0 effect disappears (β=-0.0013, bootstrap p=0.994)
5. The original finding was likely driven by false positives — lower-precision classification inflated the apparent effect
6. This demonstrates the critical importance of measurement validation in computational social science
7. The paper contributes: (a) a reproducible pipeline for Reddit content analysis, (b) an improved transit classifier with validated precision, (c) evidence that measurement error can both inflate and mask effects, and (d) a cautionary example of sensitivity to classification quality
</specifics>

<deferred>
## Deferred Ideas

None.
</deferred>
