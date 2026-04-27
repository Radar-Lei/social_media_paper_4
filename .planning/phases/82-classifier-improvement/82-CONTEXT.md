# Phase 82: Classifier Improvement - Context

**Gathered:** 2026-04-27
**Status:** Ready for planning
**Mode:** Auto-generated (discuss skipped)

<domain>
## Phase Boundary

Build and validate an improved classifier achieving precision >= 0.75 on the hold-out set while maintaining schema compatibility. Key insight from Phase 80: 57% of FPs are from generic vocabulary in MOBILITY_PATTERN. Tier 1 keyword tuning should suffice — remove/restrict high-FP terms. Tier 2 (L1 LR) and Tier 3 (SetFit) only if Tier 1 fails.
</domain>

<decisions>
## Implementation Decisions

### Claude's Discretion
- Tier 1 strategy: compute per-term precision in MOBILITY_PATTERN, remove terms with precision < 0.5, add context requirements for ambiguous terms
- Hold-out set (150 posts) used ONLY for final validation, NOT for tuning
- Schema compatibility: output format identical to classify_topics.py
- Non-transit topics: housing, safety, education, entertainment via keyword rules
</decisions>

<code_context>
## Key Files
- scripts/classify_topics.py — current keyword classifier
- scripts/pmfi_config.py — MOBILITY_PATTERN and config
- scripts/validate_dictionary.py — validation metric computation
- data/derived/hold_out_set.csv — Phase 80 reserved hold-out set
- data/derived/annotation_labels.csv — 600 annotated posts
- data/outputs/error_diagnosis_report.json — Phase 80 diagnosis
</code_context>
