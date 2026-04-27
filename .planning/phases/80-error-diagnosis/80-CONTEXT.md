# Phase 80: Error Diagnosis - Context

**Gathered:** 2026-04-27
**Status:** Ready for planning
**Mode:** Auto-generated (discuss skipped per user request)

<domain>
## Phase Boundary

Systematically diagnose every keyword classifier error to understand why precision is 0.63 and identify the highest-impact fixes. All 72 false positives and 29 false negatives must be manually categorized into structured error types with per-post documentation. Per-keyword precision report and error distribution summary required. 150-post hold-out set must be reserved and locked.
</domain>

<decisions>
## Implementation Decisions

### Claude's Discretion
All implementation choices are at Claude's discretion — discuss phase was skipped per user setting. Use ROADMAP phase goal, success criteria (ERR-01 through ERR-05), and codebase conventions to guide decisions.

Key constraints from project:
- No LLM usage in analysis
- Fixed seed SEED = 42
- Annotation data at data/derived/annotation_labels*.csv
- Validation results at data/outputs/validation_results*.json
</decisions>

<code_context>
## Existing Code Insights

### Key Files
- `scripts/classify_topics.py` — Keyword-based topic classification (the classifier to diagnose)
- `scripts/pmfi_config.py` — Shared config (cities, keywords)
- `data/derived/annotation_labels*.csv` — 3-tier annotation labels (600 posts)
- `data/outputs/validation_results*.json` — 3-tier validation results

### Established Patterns
- Publication-quality plots use `scripts/paper_plot_style.py`
- All data outputs go to `data/derived/` or `data/outputs/`
</code_context>

<specifics>
## Specific Ideas

No specific requirements — discuss phase skipped. Refer to ROADMAP phase description and success criteria:
1. All 72 FPs manually categorized into structured error types
2. All 29 FNs manually categorized into structured error types
3. Per-keyword precision report with KEEP/MODIFY/REMOVE ratings
4. Error distribution summary with stacked bar charts and fix ranking
5. 150-post hold-out set reserved and locked
</specifics>

<deferred>
## Deferred Ideas

None — discuss phase skipped.
</deferred>
