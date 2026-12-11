# 永续合约·资金费率、基差与跨所价差套利

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-11 至 2026-11-12。规模、费率和资金费数字都标了日期，来源编号见第 5 节。
> 一句话结论：2026 年 11 月永续场所比以往都多（DefiLlama 跟踪 146 个有 OI 的协议，全市场 24 小时永续成交约 253 亿美元），但主流币的资金费套利已经很薄：Ethena 的 sUSDe 年化 4.5% 到 4.7%，Deribit 的 BTC 期限基差约 5.7%；作者用公开接口实测 90 天，Hyperliquid 的资金费系统性高于 Binance、Bybit（BTC +3、ETH +4、中盘币 +5 到 +8 个百分点年化，大多数日子同号），但最近 30 天均值已从 6.6 降到 2.6，而 Lighter 与 Hyperliquid 在主流币上几乎没有差。对 1 千到 5 万美元、会写代码的个人，还有肉的地方是：(1) 长尾和中盘币的跨所资金费差（XMR 90 天价差 14 到 18 个百分点，快照 p90 价差 22% 到 54%），但会反向、容量小；(2) "空 Hyperliquid、多 CEX"的结构性小价差，稳定但在收窄；(3) 零费或负 maker 费新 DEX 上的对冲仓位积分和做市奖励，收益取决于代币价值，可能归零；(4) Pendle Boros 资金费互换和 RWA 永续的周末定价差，参与者少但信息不全。

---

## 0. 读前必看：口径、假设与数据来源

- **年化口径**：资金费一律换算成"每年单利"。8 小时 0.01% = 0.01% × 3 × 365 = 10.95% 年化；Hyperliquid 每小时 0.00125% = 10.95% 年化（官方按复利写作 11.6%）。跨所比较前必须先把不同结算周期（1h、4h、8h、连续）换算到同一口径，否则会看错方向。
- **作者自测数据（第一手）**：
  - 2026-11-12 约 08:35 UTC 用 Hyperliquid 公开接口 `predictedFundings` 和 `metaAndAssetCtxs` 拉了当时的预测资金费（Hyperliquid、Binance、Bybit 三家）和 Hyperliquid 主 dex 的成交与 OI（S4）。
  - 约 08:40 UTC 用 Lighter 公开接口 `/api/v1/funding-rates` 拉了 Lighter、Hyperliquid、Binance、Bybit 四家的资金费快照（S5，接口返回的是按 8 小时归一化后的费率）。
  - 用 Hyperliquid `fundingHistory`、Binance `fapi/v1/fundingRate`、Bybit `v5/market/funding/history`、Lighter `/api/v1/fundings` 拉了 15 个币过去 90 天的实际结算资金费（Lighter 接口只给到最近约 31 天），算出已实现年化和价差（S60）。
  - 用 Deribit 公开接口算了 BTC、ETH 定期期货的年化基差（S34）。
  - 用 DefiLlama 免费 OI 接口和 perps 页面拿了各协议 OI 与成交（S1 S2 S3）。DefiLlama 的成交量接口已改为付费，所以成交量来自网页抓取。
- **快照不等于收益**：资金费是均值回归的，单个时点年化 300% 的差价可能几小时后就消失。下文凡是"快照"数字都只说明"价差会出现、能有多大"，不代表能持续拿到。
- **[假设]** 本文不预设读者的居住地。很多场所的限制名单里有中国大陆、香港、新加坡、英国、加拿大、美国（见第 1 节最后一列）。下文"能不能做"按"读者所在地不在该场所限制名单内"来写；如果在名单内，对应机会直接不可做。
- **[声明]** 用 VPN 绕开地区限制违反各场所的服务条款，可能导致资金冻结。本文不把它当成可行路径。
- **[声明]** "对敲刷量"（自己和自己成交、多个账户互相成交）不属于套利，本文已排除，不写操作方法。本文讨论的"对冲仓位领积分"指的是在两个场所各开一条真实的、方向相反的仓位并持有，这本身就是标准的资金费套利结构，积分只是副产品；但各项目可能把这类仓位判为"有毒流量"或女巫行为而降权，详见 2.3。

---

## 1. 场所与产品清单

> 规模口径：DefiLlama 的 "Reported Volume" 是各场所自报的名义成交（含杠杆），可能双边计数；"Normalized" 是 DefiLlama 校正后的数。OI 一般是单边名义持仓。同一指标的来源冲突时两个都写。没写日期的规模数字都是 2026-11-12 从 DefiLlama 抓的。

