# R5 Review: Transient Attention Bursts After Transit Disruptions

**Journal:** Urban Studies (SAGE)
**Reviewer:** R5 (Fresh review, no prior context)
**Date:** 2026-04-26

---

## 1. Research Design (Weight: 35%)

**Score: 7/10**

### Strengths

The paper makes a genuine methodological contribution by bridging the stacked event study design (Cengiz et al., 2019) with social media text data. The identification strategy is carefully reasoned: the stacked design avoids TWFE contamination from staggered treatment timing, pre-trend falsification tests are built into the event study framework, and the inclusion of day-of-week fixed effects addresses a meaningful confound. The authors are commendably transparent about why an earlier RDD specification was abandoned (Section 3.4), which signals intellectual honesty.

The four research questions are well-sequenced and internally coherent, moving from the primary causal effect (RQ1), to persistence (RQ2), to displacement (RQ3), and finally to moderation (RQ4). The pre-registration of H1 is noted, though the paper does not provide a pre-registration number or link.

### Weaknesses

**CRITICAL: Event sample size vs. inferential claims.** With only 18 events across 9 city clusters, the effective sample for causal identification is extremely small. The stacked panel has 756 city-day observations, but the effective degrees of freedom are determined by the number of clusters (G=9), not the number of observations. The authors acknowledge this limitation (Section 5.5) but the paper nonetheless makes strong causal claims ("we estimate the causal effect") throughout. The gap between the strength of the causal language and the power of the design is a recurring tension.

**The parallel trends assumption is inadequately defended for this context.** The pre-trend falsification tests are a necessary condition but not a sufficient one. In a standard DiD/event study setting, parallel trends is justified by the expectation that treated and control units would have evolved similarly absent treatment. Here, the "treatment" is a disruption event, and the "control" observations are the same city's own pre/post period. The assumption is effectively that the disruption date is as-good-as-random conditional on city and event FE plus DOW controls. But transit disruptions are not randomly timed: they may correlate with system age, maintenance schedules, ridership levels, weather, or political attention. The paper does not discuss what drives disruption timing or why we should believe it is orthogonal to discourse trends.

**The stacked design's control pool is ambiguous.** Section 3.3 states the panel spans 42 days around each event, but it is unclear which cities serve as controls. Seattle has "no qualifying events" and "contributes to the stacked panel as a control" (Section 3.2), but does every event use all non-event cities as controls, or only within-event-city observations? The specification in Equation (2) includes city FE and event FE but no explicit interaction; this should be clarified.

**No discussion of power analysis or minimum detectable effect.** With G=9 clusters and 18 events, what effect size could the design reliably detect? The paper does not report a minimum detectable effect (MDE), making it difficult to interpret null findings for RQ2 (persistence), RQ3 (crowding), and the moderation analyses.

---

## 2. Measurement Validity (Weight: 20%)

**Score: 5/10**

### Strengths

Using a share metric (transit posts / total posts) rather than raw counts is a defensible normalization strategy. The eight-category topic taxonomy is reasonable and covers the main dimensions of transit discourse.

### Weaknesses

**CRITICAL: No validation of the keyword dictionary.** The classification of 432,321 posts into topical categories relies entirely on a keyword-dictionary approach developed through "iterative refinement on a random sample of 500 posts." There is no report of precision, recall, F1 score, or inter-coder agreement against a human-coded benchmark. The authors acknowledge this in Section 5.5 ("the absence of formal validation against human-coded ground truth is a limitation"), but this is not merely a limitation -- it is a fundamental measurement concern. If the keyword dictionary systematically misclassifies posts (e.g., over-counting transit posts on days with high general discussion of traffic/congestion), the estimated treatment effect could be partially or wholly an artefact of measurement error. The 500-post development sample is also the only mention of any human review; there is no mention of an independent validation sample.

**The outcome variable is named inconsistently.** The variable is called "traffic discussion share" in Section 3.1 but the paper studies transit disruptions. "Traffic" and "transit" are not synonymous -- traffic could include automobile congestion discussions unrelated to public transit. This naming confusion raises questions about whether the keyword dictionary captures transit-specific discussion or the broader category of traffic/transportation discourse.

**The share metric creates a compositional data problem.** When total post volume is stable (as the crowding analysis suggests), the share of transit posts can increase either because transit posts increase or because non-transit posts decrease. The paper addresses this partly in Section 4.4, but the primary outcome variable (share) conflates numerator and denominator effects. An analysis using the raw count of transit posts (possibly with total posts as an offset in a Poisson or negative binomial model) would be a useful complement.

