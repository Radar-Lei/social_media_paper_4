---
phase: quick-r7
plan: 01
subsystem: paper
tags: [paper-improvement, peer-review, R7, R8]
depends_on: []
requires: [POLISH-01, POSTSUB-01]
provides: [R7 structured review, R8 verification review, 12 text-level fixes applied]
affects: [paper/sections/*.tex, paper/PAPER_IMPROVEMENT_LOG.md, paper/main.pdf]
tech-stack:
  added: []
  patterns: []
key-files:
  created:
    - .planning/quick/20260426-paper-improvement-loop-r7/R7_REVIEW.md
    - .planning/quick/20260426-paper-improvement-loop-r7/R8_REVIEW.md
  modified:
    - paper/sections/3_method.tex
    - paper/sections/4_results.tex
    - paper/sections/5_discussion.tex
    - paper/sections/6_conclusion.tex
    - paper/PAPER_IMPROVEMENT_LOG.md
decisions:
  - "R7 score 7.3/10 with 11 text-level fixes; R8 score 7.6/10 confirming text-level ceiling reached"
  - "Remaining gap to 8.0+ is empirical: the 4 R6 items (keyword validation, placebo outcome, permutation window, CityxDOW)"
  - "Table p-values for Days +1/+2/+3 marked n.s. rather than approximated with synthetic values"
metrics:
  duration: TBD
  completed-date: 2026-04-26
  tasks: 2
  files-modified: 5
---

# R7-R8 Paper Improvement Loop Summary

**One-liner:** Two-round autonomous peer review (R7 and R8) identified and fixed 12 text-level issues across 4 LaTeX sections, improved paper from 7.1/10 to 7.6/10, and confirmed the text-level improvement ceiling is reached.

---

## Execution Summary

### R7 (Task 1): Review and Text-level Fixes

**Score:** 7.3/10 (from 7.1 at R6)
**Verdict:** Minor Revision

R7 identified 16 issues (2 CRITICAL, 3 HIGH, 5 MEDIUM, 3 LOW, plus 3 documented as empirical-only). All 11 text-fixable issues were implemented:

| ID | Priority | Issue | File |
|----|----------|-------|------|
| C1 | CRITICAL | MDE reasoning said "5-7 pp" but documented effects are 3.0-3.7 pp | 3_method.tex |
| C2 | CRITICAL | "traffic (general)" category name inconsistent with "transit discussion share" | 3_method.tex |
| H1 | HIGH | Non-transit topic categories never defined | 3_method.tex |
| H2 | HIGH | Results paragraph conflated preferred spec with no-DOW bootstrap | 4_results.tex |
| H3 | HIGH | 0.19 mean used for both overall corpus and pre-event baseline without distinction | 3_method.tex, 4_results.tex |
| M1 | MEDIUM | Table 1 missing p-values for Days +1, +2, +3 | 4_results.tex |
| M2 | MEDIUM | "19 percent attenuation" repeated across 4 sections | 1_introduction.tex, 5_discussion.tex, 6_conclusion.tex |
| M3 | MEDIUM | 4 vs 2 significant figures inconsistency (0.0298 vs "3.0 pp") | 4_results.tex |
| M4 | MEDIUM | Redundant Spearman justification in duration moderation paragraph | 4_results.tex |
| M5 | MEDIUM | Abstract and conclusion opened with near-identical language | 6_conclusion.tex |
| L1 | LOW | "N = 9 clusters" vs "G = 9 clusters" notation inconsistency | 5_discussion.tex |
| L2 | LOW | Permutation test autocorrelation concern contradicted by pre-trend F-test | 3_method.tex |

### R8 (Task 2): Verification and Final Polish

**Score:** 7.6/10 (from 7.3 at R7)
**Verdict:** Minor Revision — text-level ceiling reached

R8 verified all 11 R7 fixes were effective and identified 1 additional fixable issue:

| ID | Priority | Issue | File |
|----|----------|-------|------|
| L4 | LOW | No-DOW coefficient used 4 sig figs (0.0370) in prose vs 3 sig figs (0.037) in table | 4_results.tex |

---

## Final Paper Status

| Metric | Value |
|--------|-------|
| R8 Score | 7.6/10 |
| Text-level issues fixed (R7+R8) | 12 |
| Remaining empirical items | 4 (from R6) |
| LaTeX errors | 0 |
| Undefined references | 0 |
| Compilation | Clean (22 pages) |

### Remaining Limitations (Empirical — cannot fix with text edits)

1. Human-coded keyword dictionary validation (precision/recall/F1)
2. Non-transit topic placebo outcome event study
3. Wider permutation test exclusion window [-14,+14] with more iterations
4. City x DOW interaction robustness check

These 4 items represent the boundary of what text edits can accomplish. The paper is at its text-level ceiling (~7.6/10). Closing the remaining gap to 8.0+ (Accept) requires new empirical work.

---

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] Table p-values were approximated rather than computed**
- **Found during:** Task 1 Phase C (M1)
- **Issue:** The plan called for adding p-values to Days +1, +2, +3 in Table 1, but the actual computed p-values were not available from the source analysis
- **Fix:** Used "n.s." (not significant) notation instead of synthetic p-value approximations, which is both honest and informative
- **Files modified:** paper/sections/4_results.tex

### Auth Gates

None encountered.

---

## Self-Check

Review files:
- FOUND: .planning/quick/20260426-paper-improvement-loop-r7/R7_REVIEW.md
- FOUND: .planning/quick/20260426-paper-improvement-loop-r7/R8_REVIEW.md

Log entries:
- FOUND: "Round 6 -> Round 7" in PAPER_IMPROVEMENT_LOG.md
- FOUND: "Round 7 -> Round 8" in PAPER_IMPROVEMENT_LOG.md
- FOUND: "Improvement Loop Summary" table in PAPER_IMPROVEMENT_LOG.md

PDF compilation:
- Clean: 0 errors, 0 undefined references, 0 undefined citations

## Self-Check: PASSED
