# Phase 90: Panel Rebuild & Re-analysis - Context

**Gathered:** 2026-04-27
**Status:** Ready for planning

<domain>
## Phase Boundary

用改进分类器 `is_transit_post_improved()` (P=0.794) 重新分类全部 432K 帖子，重建 city-day panel，重跑全套 stacked event study 分析 + 补充诊断，输出新旧对比表。

Deliverables:
1. `city_day_panel_topics_improved.csv` — 改进分类器的完整 panel
2. 全套重跑结果 (event study, bootstrap, permutation, placebo, LOO, share decomposition)
3. 新旧分类器 + event study 对比表
</domain>

<decisions>
## Implementation Decisions

### 分类器集成策略
- 修改 `classify_topics.py`，添加 `--improved` flag（默认使用改进分类器），`--original` flag 保留旧分类器
- 仅替换 transit binary 判定（`MOBILITY_PATTERN` → `is_transit_post_improved()`），非 transit 话题分类规则不变
- 旧分类器保留可运行，支持对比

### 输出文件命名与组织
- Panel: `data/derived/city_day_panel_topics_improved.csv`
- 结果 JSON: `data/outputs/*_improved.json`（同目录，加 `_improved` 后缀）
- 图表: `data/outputs/figures/*_improved.png`
- 对比表: `data/outputs/classifier_comparison.json` + `data/outputs/event_study_comparison.json`

### 分析执行范围与参数
- 运行顺序: panel rebuild → classify → event study (含 bootstrap/permutation/placebo) → LOO → share 分解 → 对比表
- Bootstrap: B=1000, Permutation: 500 iterations, Window: [-14,+14]
- 跳过 RDD（D1: supplementary only）和 heterogeneity analysis（依赖外部 NTD/ACS 数据，分类器不影响）

### 新旧对比框架
- 分类器对比指标: Precision, Recall, F1, N transit posts, transit share (%)
- Event study 对比: Day 0 β, SE, wild bootstrap p, permutation p, pre-trend Wald p, N events
- 格式: CSV + JSON，描述性对比（不做差异统计检验）
- 文件: `classifier_comparison.json` + `event_study_comparison.json`

### Claude's Discretion
- 具体代码修改方式和 flag 命名可灵活调整
- 对比表的具体列名和 JSON 结构自行决定
- share 分解分析具体实现方式自行决定（numerator/denominator 分别建模 vs 描述性分解）
</decisions>

<code_context>
## Existing Code Insights

### Key Scripts (无需新建，修改即可)
- `scripts/classify_topics.py` — 需添加 `--improved`/`--original` flag，集成 `is_transit_post_improved()`
- `scripts/build_city_day_panel.py` — 无需修改（panel 结构不变，仅分类器输出不同）
- `scripts/event_study_main.py` — 支持 `--n-bootstrap 1000 --n-permutations 500 --window 21` 参数
- `scripts/pmfi_config.py` — `is_transit_post_improved()` 已定义，可直接导入

### Pipeline
```
reddit_merged.parquet → build_city_day_panel.py → city_day_panel.csv
    → classify_topics.py --improved → city_day_panel_topics_improved.csv
        → event_study_main.py → results_improved.json + figures_improved.png
```

### Established Patterns
- 所有脚本使用 argparse CLI，`ROOT = Path(__file__).resolve().parent.parent` 路径约定
- 输出: `data/derived/` (panels), `data/outputs/` (JSON results, figures/)
- `SEED = 42` 全局固定
</code_context>

<specifics>
## Specific Ideas

No specific requirements beyond ROADMAP success criteria. Standard approaches preferred.
</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.
</deferred>
