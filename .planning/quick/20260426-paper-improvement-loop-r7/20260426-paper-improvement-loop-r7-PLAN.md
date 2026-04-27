---
name: auto-paper-improvement-loop-r7
phase: quick-r7
plan: 01
type: quick
created: 2026-04-26
wave: 1
depends_on: []
files_modified:
  - paper/PAPER_IMPROVEMENT_LOG.md
  - paper/sections/0_abstract.tex
  - paper/sections/1_introduction.tex
  - paper/sections/2_literature_review.tex
  - paper/sections/3_method.tex
  - paper/sections/4_results.tex
  - paper/sections/5_discussion.tex
  - paper/sections/6_conclusion.tex
  - paper/main.pdf
autonomous: true
requirements:
  - POLISH-01   # Phase 10: Final proofread of all LaTeX sections
  - POSTSUB-01  # Phase 40 prep: Revise manuscript sections as needed

must_haves:
  truths:
    - "Each paper section is read and critically assessed by the executor acting as a peer reviewer"
    - "A structured review (R7) identifies text-level issues distinct from empirical-only issues already documented"
    - "All text-level fixable issues from R7 are implemented in the LaTeX source files"
    - "PDF recompiles with zero errors after R7 fixes"
    - "A second structured review (R8) verifies R7 improvements and scores the updated paper"
    - "All text-level fixable issues from R8 are implemented"
    - "PDF recompiles with zero errors after R8 fixes"
    - "R7 and R8 scores and changes are recorded in PAPER_IMPROVEMENT_LOG.md"
  artifacts:
    - path: "paper/PAPER_IMPROVEMENT_LOG.md"
      provides: "Full improvement history with R7 and R8 entries appended"
      contains: "Round 6 → Round 7"
    - path: ".planning/quick/20260426-paper-improvement-loop-r7/R7_REVIEW.md"
      provides: "Structured peer review of current R6 paper"
    - path: ".planning/quick/20260426-paper-improvement-loop-r7/R8_REVIEW.md"
      provides: "Structured peer review of R7-updated paper, verifying improvements"
    - path: "paper/main.pdf"
      provides: "Final compiled PDF with R7 and R8 improvements applied"
  key_links:
    - from: "R7_REVIEW.md identified issues"
      to: "paper/sections/*.tex edits"
      via: "executor reads review, identifies text-level items, edits corresponding .tex files"
      pattern: "sections/[0-6]_*.tex"
    - from: "paper/sections/*.tex edits"
      to: "paper/main.pdf"
      via: "latexmk -pdf main.tex in paper/"
      pattern: "latexmk.*main"
    - from: "R8_REVIEW.md identified issues"
      to: "paper/PAPER_IMPROVEMENT_LOG.md"
      via: "final scores and summary appended to improvement log"
      pattern: "Round 6 → Round 7|Round 7 → Round 8"
---

<objective>
Run 2 rounds of autonomous paper improvement (R7, R8) via structured peer review, implement text-level fixes, and recompile, on the paper at `paper/`.

Purpose: Continuation of the auto-review loop from R6 (7.1/10, Minor Revision). R6 remaining issues are empirical (human-coded keyword validation, placebo outcome test, wider permutation window, CityxDOW interaction) and cannot be addressed with text edits. R7 and R8 search for NEW text-level issues that can be fixed in LaTeX — pushing the score toward 8.0+ (Accept) territory.

Output: Updated .tex files, recompiled PDF, R7_REVIEW.md, R8_REVIEW.md, and appended PAPER_IMPROVEMENT_LOG.md entries.
</objective>

<execution_context>
@$HOME/.claude_ds/get-shit-done/workflows/execute-plan.md
@$HOME/.claude_ds/get-shit-done/templates/summary.md
</execution_context>