### 1.1 订单簿型永续 DEX（资金费套利的主战场）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Hyperliquid**（validator 运营的永续） | 订单簿永续 DEX | 自有 L1（HyperCore + HyperEVM） | 活跃，龙头 | DefiLlama：24h 成交 98.4 亿美元（normalized 94.9 亿），OI 66.2 亿，30 天成交 2570 亿。作者用官方 API 自算（仅主 dex 235 个市场，11-12 08:35 UTC）：24h 名义成交 42.7 亿、OI 84.6 亿，与 DefiLlama 口径冲突，并列 | 按 14 天加权量分档：tier 0 taker 4.5bp / maker 1.5bp；>500 万美元 4.0/1.2；>2500 万 3.5/0.8；>1 亿 3.0/0.4；>5 亿起 maker 0。maker 返佣按 14 天 maker 量占全所比例：>0.5% 为 −0.1bp，>1.5% 为 −0.2bp，>3% 为 −0.3bp。质押 HYPE 最多打 6 折（Diamond，>50 万 HYPE） | CLOB。资金费每小时付一次，金额是 8 小时费率的 1/8。F = P + clamp(0.01% − P, −0.05%, +0.05%)，P 是每 5 秒采样、按小时平均的 impact 溢价。上限 0.5%/小时（文档原文，所有资产相同）。利息项固定 0.01%/8h，约 11.6% APR 付给空头。有 portfolio margin（2026-06-25 进入 beta）可把现货与永续合并保证金 | 公开 REST/WS：`info`（含 `fundingHistory`、`predictedFundings`，后者同时给出 Binance、Bybit 的预测费率）和 `exchange`；有官方 Python SDK | 无 KYC。服务条款自愿限制美国、加拿大安大略省和受美国制裁地区（二手来源 S58，未读到 ToS 原文） | S1 S2 S4 S6 S7 S51 S58 |
| **Hyperliquid HIP-3 市场**（trade[XYZ] 等部署者） | 无许可部署的永续（股票、指数、商品、外汇等） | Hyperliquid L1 | 活跃，2026 年增长最快的板块之一 | trade[XYZ] OI 45.1 亿美元，entropy.io 2.35 亿，Paragon 0.16 亿（DefiLlama OI 接口）。trade.xyz 占 HIP-3 OI 的 91% 到 94%（二手） | 标准费率是 validator 市场的 2 倍（tier 0 taker 9bp / maker 3bp），一半给 Hyperliquid、一半给部署者。growth mode 降 90%（tier 0 taker 0.9bp / maker 0.3bp），加密资产、加密指数、MSTR 类、黄金不能开 growth mode | CLOB。部署者自定 oracle、资金费乘数和利率；HIP-3 的 premium = 0.5 × (impact_bid + impact_ask) / oracle − 1（与主 dex 公式不同）。标的休市时 oracle 不可用，trade.xyz 用 ±5% 的"发现区间" | 同 Hyperliquid API | 同 Hyperliquid | S2 S6 S7 S30 S50 |
| **Lighter** | 订单簿永续 + 现货 + 二元期权（ZK rollup） | zkLighter；另有 Lighter on Robinhood Chain | 活跃，第二梯队龙头 | 24h 成交 26.9 亿美元（normalized 19.4 亿），OI 6.93 亿（其中 zkLighter 4.97 亿、Robinhood Chain 1.96 亿），30 天 765.7 亿 | Standard 账户：普通单 maker 0 / taker 0，TWAP、高级单和 RFQ 收 1bp；taker 延迟 300ms，maker 0ms，撤改单 300ms。Premium/Advanced 账户：未质押时 maker 0.4bp / taker 2.8bp，taker 延迟 140ms，质押 LIT 最多 7 折。Plus 账户：0.5bp，提高限速（sendTx 4000 次/分钟） | CLOB。资金费每小时结算。每分钟随机时点算一次 premium，小时末取 60 个的时间加权均值；fundingRate = clamp(premium + clamp(0.01% − premium, ±0.05%), ±4%) / 8。即每小时上限 0.5%。FundingPremiumMultiplier：加密 1、RWA 0.5、Pre-IPO 和盘前 0.01。ARC 上限 20%、RIVER 16%（按 8 小时）。资金费点对点，交易所不抽成 | REST/WS；`/api/v1/funding-rates` 一次返回 Binance、Bybit、Hyperliquid、Lighter 四家费率（8 小时口径）；`fundings` 给历史。可配置 maker-only API key | Robinhood Chain 版限制：白俄罗斯、加拿大、中国、古巴、伊朗、缅甸、朝鲜、俄罗斯、新加坡、南苏丹、苏丹、瑞士、叙利亚、乌克兰、阿联酋、英国、美国、委内瑞拉。主网文档只说"限制地区"，没给名单。KYC 未查到要求 | S1 S5 S8 S9 S10 S11 |
| **Aster** | 订单簿永续（Pro）+ Shield 模式 + 1001x + 现货 | 自有 Aster Chain（二手：2026-03 主网），此前在 BNB Chain 等 | 活跃 | 24h 成交 17.7 亿美元（normalized 14.4 亿），OI 13.25 亿，30 天 479 亿 | 加密主流：maker 0、taker 4bp（按 VIP 降）；Group B 小币 taker 10bp；RWA taker 1.25bp（2026-09-07 起）。做市商档（滚动 14 天量 ≥1.5 亿美元或 maker 占比 ≥0.25%）：taker 2.3bp、maker −0.25bp；最高档（≥6 亿或 ≥1%）taker 1.6bp、maker −0.5bp；要求报价价差 ≤0.1%（BTC/ETH）或 ≤0.25%、单笔挂单 ≥0.5 秒、全天 70% 时间达标 | CLOB。默认 8 小时结算，部分合约 4h 或 1h，极端行情下可不经公告调整周期和上下限。F = [P + clamp(0.01% − P, ±0.05%)] / (8/N)；BNBUSDT 利息项为 0。premium 每 5 秒算一次 | 与 Binance 风格相近的 REST/WS（未逐条核实） | 未查到官方限制名单与 KYC 规则 | S1 S12 S13 S14 S61 |
| **Variational（Omni）** | RFQ 型永续（对手方是 OLP 做市金库），450+ 市场 | Arbitrum | 活跃，2026 年成交增长快 | 24h 成交 23.1 亿美元，OI 8.05 亿，30 天 664 亿 | 交易手续费 0；收入来自 OLP 的报价价差（"零费率"不等于零成本）。DefiLlama 记 Gold 永续 1.54bp（冲突，未核实） | 用户发 RFQ，OLP 报价成交。资金费 F = P + clamp(0.00125%/h 利息 − P, ±0.05%)，P 每 60 秒从 impact 规模（一般 7,500 美元）的 RFQ 报价算，线性加权；上限 2%/小时。计算窗口 1h 到 8h，与 Bybit 上同币的周期一致，Bybit 没有就跟 Binance，都没有就 1 小时 | 有交易 API（细节未核实） | 未查到官方限制名单。VAR 代币计划 2026 年 Q4 TGE，32% 给积分持有者（二手） | S1 S15 S47 S59 |
| **GRVT** | 混合式订单簿永续（自托管、ZK 结算）+ 现货 + SFP | 自有 ZK 链（Grvt Chain） | 活跃；GRVT 代币 2026-07-30 TGE；Grvt 2.0 计划 2026-11 月底 | 24h 成交 5.15 亿美元，OI 3.82 亿，30 天 147 亿 | 9 档，**Level 1 起 maker 就是负费率**：Level 1 maker −0.01bp / taker 4.5bp；…；Level 9（30 天量 ≥10 亿美元）maker −0.3bp / taker 2.4bp。提现固定费 1.01 到 2 USDT | CLOB。2025-10-15 起新机制：市场分 1h、4h、8h 三种周期；"公平价"= 最优买、最优卖、最近成交三者中位数，每 5 秒算一次；4h、8h 用越靠近结算权重越大的平均，1h 用等权平均；clamp 把均值拉向 +1bp（±5bp 内），再按与 Binance 对齐的上下限截断。明确写了"尽量减少与 Binance 同币资金费的偏离" | 有 API（Builder Code 等） | **禁止**：美国（含属地）、新加坡、香港、加拿大、俄罗斯、白俄罗斯、伊朗、朝鲜、缅甸、古巴、阿富汗、利比亚、索马里、苏丹、南苏丹、叙利亚、乌克兰被占区。是否强制 KYC 未核实 | S1 S27 S47 |
| **edgeX** | 订单簿永续（StarkEx，迁往自有 EDGE Chain） | StarkEx / edgeX L1 | 活跃；EDGE 代币 2026-03-31 TGE | 24h 成交 3.89 亿美元，OI 1.53 亿（edgeX V2），30 天 171 亿 | 非 VIP maker 1.2bp / taker 3.8bp；VIP 6（30 天 ≥20 亿美元）maker 0 / taker 2.4bp（DefiLlama 引官方，2026-05-11 核实） | CLOB。官方文档写资金费每小时交换，公式同 Binance 型（P + clamp(I − P, ±0.05%)），按 N 小时周期做线性加权 TWAP，并以 4 小时为例；DefiLlama 写 8h（冲突） | 有 Funding Rate API | 未查到 | S1 S26 S48 |
| **Paradex** | 订单簿永续 + 期权 + 现货（Starknet 应用链） | Paradex Chain | 活跃；DIME 代币 2026-03-05 TGE（二手） | 永续 24h 成交 978 万美元，永续 OI 1295 万，30 天 2.64 亿；**期权 OI 1.10 亿** | Retail（网页界面）maker 0 / taker 0（下单有 500ms、撤单 300ms 减速，限 3 单/秒）。Pro（API）：maker 0.3bp（2026-07-03 起）；taker 4.5bp 起，按量、质押 DIME、用 DIME 付费、FastFills 叠加折扣，下限 1.75bp | CLOB。**连续资金费**：每秒重算一次。premium 取 Paradex、Binance、Bybit、OKX、Hyperliquid、Lighter 六家 impact 溢价的加权中位数（Paradex 权重分 3.5，其余各 1.2），再做半衰期 30 分钟的 EWMA；上限 BTC/ETH/SOL 2%/8h、TradFi 0.5%、其他 5% | REST/WS + MCP 服务器 | 未读到官方名单；二手来源称限制美国 | S3 S16 S17 S49 |
| **Extended** | 订单簿永续 + 现货（+ RFQ 市场） | 2026-10-22 从 Starknet 迁到 Circle 的 Arc L1 | 活跃；XTEN 代币计划 2026-11 TGE（30% 给社区，二手） | 24h 成交 2.03 亿美元，OI 6284 万，30 天 67.9 亿 | 统一费率 taker 2.5bp / maker 0；RWA taker 1bp。maker 返佣按 30 天 maker 量占比：≥0.5% 返 0.2bp，≥1% 返 0.4bp，≥2.5% 返 0.6bp，≥5% 返 1bp（每日返佣低于 10 美元不发） | CLOB。每小时收付；Funding = [P + clamp(0.01% − P, ±0.05%)] / 8，P 每 5 秒算、720 个点线性加权；每小时上限按市场分组 0.25% 到 2%。RFQ 市场中以 Binance 为价格源的，资金费**直接照搬 Binance** | REST/WS | 文档写"有资格与地区限制"，名单未读到。2026-10-08 起停止 USDT 和 wBTC 充值 | S3 S18 S19 S20 S47 |
| **Pacifica** | 订单簿永续 | Solana（DefiLlama 记为 Off Chain） | 活跃 | 24h 成交 4.05 亿美元，OI 5373 万，30 天 112 亿 | 30 天量 0：maker 1.5bp / taker 4bp；>500 万 1.2/3.8；…；>1 亿 maker 0 / taker 3bp | CLOB。每 5 秒采样，每小时结算一次 TWAP；公式同 Binance 型 /8；impact 规模 BTC 2 万美元、其他 6 千美元；每小时上限 ±4% | REST/WS | 未查到 | S3 S21 S22 S23 |
| **Nado** | 订单簿永续 + 现货 + 杠杆（Kraken 系，Vertex 团队） | Ink（Kraken 孵化的 OP Stack L2） | 活跃；Season 2 积分 2026-05-21 起 | 24h 成交 4.08 亿美元，OI 3846 万，30 天 111 亿 | 入门档 taker 3.5bp / maker 1bp；2500 万档 taker 3bp / maker 0.5bp；50 亿档 taker 1.5bp / maker −0.8bp；用 USDT0 结算 | CLOB。每小时结算 F/8；P 用最优买卖价相对 Stork 指数的溢价，每 5 秒采样、小时 TWAP；API 返回的 `funding_rate` 是 24 小时口径（3F）；上限 ±2%/天。股票、外汇、商品市场还在用旧公式（无利息项） | REST/WS | 完全禁止：白俄罗斯、古巴、伊朗、朝鲜、巴拿马、俄罗斯、叙利亚、乌克兰三地区；**美国、加拿大只能看不能交易** | S3 S24 |
| **ApeX Omni** | 订单簿永续 | 多链入金（DefiLlama 记为 Ethereum） | 活跃；现货 2026-08-05 下线 | 24h 成交 2.95 亿美元，OI 7006 万，30 天 95.6 亿 | maker 2bp / taker 5bp；bot 单 −0.2bp；VIP 最多 −0.5bp（DefiLlama 场所页） | CLOB；资金费每小时（二手） | 有 API（二手） | 未查到 | S3 S55 |
| **dYdX v4** | 订单簿永续（Cosmos 应用链） | dYdX Chain | 活跃但萎缩 | 24h 成交 1690 万美元，OI 3842 万，30 天 11.0 亿；独立交易者 Q1 2026 6,268 人、Q2 4,210 人（基金会报告） | 来源冲突：Tier 6 taker 2.5bp / maker −0.5bp，另一来源 maker 2bp / taker 5bp | CLOB；资金费每小时（二手） | Indexer API + 链上 | 官方前端限制美国、加拿大、英国及受制裁国家 | S3 S54 |
| **Orderly** | 共享订单簿（给多个前端 builder 用） | Orderly Network（多链） | 活跃 | 24h 成交 7589 万美元，OI 2442 万，30 天 17.9 亿 | 基础 taker 2.5bp 到 3bp（来源冲突），maker 0；builder 可加价 | CLOB；默认 8 小时，可调为 4h、2h、1h | REST/WS | 取决于前端 | S3 S56 |
| **Ethereal** | 订单簿永续（Ethena 系，USDe 作保证金） | Ethereal（自有链） | 活跃（但 DefiLlama 当前 OI 记为 0，数据缺失） | DefiLlama 无有效数据 | maker 0 / taker 3bp | 每小时结算；参数按 APR 配置：基线 10% APR、死区 1% APR、上限 BTC/ETH 200%、SOL/HYPE 95%、其他 145% APR；Pyth Lazer 指数；结算失败在前 15 秒重试，失败则该小时作废 | Trading API（`GET /v1/product` 给参数） | 未查到。USDe 余额自动拿 Balance APR；交易同时拿 Ethereal 积分和 Ethena 积分（换 ENA） | S2 S25 |
| **Reya** | 订单簿永续（自有 rollup） | Reya Chain | 状态存疑：费率文档 2026-09-28 还在更新，但 DefiLlama 记 30 天成交 0、OI 210 万 | 见左 | taker 3bp（<100 万）到 2bp（≥50 亿），maker 0；maker 返佣"计划中" | 每 5 秒重算、**连续计入** PnL，无时间平均；8 小时利息 0.01%、clamp ±0.05%、日上限 96% | REST | 未查到 | S3 S28 |
| **Aevo** | 永续 + 期权 | Aevo L2 | 活跃但萎缩 | 永续 30 天 1.07 亿美元，永续 OI 1009 万；期权 OI 1210 万 | 未核实 | CLOB | 有 API | 未查到 | S3 |
| **Bluefin Pro** | 订单簿永续 | Sui | 活跃但很小 | 30 天 2461 万美元，OI 66.7 万 | 未核实 | CLOB | 有 API | 未查到 | S3 |
| **SynFutures V3** | oAMM + 订单簿永续 | Base、Blast | 活跃，数据可疑 | 30 天成交 23 亿美元，但 OI 只有 111 万（成交/OI 比异常高，原因未核实） | 未核实 | oAMM | 合约可调用 | 未查到 | S3 |
| **Backpack** | 中心化交易所的永续（索拉纳系） | 中心化 | 活跃 | 未查到 | 二手：maker 2bp / taker 5bp（未核实）；EU 实体 perps 与现货同档 | 2025-08-20 起全部永续改为每小时结算；利息项 = 0.03% × (周期小时 / 24)；每个市场有单独的上下限 | REST/WS | **强制 KYC**；EU 实体有 MiFID 式适当性测试 | S53 |
| **Polymarket Perps** | 永续（加密、股票、指数、商品、外汇） | 链下撮合、Polygon 结算 | 活跃（2026-09-03 公开） | OI 1.14 亿美元，24h 9378 万，30 天 21.3 亿 | 详见 01 号报告：小户 taker 4bp / maker 1.25bp | 资金费每小时，上限 ±4%/小时 | REST/WS | 美国用户导向 Polymarket US（无 perps） | S1 S62 |
| **Kalshi Perps** | CFTC 监管的永续 | 中心化 | 活跃 | 详见 01 号报告 | 0 档 taker 12bp / maker 5bp | 每 8 小时 | 有 | **只对美国会员开放** | S62 |

