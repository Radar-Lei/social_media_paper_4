# MILESTONES — Social Media Paper 4

## v1.3 — P0 Panel Rebuild + Decision Gate

**Shipped:** 2026-04-27
**Phases:** 4 (3 complete, 1 skipped) | **Plans:** 4 + 1 quick task
**Known deferred items at close:** 0 (PAP-04 completed post-audit)

### Delivered

Improved classifier (P=0.794) eliminated the apparent Day 0 transit discussion effect (β=-0.0013, bootstrap p=0.994), confirming the original finding as a measurement artifact. Decision gate routed NO-GO → descriptive paper. All 6 paper sections rewritten with measurement validation framing. Two-round improvement loop (R3+R4) fixed 14 text issues including 3 CRITICAL residual causal language.

### Key accomplishments

1. Improved classifier pipeline built (classify_topics.py --classifier flag, panel rebuild)
2. Full event study rerun on improved panel (Day 0: +0.030→-0.0013, bootstrap p: 0.009→0.994)
3. Decision gate executed (all 3 criteria FAIL → NO-GO → Phase 96)
4. Paper rewritten with measurement validation framing (zero-error compile, 22 pages)
5. Auto-paper-improvement-loop (R3: 7.1→R4: 7.9/10, 14 text fixes)
6. Supplementary diagnostics added (LOO, share decomposition, classifier comparison)

### Key decisions

- D6: Within-city comparison and synthetic control dropped (insufficient power/donor pool)
- D7: P0 treated as go/no-go gate, not guaranteed improvement
- D8: NO-GO → descriptive/associational framing (bootstrap p=0.994)
- D9: Improved classifier eliminates apparent effect — measurement artifact, not real phenomenon

### Known gaps

- No ground-truth labels for full 432K corpus (accepted limitation)
- Improved classifier recall 0.711 (~29% transit posts missed)

### Archive

- [Roadmap archive](milestones/v1.3-ROADMAP.md)
- [Requirements archive](milestones/v1.3-REQUIREMENTS.md)
- [Audit report](../v1.3-MILESTONE-AUDIT.md)

---

## v1.2 — Classification Fix & Validation

**Shipped:** 2026-04-27
**Phases:** 5 | **Plans:** 5+

### Delivered

Classifier precision improved from 0.63 to 0.79 (κ=0.945) through error diagnosis (72 FPs/29 FNs categorized), annotation (3 tiers, 600 posts), and iterative refinement. Full re-validation including error propagation and cross-tier consistency. Robustness analysis (bootstrap, permutation, placebo, LOO). Paper sections 3.1/4.2/4.4 rewritten.

### Key accomplishments

1. Error diagnosis: 72 FPs and 29 FNs systematically categorized into 6 FP types + 3 FN types
2. Second coder annotation achieved κ=0.945 inter-rater reliability
3. New classifier: is_transit_post_improved() with P=0.794, R=0.711, F1=0.750
4. Error propagation analysis: original Day 0 effect 19% attributable to DOW composition bias

---

## v1.0 — Submission Preparation

**Shipped:** 2026-04-26
**Phases:** 4 (3 complete, 1 backlog)

### Delivered

Paper compiled and submitted-ready. Reproducibility package created. Initial submission prepared.

### Archive

- [Roadmap archive](milestones/v1.0-ROADMAP.md)
