# PROJECT.md

## Project Overview

**Title**: Transient Attention Bursts After Transit Disruptions: A Stacked Event Study of Reddit Discussion in U.S. Cities

**Research Question**: Do unexpected public transit disruptions cause measurable causal effects on online public discourse in affected cities?

**Target Venue**: Urban Studies (SAGE), ~8000 words

**Status**: v1.3 shipped — improved classifier eliminated effect → descriptive paper framing

## Current State (post-v1.3)

**Shipped:** v1.3 — P0 Panel Rebuild + Decision Gate (2026-04-27)

Improved classifier (P=0.794) revealed the original Day 0 transit discussion increase was a measurement artifact:
- Original classifier (P=0.625): Day 0 β=+0.030, bootstrap p=0.009
- Improved classifier (P=0.794): Day 0 β=-0.0013, bootstrap p=0.994

Decision gate routed NO-GO → descriptive paper without causal claims. Paper rewritten with measurement validation framing: the improved classifier's higher precision eliminates the apparent effect, suggesting the original finding was driven by false positives from the regex-based classifier.

**Paper:** `paper/main.pdf` — 22 pages, zero-error compile
**Latest review score:** 7.9/10 (R4, v1.3 descriptive paper)
**Key artifact:** `data/derived/city_day_panel_topics_improved.csv`

## Next Milestone Goals

No active milestone. Possible directions:
- Submit to Urban Studies as descriptive/measurement-validation paper
- Address remaining reviewer concerns (attention reallocation index interpretation, title)
- Run `/gsd-new-milestone` to define next steps

## Goals

### Primary
- Submit to Urban Studies (SAGE)

### Quality
- Address remaining R4 reviewer concerns: attention reallocation index sign interpretation, title accuracy
- Maintain all verified claims traceable to output data

### Methodology
- Ensure full reproducibility of all analyses from raw data through figures
- Preserve wild cluster bootstrap as primary inference method
- Keep stacked event study as primary identification strategy

## Constraints

- **No LLM usage in analysis**: All text classification uses regex/keyword matching and LDA topic modelling; no LLM-based sentiment or classification
- **No PMFI**: The Perceived Mobility Friction Index was abandoned early (no literature support, no construct validity); related code exists but is not part of the current paper
- **Causal inference only**: Paper must use established causal identification (stacked event study), not correlational methods
- **Shared data**: Raw Reddit data is symlinked from `social_media_paper_2` (`data/raw/reddit_merged.parquet` -> `social_media_paper_2/data/processed/reddit_merged.parquet`); project cannot run independently without that symlink target
- **Fixed seed**: All stochastic procedures use `SEED = 42`

## Requirements

### Validated

- ✓ Panel rebuild with improved classifier — v1.3 (PNL-01 to PNL-09)
- ✓ Decision gate execution — v1.3 (GAT-01 to GAT-03)
- ✓ Paper finalization — v1.3 (PAP-01 to PAP-05)
- ✓ Classifier improvement (P 0.63→0.79, κ=0.945) — v1.2

### Active

*No active requirements. Run `/gsd-new-milestone` to define next milestone requirements.*

### Out of Scope

| Feature | Reason |
|---------|--------|
| Within-city comparison | 4 events insufficient (research review) |
| Synthetic control | Donor pool too small (research review) |
| Joint uncertainty propagation | No-go decision (Day 0 null) |
| Expanding event sample | Data collection scope |
| Tier 2/3 classifier | Tier 1 met precision target |
| Multi-platform analysis | Paper scope constraint |
| Mobile app | N/A |
| Video chat | N/A |

## Context

**Codebase:** Python 3, pandas/numpy/statsmodels/matplotlib. ~10 analysis scripts.
**Paper:** LaTeX with SAGE journal template. 22 pages, zero-error compile.
**Tech debt:** No ground-truth labels for full 432K corpus. Improved classifier recall 0.711.
**Key limitation:** G=9 city clusters limit statistical power for subgroup analyses.

## Technology Stack