**No sensitivity analysis of the keyword dictionary.** How robust are the results to reasonable changes in the keyword lists? What happens if the dictionary is broadened or narrowed? The absence of any sensitivity analysis on the measurement instrument is a significant gap given that it is unvalidated.

---

## 3. Robustness (Weight: 15%)

**Score: 7/10**

### Strengths

The robustness section is one of the paper's stronger components. The three-pronged inferential approach (cluster-robust SEs, wild cluster bootstrap, permutation test) is appropriate for the small-cluster setting. The leave-one-city-out analysis is transparent and informative. The window sensitivity analysis across four specifications ([-14,+14] through [-35,+35]) demonstrates stability. The placebo date permutation test is a clean falsification exercise.

The RDD falsification section (Section 4.5 / 3.4) is a model of transparency: the authors document why the RDD fails (donut-hole eliminates the effect, DOW controls reverse the sign, pre-trend violations) rather than suppressing negative results.

### Weaknesses

**HIGH: The bootstrap p-value and the conventional p-value tell conflicting stories.** The conventional cluster-robust p-value is 0.085 (not significant at 0.05), while the wild cluster bootstrap yields p=0.009. This order-of-magnitude discrepancy is not adequately explained. While the bootstrap is preferred with few clusters, such a large divergence could also indicate model instability or sensitivity to the error structure. The paper should discuss why the discrepancy is so large and what it implies about inference.

**The permutation test has a subtle design flaw.** The placebo dates are randomly drawn from the same city's time series, excluding [-7,+7] days around the actual event. But if transit discussion exhibits autocorrelation (which seems likely -- high-transit-discussion days may cluster), the exclusion window may not be wide enough. A 14-day exclusion window would be more conservative.

**No falsification with non-transit topics.** A strong robustness check would be to estimate the same event study specification using the share of, say, housing or sports discussion as the outcome. If the "effect" appears for non-transit topics, it would suggest a general posting-volume shock rather than a transit-specific response.

**The Appendix Tables A2-A4 appear to report RDD estimates, not stacked event study estimates.** Table A2 references "bandwidth sensitivity" and "polynomial order," which are RDD parameters, not stacked event study parameters. This creates confusion about whether the robustness checks in the Appendix correspond to the primary specification (stacked event study) or the supplementary specification (RDD). The main text robustness section (4.2) appears self-contained, but the Appendix tables may inadvertently undermine confidence by reporting results from a specification the authors have explicitly rejected.

---

## 4. Results Interpretation (Weight: 15%)

**Score: 6/10**

### Strengths

The interpretation of the transient spike as consistent with Downs' (1972) "issue-attention cycle" is apt and well-connected to the broader literature. The discussion of the day-of-week confound as a methodological lesson for the field is valuable and likely the paper's most influential practical contribution. The null findings on crowding and severity are appropriately interpreted as substantive rather than merely disappointing.

The duration moderation result (longer disruptions generate weaker responses) is intriguing and the proposed explanation (acute information gaps vs. sustained official communication) is plausible.

### Weaknesses

**HIGH: The paper overstates the causal certainty of its claims.** The abstract states "we estimate the causal effect" and the introduction says the paper "bridges these literatures by... estimating the causal effect." But with G=9 clusters and a marginally significant conventional p-value, the language should be more hedged. The paper establishes an association that is robust to several sensitivity checks and consistent with a causal interpretation, but it does not definitively estimate a causal effect in the way that, say, a randomized trial or a clean natural experiment would.

**The "16 percent relative increase" framing may be misleading.** A 3.0 pp increase on a baseline of 0.19 is described as "roughly a 16 percent relative rise." This is arithmetically correct, but the baseline share of 0.19 is itself an artifact of the unvalidated keyword dictionary. If the true baseline share is lower (say 0.12 due to over-counting), the relative increase would be 25 percent; if higher, it would be smaller. The precision of the "16 percent" figure is unwarranted given the measurement uncertainty.

**The NYC sensitivity deserves more discussion.** The leave-one-city-out analysis shows that excluding NYC attenuates the estimate and raises the p-value to 0.122 (marginally above the 0.10 threshold even for the bootstrap). NYC contributes 4 of 18 events and has the largest transit system in the country. The paper briefly discusses this (Section 5.4) but should more explicitly acknowledge that the evidence is geographically concentrated and that the result may not generalize to cities without NYC-scale transit systems.

