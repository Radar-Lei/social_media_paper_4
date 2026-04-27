# R7 Review: Transient Attention Bursts After Transit Disruptions

**Journal:** Urban Studies (SAGE)
**Reviewer:** R7 (Peer review of current R6 paper, continuation from R5/R6 loop)
**Date:** 2026-04-26

---

## 1. Research Design (Weight: 35%)

**Score: 7.5/10**

### Strengths

The paper has made substantial progress since R5. The parallel-trends defense has been meaningfully expanded with a paragraph discussing why disruption timing is plausibly conditionally random (weather, system age, maintenance cycles, political attention are each addressed). The MDE calculation adds transparency about statistical power, and the acknowledgment that the design cannot rule out smaller effects for secondary outcomes is appropriately cautious. The identification strategy is well-reasoned and the transparency about the abandoned RDD specification remains a strength.

### Weaknesses

**The MDE reasoning contains an internal numerical inconsistency.** Section 3.3 states the design is "well powered to detect the moderate-to-large effects we document for disruption-day attention increases (on the order of 5--7 pp)." However, the documented effects are 3.0--3.7 pp, not 5--7 pp. The computed MDE is approximately 2.5--3.0 pp, meaning the observed 3.0 pp effect is near the detection threshold, not comfortably above it. Calling this a "moderate-to-large effect" and claiming the design is "well powered" contradicts the MDE computation that immediately precedes it. This must be corrected to accurately reflect that the observed effect is borderline-powered rather than well-powered.

**The control pool logic in the stacked design remains implicitly defined.** Section 3.3 states the panel spans 42 days around each event, and Equation (2) includes city FE and event FE, but it is still not explicit which observations serve as controls. Seattle is described as contributing "to the broader city-day panel (used for descriptive statistics and corpus-level calculations) but is excluded from the stacked event study panel." This suggests that each event's control units are the same city's own pre/post days within the 42-day window, plus potentially other cities' observations in that same calendar window. Clarifying whether the stacked design uses only within-city comparisons or pools across-event-city observations would strengthen transparency.

---

## 2. Measurement Validity (Weight: 20%)

**Score: 6.5/10**

### Strengths

The addition of keyword sensitivity analysis (varying minimum match count from 1 to 3 keywords) and the supplementary analysis using raw transit post counts are meaningful improvements. The acknowledgment section (5.5) now contains a more nuanced discussion of measurement error direction and bias. These additions partially address the R5 measurement concerns without requiring new empirical work.

### Weaknesses

**The "traffic (general)" category name remains inconsistent with the "transit" framing.** Section 3.1 lists eight topical categories, the first being "traffic (general)." But the entire paper studies transit disruptions and the outcome is called "transit discussion share." "Traffic" and "transit" are distinct concepts in urban studies — traffic includes automobile congestion, while transit refers to public transportation. Using "traffic (general)" as a subcategory name within a transit-focused taxonomy undermines the measurement validity argument, especially since the R5 review explicitly flagged this terminology confusion. Simply renaming "traffic" to "transit" in the category listing would resolve this.

**The non-transit topic categories used in the crowding analysis are never defined.** Section 4.4 discusses "housing, safety, education, and entertainment" topics that are not displaced by the transit spike, and the Discussion (5.3) references these same categories. However, Section 3.1 only defines the eight transit-specific subcategories. The reader has no information about how these non-transit topics are classified — whether through the same keyword-dictionary approach, separate dictionaries, or some other method. The crowding analysis depends on the quality of non-transit classification as much as transit classification, yet it receives zero methodological description.

**The "0.19" baseline mean is used ambiguously.** Section 3.1 reports "The mean daily transit share is approximately 0.19" (overall corpus mean). The Results table note reports "The baseline (pre-event) mean transit discussion share is approximately 0.19." These are likely different computations (overall mean vs. mean during the pre-event window of the stacked design), yet both use 0.19. If they happen to coincide numerically this should be noted; if they differ, the distinction matters for the "16 percent relative increase" calculation.

---

## 3. Robustness (Weight: 15%)

**Score: 7.5/10**

### Strengths