### 1.2 预言机定价 / 资金池型永续（对手方是 LP 池）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **GMX**（v2 EVM + GMX Solana） | 池子型永续（GM 池） | Arbitrum、Avalanche、MegaETH、Solana 等 5 条链 | 活跃 | 24h 成交 14.2 亿美元，OI 2.24 亿（EVM 5360 万 + Solana 1.68 亿），30 天 241 亿 | 开平仓费 + 价格冲击费 + 借贷费（按池利用率）+ 自适应资金费（多空不平衡时多数方付给少数方，平滑变化） | 预言机定价，无订单簿 | 合约直接调用；keeper 执行 | 前端限制未核实 | S1 S2 |
| **Jupiter Perps** | 池子型永续（JLP 池） | Solana | 活跃 | 24h 成交 2.05 亿美元，OI 4449 万，30 天 58.6 亿 | 开平仓费 + 每小时借贷费；**没有多空互付的资金费** | 预言机定价 | 合约可调用 | 前端限制未核实 | S3 |
| **Veranta（原 Avantis）** | 池子型永续（加密 + 外汇、股票、商品） | Base | 活跃；DefiLlama 已把 avantis 重定向到 Veranta（AVNT），推断为改名，未找到官方公告 | 24h 成交 3.14 亿美元，OI 8061 万，30 天 157.5 亿；TVL 1138 万 | 未核实 | 预言机定价 | 合约可调用 | 未查到 | S3 |
| **Ostium** | 池子型 RWA 永续 | Arbitrum | 活跃但小 | 30 天 1.06 亿美元，OI 970 万 | 开仓费 3 到 10bp；每次取价 0.10 USDC；**双向 rollover 费**：多头 = 标的持有成本 + 1% 到 2% 加价，空头 = −标的持有成本 + 加价（标的深度贴水时多头反而收钱，文档例：WTI 贴水 40% 时多头约收 38% 年化）；15 秒内平掉的盈利单收 0 到 40bp | 预言机（Stork、QUODD） | 合约 + Builder API | 未查到 | S3 S29 |
| **Gains Network（gTrade）** | 池子型 | MegaETH、Base、Polygon 等 | 活跃但小 | OI 300 万美元 | 未核实 | 预言机 | 合约 | 未查到 | S2 |
| **Velocity DEX（原 Drift）** | 订单簿 + 池子混合 | Solana | 2026-04-01 被盗约 2.85 亿到 2.95 亿美元后改名，私测（白名单） | OI 约 20 万美元（DefiLlama "Velocity"）；原 Drift Trade OI 记为空 | 未核实 | 改用 USDT 结算 | 合约 | 未查到 | S2 S41 |

### 1.3 中心化交易所（对手腿）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Binance USDⓈ-M** | CEX 永续 + 定期 | 中心化 | 活跃 | 未单独抓取 | 普通用户 maker 2bp / taker 5bp，用 BNB 付费 9 折（二手指南，与官方 FAQ 一致） | 默认 8 小时（部分 4h）。**2025-05 起**：上一次结算触及上下限时约 15 分钟后自动改为每小时结算；BTCUSDT 示例上下限 ±0.3%（公告原文）。另一来源称约 34 个核心合约上限 = 0.75 × 维持保证金率，其他 ±2%（冲突并列）。公式同 F = P + clamp(0.01% − P, ±0.05%)，premium 每 5 秒采样 | 公开 `fapi/v1/fundingRate`、`premiumIndex` | 强制 KYC；美国走 Binance.US（无永续）；其他受限国家名单未逐条核实 | S31 S36 |
| **OKX** | CEX 永续 | 中心化 | 活跃 | 未抓取 | 未核实 | 2025-09 启用自动调周期（触及上下限改 1h）；2026-04-14 升级为溢价恢复正常后自动改回默认周期 | 公开 API | 强制 KYC；限制美国等 | S32 |
| **Bybit** | CEX 永续 | 中心化 | 活跃 | 未抓取 | 二手：maker 2bp / taker 5.5bp | 2025-10 下旬上线动态结算：触及上下限后约 4 分钟内改为每小时，此后变更不另行公告 | 公开 `v5/market/funding/history` | 强制 KYC；限制美国、英国等 | S32 |
| **Deribit** | CEX 永续 + 定期 + 期权 | 中心化 | 活跃 | BTC 永续 24h 成交 17.7 亿美元，OI 6.83 亿；BTC 2026-12-25 期货 OI 2.67 亿（作者 API，11-12） | 未核实 | 永续连续计息；定期期货到期交割 | 公开 API | KYC；限制美国 | S34 |
| **KuCoin、Gate、Bitget、MEXC、HTX 等** | CEX 永续 | 中心化 | 活跃 | 未抓取 | 未核实 | KuCoin 2026-07-24 起全部永续用新公式（按结算小时数 N 缩放） | 公开 API | 各有限制 | S33 |

### 1.4 资金费衍生品、收益型产品、数据面板

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Pendle Boros** | 资金费率互换（YU：固定换浮动） | Arbitrum | 活跃；2026-10-15 上线 spread markets（首批 BTC、ETH，Hyperliquid 对 Gate） | OI 1.60 亿美元（DefiLlama OI 接口 11-12）；截至 2026 年中累计名义成交超 200 亿、超过 170 个市场（二手）；OI 上限设计为标的永续 OI 的 1.2 倍（二手） | 新版：在结算时对 YU 的固定利率一侧收固定费（例：0.1% 档把 8% 固定变成多头 8.1%）；旧版是成交时的 swap 费；另有清算费 | Long YU = 付固定、收浮动资金费；Short YU = 收固定、付浮动。按 mark implied APR 计算净值，有 implied APR 保证金下限；结算时用预言机读取标的所资金费 | 合约 + 前端 | 未查到 | S2 S39 |
| **Ethena USDe / sUSDe** | 合成美元（多现货 + 空永续） | Ethereum 等 | 活跃但收缩 | TVL 约 53.6 亿美元（DefiLlama，截至 11-08）；USDe 供应 2026-08 下旬跌破 50 亿（二手） | — | sUSDe 30 天平均收益 4.74%、90 天 4.53%（截至 2026-10-14，二手引 Ethena 数据） | 合约 | 铸赎需白名单/KYC，二级市场持有不需要 | S40 |
| **GRVT SFP（Stable Funding Perps）** | RWA 永续，RFQ，类似 CFD 隔夜利息 | GRVT | 活跃 | 未查到 | 0 交易费，成本在报价价差 | 每个工作日收盘收一次资金费（某一天按 3 倍），费率由指定做市商按 TradFi 资金成本报、加平台加价，多空各有费率、可能双方都付；休市时不能平仓 | GRVT API | 同 GRVT | S27 |
| **Hyperliquid HLP / Lighter LLP / 各类 delta-neutral 金库**（Liminal、Harmonix 等） | 做市/清算金库、资金费金库 | 各自 | 活跃 | HLP 存款约 1.78 亿美元、APR 约 3.5%（2026-10 中旬，二手）；另一来源称截至 2026 Q2 十二个月净 APR 约 22%（冲突） | — | 被动替代方案，也是竞争者 | — | — | S52 |
| **数据面板与工具** | 资金费比较、回测 | — | 活跃 | — | 多数免费 | Coinglass（资金费页）、Loris Tools（覆盖 24 家：11 家 CEX + 13 家 DEX，有 HIP-3 面板、回测指南）、arb.sh、perpys.com、DefiLlama 资金费面板；开源：perp-cli（MIT，覆盖 Hyperliquid、Lighter、Pacifica、Aster，含双腿执行）、grzresearch Carry Desk（Hyperliquid 现货-永续 carry 计算）、sircharan/hype（HYPE carry 回测） | Hyperliquid `predictedFundings`、Lighter `funding-rates` 本身就是免费的跨所资金费源 | — | S4 S5 S57 |

### 1.5 名单之外新发现的场所（只核到 DefiLlama 数据，未逐个读文档）

| 名称 | 链（DefiLlama） | OI（11-12） | 30 天成交 | 备注 |
|---|---|---|---|---|
| Antarctic | Off Chain | 3.30 亿 | 116.9 亿 | 24h 成交 7.23 亿，7 天环比 +75.6% |
| QFEX | Off Chain | 2.03 亿 | 107 亿 | |
| SoDEX（SoSoValue） | ValueChain | 1.53 亿 | 61.4 亿 | 7 天环比 −57% |
| Arcus | Robinhood Chain | 9979 万 | 97.3 亿 | |
| PopDEX | Morph | 9563 万 | 42.4 亿 | |
| Vest Markets | Off Chain | 8425 万 | 28.9 亿 | |
| Ondo Perps | Off Chain | 8256 万 | 86.1 亿 | RWA 系 |
| Derive V3 Perps（原 Lyra） | Derive | 7500 万 | 未抓取 | Derive 期权 OI 17.4 亿，期权板块见 06 号报告 |
| TxFlow、RISEx、Phoenix Perp（Solana）、BULK、SunX、Rho X、Gate Perp、Hypernova、Bullet、Decibel（Aptos）、Hibachi、Injective、Aftermath（Sui）、01 Exchange（N1）、StandX、Perpl（Monad）、Synthetix V4 | 各自 | 3950 万到 30 万不等 | 未抓取 | 都是小场所；流动性薄、资金费更容易极端，是长尾机会的潜在来源，也是对手方风险最高的地方 |

### 1.6 已死、萎缩或改名（记一笔）

- **Vertex Protocol**：2025-07-08 宣布关停 Arbitrum 部署、VRTX 代币退场，团队并入 Ink 基金会；有来源称 2025-08-14 正式结束（未核实）。继任者是 Ink 上的 Nado（S42）。
- **RabbitX**：二手来源称 2025-10 宣布关停、暂停提现（来源质量低，只有 Google Sites 页面）；DefiLlama OI 记为 0，与关停一致（S2 S43）。
- **Drift**：2026-04-01 被盗约 2.85 亿到 2.95 亿美元（Mandiant 归因朝鲜相关组织），后改名 Velocity DEX、换 USDT 结算、拿 Tether 1.275 亿美元信贷额度，2026 年中起白名单私测；联合创始人 Cindy Leow 2026-09-29 卸任。原 Drift Trade 在 DefiLlama 上 OI 为空（S41）。
- **MYX Finance**：DefiLlama 记过去 30 天费用为 0、TVL 约 10 万美元；2026-02 代币单月跌 89%，V2 是否上线未查到（S3）。
- **dYdX v3、GMX v1、Synthetix v1/v2/v3、Kwenta 一代**：DefiLlama OI 为 0，已退役。Synthetix V4 在以太坊主网重启，OI 约 30 万美元（S2）。
- **Elixir deUSD**：2025-11 因借给 Stream Finance 的 6800 万美元收不回（Stream 自报外部基金经理亏损 9300 万）而停止，deUSD 一度跌到 0.02 美元。它和 Stream xUSD 都打着"delta-neutral"的旗号（S45）。
- **ApeX Omni 现货**：2026-08-05 下线（S55）。
- **Extended 的 Starknet 结算与 USDT、wBTC 抵押**：2026-10-08 停充、2026-10-22 迁到 Arc（S20）。
- **Aevo、Bluefin、dYdX**：仍在运行，但成交与 OI 已经很小（S3）。

