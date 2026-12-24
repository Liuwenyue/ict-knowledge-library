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
| 4. 引擎映射 | ICT 概念 ↔ V15 引擎函数对照，判定保持/改/补/不动（只做 ICT 侧，不展开阿布） | ✅ 完成（2026-12-24，ENGINE-MAPPING.md：18 直接对应加 12 候选加 4 模型全部判定）|
| 5. 候选评估 | 12 个候选概念逐个判定能否量化、值不值得补 | ✅ 完成（2026-12-24，PHASE5-EVALUATION.md：七候选全部不加分，引擎冻结不动）|
| 6. ICT 产出落盘 | 写 ICT 规则溯源清单，同步 Skill | ✅ 完成（2026-12-24，ICT-PROVENANCE.md：38 条规则溯源，格式对齐阿布清单）|
| 7. 对比（最后） | ICT ↔ 阿布 ↔ 引擎三方对照，差异登记，写 ict-comparison.md | ✅ 完成（2026-12-24，ICT-COMPARISON.md：8 组概念对比加 12 条差异登记）|

## 范围决策（已确认）

ICT 有 927 条视频，全量蒸馏不现实。建议范围：

1. **概念优先**：以知识库的 288 个概念文件为骨架，不逐期看视频。概念文件已带原话引用，蒸馏成本低。
2. **引擎相关优先**：只蒸馏能和 V15 引擎挂钩的概念（market structure、liquidity、order block、FVG、killzone、OTE、risk management），其余进阶主题（quarterly theory、IPDA、silver bullet、turtle soup）先登记不动。
3. **转写备查**：需要核对原话时查 `raw/` 的 whisper 转写，不另下载音频。

## 工作量估计

实际用时 8 轮（阶段 0–7 各 1 轮加收尾）。比估计的 8–13 轮少，因为知识库已把蒸馏做完了一半，且阶段 5 探针一次跑完七段面板。

## 隔离与对比的顺序（已完成）

用户确认 ICT 与阿布隔离做。阶段 4–6 只处理 ICT 侧：引擎映射只写 ICT 概念与引擎函数的关系，阿布侧仅引用不展开；ICT 规则溯源清单格式对齐阿布的 [规则溯源清单](../fangfangtu-price-action/references/strategy/rule-provenance.md)，每条标「ICT 原话、项目自定、未实现」。阶段 7 做三方对比，写 [ICT-COMPARISON.md](ICT-COMPARISON.md) 并登记 12 条差异。

阿布工作区在 `../fangfangtu-price-action/`（Skill）和 `../quant-backtest/`（引擎与文档），阶段 4–6 期间只读不改。

## 产出清单

| 文件 | 内容 |
|---|---|
| [TERMS.md](TERMS.md) | 11 组术语对照，社区标签单独标注 |
| [SCOPE.md](SCOPE.md) | 288 概念三档筛选，18 直接对应 12 候选 258 登记 |
| [DISTILLED.md](DISTILLED.md) | 18 概念蒸馏，6 已实现 12 近似 |
| [ENGINE-MAPPING.md](ENGINE-MAPPING.md) | 30 概念引擎映射，保持/改/补/不动判定 |
| [PHASE5-EVALUATION.md](PHASE5-EVALUATION.md) | 七候选探针，全部不加分 |
| [ICT-PROVENANCE.md](ICT-PROVENANCE.md) | 38 条规则溯源清单 |
| [ICT-COMPARISON.md](ICT-COMPARISON.md) | 三方对比，12 条差异登记 |