**The counter-intuitive duration finding requires more scrutiny.** The negative duration moderation (p=0.025) is based on 18 events. With such a small sample, a single outlier could drive this result. The paper should report a robust regression or a rank-based alternative to confirm the finding is not driven by leverage points.

---

## 5. Contribution & Novelty (Weight: 10%)

**Score: 7/10**

### Strengths

The paper makes a genuine methodological contribution by applying the stacked event study design to social media text data. This bridges two literatures (causal inference in transport economics, and social media analysis in urban studies) that have developed largely in parallel. The finding that day-of-week confounds are a first-order concern for social media event studies is novel and likely to be influential.

The null finding on attention crowding (transit discussion is additive, not substitutive) contributes to understanding online civic discourse dynamics. The transient nature of the response challenges assumptions that social media attention is durable or transformative.

### Weaknesses

**The substantive contribution is modest.** The core finding -- transit disruptions cause a brief spike in transit discussion on Reddit -- is intuitively obvious. The value added is primarily methodological (showing that the effect is causal, quantifying it, and demonstrating the DOW confound) rather than substantive. This is a perfectly valid contribution, but it should be framed accordingly rather than as a major advance in understanding urban discourse.

**The paper does not engage with the "so what" question deeply enough.** Even if the causal effect is real, what does a 3.0 pp one-day increase in Reddit transit discussion tell us about urban governance, transit policy, or civic engagement? The discussion of agency communication strategies (Section 5.1) is sensible but thin. The paper would benefit from a more developed discussion of the normative implications.

---

## 6. Presentation (Weight: 5%)

**Score: 7/10**

### Strengths

The paper is clearly structured and well-written. The four research questions provide a clean organizational framework. The transition from RDD (rejected) to stacked event study (adopted) is transparently documented. The hero figure (Figure 1) effectively previews the main finding.

### Weaknesses

**The terminology is inconsistent.** The outcome variable is called "traffic discussion share" in the methods section and "transit discussion share" in the results and discussion. The abstract uses "transit-related discussion." These should be unified. More importantly, "traffic" and "transit" denote different things in urban studies; this is not merely a stylistic issue.

**The Appendix has inconsistencies with the main text.** Table A1 lists 20 events, but the main text consistently states 18 events (with 2 excluded for insufficient pre-event data). The Appendix should clearly indicate which 2 events were excluded and why. Currently, all 20 events appear in the table without annotation.

**The Appendix tables (A2-A4) appear to report RDD specifications (bandwidth sensitivity, polynomial order, donut-hole) despite the paper explicitly rejecting the RDD as the primary specification.** This creates confusion about whether the robustness evidence supports the stacked event study or the RDD.

**Table 1 in the main text is sparse.** The table only reports the Day 0 coefficient and directs the reader to Figure 2 for the full coefficient vector. For a journal submission, the primary results table should report at minimum the Day 0 through Day +3 coefficients, the joint pre-trend F-test, and the number of observations and clusters.

**Citation formatting appears incomplete in places.** Several references use \citet{} commands that suggest the paper was compiled from a LaTeX source, but the bibliography file was not reviewed. The reference to "goodman2021difference" in Section 3.3 appears to differ from "goodmanbacon2021difference" cited in the literature review, suggesting a possible duplicate entry.

---

## Overall Score: 6.4/10

### Summary Verdict

This is a methodologically ambitious paper that makes a genuine contribution by importing the stacked event study design into social media analysis. The day-of-week confound finding alone is a valuable methodological insight for the field. However, the paper is undermined by (1) an unvalidated measurement instrument, (2) a very small cluster sample that limits inferential certainty, (3) inconsistencies between the main text and appendix, and (4) causal language that outpaces the evidence. The paper is suitable for major revision and resubmission.

---

## Specific Improvements Needed

### CRITICAL

| # | Issue | Location | Action |
|---|-------|----------|--------|
| C1 | **Keyword dictionary unvalidated** | `3_method.tex`, Section 3.1 | Conduct and report a formal validation exercise: randomly sample 300-500 posts, have two human coders classify them, report precision, recall, and F1 for the keyword dictionary against the human-coded benchmark. If validation is not possible before submission, explicitly label the outcome variable as a proxy and conduct sensitivity analysis with alternative keyword thresholds. |
| C2 | **Inconsistent event count: 20 in Appendix vs. 18 in main text** | `appendix.tex`, Table A1 | Clearly annotate the 2 excluded events in Table A1 (mark them with an asterisk and note) or remove them from the table. Add a footnote explaining the exclusion criteria and which events were excluded. |
| C3 | **Parallel trends assumption insufficiently defended** | `3_method.tex`, Section 3.3 | Add a paragraph discussing why disruption timing can be considered as-good-as-random conditional on city and event FE plus DOW controls. Address potential confounders (weather, system age, maintenance cycles) explicitly. Consider adding a balancing test table showing that observable characteristics do not predict disruption timing. |