---

## 2. 套利与类做市机会

> 评分（0 到 100）是对"个人、无美国身份、1 千到 5 万美元、会写代码"的综合吸引力，不是收益预测。

### 先看总体数据：资金费价差到底有多大

**(a) 2026-11-12 快照，Hyperliquid 对 Binance、Bybit（S4）**

- 375 组"同币、Hyperliquid 对一家 CEX"的年化价差：中位数 0.1%，p75 11.3%，p90 27.5%，最大 386%。中位数接近 0 是因为大量小币两边都停在利息基线上。
- 只看 Hyperliquid 24h 成交大于 500 万美元的 46 组：中位数 7.2%，p90 53.5%。
- 主流币当时年化：BTC：Binance 5.6%、Hyperliquid 8.3%、Bybit 3.0%。ETH：Binance 5.0%、Hyperliquid −2.2%、Bybit 7.8%。SOL：Binance 1.4%、Hyperliquid −0.2%、Bybit 11.0%。XRP 三家都在 10% 到 11%。
- 极端例子：XMR 在 Hyperliquid 397%、Binance 145%、Bybit 11%（Hyperliquid 上 XMR OI 1.42 亿、24h 成交 3070 万美元）。LIT 在 Hyperliquid −42.5%，在 Bybit 11%、Binance 7.4%。

**(b) 同一时刻 Lighter 的接口（S5）**

- Lighter 对 Hyperliquid（125 个共同币）：年化价差中位数 2.0%，p75 11.0%，p90 22.0%。
- Lighter 对 Binance（175 个）：中位数 3.5%，p90 30.2%；对 Bybit（177 个）：中位数 3.5%，p90 39.4%。
- 极端例子：XMR 在 Lighter 136%、Hyperliquid 369%（差 233%）；PRL 在 Lighter 132%、Bybit −519%；SPX、VVV、CRO 在 Lighter −58% 到 −60%，在其他所多为 11% 基线。
- 注意：Bybit 和 Lighter 上大量币恰好是 11.0%，说明溢价落在 clamp 区间里，费率被钉在 0.01%/8h 的利息基线。

**(c) 过去 90 天实际结算的资金费（作者自测，S60）**

窗口：Hyperliquid、Binance、Bybit 为 2026-08-14 至 2026-11-12（90 天）；Lighter 接口只返回最近约 750 小时，所以 Lighter 列是 2026-10-12 至 11-12（31 天）。数值是"把这段时间内实际结算的资金费加总，再按天数换算成年化单利"，正数表示空头收钱。

| 币 | Hyperliquid（90 天） | Binance（90 天） | Bybit（90 天） | Lighter（31 天） | HL − Binance（90 天） | HL − Bybit（90 天） | HL − Binance 日度同号天数 |
|---|---|---|---|---|---|---|---|
| BTC | 9.2% | 6.2% | 5.5% | 9.8% | +3.0 | +3.7 | 75/89 |
| ETH | 8.6% | 4.7% | 4.3% | 7.2% | +4.0 | +4.4 | 78/89 |
| SOL | 7.3% | 4.3% | 3.0% | 7.8% | +3.0 | +4.3 | 62/89 |
| XRP | 10.2% | 5.1% | 4.0% | 5.9% | +5.1 | +6.2 | 70/89 |
| DOGE | 11.2% | 6.5% | 3.4% | 9.1% | +4.7 | +7.8 | 78/89 |
| SUI | 11.6% | 5.6% | 4.8% | 7.0% | +6.0 | +6.8 | 75/89 |
| ENA | 13.7% | 7.3% | 5.2% | 7.0% | +6.4 | +8.5 | 72/89 |
| WLD | 8.8% | 0.6% | 2.5% | 5.1% | +8.2 | +6.3 | 76/89 |
| XMR | 39.7% | 25.5% | 21.4% | 19.9% | +14.2 | +18.4 | 63/89 |
| ZEC | 14.1% | 6.0% | 9.4% | 8.5% | +8.1 | +4.7 | 81/89 |
| LIT | 9.9% | 6.9% | 1.7% | 6.0% | +3.0 | +8.1 | 49/89 |
| PUMP | 13.6% | 6.6% | 无数据 | 10.4% | +7.0 | — | 75/89 |
| AVAX | 5.7% | 4.9% | 4.0% | −4.0% | +0.9 | +1.8 | 54/89 |
| LINK | 10.8% | 6.1% | 4.4% | 1.2% | +4.7 | +6.4 | 71/89 |
| ARB | 7.9% | 2.1% | 3.5% | −0.5% | +5.8 | +4.5 | 69/89 |

同一 31 天窗口内的对比（2026-10-12 至 11-12）：

| 币 | Hyperliquid | Binance | Bybit | Lighter | Lighter − HL | HL − Binance |
|---|---|---|---|---|---|---|
| BTC | 9.7% | 7.3% | 6.9% | 9.9% | +0.2 | +2.4 |
| ETH | 7.1% | 4.4% | 3.8% | 7.4% | +0.3 | +2.7 |
| SOL | 5.7% | 5.9% | 3.9% | 7.8% | +2.1 | −0.2 |
| XMR | 41.2% | 20.5% | 19.3% | 20.3% | −20.8 | +20.7 |
| LIT | 1.1% | 7.0% | −7.0% | 5.9% | +4.8 | −5.9 |
| AVAX | 1.3% | 3.5% | 1.9% | −3.8% | −5.0 | −2.3 |
| LINK | 7.6% | 6.0% | 2.9% | 1.3% | −6.3 | +1.6 |
| ARB | 7.3% | 2.6% | 2.8% | −0.4% | −7.6 | +4.7 |

HL − Binance 价差按 30 天分段（年化百分点，从旧到新：8/14–9/13、9/13–10/13、10/13–11/12）：BTC 1.8 → 4.7 → 2.5；ETH 3.8 → 5.5 → 2.7；SOL 4.7 → 4.6 → −0.2；XRP 7.0 → 7.5 → 0.8；ENA 10.7 → 6.2 → 2.3；WLD 10.1 → 11.8 → 2.7；XMR 15.3 → 6.2 → 20.9；LIT 8.6 → 6.3 → −5.8；ARB 2.1 → 10.8 → 4.7。15 个币的平均值在第二段为 6.6，第三段降到 2.6。

一个最简单的"事前选币"回测：每段开头按前 7 天 HL − Binance 价差绝对值选前 3 个币、按前 7 天的方向持有 30 天。第二段选中 WLD、SUI、ENA，实现 11.8、7.4、6.2（均值 8.5，高于全体均值 6.6）；第三段选中 WLD、XRP、DOGE，实现 2.7、0.8、1.1（均值 1.5，**低于**全体均值 2.6）。样本只有两期，只能说明"按近期价差追"不稳定。

最坏情况：滚动 7 天 HL − Binance 价差的最小值，XMR 为 −6.4%，BTC −1.3%，ENA +0.1%。

读法：
1. **Hyperliquid 的资金费系统性高于 Binance 和 Bybit**：15 个币里 14 个在 90 天内是正价差，主流币 +3 到 +4 个百分点、中盘币 +5 到 +8 个百分点，且大多数币有 70 到 81 天（共 89 天）是同号。这和 Boros 报道里"Hyperliquid ETH 资金费历史上比 Binance 高几个百分点"一致（S39）。原因推测：Hyperliquid 的利息项会把 premium 落在 clamp 区间的时段钉在 10.95% 年化，而 Binance、Bybit 上主流币溢价常常为负、拉低了实际费率；另外 Hyperliquid 上多头散户占比更高。（推测，未验证。）
2. **这个价差在缩小**：最近 30 天的均值只有 2.6 个百分点，SOL、LIT、AVAX 已经反向。
3. **Lighter 和 Hyperliquid 在主流币上几乎一样**（BTC、ETH 差 0.2 到 0.3 个百分点），两家 DEX 之间做主流币没有空间；差异集中在 XMR、LINK、ARB、AVAX 这类中小币上。
4. **XMR 是 90 天里最大、也最持续的机会**：HL 39.7% 对 Binance 25.5%，最近 31 天 HL 41.2% 对 Lighter 20.3%、对 Binance 20.5%。

**(d) 主流币的"无风险"基准（S34 S40）**

- Deribit BTC 定期期货年化基差（2026-11-12，BTC 约 73,400 美元）：2026-12-25 到期 5.67%，2027-03-26 5.66%，2027-06-25 5.72%，2027-09-24 5.79%。ETH（约 2,044 美元）：2026-12-25 4.47%，2027-03-26 4.43%，2027-06-25 4.69%。
- sUSDe 30 天平均收益 4.74%（2026-10-14）。
- BitMEX 统计 2025 年 Q3 其 BTC 永续有 78.19% 的时间资金费恰好是 0.01%，ETH 是 87.52%，正资金费时间超过 92%（S36 转引）。

结论：主流币的期现收益大约在 4.5% 到 6% 年化，与美元利率（2026-04 一篇分析给的联邦基金利率 3.6%）只差一两个百分点；永续资金费"停在基线"时名义上有 11%，但它只在溢价落在 clamp 区间时成立，实际结算往往更低（见上表）。

---

### 2.1 长尾币跨 DEX 资金费价差（永续对永续，双边对冲）〔id: xfund-longtail-1〕

**机制**
- 腿一：在资金费高的场所做空（收资金费）；腿二：在资金费低或为负的场所做多同币（付得少或也收钱）。价格风险基本对冲，赚两边资金费之差。
- 为什么会有价差：(1) 各所 premium 的计算口径不同：impact 规模（Hyperliquid 按保证金算、Pacifica BTC 2 万美元、Paradex 1 千到 5 千美元、Variational 7,500 美元）、采样频率（5 秒、1 分钟随机、1 秒）、平均方式（等权、线性加权、EWMA）、上限（0.5%/h、2%/h、4%/h、2%/天）都不一样；(2) 用户结构不同：Hyperliquid 上多头散户多，新币和 meme 的资金费常年为正，CEX 上同币可能有大量现货对冲空头；(3) 新上线、盘前、RWA 市场的流动性薄，premium 容易被一两笔单推到上限；(4) Paradex 的资金费是六家的加权中位数，Extended RFQ 市场直接照搬 Binance，GRVT 明确往 Binance 靠，所以这些场所和"独立定价"的场所（Hyperliquid、Lighter、Aster）之间会系统性出现差。
- 入场与出场尽量用 maker 单（Lighter Standard、Extended、Aster、GRVT 的 maker 费是 0 或负），持有期以天计。

