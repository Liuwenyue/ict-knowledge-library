# ICT 规则溯源清单

阶段 6 产出。把 V15 引擎的每条规则拆成 ICT 侧来源，逐条标注出处。**ICT 原话**指 ICT 转写或概念文件写了明确规则，引擎照做。**项目自定**指 ICT 概念方向明确但具体数值由引擎作者选定。**未实现**指 ICT 有、引擎没做，登记为探测项。

格式对齐阿布的 [规则溯源清单](../fangfangtu-price-action/references/strategy/rule-provenance.md)。出处引用 [SOURCES.md](SOURCES.md) 的 Source ID 加时间码，或 [concepts/](concepts/) 概念文件。分歧保留在本文件第五节，未擅自合并。引擎语义以 [../quant-backtest/docs/fangfangtu-v15.md](../quant-backtest/docs/fangfangtu-v15.md) 和 [ENGINE-MAPPING.md](ENGINE-MAPPING.md) 为准。

## 一、ICT 原话，引擎照做

| # | 规则 | ICT 出处 | 引擎 | 备注 |
|---|---|---|---|---|
| 1 | R 倍数作交易质量度量，扣费后空间不足即拒绝 | ICT-2020-OTE-VOL01 41:51「1:1 仍然不错」 | `cost_screen()` 净 1R | 引擎略严于 ICT 下限，方向一致 |
| 2 | 权益乘每笔风险百分比除以止损距离定仓 | ICT-2022-MENTORSHIP-EP41 22:18–22:45 | `size()` | 机制相同，百分比见二 |
| 3 | 分批离场：1R–2R 平部分仓位，追踪剩余 | ICT 概念文件 32-risk-management | V15.4 `level_half` | 对照版实现，主版全仓（回测决定） |
| 4 | 均衡是区间 50% 中点，EQ 之上溢价之下折价 | ICT-2016-EQUILIBRIUM-DISCOUNT 10:26、ICT-2016-EQUILIBRIUM-PREMIUM 03:57 | `location()` range_position | 中点语义相同，用途不同 |
| 5 | 止损单入场（stop entry） | ICT-2022-MENTORSHIP-EP5 STOP-ENTRY-TECHNIQUES | 止损单路径 | 引擎全部止损单路径 |
| 6 | 位移是二元能量测试， energetic vs weak | ICT-2022-MENTORSHIP-EP05 20:40、EP06 19:05 | `good_signal()` | 阈值见二 |

## 二、ICT 概念，项目自定数值

| # | 规则 | ICT 依据 | 引擎自定值 | 位置 |
|---|---|---|---|---|
| 7 | regime 分类窗口 | 四形态描述，无窗口长度 | 信号前 **12 根**已收盘线 | `regime()` |
| 8 | 信号线收在顺向外侧三分之一 | 二元能量测试，无公式 | **3*(h−c) ≤ h−l** | `good_signal()` |
| 9 | 拥挤判定倍数 | 「窗口总高度」定性 | 不超过平均单根振幅 **2 倍** | `regime()` |
| 10 | 单股风险预算 | EP41 例 1% | **0.5%**（`RISK = 0.005`） | `fangfangtu_patterns.py` |
| 11 | 开盘参考位窗口 | killzone 08:00–11:00（2017 口径 07:00–10:00） | 前 **18 根**（90 分钟）极值 | `GATES` opening |
| 12 | EMA20 系数 | 无 | **2/21** | `session_ema()` |
| 13 | 单边佣金 | 无 | **0.03%**（`COST_PER_SIDE`） | `constants.py` |
| 14 | 窄通道效率阈值 | 「效率」定性 | **0.4** | `regime()` |
| 15 | Always In 回看根数 | 「前六根极值」定性 | **6 根** | `always_in()` |

## 三、ICT 有、引擎未实现（探测登记）

七段 34 笔探针见 [PHASE5-EVALUATION.md](PHASE5-EVALUATION.md)。

