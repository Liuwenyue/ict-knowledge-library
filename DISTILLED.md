# ICT 概念蒸馏（18 个直接对应）

阶段 3 产出。逐概念提炼规则，每条标 ICT 原话（概念文件引用加 Source ID 时间码）、引擎对应、V15 现状。格式对齐阿布的 [规则溯源清单](../fangfangtu-price-action/references/strategy/rule-provenance.md)。范围见 [SCOPE.md](SCOPE.md)，术语见 [TERMS.md](TERMS.md)。

「V15 现状」三档：**已实现**指引擎有对应函数。**近似**指引擎有部分实现但语义不完全相同。**无**指引擎没有对应。

## 一、市场结构

### 1. market structure break / MSS（市场结构转移）

**ICT 原话。** ICT 用 shift、break、market structure shift、market structure break 指同一事件，明确说互换使用（ICT-2022-MENTORSHIP-EP03 [02:20]）。唯一区分是显著性：shift 指日内较小事件，break 指更重要的（EP03 [02:51]）。无 CHoCH 层级，该词在 153 个 2016–17/2020 包与 40 个 2022 集里 0 命中。

**引擎对应。** `regime()`（`engine/fangfangtu_context.py`）用信号前 12 根已收盘线分类 breakout/tight/broad/congestion/range。突破判定要求最后两根收在顺向外侧三分之一且收过前十根高点。

**V15 现状。** 已实现（近似）。阿布的四形态切换对 ICT 的 break，但窗口长度（12 根）和效率阈值（0.4）是项目自定，ICT 不给数值。

### 2. swing high / swing low（摆动高低点）

**ICT 原话。** STH/ITH/LTH 为短期/中期/长期分层（概念文件 01-market-structure）。

**引擎对应。** `bounds()` 返回窗口最低最高点，`regime()` 用 `bounds(w[:6])` 与 `bounds(w[6:])` 比较判定 narrow channel。

**V15 现状。** 已实现（近似）。引擎用十二根窗口极值，ICT 用分形分层，粒度不同。

### 3. range expansion / contraction（区间扩张 / 收缩）

**ICT 原话。** ICT 四种市场状态之二（2016 年 9 月）。扩张是价格快速离开均衡，收缩是积累/整固阶段。

**引擎对应。** `regime()` 的 breakout 对扩张，congestion 对收缩。拥挤判定是窗口总高度不超过平均单根振幅两倍。

**V15 现状。** 已实现（近似）。倍数阈值 2 是项目自定。

## 二、流动性

### 4. liquidity / liquidity pool（流动性池）

**ICT 原话。** 「流动性是市场中买卖双方的未平仓合约，可进一步定义为特定价格位或附近的实体」（ICT-2016-LIQUIDITY-POOLS 00:50–00:56）。「旧高点上方的流动性池」（04:26）。「算法被引向这些池：市场被推高，算法去攻击那个买方流动性池」（ICT-2022-MENTORSHIP-EP02 21:32）。

**引擎对应。** `context()` 的参考位与障碍目标（`obstacle`、`target`）。`cost_screen()` 用目标截断。

**V15 现状。** 已实现（近似）。阿布称参考位，ICT 称流动性池，语义最近但 ICT 强调算法引力，引擎只作目标截断。

### 5. BSL / SSL（买方 / 卖方流动性）

**ICT 原话。** 「买方流动性是价格上方的等待买入订单，主要是空头止损和突破买入者的止损入场单」（概念文件 02）。「那些买入止损是聪明钱想做空的对手方」（ICT-2022-MENTORSHIP-EP02 22:01）。「买方流动性被注入市场，是市价买单的洪流，聪明钱去那里积累并卖出」（ICT-2016-LIQUIDITY-POOLS 08:44）。

**引擎对应。** `obstacle` 上方目标对 BSL，下方保护对 SSL。

**V15 现状。** 已实现（近似）。引擎不区分买卖方流动性，只作目标位。

### 6. liquidity sweep（流动性扫荡）

**ICT 原话。** 「扫荡是价格穿过流动性池、吃掉等待订单、然后未能跟随，反转回区间或进入扩张」（ICT-2022-MENTORSHIP-EP23 05:16–05:39）。「低点被扫掉，那就是你预期 turtle soup 的时候」（ICT-2016-EQUILIBRIUM-DISCOUNT 40:20）。2016 教为 stop run。

**引擎对应。** V11.4 `gap_open`（六根阻力突破且回踩未回补）近似扫荡后反转。

**V15 现状。** 近似。引擎缺口近似对扫荡，但 ICT 强调「未能跟随」这一失败条件，引擎无此判定。

### 7. equal highs / equal lows（等高点 / 等低点）