**证据与数字**
- 快照分布见上面 (a)(b)：p90 在 22% 到 54% 年化之间，极端值几百个百分点（S4 S5）。
- 90 天已实现数据见 (c)：长尾和中盘币的价差比主流币大（XMR 14 到 21 个百分点，WLD、ZEC、ENA、PUMP 6 到 8 个百分点），但会反向（LIT 最近 30 天 −5.8、AVAX −2.3），按近 7 天价差追币的简单规则在第三段跑输全体均值。
- 以 XMR 为例算一笔（假设，不是实测收益）：最近 31 天在 Hyperliquid 做空、Lighter 做多，资金费差约 20.8 个百分点年化；每条腿 3 倍杠杆，资本 = 2 × 名义 / 3，资本回报 ≈ 20.8 × 3 / 2 ≈ 31% 年化，再减去入场和出场成本（Lighter 0 费、Hyperliquid maker 1.5bp，合计不到 0.1%）。但 XMR 在 Hyperliquid 的 24h 成交只有 3070 万美元，单边几万美元的仓位已经会推动 premium，价差本身也可能被套利者压平。
- 卖方案例：一篇 2026-03 的 Variational 官方博客举例 TRUMP 永续在 Variational +2.4%、Hyperliquid −58.9%（单一时点、厂商文章）（S59）。一个 2026-10 下旬的追踪站称 Hyperliquid、Lighter、Aster 的 OI 加权资金费指数为 9.2% APR，最大价差都在薄市场（二手）。
- 成本算一下：四条腿都用 taker（Hyperliquid 4.5bp × 2 + Binance 5bp × 2）约 19bp；持有 30 天，摊到年化约 19bp × 365 / 30 ≈ 2.3%；持有 7 天约 9.9%。用 maker 入场（Hyperliquid 1.5bp、Lighter 0、Extended 0）可以压到 3bp 到 7bp。**所以价差至少要持续一周以上、年化在 15% 以上才值得做**，这和 OneKey 等教程给的"盈亏平衡不超过 48 小时才算安全"的经验相互印证（S36 S37）。

**资金与基础设施**
- 资金：两个场所各放一半保证金。1 千美元可以试 1 到 2 组，但单组几百美元的名义仓位让固定成本（跨链桥、提现费，GRVT 提现 1 到 2 USDT）占比偏高；5 千到 5 万美元比较合适。每条腿建议 2 到 3 倍以内杠杆，给价格背离留余量。
- 基础设施：一台 VPS；接 Hyperliquid `predictedFundings` 和 Lighter `funding-rates` 两个免费接口就能扫描 4 到 5 家（S4 S5）；各所下单 SDK；一个对每组仓位持续算"净 delta、两边保证金率、两边 mark 价差"的风控循环；跨所搬资金的流程（USDC 原生链、CCTP、各所充提）。

**竞争**
- 主流币（BTC、ETH、SOL）被 Ethena、做市商、各类 delta-neutral 金库（Liminal、Harmonix 等）和 CEX 内置的"套利机器人"产品压平。
- 长尾币竞争少，但容量也小：单币 OI 几百万到几千万美元，资金费一高就会有人进场把它压下去。

**风险**
- **价差反转**：资金费均值回归，进场时 200% 的差可能第二天就变成 0 或反向；按快照下单是最常见的亏法。
- **两边价格不一致导致单边爆仓**：两个场所的 mark 价、指数源不同（Hyperliquid 自有 oracle、Nado 用 Stork、Ethereal 用 Pyth Lazer），长尾币单边插针时一条腿可能被清算，另一条腿的浮盈锁在别的场所，取不出来补保证金。
- **ADL**：2025-10-10 大跌时，各所把盈利的空头仓位强制减仓去填爆仓多头的窟窿，大量"多现货、空永续"的做市商被打掉了对冲腿（BitMEX 报告）；Hyperliquid 当天首次触发跨保证金 ADL（S44）。
- **上下限与周期不同**：Hyperliquid 每小时上限 0.5%，Binance 触及上下限后改每小时结算，Lighter 8 小时 4%，Pacifica 每小时 4%。极端行情时两边的资金费上限不对称，可能一边被封顶、一边继续收你钱。
- **下架、改参数**：长尾市场可能被下架（Paradex 下架时收 1.5bp 结算费）、改资金费乘数或上限（Aster 可不经公告调整）。
- **对手方与合约风险**：小场所跑路、被盗（Drift 2026-04 被盗约 2.9 亿美元）、提现暂停（RabbitX，仅有低质量来源）。
- **跨链桥与提现延迟**：补保证金时资金在路上的几分钟到几小时里，另一条腿可能已经被清算。

**补贴**
- 零费或负 maker 费场所做腿本身就是补贴（Lighter Standard 0 费、GRVT Level 1 maker −0.01bp、Extended/Aster maker 0）。积分与空投见 2.3。

**来源**：S4 S5 S7 S8 S12 S15 S17 S19 S21 S24 S36 S37 S44 S59 S60

---

### 2.1A Hyperliquid 系统性偏高的资金费：空 Hyperliquid、多 Binance 或 Bybit〔id: hl-premium-1b〕

**机制**
- 腿一：在 Hyperliquid 做空永续（收资金费）；腿二：在 Binance 或 Bybit 做多同币永续（付得少）。这是 2.1 的"主流与中盘币"版本，靠的不是偶发的长尾价差，而是两类场所资金费口径和用户结构的长期差异。
- 为什么会长期存在：Hyperliquid 利息项 0.01%/8h 在溢价落入 clamp 区间时把费率钉在 10.95% 年化，而 Binance、Bybit 上主流币的溢价常为负，实际费率低于基线；CEX 上有大量现货对冲空头（含 Ethena 这类规模资金），Hyperliquid 上多头散户占比高。（原因是推测，未验证。）

**证据与数字**
- 作者 90 天实测（S60）：15 个币里 14 个 HL − Binance 为正；BTC +3.0、ETH +4.0、SOL +3.0、XRP +5.1、DOGE +4.7、SUI +6.0、ENA +6.4、ZEC +8.1、XMR +14.2 个百分点；大多数币 70 到 81 天（共 89 天）同号。
- 但在收窄：15 个币平均从第二个 30 天段的 6.6 降到最近 30 天的 2.6，SOL、LIT、AVAX 已经反向。
- 第三方佐证：Boros 报道称 Hyperliquid ETH 资金费历史上比 Binance 高几个百分点，并据此上线了 Hyperliquid 对 Gate 的 spread market（S39）。卖方文章（NeuralArb）给的"主流币 3% 到 12% 净年化"无法用它自己的数据复现（S37）。
- 净收益粗算：BTC 价差 3%、四条腿全用 maker（Hyperliquid 1.5bp × 2 + Binance 2bp × 2 = 7bp），持有 90 天摊下来约 0.3% 年化；每条腿 3 倍杠杆时资本回报约 (3.0 − 0.3) × 3 / 2 ≈ 4% 年化。中盘币（ENA、ZEC）约 8% 到 12% 年化。都要再扣跨所资金占用和偶尔的再平衡成本。

**资金与基础设施**
- 1 千美元可起步，但收益绝对值很小；5 万美元按上面的粗算一年几千美元。需要 Binance 或 Bybit 账户（强制 KYC），两边 API、自动再平衡（价格单边大涨时空头腿保证金不足，要从多头腿那边提浮盈过去）。

**竞争**：中等偏高。这是公开的结构性价差，做市商和 Boros spread market 的参与者都在做，价差已经在被压缩。

**风险**
- 价差收窄或反向（已经在发生）。
- 跨所保证金：一边浮亏一边浮盈，不在同一账户，单边价格大幅波动时需要快速搬钱；CEX 提现审核或链拥堵时可能来不及。
- ADL 打掉空头腿（2025-10-10 Hyperliquid 首次触发跨保证金 ADL）（S44）。
- CEX 账户冻结、地区政策变化。

**补贴**：Hyperliquid maker 1.5bp（量大后降到 0 或返佣）；HYPE 质押折扣。

**来源**：S6 S7 S31 S37 S39 S44 S60

---

### 2.2 零费或负 maker 费场所上的做市与官方做市奖励〔id: mm-rebates-2〕

**机制**
- 在 maker 费为 0 或负的场所挂双边单，赚买卖价差 + maker 返佣 + 做市奖励池；库存用另一场所（Hyperliquid、Binance）对冲，或在本所两侧轮动。
- 永续做市和现货做市的区别是：持有库存期间要付或收资金费。2026-05 一篇 arXiv 论文（Le，用 Hyperliquid 的 ETH、BTC、SOL 数据）把资金费当随机状态变量，推出"考虑资金费的报价偏移"，在 ETH、BTC 上相对经典 Avellaneda-Stoikov 模型改善了均值表现、降低了库存波动（S38）。

**证据与数字（各所的做市补贴，2026-11 官方文档）**
- **Lighter Liquidity Partner Program**：每周一个全局奖励池，按"离最优价越近权重指数越高 × 波动率乘数"在随机快照（约每分钟一次）计分；**要求 Premium/Advanced 账户**（maker 0.4bp、taker 2.8bp）；每周奖励额提前公布（金额未查到）（S10）。
- **Aster 做市商档**：门槛是滚动 14 天 1.5 亿美元成交或 0.25% maker 份额，maker −0.25bp 到 −0.5bp；RWA 永续的 maker 量按 10 倍计入。对 5 万美元本金来说门槛偏高，但 RWA 的 10 倍加成让门槛实际上降到 1500 万美元 RWA maker 量（S14）。
- **Pacifica 做市计划**：参与者 maker 0 费；奖励池 = 做市对手方产生的全部交易费的 12%（现金）加每周 100 万积分，可选现金或积分；评分看 maker 量、交易对数、报价价差与深度、在线率；需发邮件报名（S23）。
- **GRVT**：所有档位 maker 都是负费率，Level 1 −0.01bp（几乎可忽略），Level 9 −0.3bp（S27）。
- **Extended**：maker 份额 ≥0.5% 返 0.2bp，≥5% 返 1bp（S18）。
- **Hyperliquid**：maker 份额 >0.5% 才有 −0.1bp；DefiLlama 的 Hyperliquid 30 天成交 2570 亿美元，0.5% 就是约 13 亿美元 maker 量，个人基本够不到（S6 S1）。
- **Nado**：50 亿美元档才有 −0.8bp（S24）。
- **Paradex**：Pro maker 收 0.3bp，没有 maker 返佣，做市不划算（S16）。

**资金与基础设施**
- 5 千到 5 万美元可以在 1 到 3 个中小场所的几个中小币上做；需要 WebSocket 订单簿、批量下撤单、断线自动撤单、库存与资金费风控、对冲腿的低延迟执行。Lighter Premium 账户的撤单和 post-only 无延迟；Standard 账户撤改单有 300ms 延迟，不适合做市（S9）。

**竞争**
- 主流币上是专业做市商（DWF、Wintermute 等）和 HLP、LLP 这类金库；长尾币上竞争少，但逆向选择更严重。

**风险**
- 被单边吃（新闻、插针、清算瀑布）；库存的资金费成本；奖励规则不透明（Pacifica 写明"公式动态、刻意不透明"）且可随时改；奖励多以积分发放，价值不确定。

**补贴**：见上。