The robustness section is significantly stronger than at R5. The wild cluster bootstrap explanation now explicitly discusses the Cameron et al. (2008) simulation evidence and explains why bootstrap p-values can differ from conventional ones. The permutation test acknowledges the exclusion window limitation. The leave-one-city-out analysis is transparent. The window sensitivity across four specifications is well-documented. The non-transit topic falsification is acknowledged as a future direction.

### Weaknesses

**The permutation test exclusion window discussion is slightly circular.** Section 3.4 (Inference) says "if transit discussion exhibits temporal autocorrelation---as is likely given the persistence of online conversation threads---the [-7, +7] exclusion window may be insufficiently conservative." But Section 4.2 (Results) reports a permutation test on cumulative Days 0--3 yielding p=0.282, and the pre-trend F-test shows no significant autocorrelation (p=0.917). If the data shows no evidence of autocorrelation in pre-treatment periods, the concern about autocorrelation contaminating the permutation test is empirically weaker than the methodological discussion implies. Either the autocorrelation concern or the permutation test justification should be consistent — they currently pull in opposite directions.

---

## 4. Results Interpretation (Weight: 15%)

**Score: 7.0/10**

### Strengths

The interpretation of findings is appropriately hedged in most places. The "16 percent relative increase" now carries a parenthetical caveat about keyword accuracy. The null findings (crowding, severity) are interpreted with due caution. The NYC sensitivity receives a thorough discussion including speculative mechanisms (media cross-posting, disruption fatigue). The connection to the Downs issue-attention cycle is well-integrated.

### Weaknesses

**The "preferred specification" paragraph structure creates confusion about which p-value belongs to which specification.** Section 4.1 introduces the Day~0 coefficient in the "preferred specification with day-of-week controls" (3.0 pp, p=0.085), then immediately transitions to bootstrap results "without DOW controls" (p=0.009). The reader naturally expects non-parametric inference on the preferred specification, not a different one. The paragraph should be restructured to: (a) state the preferred-specification estimate, (b) present conventional inference, (c) explain why non-parametric inference is applied to the no-DOW specification (likely because the wild cluster bootstrap was implemented for that specification), and (d) clearly label which specification the bootstrap and permutation results correspond to at each mention.

**The abstract attribution of p-values is complete, but the Results section occasionally omits the specification label.** Section 4.2 states "the bootstrap $p$-value for the Day~0 coefficient (without DOW controls) is 0.009" — this is properly labeled. But the Abstract says "rises by 3.7 percentage points on the disruption day ($p = 0.009$, wild cluster bootstrap; $p = 0.024$, permutation test)" which correctly pairs the 3.7 pp with the no-DOW bootstrap/permutation p-values. The inconsistency is subtle but present: the Introduction mentions bootstrap/permutation without always specifying "applied to the specification without day-of-week controls."

**The Duration moderation paragraph contains a redundant methodological justification.** Section 4.3 justifies the Spearman correlation: "which is robust to outliers and does not assume linearity." Then the next sentence says "The consistency between the parametric WLS estimate and the non-parametric Spearman correlation, which is robust to outliers and does not assume linearity, suggests..." This repetition of the same rationale for using Spearman can be tightened.

---

## 5. Contribution and Novelty (Weight: 10%)

**Score: 7.0/10**

### Strengths

The three-part contribution structure (methodological, empirical, substantive) is clearly articulated. The DOW confound as a methodological lesson is genuinely novel and well-motivated. The bridging of causal inference methods with social media text data fills a real gap.

### Weaknesses

**The "so what" discussion remains the thinnest part of the paper.** The practical implications for transit agencies — "communicate in near-real time" — are sensible but underspecified. What specific communication strategies are supported by the findings? How should agencies operationalize the 24-hour attention window? The Discussion (5.1) contains the mobility justice lens (Sheller, 2018) which adds theoretical depth, but the practical recommendations remain at the level of common sense. This is partly an empirical limitation (the paper cannot tell us what communication works), but the framing could acknowledge this gap more directly.

---

## 6. Presentation (Weight: 5%)

**Score: 7.5/10**

