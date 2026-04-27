# RETROSPECTIVE — Social Media Paper 4

## Milestone: v1.3 — P0 Panel Rebuild + Decision Gate

**Shipped:** 2026-04-27
**Phases:** 4 (3 complete, 1 skipped) | **Plans:** 4 + 1 quick task

### What Was Built
- Improved classifier pipeline with `--classifier` flag (classify_topics.py)
- Enhanced event study script with `--panel`, `--output-suffix`, LOO, share decomposition
- Full panel rebuild (41,077 transit posts vs 79,908 original)
- Complete event study rerun with all robustness checks
- Decision gate with documented criteria and routing
- Rewritten paper (measurement validation framing, 22 pages, 7.9/10)
- Classifier comparison tables (JSON + CSV)

### What Worked
- **Gate mechanism was effective**: Pre-defining decision criteria (Day 0 > 0, bootstrap p < 0.15, LOO all positive) before seeing results prevented motivated reasoning. All 3 criteria failed cleanly, making the NO-GO decision unambiguous.
- **Phase 90 execution was smooth**: 4 plans executed in sequence with clear dependencies. Bug discovered and fixed in-flight (traffic_posts recomputation) without derailing timeline.
- **Quick tasks for deferred work**: PAP-04 was correctly deferred from Phase 96 and handled as a quick task. The auto-paper-improvement-loop on the rewritten paper found 14 issues including 3 CRITICAL residual causal language that would have been embarrassing in submission.
- **Measurement-first framing**: Pivoting from causal to measurement validation framing turned a "failed" result into a methodological contribution.

### What Was Inefficient
- **No git repo**: The project lacks git version control, making it impossible to tag milestones, track changes, or revert. All quick tasks show "N/A (no git)" for commits.
- **gsd-sdk version mismatch**: The installed gsd-sdk (v1) doesn't support `query` subcommands referenced by the workflow. Required manual execution of all checks.
- **Phase boundary ambiguity**: Phase 92 (decision gate) and Phase 96 (paper finalization) are documentation/decision phases that don't produce code. The GSD framework's plan→summary→verify structure is awkward for non-code phases — VERIFICATION.md served double duty as summary.
- **Single-day execution pressure**: All v1.3 work happened on 2026-04-27. While efficient, this compressed timeline left no room for reflection between phases.

### Patterns Established
- **Gate-then-pivot pattern**: For research projects with uncertain outcomes, pre-register decision criteria and treat intermediate results as go/no-go gates. This worked well and should be the default for future milestones with diagnostic phases.
- **Quick task for deferred paper work**: PAP-04 was correctly sized as a quick task rather than a full phase plan. The quick/ directory pattern is appropriate for follow-up work on completed phases.
- **VERIFICATION.md as phase completion**: For non-code phases, VERIFICATION.md (with must-have checklist and evidence) is sufficient completion evidence. SUMMARY.md on individual plans is only needed for code-producing plans.

### Key Lessons
1. **Measurement error can produce spurious "significant" results**: The original classifier (P=0.625) produced a "significant" Day 0 effect (bootstrap p=0.009). The improved classifier (P=0.794) eliminated it entirely. This is a textbook case of measurement error as a first-order confound — worth citing in the paper itself.
2. **Pre-registering decision criteria prevents p-hacking**: Having the gate criteria documented before seeing Phase 90 results made the NO-GO decision mechanical rather than judgmental. This should be standard practice for any diagnostic/validation phase.
3. **Residual language persists through multiple passes**: Even after Phase 96's systematic causal→descriptive rewrite, the R3 review found 3 CRITICAL instances of residual causal framing ("causal effect", "treatment effect"). Automated grep is not enough — human (or LLM) review catches context-dependent framing.
4. **Single-day milestones are feasible but fragile**: v1.3 was executed entirely on 2026-04-27. This required clear upfront planning (Phase 90 had 4 well-specified plans) and a narrow, well-defined scope.

### Cost Observations
- Model mix: Primarily Opus (planning, verification) + Sonnet (execution)
- Sessions: ~6-8 sessions across planning, execution, and quick tasks
- Notable: Decision gate and paper phases were LLM-heavy (writing, reviewing). Phase 90 execution was compute-heavy (26 min for event study) but LLM-light.

---

## Milestone: v1.2 — Classification Fix & Validation

**Shipped:** 2026-04-27
**Phases:** 5 | **Plans:** 5+

### What Was Built
- Error diagnosis: 72 FPs and 29 FNs systematically categorized
- Second coder annotation with high IRR (κ=0.945)
- Improved classifier (is_transit_post_improved, P=0.794, F1=0.750)
- Error propagation and cross-tier consistency analysis
- Robustness analysis suite (bootstrap, permutation, placebo, LOO)
- Paper sections 3.1/4.2/4.4 rewritten

### Key Lessons
1. **Error diagnosis before improvement**: Categorizing all 72 FPs and 29 FNs before modifying the classifier prevented whack-a-mole fixes. Each FP/FN type mapped to a specific root cause (e.g., non-transit infrastructure terms, ambiguous event names).
2. **Second coder IRR is essential**: κ=0.945 provided credible evidence that the annotation scheme is reproducible. Without this, reviewer would challenge the "improved" classifier as arbitrary.

### Cost Observations
- Model mix: Primarily Opus (error diagnosis, paper writing) + Sonnet (code fixes)
- Sessions: ~4-6 sessions
- Notable: Error categorization was the most LLM-intensive phase (required reading and classifying 101 labeled posts)

---

## Milestone: v1.0 — Submission Preparation

**Shipped:** 2026-04-26
**Phases:** 4 (3 complete, 1 backlog)

### What Was Built
- Compilable paper with all sections
- Reproducibility package
- Initial submission package

---

## Cross-Milestone Trends

| Metric | v1.0 | v1.2 | v1.3 |
|--------|------|------|------|
| Phases | 4 | 5 | 4 |
| Duration (days) | ~1 | ~1 | 1 |
| Review score | 6.13/10 | — | 7.9/10 |
| Key pivot | RDD→Event Study | Regex→ML classifier | Causal→Descriptive |
| Git tagged | No | No | No |

### Recurring Patterns
- **Progressive measurement improvement**: Each milestone improved measurement quality (v1.0: basic pipeline, v1.2: classifier fix, v1.3: panel rebuild with improved classifier). The core finding weakened at each step.
- **Review-driven development**: All milestones were shaped by external review feedback rather than internal roadmap. This kept work grounded but reactive.
- **No git**: Consistent across all milestones — the project has never been under version control.

### Systemic Improvements Needed
- Initialize git repo before next milestone
- Update gsd-sdk to version that supports `query` subcommands
- Establish branching strategy for phase isolation