**来源**：S6 S9 S10 S14 S16 S18 S23 S24 S27 S38

---

### 2.3 对冲仓位 + 积分/空投（跨场所持有真实反向仓位）〔id: points-hedge-3〕

**机制**
- 在两个尚未发币或积分季仍在进行的场所各开一条方向相反的真实仓位（例如 Variational 多、Extended 空），价格风险对冲，持有期间的资金费差、手续费、价差是成本或收益，积分是主要收益。
- 不属于这里的：同一账户或关联账户之间互相成交刷量（对敲），不属于套利，已排除。

**证据与数字（2026-11 状态）**
- **进行中**：Variational（VAR 计划 2026 Q4 TGE，32% 给积分持有者，积分持续到 TGE；有"亏损返还"抽奖）、Extended（XTEN 计划 2026-11 TGE，总量 10 亿、30% 社区、TGE 时全部解锁；但积分本身不保证分配）、Pacifica（每周 1000 万积分，2025-09-04 起，"公式动态且不透明"，明确写"自成交、女巫不给分"）、Nado Season 2（2026-05-21 起，每周池 30 万到 95 万积分随协议成交量浮动，个人份额会按"费率档和毒性"调整）、Ethereal（积分 + Ethena 积分换 ENA，且 USDe 余额自动生息）、Lighter on Robinhood Chain（单独积分计划，限制名单含中国、新加坡、英国、美国等）（S11 S23 S24 S25 S47）。
- **已结束**：Lighter 主网（2025-12 TGE，25% 即 2.5 亿 LIT 给积分用户，二手称发放时价值约 6.75 亿美元，但空投后三周成交量跌约 70%）、edgeX（2026-03-31 TGE，pre-TGE 积分季已结束）、Paradex（DIME 2026-03-05 TGE）、GRVT（2026-07-30 TGE，28% 社区）、Aster Stage 计划（二手：Stage 6 于 2026-03-29 结束）（S46 S47 S48 S49）。
- 成本基准：零费场所（Variational、Lighter Standard）手续费为 0，但 Variational 的成本藏在 OLP 报价价差里；Extended taker 2.5bp。一组对冲仓位每月换手几次的话，总成本大约是名义金额的 0.1% 到 0.5%。
- 点数估值：只有二手估值（Oak Research 等对 VAR 积分的估值报告，未读原文），没有可靠的"每 1 美元成本换多少空投"的公开实测。

**资金与基础设施**
- 1 千美元起可以参与，但大部分项目按成交量、持仓、费用加权，资金越多分得越多；要监控两边保证金和价格背离。

**竞争**
- 极激烈：积分是公开的，大量"刷分工作室"在做，项目方也越来越多地按"毒性""对冲"降权（Nado 明写）。

**风险**
- 空投价值完全不确定，可能远低于成本；规则可事后改（Nado S2 把 S1 预留的 800 万奖励积分砍到 200 万）；被判女巫则全部作废；TGE 后成交和流动性骤降（Lighter）；地区限制可能导致无法领取（Lighter RH、Extended 称 EEA 用户上线时不能在现货交易 XTEN）。

**补贴**：积分本身就是补贴。

**来源**：S11 S23 S24 S25 S46 S47 S48 S49

---

### 2.4 单所现货-永续 carry（同一场所内期现）〔id: spot-perp-carry-4〕

**机制**
- 在同一场所买现货、做空同币永续，收资金费。好处是没有跨所资金搬运，保证金可以合并（Hyperliquid portfolio margin 2026-06-25 进入 beta，现货余额和全仓永续一起算保证金），也没有两所 mark 价不一致的问题。
- 当溢价落在 clamp 区间（−0.04% 到 +0.06% 每 8 小时）时，Binance 型公式会把资金费钉在 0.01%/8h，即约 11% 年化付给空头；这是"基线 carry"的来源（S7 S36）。

**证据与数字**
- 90 天已实现资金费（2 节开头 (c) 表）：做空永续一方的毛收益，BTC 在 Hyperliquid 9.2%、Binance 6.2%、Bybit 5.5%；ETH 8.6%、4.7%、4.3%。所以同样的"多现货、空永续"，放在 Hyperliquid 上比放在 Binance 上多拿约 3 到 4 个百分点。但 Hyperliquid 现货的 BTC、ETH 是桥接资产（UBTC、UETH），多了一层托管风险。
- 基准：Ethena 做的就是这件事，规模几十亿美元，sUSDe 30 天收益 4.74%（S40）；Deribit 期限基差 5.7%（S34）。
- 2025-10-10 之后 BitMEX 称资金费率跌到 4% 以下（S44）。
- 一篇 2026-09 的文章转述 He、Manela 等人的论文：BTC/ETH 期现套利收益中约 63% 到 65% 来自价格收敛、只有约 35% 来自资金费；零费时夏普 3.53/4.83，高零售成本时降到 1.80/2.55（S35 S36，论文 v7 于 2026-09-17 更新，具体表格未读原文）。

**资金与基础设施**
- 1 千美元起。现货腿在 Hyperliquid 可用 HYPE、UBTC、UETH 等；Binance 现货 + U 本位永续是最成熟的路径（需 KYC）。

**竞争**：极激烈（Ethena、CEX 理财产品、所有金库）。

**风险**
- 资金费转负时空头要付钱；Hyperliquid 主流币溢价常年为负，资金费常低于基线。（2026-12-11 审查：这句与前文"Hyperliquid 的资金费系统性高于 Binance 和 Bybit"的自测结果不一致，存疑。）
- ADL 打掉空头腿（2025-10-10）。
- 现货腿的托管与脱锚（UBTC、UETH 是桥接资产）。
- Portfolio margin 仍是 beta，有额度限制。

**补贴**：无直接补贴；HYPE 可另外质押拿费率折扣。

**来源**：S7 S34 S35 S36 S40 S44 S51 S60

---

### 2.5 资金费率衍生品：Pendle Boros 锁定 carry 与 spread markets〔id: boros-fixed-5〕

**机制**
- 腿一：在 Hyperliquid、Binance 等所持有收资金费的仓位（例如空永续 + 多现货）；腿二：在 Boros 卖出 YU（Short YU = 收固定、付浮动），把浮动资金费换成固定收益。当 Boros 的 implied APR 明显高于你对未来实际资金费的预期时，这是"高价卖出浮动"的套利。
- 反过来，implied APR 远低于近期实际资金费时，买 YU（付固定、收浮动）做多资金费。
- 2026-10-15 上线的 spread markets 把"两所资金费之差"做成一个可交易的品种（首批：BTC、ETH，Hyperliquid 对 Gate），以前需要四条腿、分散在两个所的保证金，现在一条腿就能表达（S39）。

**证据与数字**
- 二手报道：旧的四腿结构锁定约 25% 到 35% APR，短期限在特定情形下到 43% 到 49% APR；Hyperliquid 的 ETH 资金费历史上比 Binance 高几个百分点（cryptobriefing 2026-10-14，未给出数据期间和方法，可信度一般）（S39）。
- Boros OI 1.60 亿美元（DefiLlama 2026-11-12），相对全市场 160 亿美元以上的永续 OI 很小，说明定价可能偏离（S2）。
- 当前各市场的 implied APR 未查到。

**资金与基础设施**
- 1 千美元可起步；需要读 Boros 合约或前端的 implied APR、到期日、保证金下限，和标的所的资金费历史做比较。

**竞争**：参与者少，偏专业；OI 上限（标的 OI 的 1.2 倍）限制容量。

**风险**
- implied APR 本身会波动，按 mark implied APR 计保证金，可能被清算；结算依赖预言机读取标的所资金费；Arbitrum 合约风险；标的所改资金费公式会直接改变 YU 的价值。

**补贴**：Pendle 对部分市场有激励（例：WTIOIL、BRENOIL 资金费市场 24 万美元以上的 USDG 激励，日期未注明）（S39）。

**来源**：S2 S39

---

### 2.6 RWA / HIP-3 永续的周末与休市定价差〔id: rwa-weekend-6〕

**机制**
- 股票、指数、商品永续 24/7 交易，但标的市场周末和节假日休市。休市期间永续价格由链上供需决定、资金费照常结算，于是：(1) 不同场所的同一 RWA 永续之间会出现价差（trade[XYZ]、Lighter RWA、Aster RWA、Extended RWA、Ondo Perps、Ostium、GRVT SFP 休市不交易）；(2) 永续的周末价格和周一开盘价之间会有差，可以用 TradFi 工具（期货、CFD、券商）在开盘时对冲。
- 资金费口径差异很大：Lighter RWA 乘数 0.5、利息 0.0032%；Extended RWA 利息 0.0035%/8h；Paradex TradFi 乘数 0.5、上限 0.5%；Nado 股票外汇用旧公式无利息项；Ostium 用双向 rollover（标的贴水时多头收钱）；GRVT SFP 每个工作日收一次、多空各自定价（S8 S17 S19 S24 S27 S29）。

**证据与数字**
- Blockworks 研究 199 个"品种-周末"：trade.xyz 上 HIP-3 品种在开盘前最后一刻的价格，比周五收盘价更接近周一开盘价的比例是 78.4%；另一研究 23 个股票市场、146 个周末样本；周末成交约为工作日的 0.31 倍（S50）。
- trade.xyz 在 oracle 不可用时启用 ±5% 的"发现区间"，有交易者在触及区间前建仓、周一开盘平仓吃缺口（二手）（S50）。
- 一个运营者自称用 IBKR 报价当"真实价"扫描 HIP-3 套利，单月成交约 8.5 亿美元、赚 50 万美元以上（自报，月份与年份未核实）（S50）。

**资金与基础设施**
- 需要 TradFi 对冲腿（券商账户要 KYC）或至少两个 RWA 永续场所；5 千美元起；要处理交易时段日历、休市不可平仓（GRVT SFP 休市时连减仓单都拒绝）。

**竞争**：中等，增长快；HIP-3 的 OI 已到几十亿美元，专业做市商已进场。

**风险**
- 周末跳空方向不确定（这是价差存在的原因）；休市时无法对冲；oracle 切换规则复杂；各所 RWA 合约规格（是否含股息、拆股处理）不同。

**补贴**：HIP-3 growth mode 费率降 90%；Aster RWA maker 量按 10 倍算做市档（S14 S30）。

**来源**：S8 S14 S17 S19 S24 S27 S29 S30 S50

---

### 2.7 结算周期与上限错配（1h 对 8h，动态切换）〔id: interval-cap-7〕

**机制**
- 同一币在 A 所每小时结算、在 B 所每 8 小时结算。资金费在 8 小时内变化时，按小时结算的一边已经付或收了，另一边还没结算，持仓跨越结算点的时间分布决定实际收付。
- 更重要的是"触顶"事件：Binance（2025-05 起）、OKX（2025-09 起）、Bybit（2025-10 起）在资金费触及上下限时自动改成每小时结算；Hyperliquid 每小时上限 0.5%，Lighter 每 8 小时 4%，Pacifica 每小时 4%，Nado 每天 2%，Variational 每小时 2%。逼空、逼多行情里各所上限和周期不同，同一币的实际结算会相差几倍（S31 S32 S7 S8 S21 S24 S15）。

