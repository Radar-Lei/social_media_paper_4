---
phase: quick-a3
plan: 01
subsystem: paper-figures
tags: [tikz, figures, paper, visualization, standalone]
depends_on: []
requires: [paper/main.tex, paper/sections/1_introduction.tex, paper/sections/3_method.tex]
provides: [fig:workflow, fig:error_diagnosis, fig:event_study_design]
affects: [paper-compilation, paper-visuals]
tech-stack:
  added: [TikZ, standalone document class]
  patterns: [standalone-figures, includegraphics-fallback]
key-files:
  created:
    - paper/figures/tikz/fig_workflow.tex
    - paper/figures/tikz/fig_error_diagnosis.tex
    - paper/figures/tikz/fig_event_study_design.tex
    - paper/figures/tikz/fig_workflow.pdf
    - paper/figures/tikz/fig_error_diagnosis.pdf
    - paper/figures/tikz/fig_event_study_design.pdf
  modified:
    - paper/main.tex
    - paper/sections/1_introduction.tex
    - paper/sections/3_method.tex
decisions:
  - "Used \\includegraphics fallback instead of \\input+standalone for TikZ figures — standalone package strips preamble but does not load TikZ in parent document"
  - "Academic blue-gray color palette for all three figures (blue!5/red!5 backgrounds, muted tones)"
  - "Dashed border on Finding node (workflow) to indicate null result"
  - "Tree layout with manual positioning for error diagnosis (avoids extra package dependencies like forest/qtree)"
metrics:
  duration: ""
  completed_date: 2026-04-27
---

# Phase quick-a3 Plan 01: Paper TikZ Figures Summary

为论文创建三张 TikZ 框架性示意图（研究流程图、分类器错误诊断图、堆叠事件研究设计图），并集成到论文中，实现零错误编译。

## Tasks Executed

### Task 1: 创建三个独立的 TikZ 图源文件

创建了三个 `standalone` TikZ 源文件，每个文件均可通过 `pdflatex` 独立编译为 PDF，也可通过 `\includegraphics` 嵌入主文档。

**fig_workflow.tex** — 研究流程概览图（8 节点，从上到下）：
- 节点 1--3：Reddit 数据收集 → 关键词分类器 → 事件研究估计
- 节点 4（高亮红色背景）：错误诊断（72 FPs / 29 FNs）— 核心贡献
- 节点 5--7：分类器改进 → 面板重建 → 重新估计
- 节点 8（虚线边框）：发现（Day 0: −0.0013, p = 0.994，零效应）

**fig_error_diagnosis.tex** — 分类器错误诊断树状图：
- 根节点：「450 训练帖子」
- 左分支：假阳性（72）→ 通用词汇（41, 56.9%）/ 主题相邻（29, 40.3%）/ 其他（2, 2.8%）
- 右分支：假阴性（29）→ 隐含引用（26, 89.7%）/ 其他（3, 10.3%）
- 包含 FP/FN 术语说明图例

**fig_event_study_design.tex** — 堆叠事件研究设计示意图：
- 顶部：4 条代表性事件时间线（NYC derailment, Boston fire, Chicago equipment, DC safety），τ=−21 至 τ=+21
- 中部：花括号连接 "18 events × 9 cities → 756 city-day observations"
- 底部：合成面板，显示概念性数据线（扁平，反映零效应），x 轴为相对事件时间 τ
- 包含设计说明框：42 天/事件，756 次观测，城市聚类标准误，wild cluster bootstrap

### Task 2: 将图集成到论文并验证编译

- 在 `main.tex` 中添加了 `\usepackage{standalone}` 和 `\graphicspath{{figures/}{figures/tikz/}}`
- 在 `sections/1_introduction.tex` 路线图段落后插入 fig:workflow
- 在 `sections/3_method.tex` 错误诊断段落后插入 fig:error_diagnosis
- 在 `sections/3_method.tex` 第 3.3 节标题后插入 fig:event_study_design
- 论文零错误编译，24 页，799K，所有交叉引用已解析

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 3 - 阻塞] standalone 包无法在父文档中解析 tikzpicture 环境**
- **发现于：** Task 2，步骤 5（编译）
- **问题：** 计划指定使用 `\input{figures/tikz/*.tex}` 配合 `\usepackage{standalone}`。但 standalone 包仅剥离子文档的前导区，并不会在父文档中加载 TikZ 包。因此当主文档通过 `\input` 包含 tikzpicture 环境时，会因 `Environment tikzpicture undefined` 而报错。
- **修复：** 使用计划中明确记录的回退方案——改用 `\includegraphics[width=\textwidth]{...}` 引用已编译的 PDF 文件。视觉输出完全一致，且更稳定。
- **修改的文件：** `paper/sections/1_introduction.tex`, `paper/sections/3_method.tex`（将 `\input{figures/tikz/*.tex}` 改为 `\includegraphics[width=\textwidth]{*.pdf}`）

## Compilation Verification

```
paper/figures/tikz/fig_workflow.pdf:         54,687 bytes (PASS)
paper/figures/tikz/fig_error_diagnosis.pdf:   44,886 bytes (PASS)
paper/figures/tikz/fig_event_study_design.pdf: 81,255 bytes (PASS)
paper/main.pdf:                              818,260 bytes, 24 pages (PASS)
```

- 零编译错误
- 零未解析引用（main.log 中 `??` 计数 = 0）
- 所有 three 标签在 main.aux 中：fig:workflow, fig:error_diagnosis, fig:event_study_design

## Self-Check: PASSED

所有已创建和已修改的文件均已验证存在，PDF 输出已确认，编译零错误。