- **Language**: Python 3
- **Core libraries**: pandas, numpy, statsmodels, matplotlib, linearmodels (optional fallback to manual OLS)
- **Supplementary**: rdrobust, rddensity (graceful fallback if unavailable), scipy, seaborn
- **Paper**: LaTeX with SAGE journal template (`sage_latex_template/`)
- **Plots**: matplotlib with custom style (`scripts/paper_plot_style.py`; STIX Two Text serif fonts, 320 DPI, #c0392b/#3498db/#2c3e50 palette)

## Key Findings

| Finding | Detail |
|---|---|
| Day 0 transit discussion increase (original) | ~3.0pp (wild bootstrap p=0.009) — MEASUREMENT ARTIFACT |
| Day 0 transit discussion (improved) | -0.13pp (wild bootstrap p=0.994) — NO EFFECT |
| Effect persistence | None; entirely transient (Day 0 only) |
| Attention crowding | No detectable crowding of other public issues |
| Duration moderation | Longer disruptions produce weaker attention response (p=0.025) |
| DOW composition bias | ~19% of raw effect attributable to day-of-week composition |
| **Key conclusion** | Original finding was driven by classifier false positives. Improved precision (0.63→0.79) eliminates the effect. |

## Key Decisions Logged

### D9: Improved classifier eliminates apparent effect (v1.3)
- **When**: Phase 90-92, 2026-04-27
- **Why**: Original classifier (MOBILITY_PATTERN regex, P=0.625) classified 79,908 transit posts. Improved classifier (P=0.794, κ=0.945) classified 41,077. The 38,831 removed posts were predominantly false positives concentrated on disruption days, inflating the original Day 0 effect.
- **Consequence**: Day 0 effect eliminated (β=-0.0013, p=0.994). Paper reframed as measurement validation study.
- **Outcome**: ✓ Good decision — measurement error is the first-order explanation

### D8: NO-GO → descriptive framing (v1.3)
- **When**: Phase 92, 2026-04-27
- **Why**: All 3 decision criteria failed: Day 0 not > 0, bootstrap p=0.994, LOO unstable (15/20 non-positive). Effect not recoverable.
- **Consequence**: Phase 94 (joint uncertainty propagation) skipped. Paper rewritten without causal language.
- **Outcome**: ✓ Good decision — honest reporting of null result

### D7: P0 as go/no-go gate (v1.3)
- **When**: Phase 92 planning, 2026-04-27
- **Why**: Joint uncertainty propagation (Phase 94) is expensive (J=100 × B=1000) and only valuable if there's a signal to propagate uncertainty around.
- **Consequence**: Gate criteria defined: Day 0 > 0 AND bootstrap p < 0.15 AND LOO all positive.
- **Outcome**: ✓ Good decision — saved significant compute for null result

### D6: Within-city comparison and synthetic control dropped (v1.3)
- **When**: Research review, 2026-04-27
- **Why**: NYC has only 4 events (insufficient for within-city identification). Donor pool of 9-10 cities too small for synthetic control.
- **Consequence**: Analysis focused on pooled stacked event study with city-level clustering.
- **Outcome**: ✓ Good decision

### D1-D4: Earlier decisions (v1.0-v1.2)
See v1.0 and v1.2 milestones for full details.

| Decision | Summary | Outcome |
|----------|---------|---------|
| D1: RDD → Stacked Event Study | RDD had fatal flaws (donut-hole, FWL, pre-trends) | ✓ Good |
| D2: Abandoned PMFI | No construct validity, no literature support | ✓ Good |
| D3: DOW controls essential | 19% attenuation from DOW composition bias | ✓ Good |
| D4: Wild cluster bootstrap | Only 9 clusters, CR1 unreliable | ✓ Good |

## Architecture Summary

```
scripts/
  build_city_day_panel.py    # Raw Reddit -> city-day panel
  classify_topics.py         # Keyword-based topic classification -> panel with topic shares
  event_study_main.py        # PRIMARY: stacked event study, bootstrap, permutation, leave-one-out
  rdd_main_analysis.py       # SUPPLEMENTARY: per-event RDD, meta-analysis
  robustness_checks.py       # Validation checks
  heterogeneity_analysis.py  # Duration severity, transit dependency moderation
  paper_plot_style.py        # Shared publication-quality plotting
  make_publication_figures.py # Generate paper figures
  compare_classifiers.py     # Classifier comparison tables (v1.3)
  fetch_acs_city_metrics.py  # Census ACS data
  fetch_epa_cbsa_metrics.py  # EPA walkability
  ntd_city_metrics.py        # NTD transit metrics
  pmfi_config.py             # Shared config (cities, keywords, ACS codes)
  changepoint_detection.py   # PELT changepoint analysis

paper/
  main.tex                   # SAGE template wrapper
  sections/*.tex             # 7 paper sections
  figures/                   # Publication figures (PNG)

data/
  raw/    reddit_merged.parquet (symlink)
  derived/ panels, events, classification outputs
  outputs/ JSON results files
```

**Pipeline**: `reddit_merged.parquet` -> `city_day_panel.csv` -> `city_day_panel_topics_improved.csv` -> `event_study_main.py` -> results JSON + figures -> `paper/`

## Related Projects

| Project | Location | Description | Relationship |
|---|---|---|---|
| social_media_paper_1 | `/Users/leida/Cline/social_media_paper_1/` | Early exploration: configs, notebooks, initial experiments on Reddit data | Predecessor; exploratory work, no paper produced |
| social_media_paper_2 | `/Users/leida/Cline/social_media_paper_2/` | Data pipeline: Reddit data collection, EDA, download scripts | **Data source**; hosts `reddit_merged.parquet` that this project reads via symlink |
| social_media_paper_3 | `/Users/leida/Cline/social_media_paper_3/` | Separate paper using Elsevier CAS template, different research angle on same Reddit data | Parallel project; shared data, different research question |
| service_program_impact | `/Users/leida/Cline/service_program_impact/` | Service program impact analysis using social media sentiment (Chinese-language README) | Unrelated project; different domain |

## Review History

| Round | Score | Verdict | Key Change |
|---|---|---|---|
| R0 | 3.35/10 | Reject and Resubmit | 3 fatal flaws identified in RDD |
| R2 | 4.60/10 | Reject and Resubmit | Code-level fixes, core issues persist |
| R3 | 5.70/10 | Major Revision | RDD -> Stacked Event Study pivot |
| R4 | 6.13/10 | Minor Revision | DOW controls, wild bootstrap, leave-one-out, permutation fix |
| R5 (v1.2) | 6.0/10 | — | Classification measurement fix |
| R3 (v1.3 desc.) | 7.1/10 | Major Revisions | Causal→descriptive reframing |
| R4 (v1.3 desc.) | 7.9/10 | Minor Revisions | Text-level ceiling reached |

---
*Last updated: 2026-04-27 after v1.3 milestone*