**证据与数字**
- 快照里 XMR 在 Hyperliquid 397%、Binance 145%、Bybit 11%（S4）；INIT 在 Hyperliquid −813%、Binance −716%、Bybit −576%（S4）。这类事件币是这条机会的来源。
- 没有找到关于"周期错配"收益的公开研究或实测。

**资金与基础设施**：事件驱动，需要实时监控所有所的预测费率、周期变更（Binance 有 API 字段，Bybit 声明之后改动"不另公告"）。

**竞争**：中等；需要快。

**风险**：触顶通常伴随剧烈价格波动和插针，清算风险最高；周期改变不另行公告；CEX 端要 KYC。

**补贴**：无。

**来源**：S4 S7 S8 S15 S21 S24 S31 S32

---

### 2.8 收益型保证金叠加（USDe、Earn on Equity、自动出借）〔id: yield-collateral-8〕

**机制**
- 资金费套利的保证金本身也能生息：Ethereal 上 USDe 余额自动拿 Balance APR；GRVT 的 Earn on Equity 对 USDT 余额计息；Backpack 有 Auto Lend；Hyperliquid portfolio margin 可借贷 USDC（USDT 在测试）。把这部分收益叠在资金费 carry 上，抬高总收益（S25 S27 S53 S51）。

**证据与数字**：各平台当前利率未查到；sUSDe 本身约 4.7%（S40）。

**资金与基础设施**：低，1 千美元起。

**竞争**：不构成竞争关系，是被动收益。

**风险**：USDe 在 2025-10-10 曾在部分 CEX 短暂脱锚并引发清算（Binance 承认部分清算与 USDe、bnSOL、wBETH 脱锚有关）；平台本身的对手方风险；叠加越多，出事时损失越集中（S44）。

**补贴**：本身就是平台补贴。

**来源**：S25 S27 S40 S44 S51 S53

---

### 2.9 定期期货期限基差（cash-and-carry 与日历价差）〔id: dated-basis-9〕

**机制**
- 买现货、卖定期期货（或买永续、卖定期期货），持有到期吃基差。基差在到期日必然收敛，这是它和永续资金费的根本区别（永续没有强制收敛）。

**证据与数字**
- Deribit 2026-11-12：BTC 各期限 5.7% 左右，ETH 4.4% 到 4.7%（S34）。
- 2026-04 一篇分析称 CME 年化基差 4% 到 6%（二手），2025 年底 ETF 资金流出时曾为 −2.35%（二手）。

**资金与基础设施**：低；Deribit、Binance 定期合约都有公开 API。

**竞争**：极激烈（机构、ETF 基差交易）。

**风险**：保证金占用；交易所对手方风险；需要 KYC。收益只比美元利率高一两个百分点。

**补贴**：无。

**来源**：S34

---

### 2.10 跨所同币价格价差（订单簿之间、订单簿对预言机池）〔id: cross-venue-px-10〕

**机制**
- 同一币在不同 DEX 的成交价短时偏离（一个所被大单砸穿、另一个还没跟），低买高卖、两边对冲。
- 订单簿对预言机池：GMX、Jupiter、Veranta、Ostium 按预言机价成交，订单簿所的价格先动时可能有可利用的延迟。这部分与 05 号报告（长尾、预言机定价、清算）重叠，详细放在那里。

**证据与数字**：本次没有找到 2026 年的公开实测。Lighter Standard 账户 taker 有 300ms 延迟，Paradex 零售单 500ms 减速，Ostium 对 15 秒内平掉的盈利单收最高 40bp，这些设计都是为了压制延迟套利（S9 S16 S29）。

**资金与基础设施**：需要低延迟（同机房）、多所常驻库存。

**竞争**：极激烈，是 HFT 的地盘。

**风险**：腿风险、延迟、费用；对个人吸引力最低。

**补贴**：无。

**来源**：S9 S16 S29

---

### 不属于套利，已排除

- **对敲刷量领积分**：自己和自己（或关联账户之间）成交。不属于套利，属于虚假交易，多数积分计划明令禁止（Pacifica 写明"自成交、女巫不得分"），已排除。
- **操纵薄市场的 mark 价或 oracle 以触发他人清算、或让金库接盘**（2025 年 Hyperliquid 上 JELLY、POPCAT 一类事件）：属于操纵，不属于套利，已排除。

---

## 3. 已失效的机会

- **主流币 CEX 之间的资金费套利**：BTC、ETH 资金费大部分时间停在 0.01%/8h 基线（BitMEX：2025 Q3 BTC 78.19%、ETH 87.52% 的时间），各所同币价差在快照里只有几个百分点（BTC：Binance 5.6%、Bybit 3.0%），扣掉成本几乎为零（S36 S4）。
- **2024 年那种 20% 以上的期现 carry**：2026 年 sUSDe 收益 4.5% 到 4.7%，Deribit 期限基差 5.7%，2025-10-10 之后 BitMEX 称资金费跌到 4% 以下（S40 S34 S44）。
- **"触顶后 8 小时内赚上限"的 CEX 资金费事件交易**：Binance（2025-05）、OKX（2025-09）、Bybit（2025-10）都改成触顶后自动转为每小时结算，极端费率持续时间被压短；OKX 2026-04-14 又加了"溢价恢复后自动改回"（S31 S32）。
- **Hyperliquid 对 CEX 的主流币资金费套利的"高收益"版本**：卖方文章声称 3% 到 12% 净年化，但按它自己公布的费率和价差表重算是负的，不可复现（NeuralArb 2026-04-24）（S37）。作者实测的结构性价差确实存在（BTC 90 天 +3.0 个百分点），但最近 30 天已降到 +2.5，见 2.1A。没死，只是很薄。
- **两家大 DEX 之间的主流币资金费套利**：最近 31 天 Lighter 与 Hyperliquid 的 BTC、ETH 资金费只差 0.2 到 0.3 个百分点（S60）。
- **Lighter 主网积分**：2025-12 TGE 后结束，空投后三周成交跌约 70%（S46）。edgeX、Paradex、GRVT、Aster Stage 的积分季也已结束（S47 S48 S49）。
- **Extended 的 USDT、wBTC 抵押与 Starknet 结算**：2026-10 停用（S20）。
- **ApeX 现货腿**：2026-08-05 下线（S55）。
- **Vertex、RabbitX、Drift（原形态）、MYX**：见 1.6。
- **"delta-neutral 收益币"**：Elixir deUSD、Stream xUSD 于 2025-11 崩溃，说明"资金费套利包装成稳定币"的产品可能在策略之外的环节（放贷、杠杆、托管）出事（S45）。

---

## 4. 未能核实的内容

- **地区限制与 KYC**：Aster、Variational、Extended、Pacifica、Paradex、edgeX、ApeX、Lighter 主网的官方限制名单都没读到原文；GRVT 是否强制 KYC 未核实；Hyperliquid 的限制只有二手来源。
- **Hyperliquid 资金费上限**：官方文档当前写 0.5%/小时；另有未经核实的说法是 4%/小时，是否曾变更未核实。
- **成交量口径**：Hyperliquid 自算（主 dex 42.7 亿美元、OI 84.6 亿）与 DefiLlama（98.4 亿、OI 66.2 亿）差一倍以上，原因可能是 DefiLlama 把 HIP-3 计入或双边计数，未核实。
- **Veranta 是否就是 Avantis 改名**：只有 DefiLlama 重定向和一个价格站作证据。
- **Ethereal 当前规模**：DefiLlama 没有有效数据。
- **Reya 是否还活着**：文档在更新，DefiLlama 成交为 0。
- **SynFutures 成交真实性**：成交与 OI 之比异常。
- **edgeX 资金费周期**：官方文档写每小时、DefiLlama 写 8 小时。
- **dYdX、Bybit、OKX、Backpack 的当前费率表**：只有二手。
- **Binance 资金费上下限**：公告例子写 BTCUSDT ±0.3%，另一来源写 0.75 × 维持保证金率，未读到当前完整表。
- **Boros 当前 implied APR、费率档位和 spread market 的成交**：未查到；"25% 到 35% APR"出自二手报道。
- **各积分计划的每周奖励金额、换算比例**：Lighter LPP 的每周奖励额、Pacifica 公式都不公开。
- **真实运营者的净收益**：没有找到可信的、扣完成本的个人资金费套利实盘记录；能找到的都是卖方文章或自报数字（IBKR 对 HIP-3 那位的 50 万美元/月）。
- **He、Manela 等论文 v7 的具体收益表**：只读到摘要和二手转述。
- **X 和 Discord 里要登录才能看的内容**：未覆盖。
- **Coinglass**：没有打开它的资金费套利页，只把它列为面板。

**作者自测数据的局限（自我攻击检查）**
- 选币偏差：15 个币是作者挑的"四家都上线、流动性较好"的币，不代表真正的长尾；长尾价差更大，但成交更薄、更难对冲。
- 资金费不等于盈亏：表里只算了资金费，没算两所 mark 价在入场和出场时的价差、滑点、跨所搬钱成本，也没算为防爆仓多留的保证金（实际资本回报会比文中"× 杠杆 / 2"的粗算低）。
- 窗口不一致：Lighter 只有 31 天，已单独做了同窗口对比。
- 单位换算：Lighter `fundings` 接口的 `rate` 是"百分比/小时"（BTC 返回 0.0012，对应 0.0012%/h ≈ 0.01%/8h），已除以 100；方向字段 `short` 已取负号。Lighter `funding-rates` 接口按 8 小时归一化，这是用 Hyperliquid BTC 的小时费率乘 8 对上之后推断的。
- 只有两期的"事前选币"回测，样本太小，只能用来说明"不稳定"，不能用来说明"无效"或"有效"。
- 快照（11-12 08:35 UTC）是一个时点，年化数字会夸大可持续收益。

---

## 5. 来源列表

数据类（作者在 2026-11-12 直接调用或抓取）：
- S1 DefiLlama Perps 总览（成交、OI、30 天成交）：https://defillama.com/perps
- S2 DefiLlama 开放 OI 接口：https://api.llama.fi/overview/open-interest?excludeTotalDataChart=true
- S3 DefiLlama 各协议页（perpVolume）：https://defillama.com/protocol/paradex 、/extended 、/pacifica 、/dydx 、/nado 、/apex-protocol 、/orderly-network 、/jupiter 、/avantis（跳转 /veranta）、/ostium 、/aevo 、/reya 、/bluefin 、/synfutures 、/myx-finance
- S4 Hyperliquid info 接口 `predictedFundings`、`metaAndAssetCtxs`：https://api.hyperliquid.xyz/info
- S5 Lighter 跨所资金费接口：https://mainnet.zklighter.elliot.ai/api/v1/funding-rates （文档 https://docs.lighter.xyz/api/funding/funding-rates.md）
- S34 Deribit 公开接口：https://www.deribit.com/api/v2/public/get_book_summary_by_currency?currency=BTC&kind=future
- S60 资金费历史：Hyperliquid `fundingHistory`、https://fapi.binance.com/fapi/v1/fundingRate 、https://api.bybit.com/v5/market/funding/history 、https://mainnet.zklighter.elliot.ai/api/v1/fundings （作者脚本，2026-08-14 至 2026-11-12）