<context>
@.planning/STATE.md — Milestone v1.0 completed, paper at R6
@.planning/quick/20260426-paper-improvement-loop/SUMMARY.md — Previous R5->R6 results
@.planning/quick/20260426-paper-improvement-loop/R5_REVIEW.md — R5 review format reference
@paper/PAPER_IMPROVEMENT_LOG.md — Full improvement history (R0 through R2)
@paper/main.tex — Paper entry point
@paper/sections/*.tex — All 7 paper sections

<interfaces>
Paper structure for executor reference. No need to explore codebase.

From main.tex — section loading order:
```latex
\input{sections/0_abstract}          % ~1400 bytes
\input{sections/1_introduction}      % ~8600 bytes
\input{sections/2_literature_review} % ~6900 bytes
\input{sections/3_method}            % ~15200 bytes
\input{sections/4_results}           % ~13900 bytes
\input{sections/5_discussion}        % ~11800 bytes
\input{sections/6_conclusion}        % ~2500 bytes
```

Compilation: `cd paper && latexmk -pdf main.tex` (requires LaTeX with sagej.cls, SageH.bst)

R6 known remaining items (empirical — SKIP, do not re-report as issues):
1. Human-coded keyword dictionary validation (precision/recall)
2. Non-transit topic placebo outcome event study
3. Wider permutation test exclusion window [-14,+14] with more iterations
4. CityxDOW interaction robustness check

Review format: Follow R5_REVIEW.md structure with 6 criteria (Research Design, Measurement Validity, Robustness, Results Interpretation, Contribution and Novelty, Presentation), each with Score/Strengths/Weaknesses, plus overall score and specific improvement table.
</interfaces>
</context>

<tasks>

<task type="auto">
  <name>Task 1: R7 review and text-level fixes</name>
  <files>
    paper/sections/0_abstract.tex
    paper/sections/1_introduction.tex
    paper/sections/2_literature_review.tex
    paper/sections/3_method.tex
    paper/sections/4_results.tex
    paper/sections/5_discussion.tex
    paper/sections/6_conclusion.tex
    paper/main.pdf
    paper/PAPER_IMPROVEMENT_LOG.md
    .planning/quick/20260426-paper-improvement-loop-r7/R7_REVIEW.md
  </files>
  <action>
Phase A — Read the paper thoroughly:

1. Read all 7 section .tex files (`paper/sections/0_abstract.tex` through `6_conclusion.tex`) to understand the full manuscript content.
2. Read `paper/main.tex` for structure context.
3. Read `paper/references.bib` to understand citation coverage.

Phase B — Produce R7 structured review:

Create `.planning/quick/20260426-paper-improvement-loop-r7/R7_REVIEW.md` following the R5_REVIEW.md format:

```
# R7 Review: Transient Attention Bursts After Transit Disruptions

## 1. Research Design (Weight: 35%) — Score: X/10
### Strengths / ### Weaknesses

## 2. Measurement Validity (Weight: 20%) — Score: X/10
### Strengths / ### Weaknesses

## 3. Robustness (Weight: 15%) — Score: X/10
### Strengths / ### Weaknesses

## 4. Results Interpretation (Weight: 15%) — Score: X/10
### Strengths / ### Weaknesses

## 5. Contribution and Novelty (Weight: 10%) — Score: X/10
### Strengths / ### Weaknesses

## 6. Presentation (Weight: 5%) — Score: X/10
### Strengths / ### Weaknesses

## Overall Score: X.X/10
## Summary Verdict

## Specific Improvements Needed

| Priority | # | Issue | Location | Action | Implementable as text edit? |
|----------|---|-------|----------|--------|----------------------------|
| CRITICAL | C1 | ... | file.tex | ... | Yes/No |
| HIGH | H1 | ... | file.tex | ... | Yes/No |
| MEDIUM | M1 | ... | file.tex | ... | Yes/No |
| LOW | L1 | ... | file.tex | ... | Yes/No |
```

Key review guidelines:
- CRITICAL/HIGH issues must be new issues NOT already documented as R6 remaining items. Look for: internal contradictions, ambiguous language, unwarranted certainty, missing connections between sections, logical gaps, presentation clarity, citation issues, figure/table descriptions, terminology drift, numerical consistency.
- MEDIUM issues: minor wording improvements, transition quality, paragraph structure, citation formatting, consistency polish.
- LOW issues: typos, grammar, LaTeX formatting nits.
- SKIP entirely: the 4 R6 empirical items (human-coded validation, placebo outcome test, wider permutation window, CityxDOW interaction). Note them as "previously documented — requires empirical work" but do not re-list as actionable issues.
- Rate conservatively. A score of 8.5+ would mean "Accept with minor polish." The paper is currently at 7.1. R7 should target ~7.5-8.0 if text-level improvements are substantive.

Phase C — Implement text-level fixes from R7:

1. Re-read R7_REVIEW.md and identify every issue marked "Implementable as text edit? Yes"
2. For each fixable issue, use Edit to modify the corresponding .tex file
3. Prioritize: CRITICAL first, then HIGH, then MEDIUM, then LOW
4. For each edit, ensure the fix addresses the reviewer concern without introducing new errors
5. Do NOT touch empirical-only issues (the 4 R6 items) — these are out of scope for text edits

Phase D — Recompile:

Run: `cd paper && latexmk -pdf main.tex`
Verify: zero errors, zero undefined references, zero undefined citations.
Run a second time to resolve cross-references: `cd paper && latexmk -pdf main.tex`

Phase E — Log R7:

Append to `paper/PAPER_IMPROVEMENT_LOG.md`:

```
## Round 6 to Round 7 (GPT-5.4 xhigh Review)

**Round 7 Score:** X.X/10 ([Verdict])

### Fixes Applied:
{numbered list of issues fixed, formatted like R5 to R6 entries in the existing log}
```
  </action>
  <verify>
    <automated>bash -c 'test -f .planning/quick/20260426-paper-improvement-loop-r7/R7_REVIEW.md && test -s .planning/quick/20260426-paper-improvement-loop-r7/R7_REVIEW.md && echo "R7_REVIEW.md exists and non-empty"'</automated>
  </verify>
  <done>
    - R7_REVIEW.md exists with structured review following R5 format (6 criteria + improvement table)
    - All CRITICAL/HIGH/MEDIUM/LOW text-level fixes applied to .tex files
    - R6 empirical-only items are NOT re-listed as actionable issues
    - `latexmk -pdf main.tex` completes with zero errors, zero undefined references
    - PAPER_IMPROVEMENT_LOG.md has "Round 6 to Round 7" entry with score and fixes list
  </done>
</task>

<task type="auto">
  <name>Task 2: R8 review, final fixes, and log</name>
  <files>
    paper/sections/0_abstract.tex
    paper/sections/1_introduction.tex
    paper/sections/2_literature_review.tex
    paper/sections/3_method.tex
    paper/sections/4_results.tex
    paper/sections/5_discussion.tex
    paper/sections/6_conclusion.tex
    paper/main.pdf
    paper/PAPER_IMPROVEMENT_LOG.md
    .planning/quick/20260426-paper-improvement-loop-r7/R8_REVIEW.md
  </files>
  <action>
Phase A — Review the R7-updated paper:

1. Read the updated section .tex files (focus on sections modified in Task 1 — check modification timestamps)
2. Read the recompiled `paper/main.pdf` for visual/structural verification
3. Read `R7_REVIEW.md` to understand what was already fixed

Phase B — Produce R8 structured review:

Create `.planning/quick/20260426-paper-improvement-loop-r7/R8_REVIEW.md` with the same format as R7_REVIEW.md.

R8 is a verification + polish round. Its purpose is:
1. Confirm that R7 fixes actually resolved the issues (re-check each CRITICAL/HIGH item)
2. Find any remaining text-level issues that R7 missed
3. Catch new issues introduced by R7 edits
4. Assess whether the paper has reached a score plateau (text-level ceiling)

Score the paper honestly. If R7 fixes were substantive, R8 should show improvement. If the paper has reached its text-level ceiling (no more fixable text issues), acknowledge this — the remaining gaps are empirical.

Phase C — Implement R8 text-level fixes:

Same process as Task 1 Phase C. Edit .tex files for all fixable issues.

Phase D — Recompile:

`cd paper && latexmk -pdf main.tex` (twice for cross-refs). Verify clean compilation.

Phase E — Final log update:

Append to `paper/PAPER_IMPROVEMENT_LOG.md`:

```
## Round 7 to Round 8 (GPT-5.4 xhigh Review)

**Round 8 Score:** X.X/10 ([Verdict])

### Fixes Applied:
{numbered list}

### Remaining Limitations (Empirical):
{the 4 R6 items, plus any new empirical-only issues identified in R7/R8}
```

Also add a summary table at the end of the log:

```
## Improvement Loop Summary

| Round | Score | Verdict | Key Changes |
|-------|-------|---------|-------------|
| R0 | ~5.5/10 | — | Initial draft |
| R1 | ~6.2/10 | — | Abstract/citations fix |
| R2 | ~6.6/10 | — | Hero figure/DOW spec fix |
| R3 | ~6.4/10 | — | Auto-review |
| R4 | 6.13/10 | Minor Revision | 4-round auto-review completed |
| R5 | 6.4/10 | Major Revision | Fresh review, 13 issues fixed |
| R6 | 7.1/10 | Minor Revision | Remaining issues identified |
| R7 | X.X/10 | [Verdict] | [Summary] |
| R8 | X.X/10 | [Verdict] | [Summary] |
```
  </action>
  <verify>
    <automated>bash -c 'test -f .planning/quick/20260426-paper-improvement-loop-r7/R8_REVIEW.md && test -s .planning/quick/20260426-paper-improvement-loop-r7/R8_REVIEW.md && echo "R8_REVIEW.md exists and non-empty"'</automated>
  </verify>
  <done>
    - R8_REVIEW.md exists confirming R7 improvements and identifying remaining issues
    - All text-level fixes from R8 applied to .tex files
    - `latexmk -pdf main.tex` completes with zero errors, zero undefined references
    - PAPER_IMPROVEMENT_LOG.md has "Round 7 to Round 8" entry AND improvement loop summary table
    - Remaining limitations (empirical-only) are clearly documented
  </done>
</task>

</tasks>

<verification>
Overall checks:
1. `grep -c "Round 6.*Round 7" paper/PAPER_IMPROVEMENT_LOG.md` returns >= 1 (R7 logged)
2. `grep -c "Round 7.*Round 8" paper/PAPER_IMPROVEMENT_LOG.md` returns >= 1 (R8 logged)
3. `cd paper && latexmk -pdf main.tex 2>&1 | grep -c "Error"` returns 0 (no LaTeX errors)
4. Both review files have the 6-criterion structured format matching R5_REVIEW.md
</verification>

<success_criteria>
- [ ] R7_REVIEW.md contains structured peer review with 6 scored criteria and specific improvement table
- [ ] R8_REVIEW.md contains structured peer review verifying R7 improvements
- [ ] At least 5 text-level issues identified and fixed across R7+R8 (minimum bar)
- [ ] Zero empirical-only issues re-reported as actionable (the 4 R6 remaining items are noted but skipped)
- [ ] PAPER_IMPROVEMENT_LOG.md has complete R7 and R8 entries with improvement loop summary table
- [ ] Final PDF compiles cleanly with `latexmk -pdf main.tex` (zero errors)
- [ ] Both review rounds documented in SUMMARY.md for this quick task
</success_criteria>

<output>
After completion, create `.planning/quick/20260426-paper-improvement-loop-r7/SUMMARY.md` containing:
- R7 score, verdict, and key fixes applied
- R8 score, verdict, and key fixes applied
- Final paper status and remaining limitations
- Reference paths to R7_REVIEW.md and R8_REVIEW.md
</output>
