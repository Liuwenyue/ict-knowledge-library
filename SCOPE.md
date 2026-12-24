# ICT 概念筛选清单

阶段 2 产出。从 288 个概念里挑出与 V15 引擎相关的部分，按三档分类。**直接对应**指 ICT 概念在阿布引擎里已有对应实现。**候选补入**指引擎没有但概念可量化、可能补进未来版本。**仅登记**指概念存在但暂不进引擎（宏观、社区标签、过细的时段规则等）。

依据：[INDEX.md](INDEX.md) 全部 33 目录摘要、[TERMS.md](TERMS.md) 术语对照、引擎源码（`../quant-backtest/engine/`）。筛选标准是「概念能否映射到引擎函数或已有门控」。

## 一、直接对应（18 个概念，阶段 3–4 重点蒸馏）

| ICT 概念 | 目录 | 引擎对应 | 说明 |
|---|---|---|---|
| market structure break / MSS | 01 | `regime()` 四形态切换 | ICT 的 break 对阿布的四形态重判 |
| swing high / swing low | 01 | `bounds()` 窗口高低点 | 引擎用十二根窗口极值 |
| range expansion / contraction | 01 | `regime()` 的 breakout / congestion | 扩张对突破，收缩对拥挤 |
| liquidity / liquidity pool | 02 | `context()` 参考位 | 引擎的障碍目标与参考位 |
| BSL / SSL | 02 | `obstacle` 目标 | 上方买入流动性对上方目标 |
| liquidity sweep | 02 | V11.4 `gap_open` 近似 | 扫荡后反转对缺口回踩 |
| equal highs / equal lows | 02 | 探针 (b) 等低双底 | 已探，V15 数据 0 增 0 减 |
| FVG | 06 | `gap_open`（六根阻力突破且回踩未回补） | ICT 三根 K 线失衡对引擎缺口近似 |
| displacement | 09 | `good_signal()` 强信号线 | 位移对顺向实体收在外侧三分之一 |
| order block | 07 | 信号线极值定保护位 | ICT 用区域，阿布用极值，语义最近 |
| kill zone（NY AM） | 10 | `opening_ok` 门与前 18 根参考位 | 纽约早盘对开盘 90 分钟 |
| OTE 0.62–0.79 回撤 | 17 | `Pullback` 状态机 H1→失败→H2 | 都是回调入场，计数方式不同 |
| mitigation | 18 | `pullback_2` 第二次回调 | 回测区域对二次回调 |
| R-multiple | 32 | `cost_screen()` 净 1R | R 倍数对扣费后空间 |
| position sizing | 32 | `size()` 0.5% 风险预算 | 止损定仓位 |
| stop placement by PD array | 32 | `protective_stop()` 结构/通道取舍 | 按数组定止损对按结构定止损 |
| partial takes | 32 | V15.4 `level_half` 对照 | 分批离场对平半仓 |
| equilibrium 50% | 27 | `location()` 的 range_position | 区间中点对拥挤位置过滤 |

## 二、候选补入（12 个概念，评估能否量化）

| ICT 概念 | 目录 | 候选理由 | 待评估问题 |
|---|---|---|---|
| breaker block | 08 | 引擎无此概念，极性翻转机制明确 | 能否用十二根窗口判定失败摆动 |
| displacement strength criteria | 09 | 二元 energetic-vs-weak 测试 | 能否映射到 `good_signal` 的强弱分支 |
| liquidity void | 02 | 与 FVG 同源，低周期视角 | 引擎已有 FVG，是否重复 |
| draw on liquidity | 02 | 目标池选择 | 能否替代参考位截断逻辑 |
| premium / discount array | 05 | 区间上下半 | 能否加入 `location()` 过滤 |
| dealing range | 05 | 最近 energetic swing | 与 `regime()` 窗口关系待清 |
| mean threshold（MT） | 27 | OB 实体中点，收盘基准 | 能否作为保护位候选 |
| silver bullet 窗口 | 11 | 三个一小时窗口 | 语料库未证实，先登记 |
| Judas swing | 13 | 假 move 后反转 | 与阿布「抢购高潮」语义相近 |
| turtle soup（失败突破） | 20 | V13 区间失败突破 0 笔成交 | 社区归因，重试价值低 |
| SMT divergence | 16 | 相关资产背离 | 三股同向，背离信号弱 |
| Asian range | 14 | 亚洲区间高低点 | 美股品种无亚洲时段，价值低 |

## 三、仅登记（其余 258 个概念）

按目录整组登记，不进引擎：

| 目录 | 文件数 | 登记理由 |
|---|---:|---|
| 03-order-flow（宏观订单流） | 18 | 美元、债券、COT、利率差，非价格行为 |
| 04-time-cycles（时间周期） | 14 | 宏观时段、季节窗口，引擎无时段建模 |
| 05-pd-arrays（除 premium/discount/dealing range） | 6 | 层级、嵌套、矩阵，过细 |
| 12-power-of-three / 24-amd-cycle | 10 | AMD 周期，与阿布四形态部分重叠但无引擎对应 |
| 15-sessions（时段） | 17 | 债券分段、CBDR、flout，美股品种不适用 |
| 21-crt / 22-quarterly / 23-ipda | 25 | 社区归因或季度理论，引擎无对应 |
| 25-htf-bias（除 timeframe-selection） | 12 | 多周期偏向打分，引擎用 15/60 分钟门 |
| 28-fibonacci（除 OTE 锚定） | 8 | 标准差投射、对称投射，引擎无量度投射 |
| 30-news-driven | 5 | FOMC、NFP、CPI，引擎无新闻门 |
| 31-models（模型） | 30 | 多数为 ICT 个人模型变体，选 4 个评估 |
| 32-risk-management（除已对应） | 6 | 30% 资本分配、六个月模型，项目自定 0.5% |
| 其余消歧、术语与未列目录 | 约 112 | disambiguation、术语深潜及未逐目录列出的概念，不进引擎 |

## 四、31-models 里值得评估的 4 个

| 概念 | 理由 |
|---|---|
| ict-2022-model | NY 扫荡 → MSS 带位移 → FVG 近边限价入场，完整模型，与 V15 二次入场最像 |
| bread-and-butter-setup | 每日重复交付序列，可能对应引擎的日常形态 |
| one-shot-one-kill | ICT 短线模型，月度/周度反向数组，H1 执行 |
| ict-core-patterns | ICT 完整 repertoire（OTE、turtle soup、breaker 应急），作总览 |

## 五、汇总

| 档 | 数量 | 处理 |
|---|---:|---|
| 直接对应 | 18 | 阶段 3 逐概念蒸馏，阶段 4 映射引擎函数 |
| 候选补入 | 12 | 阶段 3 蒸馏后评估能否量化 |
| 仅登记 | 258 | 按目录登记，不蒸馏 |
| 合计 | 288 | |

阶段 3 实际要蒸馏的是 **30 个概念**（18 直接对应加 12 候选）。这比预想的 40–60 个少，因为 03、04、15、22、23、25、30、31 这些大目录多数是宏观或社区内容，与价格行为引擎无关。

## 与阿布 rule-provenance 的衔接

阶段 4 映射时，每个直接对应的 ICT 概念要标清：ICT 原话（概念文件引用）、阿布对应（课件页码或引擎函数）、V15 现状（已实现 / 近似 / 无）。格式对齐 [规则溯源清单](../fangfangtu-price-action/references/strategy/rule-provenance.md)。