官方文档：
- S6 Hyperliquid 费率：https://hyperliquid.gitbook.io/hyperliquid-docs/trading/fees
- S7 Hyperliquid 资金费：https://hyperliquid.gitbook.io/hyperliquid-docs/trading/funding
- S8 Lighter 资金费：https://docs.lighter.xyz/trading/funding.md
- S9 Lighter 费率与账户类型：https://docs.lighter.xyz/trading/trading-fees.md
- S10 Lighter Liquidity Partner Program：https://docs.lighter.xyz/programs/liquidity-partner-program.md
- S11 Lighter on Robinhood Chain 积分与限制地区：https://docs.lighter.xyz/programs/lighter-on-robinhood-chain-points.md
- S12 Aster 资金费：https://docs.asterdex.com/trading/perpetuals/fees-and-specs/funding-rate
- S13 Aster 费率：https://docs.asterdex.com/trading/perpetuals/fees-and-specs/fees.md
- S14 Aster 做市商计划：https://docs.asterdex.com/trading/perpetuals/market-maker-program.md
- S15 Variational Omni 资金费：https://docs.variational.io/omni/trading/funding-rates
- S16 Paradex 费率：https://docs.paradex.trade/trading/trading-fees.md
- S17 Paradex 资金费机制：https://docs.paradex.trade/risk/funding-mechanism.md
- S18 Extended 费率与返佣：https://docs.extended.exchange/extended-resources/trading/trading-fees-and-rebates.md
- S19 Extended 资金费：https://docs.extended.exchange/extended-resources/trading/funding-payments.md
- S20 Extended 迁移到 Arc：https://docs.extended.exchange/about-extended/migration-from-starknet-to-arc.md
- S21 Pacifica 资金费：https://docs.pacifica.fi/trading-on-pacifica/funding-rates.md
- S22 Pacifica 费率：https://docs.pacifica.fi/trading-on-pacifica/trading-fees.md
- S23 Pacifica 积分与做市计划：https://docs.pacifica.fi/programs/points-program.md 、https://docs.pacifica.fi/programs/market-maker-program.md
- S24 Nado 费率、资金费、限制地区、Season 2：https://docs.nado.xyz/core/fees-and-rebates.md 、https://docs.nado.xyz/core/funding-rates.md 、https://docs.nado.xyz/legal/legal/restricted-territories.md 、https://docs.nado.xyz/incentives-and-rewards/points/season-2-live.md
- S25 Ethereal 费率、资金费、积分：https://docs.ethereal.trade/trading/perpetual-futures/fees.md 、https://docs.ethereal.trade/trading/perpetual-futures/funding-rates.md 、https://docs.ethereal.trade/points/rewards-and-points.md
- S26 edgeX 资金费与费率：https://edgex-1.gitbook.io/edgex-documentation/trading/funding-fees.md 、DefiLlama 场所页 https://defillama.com/rwa/perps/venue/edgex?view=information
- S27 GRVT 资金费、费率、限制地区、SFP、奖励：https://help.grvt.io/en/articles/12555039-funding-rate-mechanism 、https://help.grvt.io/en/articles/9614699-how-does-grvt-s-fee-model-work 、https://help.grvt.io/en/articles/9711621-restricted-jurisdictions 、https://help.grvt.io/en/articles/18186504-stable-funding-perps-sfp-the-complete-product-guide 、https://help.grvt.io/en/articles/15583631-how-rewards-are-calculated-on-grvt
- S28 Reya 资金费与费率：https://docs.reya.xyz/developers/pricing-and-funding/funding.md 、https://docs.reya.xyz/developers/reference/fees.md
- S29 Ostium 费率：https://docs.ostium.com/traders/reference/fees.md
- S30 trade[XYZ] 费率：https://docs.trade.xyz/trading/fees
- S31 Binance 资金费结算频率公告（2025-05-02）：https://www.binance.com/en/support/announcement/3243c81a35bd4f0c86a37315c3dc96cc ；费率 FAQ：https://www.binance.com/support/faq/360033544231
- S32 OKX 自动调整结算周期（镜像）：https://okx-api.aperture.finance/fr/help/okx-announcement-on-the-upgrade-of-automatic-funding-fee-settlement ；Bybit 动态结算（2025-10-29 新闻稿）：https://www.streetinsider.com/PRNewswire/Bybit+Launches+Dynamic+Settlement+Frequency+System+for+Perpetual+Contracts/25515658.html
- S33 KuCoin 资金费公式修订（2026-07-24）：https://www.kucoin.com/announcement/en-revision-of-the-funding-rate-formula-for-kucoin-perpetual-futures-2026-07-24
- S51 Hyperliquid portfolio margin：https://hyperliquid.gitbook.io/hyperliquid-docs/trading/portfolio-margin
- S53 Backpack 永续规格：https://guide.backpack.exchange/trading/futures-specs
- S54 dYdX 地区限制：https://help.dydx.trade/en/articles/166970-geo-restrictions-site-access ；H1 2026 生态报告：https://www.dydx.foundation/blog/dydx-ecosystem-report-h1-2026
- S55 ApeX Omni（DefiLlama 场所页）：https://defillama.com/rwa/perps/venue/apex-omni?view=information ；现货下线：https://tradersunion.com/news/brokers-news/show/2777112-apex-to-end-omni-spot/
- S56 Orderly 资金费：https://orderly.network/docs/introduction/trade-on-orderly/perpetual-futures/funding-rate ；Raydium Perps 费率（Orderly 基础费）：https://docs.raydium.io/products/perps/fees
- S39 Pendle Boros：spread markets（2026-10-14）https://cryptobriefing.com/boros-launches-funding-rate-spread-markets/ ；费率文档 https://docs.pendle.finance/boros-docs/boros-systems/fees ；Blockworks https://blockworks.com/news/boros-sleeper-perps

研究与报道：
- S35 He, Manela, Ross, von Wachter, "Fundamentals of Perpetual Futures"（arXiv 2212.06888，v7 2026-09-17）：https://arxiv.org/abs/2212.06888
- S36 Coincub, "Perpetual Futures Funding Rates: 78% of a Quarter at 0.01%"（2026-09-29）：https://coincub.com/blog/perpetual-futures-funding-rates-78-of-a-quarter-at-0-01/
- S37 NeuralArb, "Hyperliquid vs CEXs: Is Perp Arbitrage Still Worth It"（2026-04-24，卖方）：https://www.neuralarb.com/2026/04/24/hyperliquid-vs-cexs-perp-arbitrage-after-fees-funding-slippage/
- S38 Nam Anh Le, "Funding-Aware Optimal Market Making for Perpetual DEXs"（arXiv 2605.06405，2026-05-07）：https://arxiv.org/abs/2605.06405
- S40 Ethena：DefiLlama https://defillama.com/protocol/ethena ；收益数据 https://stablecoininsider.org/ethena-usde-q1-2026-report/
- S41 Drift / Velocity：https://decrypt.co/366897/how-solana-exchange-drift-repay-users-295-million-crypto-hack 、https://thedefiant.io/news/defi/drift-protocol-rebrands-to-velocity-dex-ahead-of-relaunch 、https://cryptobriefing.com/velocity-dex-ceo-cindy-leow-steps-down/
- S42 Vertex 关停（The Block，2025-07-08）：https://www.theblock.co/post/361570/vertex-to-sunset-vrtx-token-move-perp-dex-onto-kraken-backed-ink-layer-2
- S43 RabbitX 关停（低质量来源：一个非官方 Google Sites 页面，链接不再列出）
- S44 2025-10-10 暴跌与 ADL（BitMEX 报告转述）：https://coinmarketcap.com/academy/article/october-crypto-crash-left-market-makers-holding-coins-bitmex-reports 、https://thedefiant.io/news/cefi/crypto-derivatives-market-reset-after-oct-10-crash-bitmex
- S45 Elixir deUSD 关停（The Block）：https://www.theblock.co/post/377961/elixir-sunsets-deusd-synthetic-stablecoin-following-stream-finance-unwinding-aims-full-redemptions
- S46 Lighter 空投与之后成交下跌：https://forklog.com/en/news/perp-dex-lighter-announces-airdrop-of-12-5-million-native-tokens 、https://forklog.com/en/news/trading-volume-on-lighter-exchange-plummets-threefold-after-airdrop
- S47 XTEN、VAR、GRVT 代币：https://phemex.com/news/article/extended-unveils-xten-tokenomics-30-supply-airdropped-fully-at-tge-team-tokens-locked-12-months-102185 、https://thedefiant.io/news/tokens/variational-sets-q4-var-launch-with-32-airdrop 、https://www.kucoin.com/news/flash/grvt-announces-tge-details-grvt-airdrop-claims-open-on-july-30
- S48 edgeX TGE：https://www.pulse.bot/crypto/news/amber-group-backed-perp-dex-edgex-to-launch-token-on-march-31-3e6cca60-313e-4490-9f8c-d44cb37747f3/ ；积分文档 https://edgex-1.gitbook.io/edgex-documentation/community/xp-pre-tge-season
- S49 Paradex 零费与 DIME：https://www.falconx.io/newsroom/paradex-dime-the-zero-fee-privacy-first-perps-dex
- S50 HIP-3 周末定价：https://app.blockworksresearch.com/unlocked/hyperliquid-weekend-price-discovery-in-24-7-markets 、https://blockeden.xyz/blog/2026/04/29/hyperliquid-hip3-builder-markets-1b-oi-commodities/ 、https://dune.com/blog/hyperliquid-priced-wti-while-futures-were-shut
- S52 HLP：https://www.coingecko.com/learn/hyperliquid-hlp-vault-analysis 、https://earnpark.com/en/posts/hyperliquid-vaults-hlp-review/
- S57 工具：https://loris.tools/ 、https://arb.sh/ 、https://perpys.com/ 、https://www.coinglass.com/FundingRate 、perp-cli https://awesome.ecosyste.ms/projects/github.com%2Fhypurrquant%2Fperp-cli 、https://github.com/grzresearch/Carry-Desk-Funding-Arbitrage-Hyperliquid-Lighter 、https://github.com/sircharan/hype
- S58 Hyperliquid 与 dYdX 地区封锁（二手）：https://onekey.so/blog/ecosystem/geo-block-hyperliquid-dydx-us/
- S59 Variational 资金费套利指南（2026，厂商）：https://medium.com/@TryVariational/funding-rate-arbitrage-on-perp-dexs-a-practical-guide-for-2026-3383f8215bf0
- S61 Aster 代币排放改为只给质押（The Block）：https://www.theblock.co/post/395724/
- S62 本仓库 01 号报告（Polymarket Perps、Kalshi Perps）：01-pm-major.md