**ICT 原话。** 「零售投资者看到这个会当作双顶。所以有阻力。做空并在这些高点上方放保护性买入止损」（ICT-2016-DOUBLE-TOP-BOTTOM 04:27–04:37）。「相对等高点上方是买入止损」（ICT-2022-MENTORSHIP-EP03 01:17）。ICT 不给数值容差，只说「近似同价」。

**引擎对应。** 探针 (b) 等低双底已试，SecondEntry 首次尝试条件从 `b.l < a.l` 放宽为 `b.l <= a.l`。

**V15 现状。** 已探，V15 数据 0 增 0 减。见 [分歧记录](../fangfangtu-price-action/references/strategy/disagreements.md) D001。

## 三、公平价值缺口与位移

### 8. FVG（公平价值缺口）

**ICT 原话。** 「标注一号 K 线，二号 K 线总是缺口所在，三号 K 线给你下端。公平价值缺口的上端是一号 K 线的低点，下端是三号 K 线的高点」（ICT-2022-MENTORSHIP-EP06 [16:41]–[17:09]）。「算法倾向于回来再平衡这个缺口：我们预期价格最终会想交易回那个小缺口区域」（ICT-2016-FVG-REINFORCED [06:15]）。

**引擎对应。** `gap_open`（`engine/fangfangtu_v11.py`），六根阻力突破且回踩未回补。

**V15 现状。** 近似。ICT 是三根 K 线 wick-to-wick 失衡，引擎是六根阻力突破，几何不同。

### 9. displacement（位移）

**ICT 原话。** 「你要找这种有能量的向下移动，那就是位移，它真的很有活力」（ICT-2022-MENTORSHIP-EP05 [20:14]）。2016–17 有更宽含义，与 price imbalance 近义：「这造成价格失衡，或者我们叫它位移」（ICT-2016-LIQUIDITY-VOIDS [01:54]）。2022 在单根 K 线层面教， tie 到质量判断而非几何公式。

**引擎对应。** `good_signal()`（`engine/fangfangtu_timing.py`），要求 `b.c > b.o and 3 * (b.h - b.c) <= b.h - b.l`，即顺向实体且收在顺向外侧三分之一。

**V15 现状。** 已实现（近似）。ICT 二元 energetic-vs-weak 测试无几何公式，引擎的三分之一阈值是项目自定。

## 四、订单块与缓解

### 10. order block（订单块）

**ICT 原话。** 2016：「极端 K 线（多头为最低下行收盘、空头为最高上行收盘），候选中开盘到收盘范围最大者，位于高周期支撑/阻力附近」。2022：「它只是交付状态的改变」（ICT-2022-MENTORSHIP-EP03 [24:16]），块是同色 K 线串，其开盘价一旦被突破就翻转算法交付状态。合格要求离开时有失衡（EP18 [40:41]）：「没有失衡就没有订单块」。ICT 明确拒绝「最后一根反向 K 线」定义（EP12 [44:09]、EP18 [40:13–40:41]）。

**引擎对应。** `protective_stop()` 用信号线极值定保护位，结构止损与十根通道止损取较近者。

**V15 现状。** 近似。ICT 用区域（K 线串），阿布用单根信号线极值，语义最近但粒度不同。

### 11. mitigation（缓解）

**ICT 原话。** ICT 的 mitigate 指减少或抵消亏损，两种含义：市场参与者缓解亏损仓位（「在这个低点买入、后来看到同一摆动低点被突破的买家，会寻求缓解亏损」ICT-2016-BREAKER-BLOCK [03:22]），以及区域的新测试状态。

**引擎对应。** `pullback_2` 第二次回调（`engine/fangfangtu_v13.py`），第一次回调后重新向趋势方向尝试，随后又出现独立回调。

**V15 现状。** 已实现（近似）。ICT 缓解强调「回到入场价抵消亏损」，引擎二次回调强调形态计数，机制不同但都处理回测区域。

## 五、时段

### 12. kill zone（NY AM）

**ICT 原话。** NY AM killzone 是 08:00–11:00 NY，因与伦敦收盘重叠而是全天成交量最高的时段，通常确立日内 HOD/LOD。⚠ 2017 年 4 月 Mentorship 给不同窗口 07:00–10:00，ICT 称「这是真正的」（ICT-2017-DEFINING-DAILY-RANGE 02:13–02:27），两个口径未调和。

**引擎对应。** `opening_ok` 门与前 18 根（90 分钟）参考位（`engine/fangfangtu_v10.py` 的 `assess()`）。开盘区间极值作参考，开盘强方向仍获价格支持时避开逆向单。

**V15 现状。** 已实现（近似）。引擎用开盘 90 分钟，ICT 用 08:00–11:00（或 07:00–10:00），窗口不同。

## 六、入场

### 13. OTE（最优交易入场）