| # | 概念 | ICT 出处 | 登记理由 |
|---|---|---|---|
| 16 | breaker block | ICT-2016-BREAKER-BLOCK 02:11–02:24、EP39 20:25 | 简化定义 0/34 命中，结构不重叠 |
| 17 | FVG 三根 K 线 | ICT-2022-MENTORSHIP-EP06 16:41–17:09 | 严格因果 0/34 命中（`open_gap` 8/34 净和 −0.870% 全丢大赢家） |
| 18 | 扫荡失败条件 | ICT-2022-MENTORSHIP-EP23 05:16–05:39 | 严格因果 0/34 命中，丢三笔大赢家 |
| 19 | premium/discount 双向定位 | ICT-2016-PD-ARRAYS | 七段 15/34 净和 +3.474%，但 `extra` 反转（4/6 −0.842% 丢唯一大赢家），登记不改引擎 |
| 20 | OTE 0.62–0.79 回撤深度 | ICT-2017-OTE | 仅 5/34 命中（丢两笔大赢家），样本过小 |
| 21 | 订单块区域止损 | EP12 42:53、EP13 25:05 | V15_wide 已证放宽方向更差 |
| 22 | liquidity void | ICT-2016-LIQUIDITY-VOIDS 00:57 | 与 FVG 同源，随 FVG 走 |
| 23 | DOL 方向筛选 | ICT-2017-IPDA-DATA-RANGES 33:52–34:03 | 与流动性池联动，改动面大 |
| 24 | silver bullet 窗口 | 语料库无教学（5 处习语） | 语料库未证实，登记不落地 |
| 25 | Judas swing | ICT-2016-PROTRACTION 06:40 | 与 `opening_ok` 门语义重叠 |
| 26 | Asian range | ICT-2017-DEFINING-DAILY-RANGE 02:27–02:41 | 美股品种无亚洲时段 |
| 27 | SMT divergence | ICT-2016-USDX-SMT 02:21 | 需第二资产数据，架构限制 |
| 28 | dealing range 摆动腿锚定 | ICT-2022-MENTORSHIP-EP19 77:10 | 先做 premium/discount 再评估 |
| 29 | mean threshold（OB 实体中点） | ICT-2016-ORDERBLOCKS 10:08–10:13 | 依赖 OB 区域，排在最后 |
| 30 | displacement 强度细分 | EP05 20:40、EP24 23:30 | `good_signal` 二元已覆盖 |

## 四、ICT 有、V15 停用

| # | 形态 | ICT 出处 | 停用原因 |
|---|---|---|---|
| 31 | turtle soup（失败突破） | ICT-2016-EQUILIBRIUM-DISCOUNT 32:28–32:33 | `range_failure` V13 0 笔成交 |
| 32 | ict-2022-model 限价入场 | NY 扫荡 → MSS → FVG 近边限价 | 与引擎止损单路径不同 |
| 33 | ict-core-patterns 总览 | 完整 repertoire | 无独立规则 |
| 34 | one-shot-one-kill | 月度周度反向数组 | 多周期反向数组引擎无对应 |

## 五、分歧（ICT 内部口径不一）

| # | 分歧 | 口径 A | 口径 B | 处理 |
|---|---|---|---|---|
| 35 | NY AM killzone 窗口 | 08:00–11:00（2016/2022 公开） | 07:00–10:00（2017 Mentorship「这是真正的」） | 引擎用开盘 90 分钟，两口径均未采用 |
| 36 | FVG 回补要求 | 2016「算法倾向回来再平衡」 | 2022 EP38 04:56–05:26「不强制回补」 | 引擎 `gap_open` 不要求回补 |
| 37 | OTE 止损位置 | 腿起点极值（fib 1.0） | 社区变体 0.79 + buffer | 引擎按结构与通道取舍，非 OTE 口径 |
| 38 | R-multiple 下限 | Primer 优于 2:1 或 1.75 | Vol.01「1:1 仍然不错」 | 引擎取净 1R，比两者都严 |

## 汇总

38 条规则。**ICT 原话引擎照做 6 条**（一），**项目自定数值 9 条**（二），**ICT 有引擎未实现 15 条**（三），**ICT 有 V15 停用 4 条**（四），**分歧 4 条**（五）。与阿布清单的关系：阿布 75 条规则中课件原话 40 条，ICT 侧照做 6 条加近似 12 条。两套规则共享同一引擎，分歧不合并，阶段 7 对比时并排登记。
