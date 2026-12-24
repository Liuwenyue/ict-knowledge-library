# ICT 蒸馏进度

蒸馏目标：把 The Inner Circle Trader（ICT，Michael Huddleston）的价格行为概念整理成中文规则清单，映射到 quant-backtest 的 V15 引擎，找出能补进阿布体系的差异。

## 资料基础

| 项 | 值 | 说明 |
|---|---|---|
| 知识库 | [SrsBlack/ict-knowledge-library](https://github.com/SrsBlack/ict-knowledge-library) | 104★，2026-12-23 仍在更新，288 个概念文件 |
| 本地克隆 | 本目录 `concepts/` | 33 个概念目录，每文件带原话引用与时间码 |
| 转写原料 | 本目录 `raw/` | 151 个视频有 whisper 转写，其中 113 个是 2022 Mentorship |
| 引用索引 | `SOURCES.md` | 稳定 Source ID，覆盖 2016–2026 |
| 术语表 | `GLOSSARY.md` | 73 条 |
| 频道 | [@InnerCircleTrader](https://www.youtube.com/@InnerCircleTrader) | 230 万订阅，927 条视频 |

## 阶段与状态

| 阶段 | 内容 | 状态 |
|---|---|---|
| 0. 资料落地 | 克隆知识库，确认概念目录与转写覆盖 | ✅ 完成（2026-12-24） |
| 1. 术语对照 | 建 ICT 术语中英对照表，定中文译名 | ✅ 完成（2026-12-24，TERMS.md）|
| 2. 概念筛选 | 从 288 个概念里挑出与 V15 引擎相关的概念，分三档 | ✅ 完成（2026-12-24，SCOPE.md：18 直接对应、12 候选、258 登记）|
| 3. 概念蒸馏 | 逐概念提炼规则，标注 ICT 原话页码/时间码 | ✅ 完成（2026-12-24，DISTILLED.md：18 直接对应全部蒸馏，6 已实现 12 近似）|
| 4. 引擎映射 | ICT 概念 ↔ 阿布概念 ↔ V15 引擎函数三方对照 | 待开始 |
| 5. 差异登记 | 记录两人对同一形态的不同标法 | 待开始 |
| 6. 产出落盘 | 写 ict-comparison.md 与规则溯源清单，同步 Skill | 待开始 |

## 范围决策（待用户确认）

ICT 有 927 条视频，全量蒸馏不现实。建议范围：

1. **概念优先**：以知识库的 288 个概念文件为骨架，不逐期看视频。概念文件已带原话引用，蒸馏成本低。
2. **引擎相关优先**：只蒸馏能和 V15 引擎挂钩的概念（market structure、liquidity、order block、FVG、killzone、OTE、risk management），其余进阶主题（quarterly theory、IPDA、silver bullet、turtle soup）先登记不动。
3. **转写备查**：需要核对原话时查 `raw/` 的 whisper 转写，不另下载音频。

## 工作量估计

按阶段 0 已完成算，剩余 6 个阶段约 **12–18 轮**（术语对照 2–3 轮、概念筛选 1–2 轮、概念蒸馏 4–6 轮、引擎映射 2–3 轮、差异登记 1–2 轮、产出落盘 2–3 轮）。比阿布那次（20 多轮）省，因为知识库已把蒸馏做完了一半。

## 与阿布工作区的关系

阿布工作区在 `../fangfangtu-price-action/`（Skill）和 `../quant-backtest/`（引擎与文档）。ICT 产出最终要能和阿布的 [规则溯源清单](../fangfangtu-price-action/references/strategy/rule-provenance.md) 并排对照，格式对齐：每条规则标「ICT 原话、项目自定、未实现」。