### HIGH

| # | Issue | Location | Action |
|---|-------|----------|--------|
| H1 | **Bootstrap-conventional p-value discrepancy unexplained** | `4_results.tex`, Section 4.2 | Add 2-3 sentences discussing why the bootstrap p-value (0.009) and conventional p-value (0.085) differ so substantially. Discuss whether this indicates model sensitivity, few-cluster distortions, or something else. Reference relevant simulation evidence on bootstrap performance with G=9 clusters. |
| H2 | **Appendix tables report RDD, not stacked event study** | `appendix.tex`, Tables A2-A4 | Either (a) replace these tables with stacked event study robustness results, or (b) clearly label them as "RDD specification (supplementary)" and add corresponding tables for the stacked event study primary specification. Currently, the Appendix robustness evidence does not directly support the primary specification. |
| H3 | **"Traffic" vs. "transit" terminology inconsistency** | `3_method.tex` Section 3.1, throughout | Unify the outcome variable name. If the dictionary captures only public transit discussion, use "transit discussion share" throughout. If it also captures general traffic/automobile discussion, this must be explicitly acknowledged and the implications discussed. |
| H4 | **Share outcome conflates numerator and denominator** | `4_results.tex`, Section 4.4 | Add a supplementary analysis using raw transit post counts (with total posts as an offset or control variable) to confirm that the share increase reflects an increase in transit discussion rather than a decrease in total posting. |

### MEDIUM

| # | Issue | Location | Action |
|---|-------|----------|--------|
| M1 | **No power analysis or MDE** | `3_method.tex`, Section 3.3 | Report the minimum detectable effect size given G=9 clusters and the observed residual variance. This is essential for interpreting null findings (persistence, crowding, severity moderation). |
| M2 | **Permutation test exclusion window too narrow** | `3_method.tex`, Section 3.3 | Expand the placebo date exclusion window from [-7,+7] to [-14,+14] and re-run the permutation test. Report whether results are robust to the wider exclusion window. |
| M3 | **No falsification with non-transit outcome** | `4_results.tex` | Estimate the same event study specification with a non-transit topic share (e.g., housing or sports) as the outcome. A null result for non-transit topics would strengthen the causal interpretation. |
| M4 | **NYC sensitivity under-discussed** | `5_discussion.tex`, Section 5.4 | Expand the NYC sensitivity discussion. Report the full leave-one-city-out results including bootstrap p-values for each exclusion. Explicitly discuss the geographic external validity of the finding. |
| M5 | **Duration moderation may be driven by outliers** | `4_results.tex`, Section 4.3 | Add a robust regression or rank-based alternative to the WLS duration moderation. Report a scatter plot with leverage indicators. With N=18, a single high-duration event could drive the negative slope. |
| M6 | **No pre-registration link** | `1_introduction.tex`, Section 1.4 | If the study was pre-registered, provide the registry name and URL. If not, acknowledge this as a limitation. |
| M7 | **Table 1 is too sparse** | `4_results.tex`, Table 1 | Expand the primary results table to include at minimum Day 0 through Day +3 coefficients, pre-trend F-test, N, G, and R-squared. |

### LOW

| # | Issue | Location | Action |
|---|-------|----------|--------|
| L1 | **Possible duplicate citation entries** | `2_literature_review.tex`, `3_method.tex` | Verify that "goodmanbacon2021difference" and "goodman2021difference" refer to the same paper (Goodman-Bacon, 2021) and consolidate. |
| L2 | **Abstract mentions "756 city-day observations from Reddit, July 2024--December 2025" but Appendix Table A1 includes events from January 2024** | `0_abstract.tex`, `appendix.tex` | Reconcile the date range. If events from Jan 2024 are included, the corpus must extend earlier than July 2024. |
| L3 | **Section 3.1 mentions 10 cities but only 9 have events** | `3_method.tex`, Section 3.1 | Clarify whether the 432,321-post corpus includes all 10 cities or only the 9 with events. If 10, explain how Seattle (no events) contributes to the stacked design. |
| L4 | **The "roughly a 16 percent relative rise" framing is misleading given measurement uncertainty** | `4_results.tex`, Section 4.1 | Soften this claim to acknowledge that the percentage depends on the accuracy of the (unvalidated) baseline share estimate. |
