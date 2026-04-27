---
phase: 90
status: passed
score: 9/9
timestamp: 2026-04-27T19:45:00
---

# Phase 90 Verification: Panel Rebuild & Re-analysis

## Must-Haves Verified

| # | Requirement | Status | Evidence |
|---|------------|--------|----------|
| PNL-01 | 用 is_transit_post_improved 重新分类全部 432,321 条帖子 | Passed | classify_topics.py --classifier improved 完成，重新分类 414,437 条过滤后帖子 |
| PNL-02 | 重建 city_day_panel_topics_improved.csv | Passed | 文件存在，5181 行，schema 与原始一致 |
| PNL-03 | 重跑 stacked event study | Passed | event_study_main_results_improved.json 存在，169 KB |
| PNL-04 | 重跑 wild cluster bootstrap (B=1000) | Passed | 结果中包含 wild_bootstrap p=0.994 |
| PNL-05 | 重跑 extended permutation (500 iterations) | Passed | 结果中包含 permutation p=0.994 |
| PNL-06 | 重跑 non-transit topic placebo | Passed | 5 个非 transit placebo outcome 均报 null 结果 |
| PNL-07 | leave-one-event-out 分析 | Passed | LOO 结果已输出：15/20 non-positive，范围 [-0.0058, 0.0049] |
| PNL-08 | share 分解（traffic_posts / total_posts） | Passed | 已包含：traffic_posts β=-0.606, total_posts β=+1.407 |
| PNL-09 | 新旧分类器对比表 | Passed | classifier_comparison.json + event_study_comparison.json 已生成 |

## Key Results

| Metric | Original | Improved |
|--------|----------|----------|
| Precision | 0.625 | 0.794 |
| N Transit Posts | 79,908 | 41,077 |
| Day 0 β | +0.030 | -0.001 |
| Bootstrap p | 0.009 | 0.994 |

## Bug Fixed During Execution

classify_topics.py 初始实现未重新计算面板中的 traffic_posts — 仅替换了 df_traffic 过滤，但 traffic_posts 列来自预先聚合的 city_day_panel.csv，仍使用旧分类器的值。已在执行中修复：添加了按 city-day 聚合 improved classifier 结果并更新面板的逻辑。

## Decision Gate Preview

Phase 92 决策规则:
- Day 0 > 0: FAIL (-0.0013)
- Bootstrap p < 0.15: FAIL (0.994)
- All LOO positive: FAIL (15/20 non-positive)
- **→ Route: NO-GO → Phase 96 (descriptive paper)**

## Human Verification Items

None — all verification items are machine-checkable.