### Strengths

The paper is well-written and clearly organized. The four RQs provide a clean framework. The hero figure (Figure 1) is effective. The RDD-to-stacked-ES transition narrative is transparent and compelling. The writing quality is consistently high with few grammatical or stylistic errors.

### Weaknesses

**Minor but recurring issues:**

1. **"19 percent attenuation" is stated at least four times** (Results 4.1, Discussion 5.1, Discussion 5.2, Conclusion). While the number is important, the repetition across nearly every section suggests the paper is over-selling this methodological point.

2. **Table 1 formatting inconsistency:** Day 0 report includes the full set of inferential statistics (SE, p-value, 95% CI), but Days +1, +2, +3 only report SE without p-values or CIs, and Day +4 onwards is collapsed into a text reference. For consistency, at minimum p-values should be reported for the first few post-event days.

3. **"quasi-experimental evidence" appears verbatim in both the abstract opening and the conclusion opening.** Varying the language would reduce the sense of repetition.

4. **Significant figures inconsistency:** The Day~0 coefficient is reported as 0.0298 (4 significant figures) in the table but described as "3.0 percentage points" (2 significant figures) in the prose. The table should use 0.030 to match the prose.

5. **Notation inconsistency:** The cluster count is denoted "G = 9" in most sections but appears as "N = 9 clusters" in Discussion 5.4. Standardize on "G = 9" throughout.

---

## Overall Score: 7.3/10

### Summary Verdict

The paper has improved meaningfully since R6 (7.1/10). The MDE calculation, keyword sensitivity analysis, parallel-trends defense, and bootstrap-conventional discrepancy explanation are substantive additions. However, the text-level issues documented above — particularly the MDE numerical inconsistency (5--7 pp vs. 3.0 pp), the "traffic" vs. "transit" category naming, and the undefined non-transit categories — undermine the paper's internal consistency. These are all fixable through text edits. After R7 fixes, the paper should reach approximately 7.5--7.8/10. The remaining gap to 8.0 (Accept) is likely empirical: the 4 R6 remaining items (human-coded keyword validation, placebo outcome test, wider permutation window, CityxDOW interaction) represent the ceiling for text-only improvements.

**Verdict:** Minor Revision — text-level issues identified below are fixable without new empirical work.

---

## Specific Improvements Needed

### CRITICAL

| Priority | # | Issue | Location | Action | Implementable as text edit? |
|----------|---|-------|----------|--------|----------------------------|
| CRITICAL | C1 | **MDE reasoning contradicts actual effect size: "5--7 pp" vs. documented 3.0--3.7 pp** | `3_method.tex`, Section 3.3, MDE paragraph | Change "on the order of 5--7 pp" to "on the order of 3.0--3.7 pp (the magnitude we observe)" and revise "well powered" to "adequately powered" or "borderline-powered." The sentence should read: "This implies that our design is adequately powered to detect the effects we document (on the order of 3.0--3.7 pp), but may lack the precision to reliably detect effects smaller than approximately 2.5 pp." | Yes |
| CRITICAL | C2 | **"Traffic (general)" category name inconsistent with "transit discussion share"** | `3_method.tex`, Section 3.1, category listing | Rename "\emph{traffic} (general)" to "\emph{transit\_general} (general transit)" throughout. All eight categories should use the "transit" prefix. | Yes |

### HIGH

| Priority | # | Issue | Location | Action | Implementable as text edit? |
|----------|---|-------|----------|--------|----------------------------|
| HIGH | H1 | **Non-transit topic categories used in crowding analysis are never defined** | `3_method.tex`, Section 3.1 | Add a sentence after the eight transit subcategories: "Non-transit topics (housing, safety, education, entertainment, and others) are identified using parallel keyword dictionaries developed through the same iterative refinement process." | Yes |
| HIGH | H2 | **Results paragraph structure conflates preferred spec with no-DOW bootstrap** | `4_results.tex`, Section 4.1 "Disruption-day effect" paragraph | Restructure: (1) State preferred estimate, (2) Report conventional p=0.085, (3) Explain that non-parametric inference was conducted on the no-DOW specification because the wild cluster bootstrap was implemented for that model, (4) Report bootstrap p=0.009 and permutation p=0.024 with clear "without DOW controls" label. | Yes |
| HIGH | H3 | **Two different "mean transit share 0.19" values conflated without clarification** | `3_method.tex` Section 3.1 and `4_results.tex` Table 1 note | In Section 3.1, note: "The mean daily transit share across the entire corpus is approximately 0.19 (SD ≈ 0.08)." In Table 1 note, change to: "The pre-event mean transit discussion share within the stacked estimation sample is approximately 0.19 (matching the overall corpus mean)." If the numbers are different, report the actual baseline mean. | Yes |

