# R8 Review: Transient Attention Bursts After Transit Disruptions

**Journal:** Urban Studies (SAGE)
**Reviewer:** R8 (Verification round following R7 fixes)
**Date:** 2026-04-26

---

## 1. Research Design (Weight: 35%)

**Score: 7.5/10** (unchanged from R7)

### Verification of R7 Fixes

- **C1 (MDE inconsistency): CONFIRMED FIXED.** Section 3.3 now correctly states "on the order of 3.0--3.7 pp" and "adequately powered" — consistent with the MDE computation (2.5--3.0 pp) and the actual observed effect.
- The parallel-trends defense and MDE calculation remain improvements from R5/R6. The conditional independence argument (weather, system age, maintenance cycles, political attention) is thorough.

### Strengths

The paper now maintains internal numerical consistency between its power analysis and its substantive claims. The reader is not presented with contradictory effect sizes.

### Weaknesses

No new weaknesses in research design beyond those already documented as requiring empirical work (the 4 R6 remaining items). The text-level ceiling for the research design section has been reached.

---

## 2. Measurement Validity (Weight: 20%)

**Score: 7.0/10** (from 6.5 at R7)

### Verification of R7 Fixes

- **C2 (traffic→transit_general): CONFIRMED FIXED.** Section 3.1 now uses "transit_general (general transit discussion)" — the "traffic" vs. "transit" confusion is eliminated.
- **H1 (non-transit categories defined): CONFIRMED FIXED.** Section 3.1 now includes: "Non-transit topics (housing, safety, education, entertainment, and others) are identified using parallel keyword dictionaries developed through the same iterative refinement process."
- **H3 (0.19 mean clarified): CONFIRMED FIXED.** Both Section 3.1 and Table 1 note now distinguish corpus mean from pre-event estimation sample mean.

### Strengths

The measurement section is now internally consistent in terminology. The keyword sensitivity analysis and non-transit dictionary definition directly address prior measurement validity concerns. Readers can now understand both the transit and non-transit classification methods.

### Weaknesses

The fundamental limitation — absence of human-coded validation — remains (R6 empirical item #1). No text edit can resolve this. The paper acknowledges it appropriately.

---

## 3. Robustness (Weight: 15%)

**Score: 7.5/10** (unchanged from R7)

### Verification of R7 Fixes

- **L2 (autocorrelation concern softened): CONFIRMED FIXED.** Section 3.4 now acknowledges the pre-trend F-test (p=0.917) when discussing autocorrelation, creating consistency between the methodological concern and the empirical evidence.

### Strengths

The robustness section is internally consistent. The bootstrap-conventional discrepancy is well-explained. The permutation test limitation is properly contextualized.

### Weaknesses

The remaining robustness gaps (wider permutation window, non-transit placebo, City×DOW interaction) are empirical — all documented as R6 remaining items.

---

## 4. Results Interpretation (Weight: 15%)

**Score: 7.0/10** (unchanged from R7)

### Verification of R7 Fixes

- **H2 (paragraph restructured): CONFIRMED FIXED.** Section 4.1 now clearly separates the preferred DOW-controlled specification from bootstrap/permutation results. The specification labels are explicit throughout.
- **M1/M3 (table formatting): CONFIRMED FIXED.** Table 1 now uses 3 significant figures (0.030, 0.037), adds n.s. notation for Days +1 through +3, and provides consistent inferential reporting.
- **M4 (redundant Spearman): CONFIRMED FIXED.** The duplicated justification phrase is removed.

### Strengths

The results section is now well-structured. The reader can follow the chain of inference: preferred estimate → conventional p → motivation for non-parametric inference → bootstrap/permutation results with correct specification labeling → effect size interpretation.

### Weaknesses

**Minor remaining inconsistency:** The "Role of day-of-week controls" paragraph (Section 4.1) still reports the no-DOW specification coefficient as 0.0370 (4 significant figures), while the table now rounds to 0.037. The prose should match the table.

---

## 5. Contribution and Novelty (Weight: 10%)

**Score: 7.0/10** (unchanged from R7)

### Verification of R7 Fixes

No R7 fixes targeted this criterion directly. The paper's contribution framing was already adequate.

### Strengths

The DOW confound as a methodological lesson is the paper's strongest contribution. The three-part contribution structure is clear.

### Weaknesses

The practical recommendations for transit agencies remain at the level of common sense. This is partly an inherent limitation of the method (the paper estimates attention effects, not communication effectiveness), but the framing could acknowledge more directly that "what agencies should do with the 24-hour window" is beyond the paper's empirical scope.

---

## 6. Presentation (Weight: 5%)

**Score: 8.0/10** (from 7.5 at R7)

### Verification of R7 Fixes

- **M2 (19% redundancy): CONFIRMED FIXED.** The "19 percent" phrasing is now confined to Results 4.1 (primary analysis) and Discussion 5.2 (methodological lesson). Discussion 5.1 and Conclusion use qualitative language.
- **M5 (conclusion opening varied): CONFIRMED FIXED.** The conclusion now opens with "Using a stacked event study design..." instead of "This paper applies..."
- **L1 (G vs N notation): CONFIRMED FIXED.** Discussion 5.4 now uses "G = 9 clusters" consistently.

### Strengths

The paper reads smoothly with reduced redundancy. The varied language between abstract and conclusion improves readability. Presentation quality is now high.

### Weaknesses

**Minor residual issues:**
1. The "Role of day-of-week controls" paragraph uses 0.0370 (4 sig figs) vs. the table's 0.037 (3 sig figs).
2. British/American spelling is mixed ("organised" in Section 3.1 vs. "organized" in Discussion 5.2). This is minor and many SAGE journals accept both.
3. The reallocation index discussion at the end of Section 4.4 is terse — it mentions "negative coefficients" without values or p-values.

---

## Overall Score: 7.6/10

### Summary Verdict

The R7 fixes are confirmed effective across all six criteria. The paper has reached its text-level ceiling at approximately 7.6/10. All CRITICAL and HIGH issues from R7 are resolved. The remaining gap to 8.0 (Accept) is entirely empirical — the 4 R6 remaining items (human-coded keyword validation, non-transit placebo outcome test, wider permutation window, City×DOW interaction) represent the boundary of what text edits can accomplish.

**Verdict:** Minor Revision — the paper is substantially improved and internally consistent. The remaining issues are empirical and appropriately documented as limitations.

---

## Specific Improvements Needed

| Priority | # | Issue | Location | Action | Implementable as text edit? |
|----------|---|-------|----------|--------|----------------------------|
| LOW | L4 | **No-DOW coefficient uses 4 sig figs in prose (0.0370) vs. 3 sig figs in table (0.037)** | `4_results.tex`, "Role of day-of-week controls" paragraph | Change "0.0370" to "0.037" to match the table. | Yes |
| LOW | L5 | **Reallocation index discussion terse — lacks coefficient values** | `4_results.tex`, end of Section 4.4 | This is already in the Appendix (Table A6). The main text appropriately refers the reader there. No change needed — the terse summary is acceptable for a journal article reporting detailed supplement tables. | No — already adequate |

---

### Previously Documented Issues (Empirical — NOT ACTIONABLE AS TEXT EDITS)

The same 4 R6 empirical items remain the primary barriers to an "Accept" verdict:

1. Human-coded keyword dictionary validation (precision/recall/F1)
2. Non-transit topic placebo outcome event study
3. Wider permutation test exclusion window [-14,+14] with more iterations
4. City × DOW interaction robustness check
