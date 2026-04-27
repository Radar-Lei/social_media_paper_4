# Project State

**Project**: social_media_paper_4 — Transient Attention Bursts After Transit Disruptions
**Last Updated**: 2026-04-27
**Last activity**: 2026-04-27 - Archived v1.3 milestone
**Status**: v1.3 shipped ✅ — awaiting next milestone

## Project Reference

See: .planning/PROJECT.md (updated 2026-04-27)

**Core value:** Stacked event study with improved measurement reveals null effect — original finding was measurement artifact
**Current focus:** Planning next milestone (run `/gsd-new-milestone`)

## Completed Milestones

- [x] v1.0 — Submission Preparation (shipped 2026-04-26) — [Archive](milestones/v1.0-ROADMAP.md)
- [x] v1.2 — Classification Fix & Validation (shipped 2026-04-27)
- [x] v1.3 — P0 Panel Rebuild + Decision Gate (shipped 2026-04-27) — [Archive](milestones/v1.3-ROADMAP.md)

## v1.3 Summary

**Outcome:** Improved classifier (P=0.794) eliminated Day 0 effect (β=-0.0013, bootstrap p=0.994). Decision gate NO-GO → descriptive paper. All sections rewritten. Zero-error compile (22 pages, 7.9/10).

**Phases:** 90 (Panel Rebuild) → 92 (Decision Gate) → 94 (UNC, skipped) → 96 (Paper Finalization)

## Completed Work
- [x] Idea discovery (2026-04-15 to 04-16)
- [x] Research brief and design (2026-04-21)
- [x] Experimental implementation (scripts/)
- [x] 4-round auto-review loop (R0→R4, final 6.13/10)
- [x] Paper writing and improvement (R0→R2)
- [x] Claims audit (58 numerical claims verified)
- [x] Milestone v1.0 — Submission Preparation (2026-04-26)
- [x] Milestone v1.2 — Classification Fix (2026-04-27)
  - Error diagnosis (72 FPs/29 FNs categorized)
  - Classifier improvement (P 0.63→0.79, κ=0.945)
  - Re-validation (error propagation, cross-tier consistency)
  - Robustness analysis (bootstrap, permutation, placebo, LOO)
  - Paper integration (Sections 3.1/4.2/4.4 rewritten)
- [x] Milestone v1.3 — P0 Panel Rebuild + Decision Gate (2026-04-27)
  - Panel rebuild (P=0.794, traffic_posts 79,908→41,077)
  - Event study rerun (Day 0: +0.030→-0.0013, bootstrap p: 0.009→0.994)
  - Decision gate: NO-GO → descriptive paper
  - Paper rewritten, zero-error compile (22 pages)
  - PAP-04: Auto-paper-improvement-loop (R3: 7.1/10 + R4: 7.9/10, 14 fixes)

## Key Artifacts
- Paper: paper/main.pdf (22 pages, zero-error compile, 7.9/10)
- Improved classifier: scripts/pmfi_config.py (is_transit_post_improved)
- Annotation: data/derived/annotation_labels*.csv (3 tiers, 600 posts)
- IRR: data/outputs/inter_rater_reliability_second_coder.json (κ=0.945)
- Panel (original): data/derived/city_day_panel_topics.csv
- Panel (improved): data/derived/city_day_panel_topics_improved.csv (P=0.794)
- Results: data/outputs/event_study_main_results_improved.json (169 KB)
- Comparison: data/outputs/classifier_comparison.json + event_study_comparison.json
- Decision report: data/outputs/decision_gate_report.md
- Improvement log: paper/PAPER_IMPROVEMENT_LOG.md
- Improvement state: paper/PAPER_IMPROVEMENT_STATE.json (current_round=4, status=completed)

## Key Decisions (v1.3)
- D6: Within-city comparison and synthetic control dropped (insufficient power/donor pool)
- D7: P0 treated as go/no-go gate, not guaranteed improvement
- D8: NO-GO → descriptive framing (bootstrap p=0.994)
- D9: Improved classifier eliminates apparent effect — measurement artifact

## Quick Tasks Completed

| # | Description | Date | Directory |
|---|-------------|------|-----------|
| 260427-tg4 | auto-paper-improvement-loop (R3+R4 on v1.3) | 2026-04-27 | [quick/260427-tg4-auto-paper-improvement-loop](./quick/260427-tg4-auto-paper-improvement-loop/) |
| 260427-a3 | Add TikZ framework figures to paper | 2026-04-27 | [quick/260427-a3-paper-tikz-figures](./quick/260427-a3-paper-tikz-figures/) |
| 260427-fig | Improve all matplotlib figure aesthetics | 2026-04-27 | [quick/260427-improve-figure-aesthetics](./quick/260427-improve-figure-aesthetics/) |
| 260427-redesign | Redesign paper figures | 2026-04-27 | [quick/260427-redesign-paper-figures](./quick/260427-redesign-paper-figures/) |

## Next Action

Run `/gsd-new-milestone` to define next milestone.