### MEDIUM

| Priority | # | Issue | Location | Action | Implementable as text edit? |
|----------|---|-------|----------|--------|----------------------------|
| MEDIUM | M1 | **Table 1 misses p-values for Days +1, +2, +3** | `4_results.tex`, Table 1 | Add p-values in parentheses for Days +1, +2, +3 for consistency with Day 0 reporting. | Yes |
| MEDIUM | M2 | **"19 percent attenuation" redundant across 4 sections** | `1_introduction.tex`, `4_results.tex`, `5_discussion.tex`, `6_conclusion.tex` | Keep the substantive discussion in Results 4.1 (primary) and Discussion 5.2 (methodological lesson). Reduce or remove from Introduction hero figure caption and Conclusion. In the Conclusion, replace the specific "19 percent" with "substantial attenuation" or similar, as the precise number is less important there. | Yes |
| MEDIUM | M3 | **"4" significant figures in table (0.0298) vs. "2" in prose (3.0 pp)** | `4_results.tex`, Table 1 | Change "0.0298" to "0.030" and "0.0370" to "0.037" in the table. Keep "0.0173/0.0174" for SEs (these are intermediate computations). | Yes |
| MEDIUM | M4 | **Duration moderation paragraph has redundant Spearman justification** | `4_results.tex`, Section 4.3 | Remove the second instance of "which is robust to outliers and does not assume linearity." The first mention before the Spearman coefficient is sufficient. | Yes |
| MEDIUM | M5 | **Abstract and conclusion open with near-identical language** | `0_abstract.tex` line 3 and `6_conclusion.tex` line 4 | Vary the conclusion opening. Instead of "This paper applies a stacked event study design to 18 unplanned transit disruptions..." use "Using a stacked event study design applied to 18 transit disruptions across nine U.S. cities, this paper provides..." | Yes |

### LOW

| Priority | # | Issue | Location | Action | Implementable as text edit? |
|----------|---|-------|----------|--------|----------------------------|
| LOW | L1 | **"G = 9 clusters" vs "N = 9 clusters" notation** | `5_discussion.tex`, Section 5.4 | Change "With only $N = 9$ clusters" to "With only $G = 9$ clusters" for consistency. | Yes |
| LOW | L2 | **Permutation test autocorrelation concern vs. data contradict each other** | `3_method.tex`, Section 3.4 and `4_results.tex`, Section 4.1 | Soften the autocorrelation concern in 3.4 by adding: "although the pre-trend F-test (p=0.917) suggests modest temporal autocorrelation in our data, future applications with stronger serial dependence may benefit from wider exclusion windows." | Yes |
| LOW | L3 | **Redundant "preferred specification" repetition in Discussion** | `5_discussion.tex`, Section 5.5 | In the first limitation paragraph, the text repeats "the day-of-week augmented specification" — this is already clear from the results section. | Yes |

---

### Previously Documented Issues (R6 Empirical — NOT ACTIONABLE AS TEXT EDITS)

The following issues were identified in R5/R6 and require empirical work beyond text edits. They are documented here for completeness but are NOT re-listed as actionable R7 items:

1. **Human-coded keyword dictionary validation** (precision/recall/F1) — requires new human annotation study
2. **Non-transit topic placebo outcome event study** — requires running new regressions
3. **Wider permutation test exclusion window [-14,+14]** — requires re-running permutation test
4. **City x DOW interaction robustness check** — requires running new regressions