**ICT 原话。** OTE 是顺势回调入场，脉冲腿突破前摆动位，价格回撤到该腿 0.62–0.79 区，0.705 为最优中点。「让它 optimal 的是随后移动的性格，不是入场深度：它真的 explosive 地起飞，这是 ICT 最优交易入场的标志」（ICT-2017-OTE-DRILL-GOLD 00:21–00:40）。⚠ OTE 是延续形态不是反转形态，入场触发永远是结构突破后的顺势回调。

**引擎对应。** `Pullback` 状态机（`engine/fangfangtu_patterns.py`），H1→失败→H2 且信号线 `c > o`。

**V15 现状。** 已实现（近似）。两者都是回调入场，但 ICT 用回撤百分比定位，引擎用 K 线计数与失败判定。

## 七、风险与交易管理

### 14. R-multiple（R 倍数）

**ICT 原话。** R 是利润对风险的比率，以初始止损距离为单位。ICT 教 R 为通用交易质量度量。⚠ ICT 自己的例子更低：Primer 接受「优于 2:1，有时我会take略低于 2 的交易，可能 1.75」（ICT-2017-OTE 17:17–18:18），Vol.01 明确拒绝下限「如果是 1:1，它仍然不错」（ICT-2020-OTE-VOL01 41:51）。

**引擎对应。** `cost_screen()`（`engine/fangfangtu_dynamic.py`）净 1R 检查，`gain >= loss` 才放行。

**V15 现状。** 已实现。引擎要求净 1R，比 ICT 的 1:1 下限略严，方向一致。

### 15. position sizing（仓位计算）

**ICT 原话。** 基于账户权益、每笔风险百分比和止损距离计算手数。「一万美元权益，你想每笔风险 1%……那是一百美元……那就是一万美元的 1%」（ICT-2022-MENTORSHIP-EP41 22:18–22:45）。

**引擎对应。** `size()`（`engine/fangfangtu_patterns.py`），`RISK = 0.005` 即 0.5% 单股风险预算。

**V15 现状。** 已实现。机制相同，百分比不同（ICT 例 1%，引擎 0.5%），引擎值是项目自定。

### 16. stop placement by PD array（按数组定止损）

**ICT 原话。** 结构性止损放在数组失效位之外。「你的止损在哪？在这根 K 线高点上方」（ICT-2022-MENTORSHIP-EP12 42:53）。「我的止损必须留在这根 K 线低点下方，因为它会扎进那根 K 线，因为它会充当订单块」（EP13 25:05）。2017 日线规则用结构参考加固定缓冲：「你的止损必须在那低点下方 30 pip」。

**引擎对应。** `protective_stop()` 结构止损与十根通道止损取较近者。

**V15 现状。** 已实现（近似）。ICT 按数组极值，引擎按结构与通道取舍，都是结构性止损但参照物不同。

### 17. partial takes（分批离场）

**ICT 原话。** 在递增 R 目标平部分仓位，典型是在 1R–2R 平 1/3 到 1/2，然后追踪剩余仓位止损，目标高周期 DOL。

**引擎对应。** V15.4 `level_half` 对照（第一目标平半仓），V15 主版 `full_runner` 全仓让利润奔跑。

**V15 现状。** 已实现。V15.4 是半仓对照，V15 主版选择不分批，回测显示全仓更优。

### 18. equilibrium（均衡）

**ICT 原话。** 「均衡是价格移动的中间点」（ICT-2016-EQUILIBRIUM-DISCOUNT [10:26]）。「那全部就是均衡，是 Fib 上的 50%」（ICT-2016-EQUILIBRIUM-PREMIUM [03:57]）。EQ 之上是溢价，之下是折价。

**引擎对应。** `location()` 的 range_position 过滤（`engine/fangfangtu_context.py`），`2 * entry > high + low` 即入场价在区间上半时拒绝。

**V15 现状。** 已实现（近似）。引擎用区间中点过滤位置，ICT 用 EQ 分溢价折价，都是 50% 但用途不同。

## 汇总

| V15 现状 | 数量 | 概念 |
|---|---:|---|
| 已实现 | 6 | MSS、摆动点、区间扩张收缩、R-multiple、position sizing、partial takes |
| 近似 | 12 | 流动性池、BSL/SSL、扫荡、EQH/EQL、FVG、位移、订单块、缓解、kill zone、OTE、止损定仓、均衡 |
| 无 | 0 | |

18 个直接对应概念全部有引擎落点，其中 6 个已实现、12 个近似。没有完全空白的概念，说明 ICT 与阿布体系在核心价格行为上有实质重叠。

## 候选补入 12 个的蒸馏状态

阶段 3 的第二部分，待阶段 4 评估能否量化：breaker block、displacement strength criteria、liquidity void、draw on liquidity、premium/discount array、dealing range、mean threshold、silver bullet、Judas swing、turtle soup、SMT divergence、Asian range。这些在 [SCOPE.md](SCOPE.md) 第二节列了候选理由与待评估问题，本轮只登记不蒸馏，等引擎映射时逐个判定。
