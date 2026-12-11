# 预测市场里的金融/宏观合约 vs TradFi 与链上 RWA 衍生品，以及持仓利息套利

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-12（数据快照多在 UTC 13:45 到 15:05 之间抓取，美股 11-12 开盘前后）。
> 一句话结论：这个板块里，不依赖模型、扣完费还能吃单的纯套利几乎没有。同一场 FOMC 在 Kalshi 和 Polymarket 之间的价差扣费后年化只有 3% 到 7%，跟国债差不多；同一天 S&P 涨跌的各家二元合约，在 8 次快照里大多落在彼此的买卖价差之内；只有 Polymarket"SPX 上涨"对 Kalshi 相邻行权价的整点合约交叉过两次，扣费后每对 2 到 3 美分，但每次只有一百多张。最明确的钱是补贴：Polymarket 12 月 FOMC 两档每天发 1,600 美元流动性奖励，而 Kalshi 同一事件有深度很好、定义一致的对冲盘口。除此之外有两类偏统计的机会。第一类是 Kalshi 年度 S&P 区间的分布形状偏差：过去 30 天里，7,800 到 8,200 的上涨桶一直比对数正态模型贵 3 到 13 美分，7,000 到 7,400 的下跌桶一直便宜 2 到 5 美分，但这还没有用 SPX 期权链核对，目前只能算模型差异。第二类是卖长尾、买近乎确定的结果，有 Kalshi Financials 类目的 favorite-longshot bias 实证支持，但本质是卖尾部保险。持仓利息方面，非美国个人能拿到的只有两个：Polymarket 3.25%（低于国债，只适合给做市库存加点收益）和 ForecastEx 3.38%（要通过 IBKR 的香港、新加坡、爱尔兰或加拿大实体）。Kalshi 的 3.50% 和永续 7% 计划只给美国用户。

---

**本板块的边界与方法**

- 本文只覆盖现有清单（01 到 09 号报告）没写的部分。01 号第 2.8 节已经写过"BTC 阈值二元 vs 期权"，本文不再重复，只做股指、个股、商品、外汇、利率、宏观数据类事件合约，以及持仓利息。
- 数据来源：Kalshi 公开 API（`api.elections.kalshi.com/trade-api/v2`）、Polymarket Gamma API、Hyperliquid info API 都是免登录的只读接口，数字是我当天直接抓的（下文记为"实测"）。论文、帮助页、交易所文件都打开了原文；搜索摘要只用来找线索。
- **没做到的事（重要）**：原计划用 SPX/XSP 0DTE、周期权、SPY 期权、CME 期货期权反推隐含概率，并测一周以上的价差分布。Cboe 的延迟报价接口被 Cloudflare 拦截，无法访问。CME FedWatch、Yahoo 等页面都要跑 JavaScript 或有反爬。所以本文**没有任何期权隐含概率的实测**，只做了三件替代的事：
  1. 用 Kalshi 的日 K 线加 Hyperliquid `xyz:SP500` 和 `xyz:XYZ100` 永续的价格与 30 天已实现波动率，构造对数正态基准，测了 30 天的"Kalshi 年度区间 vs 模型"价差序列（第 2.1 节）。
  2. 在同一时间点抓 Kalshi、Polymarket、Hyperliquid HIP-4 对 11-12 当天 S&P 收盘的二元报价，做跨所对比（第 2.3 节）。
  3. 对 FOMC，用同一时刻的 Kalshi 和 Polymarket 盘口算扣费后的可执行价差；FedWatch 只拿到 10 月底的二手读数（第 2.2 节）。

---

## 1. 场所与产品清单

数量单位说明：Kalshi 每张合约名义 1 美元，所以"张"约等于"美元名义"。Polymarket 的成交量和 OI 本来就是美元口径。

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Kalshi KXINX**（S&P 500 当日 4pm 区间） | 区间二元，每天 30 个 25 点宽的桶，两端是开放区间 | 中心化 | 活跃；每天挂当日和次日两个事件 | 11-02 到 11-11 共 8 个交易日，每个事件总成交中位数 15,616 张，均值 24,793 张（11-05 那天 10.1 万张）；开盘前次日事件 OI 只有几百张（实测 2026-11-12） | taker：0.07 × C × P × (1−P)，按"费用加成本"向上取整到 0.01 美分；**该系列不收 maker 费**（maker 乘数默认 0）；tick 1 美分 | CLOB。结算值是 Kalshi 自己记录的"4pm S&P 500 指数值"（合约条款 2026-09-29 版写明 Source Agency 是 Kalshi）。持仓问责线 2.5 万美元/会员 | REST、WS、FIX | 必须 KYC；国际用户可用，但 55 个国家和地区受限（含 CN、SG、TW、GB、CA、IN、FR、IT、AU 等，详见 01 号） | S1 S2 S3 S31 |
| **Kalshi KXINXU**（S&P 整点 above/below） | 阈值二元，美东 10:00 到 16:00 每小时一个事件，每个事件 70 到 90 个 5 点间隔的行权价 | 中心化 | 活跃 | 每小时事件成交中位数 19.1 万张（11-10、11-11 共 14 个事件）；16:00 那一档 37.7 万到 41.1 万张（实测） | 同 KXINX | CLOB；同一个 Kalshi 4pm 值 | 同上 | 同上 | S1 |
| **Kalshi KXINXDUD**（S&P 当日涨跌） | 单个二元：收盘是否高于前一日收盘 | 中心化 | 活跃 | 每天 6,301 到 30,233 张（11-02 到 11-11） | 同上 | 行权价等于前一日收盘。实测：前一日的 Kalshi 结算值与次日 DUD 行权价相差 0.04 到 0.19 点（见第 2.3 节） | 同上 | 同上 | S1 |
| **Kalshi KXINXY**（S&P 年末区间） | 年度区间二元，200 点宽的桶 | 中心化 | 2026 年事件活跃；2027 年事件刚挂出 | 2026 年事件累计成交 908 万张，OI 599 万张；24 小时成交 7.7 万张（2026-11-12）。全部桶的买价合计 0.89、卖价合计 1.18，不存在"盒子"套利 | taker 0.07；**有 maker 费**（0.0175 × P × (1−P)） | CLOB；以 12-31 美东 4pm 的 Kalshi 值结算 | 同上 | 同上 | S1 S3 |
| **Kalshi KXNASDAQ100 / 100U / 100Y** | 纳指 100 的日内区间、整点阈值、年末区间 | 中心化 | 活跃 | 日内区间每天中位数 1.1 万张；整点每个事件中位数 12.8 万张；年末事件累计 637 万张，OI 474 万张 | 年度系列有 maker 费，其余没有 | 同 S&P 系列 | 同上 | 同上 | S1 S3 |
| **Kalshi KXFEDDECISION / KXFED / KXRATECUTCOUNT** | FOMC 单次会议决定（5 档）、会后利率上沿高于 X、年内降息次数 | 中心化 | 活跃；挂到 2028-01 的会议 | 12 月会议事件累计 905 万张，OI 536 万张；9 月会议事件 1.03 亿张，10 月 2,238 万张。KXFED 12 月 115 万张。"2026 年降息次数"1,145 万张，OI 664 万张（实测） | 都有 maker 费；KXRATECUTCOUNT 的 tick 是 0.1 美分 | CLOB；以 FOMC 声明结算 | 同上 | 同上 | S1 S3 |
| **Kalshi CPI / 核心 CPI / 非农 / 失业率 / GDP** | 月度、季度数据阈值 | 中心化 | 活跃 | KXCPI 10 月事件 154 万张、9 月 160 万张；KXCPIYOY 11 月事件 96 万张；KXPAYROLLS 11 月事件 1.2 万张；KXU3 5.2 万张；KXGDP 17.6 万张 | 有 maker 费。**正在跑流动性奖励**：11-12 当天 KXCPIYOY 42 个、KXCPICOREYOY 31 个、KXCPICORE 22 个、KXCPI 20 个市场各有一个奖励周期，`period_reward` 都是 1,000,000（按 Kalshi 文档的分分单位折算约 100 美元/周/市场，单位是推断） | CLOB；以 BLS 或 BEA 首次发布值结算 | 同上；奖励接口 `/incentive_programs` | 奖励只给美国用户（01 号） | S1 S5 |
| **Kalshi KXWTI**（WTI 日内区间） | 区间二元 | 中心化 | 活跃 | 每天成交中位数 29.6 万张（11-02 到 11-10）；11-03 一个事件有 133 万张 | 不收 maker 费 | 以 ICE WTI 近月合约的**日结算价**结算，市场在美东 14:30 收盘，近月在到期前 2 个交易日换月 | 同上 | 同上 | S1 |
| **Kalshi 美债收益率、外汇** | KXUST10A 等国债日 / 周收益率，KXEURUSD、KXUSDJPY 等 | 中心化 | 部分活跃 | KXUST10A 每周事件约 1.7 万张；KXEURUSD 每天约 900 张；KXUSDJPY 当天只有 4 张 | 不收 maker 费 | CLOB | 同上 | 同上 | S1 |
| **Kalshi 休眠系列** | KXGOLD 日内黄金、KXINXW、KXINX15M、KXNDQ15M、KXINXZ、KXTNOTED/W、KXSOFRD、KXN225D、KXHSID、KXSHCOMPD、KXRUTD、KXGOLDVSSILVERD、KXINXVSNDQ100 等 | 中心化 | 2026-11-12 **没有挂单中的市场**；元数据大多停在 2026-10-15 到 10-28 | — | — | 系列定义还在，以后可能重新上架 | — | — | S1 |
| **Kalshi Perps**（US 500、Tech 100、Gold、Silver 等） | 永续 | 中心化 | 活跃 | 见 01 号 | 见 01 号 | 订单簿 | Perps API | **只对美国会员开放** | S4，01 号 |
| **Kalshi APY** | 现金和持仓利息 | 中心化 | 活跃 | 预测市场 3.50%（帮助页，"3 周多前更新"）。历史上：上线时 4.05%（Kalshi 博客，10-10 起，年份推断为 2024）；第三方提到过 3.25%（未注明日期）；没找到 3.75% 的来源。永续 3.50%；"7% 永续计划"（持有 BTC、ETH、HYPE、SOL、Gold、Silver、US 500 或 Tech 100 永续时，持仓部分拿 7%，总付到 700 万美元为止） | — | 每天美东 0 点按"现金加持仓市值"计息，按月支付；月均余额至少 250 美元 | — | **只限美国及属地的合格用户**；年利息超过 10 美元要提供 SSN | S4 |
| **Polymarket 金融类**（SPX 涨跌、个股涨跌、"X 日收盘高于 K"、"X 月最高/最低到多少"） | 二元 / 多结果 | Polygon，pUSD 作抵押 | 活跃；股票和商品的 Pyth 结算市场 2026-04-02 上线 | stocks 标签下 146 个未结算事件，24 小时成交合计 17.5 万美元，OI 合计 60.9 万美元；单个事件最大的是"NVDA 2026 年末市值"，24 小时 2.7 万美元。SPX 当日涨跌（11-12）24 小时 8,458 美元，OI 6,018 美元（实测） | `finance_prices_fees`：taker 费 = 0.04 × p × (1−p)，maker 0 费，并返还 taker 费的 25%；tick 0.01 或 0.001，最小下单 5 份 | SPX 涨跌：**官方 S&P 收盘价对比前一日官方收盘**，来源 WSJ。个股和 SPY：**Pyth 正常交易时段最后一分钟那根 1 分钟 K 线的 Close**，不是收盘集合竞价价 | CLOB REST/WS；合约可直接调用 | 详见 01 号：OFAC 地区封锁，US、GB、FR、SG、TW、AU 等只能平仓，名单里没有 CN | S6 S10 S11 |
| **Polymarket 商品类**（WTI、黄金、白银、天然气、汽油） | 同上 | 同上 | 活跃 | commodities 标签 26 个事件，24 小时成交 30.5 万美元；"11 月 WTI 最高/最低到多少"OI 132 万美元；"12 月底黄金到多少"OI 124 万美元 | 同上（0.04） | WTI：Pyth "CLL"，即 **ICE Futures Europe WTI** 活跃月，取最后一分钟 Close；黄金：Pyth XAU/USD 美东 4:59pm 那根 1 分钟 K 线 | 同上 | 同上 | S6 S11 |
| **Polymarket 联储与利率**（单次会议决定、年内降息次数、国债收益率"到多少"） | 多结果 | 同上 | 活跃 | fed-rates 标签 37 个事件，24 小时 164 万美元。12 月会议事件累计 2,667 万美元，OI 407 万美元，24 小时 126 万美元；"2026 年降息几次"累计 5,582 万美元，OI 197 万美元 | `economics_fees`：0.05；部分组合市场 0 费；maker 返佣 25% | 以 FOMC 声明结算（UMA 预言机流程见 01 号） | 同上 | 同上 | S6 |
| **Polymarket Holding Rewards**（持仓奖励） | 持仓利息 | Polygon | 活跃 | 年化 **3.25%**（帮助页 2026-06-01 版）；2025-09 上线时是 4.00% | — | 每小时随机抽样一次持仓市值，每天发放。市值 = 持有的 Yes 和 No 份数各乘最新中间价，帮助页的例子把两边加在一起算。合格名单是官方列出的 19 个长期事件（2028 大选、2026 中期选举、几位领导人"2027 前下台"、俄乌停火、5 个币的 2026 价格），**没有一个金融或宏观市场**。Gamma API 每个市场有 `holdingRewardsEnabled` 字段 | Gamma API | 同上 | S6 S7 S8 |
| **pUSD** | Polymarket 自有稳定币 | Polygon | 2026-04-28 起取代 USDC.e | 流通约 4.97 亿到 5 亿美元（二手） | — | 1:1 由 USDC 支持；**持有人不付息**，储备收益归 Polymarket（二手） | ERC-20 | — | S9 |
| **Cboe Predicts：XSPBW**（Mini-S&P 500 二元期权） | 证券类二元期权，OCC 清算 | 中心化（美国期权交易所） | 2026-06-23 上线（FAQ 原计划 06-15） | 未查到二元合约单独的成交量；XSP 期权整体 2026-10 日均 30.3 万张，10-30 单日最高 51.5 万张 | 交易所费和 IBKR 佣金都没查到 | 只有 0DTE 和 1DTE，每天挂一个新到期日；行权价是前一日 XSPBX 收盘的 80% 到 110%，间隔 1 个 XSP 点（等于 10 个 SPX 点）；到期付 100 美元或 0；结算值是**官方 S&P 500 收盘的 1/10，四舍五入到美分**；交易时间美中 8:30 到 15:15，到期日 15:00 停止交易；持仓上限 150 万张；**上线时没有 LMM 计划**；不支持 FLEX | 券商 API（IBKR TWS/Client Portal），细节未核实 | 目前只通过 IBKR，Schwab"未来几个月"；非美国客户能不能交易未核实 | S13 S14 S15 S16 |
| **IBKR ForecastEx / ForecastTrader** | CFTC 注册 DCM 的事件合约 | 中心化 | 活跃 | 2026-10 成交 1,440 万美元（DeFi Rate，见 01 号） | 零佣金；YES 加 NO 等于 1.01，相当于 1 美分费用内含在价格里 | 订单簿；有 CPI、联邦基金目标利率、"US 500"等合约（具体清单未查全） | IBKR API（事件合约是否开放给 API 未核实） | **对以下实体的 21 岁以上合格客户开放：IB LLC、IB Canada、IB Hong Kong、IB Ireland、IB Singapore**；美国大选合约只给美国居民；IB Ireland 下比利时禁止，西班牙、列支敦士登、斯洛文尼亚的零售客户禁止 | S17 S18 |
| **ForecastEx 激励息票** | 持仓利息 | — | 活跃 | **3.38% APY**（2026-11-12 官网）；不同页面和时间出现过 3.83%、3.14%、3.13% | ForecastEx 从清算所抵押品利息里扣 50bp | 按每日收盘持仓市值计，每天计提、每月支付 | — | 同上 | S17，01 号 |
| **IBKR Prediction Markets 聚合入口** | 在 IBKR 账户里同时交易 Kalshi、CME Group、ForecastEx 的事件合约 | 中心化 | 活跃 | — | 零佣金（以官网说明为准） | 券商路由 | IBKR | "产品可得性取决于 IBKR 实体和居住国"；Kalshi 和 CME 合约对非美国客户是否开放未核实 | S17 |
| **CME 事件合约 / FanDuel Predicts** | S&P、纳指、原油、天然气、经济数据的事件合约 | 中心化 | 2025-12 上线 | 2026 年二季度日均成交超过 400 万张（二手，数字有冲突） | 未查到 | CME 撮合，FCM 清算 | 通过 FCM | 仅美国 | S33，01 号 |
| **Robinhood / Rothera** | 券商入口加自营交易所 | 中心化 | 活跃 | 2026 年二季度 Robinhood 事件合约 136 亿张（二手） | 未查到 | 没挂的市场路由到 Kalshi 和 ForecastEx；未查到 Rothera 上有股指合约 | 无公开 API | 仅美国 | S34 |
| **trade.xyz（HIP-3）指数和商品永续** | 永续，可作对冲腿 | Hyperliquid（HyperCore） | 活跃 | 实测 2026-11-12 约 14:00 UTC：`xyz:SP500` OI 4.55 亿美元，24 小时成交 3.63 亿，最高 50 倍，资金费 −0.00034%/小时（约 −3% 年化）；`XYZ100` OI 2.12 亿；`GOLD` 2.95 亿；`SILVER` 1.89 亿；`CL` 1.52 亿；`BRENTOIL` 3.01 亿；`NATGAS` 3,234 万；`EUR` 3,036 万；`JPY` 3,410 万；`NVDA` 5.51 亿 | 标准模式 taker 0.090%、maker 0.030%；增长模式各降至少 90%（0.009% / 0.003%）；黄金不能用增长模式；SP500 是否在增长模式中没查到 | 现货开盘时段 oracle 直接用指数现货；盘外用"期货价按 EMA 贴现率折回现货"；外部数据都没有时用内部 EMA（τ=30 分钟，每次最多更新 9.5%）；资金费是 Hyperliquid 公式乘 0.5，基线约 5.5% 年化；mark 价是三个分量取中位数，每次更新限幅 ±50bp。SP500 由 S&P DJI 授权 | Hyperliquid API | 无 KYC；前端屏蔽美国等地区（见 04、05 号） | S27 S28 |
| **trade.xyz Events（`txyz`，HIP-4）** | 全额抵押的结果合约（日内涨跌、月末价格、IPO 等） | Hyperliquid | 活跃 | 链上实测：HIP-4 共 286 个 outcome，其中 txyz 16 个（GOLD、CL 月末价、SPCX、ANT 等），skew 66 个（含 9 个 SP500、9 个 XYZ100），out 188 个 | `deployerFeeScale = 0`，所以只付 Hyperliquid 的结果合约基础费：taker 0.070%、maker 0.040%，**在平仓或结算时收**；**没有 maker 返佣** | 日内涨跌用对应 xyz 永续"结算时点前 5 根 1 分钟 K 线、每根取 (H+L+C)/3、再取平均"的 5 分钟 TWAP；Yes 要求严格大于行权价 | HL API，可直接 split / merge | 同 Hyperliquid | S27 S28 |
| **Ondo Perps** | 个股、QQQ / US100、黄金、白银、原油永续 | 链下撮合 | 活跃 | DefiLlama OI 约 8,237 万到 8,256 万美元（见 04、05 号）；**没找到 S&P 500 指数永续** | maker 1.5bp、taker 3.5bp（DefiLlama 有一处写 2.5bp，冲突）；最高 20 倍 | 可用 USDC 或 Ondo 代币化股票作抵押 | 未核实 | 不对美国人和其他禁止地区开放；KYC 情况未查到 | S29 |
| **CME FedWatch、30 天联邦基金期货（ZQ）、SOFR 期货期权** | 参照基准 | — | — | 未拿到 11 月 FedWatch 读数；10 月底二手报道说 12 月加息概率 85% 到 94% | — | FedWatch 按"两种结果"的二叉树算；联邦基金期货期权 2008 年后已经不交易（FEDS 2026-010） | — | 个人要开期货账户 | S20 S30 |

补充两条背景：
- **市场状态**：从 Kalshi 和 Polymarket 的报价看，2026-11 的利率环境是"12 月大概率加息"。Kalshi 12 月会议"加息 25bp"0.85/0.86、"加息超过 25bp"0.10/0.11；KXFED"12 月会后上沿高于 4.00%"0.95/0.96。由此推断当前目标区间是 3.75% 到 4.00%；IBKR 现金利率 3.38%，按"基准减 50bp"推，基准约 3.88%，T-bill 大约在 3.8% 到 3.9%。**[推断]**
- **结算源变化**：Kalshi 的 INX 合约条款（2026-09-29 版）写"Source Agency 是 Kalshi"，每个指数市场的规则里都加了一句"交易所已修改指数类市场的 Source Agency 和 Underlying"。第三方镜像页显示，06-08 的 S&P 合约里就已经有这句话。2026-10-26 S&P DJI 的新闻稿说：Kalshi 成为 S&P DJI 指数事件合约的"首选预测市场平台"，"即将推出的 Kalshi 事件合约将以 S&P DJI 发布的官方指数值结算"，但没有给生效日期，也没说是哪些指数（S26）。所以**目前挂着的 INX 系列仍以 Kalshi 自记的 4pm 值结算**，以后新上的合约可能改回官方值。这会消除下文 2.3 节说的 0.04 到 0.19 点口径差。

---

### 1.1 盘口深度快照（2026-11-12）

| 合约 | 最优买 / 卖（张或美元） | 往下几档 |
|---|---|---|
| Kalshi KXINX 11-13 各区间桶（开盘前） | 几乎每个桶都是买 10 万张 / 卖 10 万张，价差 4 到 5 美分 | 推断是同一家专业做市商在统一报价 |
| Kalshi KXINXY 7,800 到 8,000（14:32 UTC，开盘后） | 买 0.26（84 张）/ 卖 0.28（42 张） | 买盘 0.25（879 张）、0.23（943 张）、0.22（848 张）、0.20（196 张）、0.19（300 张） |
| Kalshi KXINXY 7,200 到 7,400（同上） | 买 0.08（555 张）/ 卖 0.09（270 张） | 卖盘 0.10（1,805 张）、0.11（1,583 张）、0.12（1,893 张）、0.13（1,514 张） |
| Kalshi FEDDECISION 12 月"维持" | 买 0.04（304,379 张）/ 卖 0.05（93,997 张） | — |
| Kalshi FEDDECISION 12 月"加息超过 25bp" | 买 0.10（40,436 张）/ 卖 0.11（66,608 张） | — |
| Polymarket 12 月 FOMC 各档 | 每档"流动性"字段 27.7 万到 53.8 万美元 | — |
| Polymarket SPX 当日涨跌 | 流动性 713 到 1,147 美元，买卖价差 2 到 5 美分 | 开盘瞬间 SPY 系列卖价跳到 0.5 到 0.7（做市方撤单） |
| HIP-4 out "`xyz:SP500` 高于 7,616.2" | 买 0.0035（约 5,800 份）/ 卖 0.17 到 0.29（35 到 416 份） | 不可交易的宽价差 |

### 1.2 对冲腿能不能用

- **trade.xyz `xyz:SP500`、`XYZ100`、`GOLD`、`CL`、`BRENTOIL`**：可以用，是本板块最好的 24 小时对冲腿。OI 和成交都是上亿美元；SP500 最高 50 倍；美股开盘时 oracle 直接取现货指数，所以和 Kalshi INX、PM SPX、XSPBW 的基差只来自收盘价口径。休市时 oracle 用期货贴现价，期货也收盘时用内部 EMA，价格只能在发现区间内移动（05 号）。资金费基线约 5.5% 年化（Hyperliquid 公式乘 0.5），实测当前约 −3% 年化。周末持有对冲仓要承担周一开盘跳空和资金费的不确定。
- **Ondo Perps**：没有 S&P 500 指数永续，只有 QQQ / US100、个股、黄金、白银、原油；不对美国开放。可以作为纳指和商品的备用腿，费率比 trade.xyz 标准模式低（maker 1.5bp、taker 3.5bp，二手）。
- **Polymarket Perps**（见 01 号）：有股票、指数、商品和外汇永续，和 Polymarket 预测市场在同一个生态里，但不是同一个保证金账户。
- **IBKR 的 SPX、XSP、SPY 期权和 XSPBW**：理论上是最精确的对冲腿（结算值相同）。非美国客户一般能通过 IB LLC 或当地实体交易美股指数期权，**[假设]，未逐条核实**。中国大陆居民 2025-08 起开户要提供境外居住或工作证明（二手）。XSPBW 对非美国客户是否开放没有查到。
- **ForecastEx**：IB 香港、新加坡、爱尔兰、加拿大实体的合格客户可以交易（S17）。Kalshi 和 CME 的事件合约经 IBKR 聚合入口对非美国客户是否开放没有查到。
- **CME ZQ、SOFR 期货期权**：要有期货账户，颗粒度（ZQ 每 bp 41.67 美元）对 1 千到 5 万美元的账户偏粗；口径和 Kalshi 不同（2.11 节）。

---

## 2. 套利与类做市机会

评分（0 到 100）是对"非美国个人、资金 1 千到 5 万美元、会写代码"这个画像的综合吸引力。

### 2.1 Kalshi 年度 S&P / 纳指区间的分布形状偏差（目前只是模型差异，待期权核实）〔id: inxy-shape-1，评分 52〕

**机制**
- 腿一：在 Kalshi KXINXY 上卖出偏贵的上涨桶（买 NO），买入偏便宜的下跌桶。
- 腿二（理想情况）：用 IBKR 上 12-31 到期的 SPX 或 XSP 期权构造窄价差，复制每个桶的数字期权，锁定价差。退而求其次，可以只用 `xyz:SP500` 永续对冲组合的净 delta，承担分布形状的风险。
- 为什么会有价差：年度区间以散户为主，倾向于追涨、押整数关口（2026-05 有媒体报道"Kalshi 交易者认为 S&P 2026 年有过半概率到 8,000"）。专业做市商则受资金占用、2.5 万美元持仓问责线和 maker 费的限制。

**证据与数字**
- 实测：11-12 开盘前（S&P 永续 7,575 附近，距 12-31 还有 49 天）。

| 桶 | Kalshi 买 / 卖 | 对数正态 σ=15% | σ=18% | σ=22% |
|---|---|---|---|---|
| 7,000 到 7,200 | 0.04 / 0.05 | 0.106 | 0.108 | 0.104 |
| 7,200 到 7,400 | 0.08 / 0.09 | 0.160 | 0.143 | 0.124 |
| 7,400 到 7,600 | 0.13 / 0.14 | 0.189 | 0.159 | 0.131 |
| 7,600 到 7,800 | 0.16 / 0.17 | 0.177 | 0.150 | 0.124 |
| 7,800 到 8,000 | **0.26 / 0.28** | 0.134 | 0.122 | 0.107 |
| 8,000 到 8,200 | 0.12 / 0.13 | 0.083 | 0.086 | 0.084 |
| 7,800 以上合计 | 中间价约 0.465 | 0.288 | 0.317 | 0.343 |

- 30 天序列（10-14 到 11-12，每天收盘）。"卖出边际" = 买价 − 两个模型（30 天已实现波动率、固定 18%）里较高的那个 − taker 费；"买入边际" = 两个模型里较低的那个 − 卖价 − taker 费。两个口径都按吃单算，而且都选对自己不利的模型，比较保守：
  - 7,800 到 8,000：卖出边际中位数 **+4.2 美分**，30 天里有 20 天超过 2 美分，最大 +13.4 美分（11-12）。
  - 8,000 到 8,200：卖出边际中位数 +2.8 美分，17 天超过 2 美分。
  - 7,200 到 7,400：买入边际中位数 **+3.6 美分**，25 天超过 2 美分。
  - 7,000 到 7,200：买入边际中位数 +1.6 美分，12 天超过 2 美分。
  - 7,400 到 7,600：买入边际中位数 +1.5 美分，13 天超过 2 美分。
- 纳指年度："高于 33,000"（11-12 的 S&P 永续对应纳指约 28,035，需要 7 周涨 17.7%）报 0.09/0.10。按 18% 波动率算只值 0.6 美分，看起来贵了 9 美分。但 `xyz:XYZ100` 的 30 天已实现波动率是 35.4%，按它算值 9.4 美分，几乎正好。所以这一条**不成立**，它说明结论对波动率假设很敏感。
- 期权偏斜的方向有利于这个结论：真实的 SPX 风险中性分布是左偏的，在相同 ATM 波动率下，下跌桶的概率比对数正态更高、上涨桶更低。所以只要 ATM 隐含波动率不显著高于 22%，用期权核对时价差只会更大。这是推理，**没有实测**。
- 外部研究：Stevens 金融系统中心 2025-05 的项目页（现已 404）用 2022 到 2024 年数据，比较 SPX 期权隐含的终值分布和 Kalshi 年末 S&P 桶价格，构建多空组合，结论是"SPX 期权含有能识别二元合约错价的信息"。这一条只来自搜索摘要，原文没读到（S23）。
- Kalshi 整体 favorite-longshot bias（Bürgi、Deng、Whelan，S22）在 Financials 类目里同样显著：费前利润 = −1.431 + 0.032 × 价格（单位美分，N=27,123）。5 美分合约平均亏 1.27 美分，95 美分合约平均赚 1.61 美分。

- 容量（14:32 UTC 开盘后，订单簿实测）：7,800 到 8,000 这个桶的 YES 买盘，从 0.26 吃到 0.22 一共约 2,750 张，均价约 0.24。按模型公允价 0.11 到 0.12 算，毛边际约 12 美分 × 2,750 张，约 330 美元，占用约 2,100 美元资金（NO 均价约 0.76）。7,200 到 7,400 这个桶，从 0.09 买到 0.12 约 5,500 张，按模型 0.12 到 0.14 算，边际 0 到 5 美分。也就是说，单个桶一次只能吃几百到几千美元。

**资金与基础设施**
- 只用 Kalshi：几千美元就能做；持仓问责线 2.5 万美元/会员（INX 系列合约条款）。需要日内重新计算模型价和自动挂单。
- 加期权对冲：一个 10 点宽的 SPX 看涨价差到期最多付 1,000 美元，大致对冲 1,000 张 Kalshi 合约；XSP 1 点宽的价差付 100 美元，对冲 100 张。需要 IBKR 账户、期权权限和 OPRA 行情。
- 用 maker 单进出更好：KXINXY 的 maker 费只有 0.0175 × P × (1−P)，约为 taker 的四分之一。

**竞争**：年度桶 OI 很大（每个桶 25 万到 33 万张），买卖价差只有 1 到 2 美分，说明有专业做市；但价格形状的偏差持续了 30 天，说明做市商只是在跟着订单流报价，没有把形状拉回来。推测原因是资金占用要到 12-31、有持仓问责线、跨所期权对冲有成本。

**风险**
- 模型风险：没有期权数据，σ 和偏斜都是假设。
- 结算口径：Kalshi 用自己记录的 4pm 值，SPX 期权用官方收盘，两者实测差 0.04 到 0.19 点，只在收盘落在桶边界附近时有影响。
- 资金锁 49 天；Kalshi 对非美国用户不付 APY。
- 单个桶是二元结果，不对冲的话路径和尾部风险都很大。
- 中国大陆在 Kalshi 的受限名单里。

**补贴**：KXINXY 当前没有流动性奖励（11-12 的奖励接口里没有）。

**来源**：S1 S2 S3 S22 S23 S27；本文脚本实测。

---

### 2.2 FOMC 同一事件跨所：Kalshi vs Polymarket（以及 vs FedWatch）〔id: fomc-xvenue-2，评分 38〕

**机制**
- 同一场 12-09 FOMC，Kalshi `KXFEDDECISION-26DEC` 和 Polymarket "Fed decision in December" 的分档定义一致：Polymarket 按利率上沿变化，不是 25bp 整数倍时向上取整；Kalshi 按"维持 / 加 25 / 加超过 25 / 降 25 / 降超过 25"。在一边买 YES、另一边买 NO，就能锁定到期 1 美元。
- 跟 FedWatch 之间的差，多数是"问题不一样"：FedWatch 给的是"会后利率为 X 的边际概率"（要对路径积分，而且只假设两种结果），两家预测市场问的是"这一次会议改不改"。

**证据与数字**
- 实测（2026-11-12 约 13:55 UTC）：

| 档位 | Kalshi 买 / 卖（挂单量） | Polymarket 买 / 卖 |
|---|---|---|
| 加息超过 25bp | 0.10（40,436 张）/ 0.11 | 0.079 / 0.085 |
| 加息 25bp | 0.85 / 0.86 | 0.86 / 0.87 |
| 维持 | 0.04（304,379 张）/ 0.05 | 0.032 / 0.033 |
| 降 25bp | 0 / 0.01 | 0.003 / 0.004 |
| 降超过 25bp | 0 / 0.01 | 0.002 / 0.003 |

  - 组合 A：PM 买"50bp 以上加息"0.085，加 Kalshi 买"加息超过 25bp"的 NO（1 − 0.10 = 0.90），合计 0.985。费用：PM 0.05 × 0.085 × 0.915 = 0.39 美分，Kalshi 0.07 × 0.90 × 0.10 = 0.63 美分。**净 0.48 美分 / 1 美元，27 天，约 6.6% 年化**。
  - 组合 B：PM 买"不变"0.033，加 Kalshi 买"维持"的 NO 0.96，合计 0.993。扣费后净 0.27 美分，约 3.7% 年化。
- Dune 研究（2026-05，S21）：2026 年 1、3、4 月三次会议上，Kalshi 和 Polymarket 互相之间的价差**平均约 1 美分，而且方向来回切换**。两家都比 FedWatch 贵（"不变"一档离会议 3 个月时高 5 到 20 美分以上），最后 2 到 3 周收敛到 1 到 2 美分以内。原因是路径积分不同，不是错价。
- FEDS 2026-010（Diercks、Katz、Wright，2026-02，S20）：会议当天 Kalshi 分布的众数自 2022 年以来**每次都等于实际结果**，中位数和众数的 MAE 显著低于联邦基金期货（0.000 vs 0.010）；联邦基金期货只能假设两种结果；SOFR 期权因为 SOFR 比 EFFR 高约 6bp，隐含概率系统性偏向"不降息"；联邦基金期货期权 2008 年后就不再交易。文中提到 Kalshi 的做市商包括 Susquehanna，单个市场最大敞口可达 700 万美元。
- 对照：同一时刻 Kalshi 加息合计约 96%，PM 约 94.7%；10 月底 FedWatch 二手读数 85% 到 94%，差异在路径和口径之内。

**资金与基础设施**：两边各放一半资金；PM 用 pUSD，Kalshi 用美元（国际用户最低电汇 1,000 美元，或用加密货币入金）。需要两套 API 和对齐的仓位记账。

**竞争**：激烈。12 月会议两边合计 OI 超过 900 万美元，价差平均 1 美分左右，说明已经有人在两边做市和对冲。

**风险**
- 结算争议：PM 走 UMA，Kalshi 走规则审查，个别边缘情形（会议改期、会间紧急变动）规则不同。
- 资金锁定、跨所出入金延迟。
- Kalshi 不给非美国用户付利息，PM 的这个市场也不在持仓奖励名单里，所以资金的机会成本是国债利率约 3.9%。净收益 3.7% 到 6.6% 年化，比国债只多一点，甚至更少。

**补贴**：Polymarket 该市场"加息 25"和"50+"两档有 CLOB 奖励，每天分别 1,000 和 600 美元（CLOB 奖励接口的 `rate_per_day` 已确认，见 2.2B 节）。Kalshi FOMC 当前没有流动性奖励。

**来源**：S1 S6 S20 S21 S30

---

### 2.2B Polymarket FOMC 市场拿流动性奖励做市，用 Kalshi 对冲库存〔id: pm-fomc-lp-hedge-13，评分 54〕

**机制**
- Polymarket 12 月 FOMC 事件里，"加息 25bp"一档有 `rate_per_day = 1000`、"50bp 以上加息"一档有 600 的 CLOB 流动性奖励（CLOB 接口 `/rewards/markets/{condition_id}` 实测：起始日 2026-11-10，`rewards_max_spread` 3.5 美分，`rewards_min_size` 200 份，奖励资产是 Polygon 上的 USDC.e，`market_competitiveness` 86.9）。也就是说，这一个事件每天发 1,600 美元给挂单的人。
- 在 Polymarket 两档里双边挂单拿奖励；被成交后产生的方向敞口，到 Kalshi `KXFEDDECISION-26DEC` 的对应档位对冲。Kalshi 那边最优价上有 4 万到 30 万张挂单，足够承接个人规模的对冲，而且两边定义一致（见 2.2 节）。
- 这是 01 号 2.1 节"Polymarket 流动性奖励做市"在宏观类里的具体实例，多出来的是一个深度很好、定义一致的对冲场所。

**证据与数字**
- 奖励（实测）：1,000 加 600 美元/天，直到 12-09 会议，约 27 天，合计约 4.3 万美元，前提是奖励设置不变。
- 竞争：这两档在 Gamma 上显示的"流动性"分别是 51.9 万和 27.7 万美元。01 号的部分扫描里，日奖励达到 1,000 美元以上的市场只有 4 个，这个事件大概率是其中之一，所以属于热门、竞争激烈的奖励池。
- 分成估算（推断，没有实测）：评分公式 S = ((v − s)/v)² × 挂单量。如果一个 1 万美元的双边挂单能在合格挂单里占 1% 到 2% 的权重，每天大约能分到 16 到 32 美元，折成年化是 58% 到 117%。实际权重取决于挂单离中间价多近、在盘口上能存活多久，必须实测。
- 对冲成本：Kalshi 这一档的买卖价差 1 美分，taker 费 0.07 × P × (1−P)，在 0.86 附近约 0.84 美分/张。每对冲一次大约要付 1.3 到 1.8 美分的成本。

**资金与基础设施**：Polymarket 和 Kalshi 各 5 千到 2 万美元。需要 Polymarket WS 订单簿、post-only、HeartBeats 自动撤单；Kalshi REST/WS 对冲；按奖励评分规则调整挂单离中间价的距离。

**竞争**：高。12 月 FOMC 是宏观类最热门的市场，专业做市商（Jump 和 Polymarket 有流动性合作，见 S32）大概率在场。

**风险**
- 数据冲击：12-04 非农、12-09 FOMC 当天被单边吃单；最好在事件前收缩报价或撤单。
- 奖励参数可能随时调整；11-23 起 Polymarket V2 迁移，01 号说奖励计分可能出问题。
- 结算口径：两边都看 FOMC 声明，风险低；但两家的结算争议流程不同。
- Kalshi 封锁中国大陆；Polymarket 对 US、GB、SG、TW、AU 等只允许平仓。
- 两边资金都不计息（非美国用户），资金的机会成本约 3.9%。

**补贴**：有，就是流动性奖励本身，加上 Polymarket economics 类 25% 的 maker 返佣。

**来源**：S6；Polymarket CLOB 奖励接口实测（https://clob.polymarket.com/rewards/markets/0x8a4196617dcb703e49d9bb36d3847bf6a75fd364dbd19f8d408ac944bf1a03d8 ）；S1；01 号 2.1 节

---

### 2.3 同一天 S&P 收盘的二元合约群：Kalshi INX / INXU / DUD、Polymarket SPX / SPY、XSPBW、HIP-4〔id: spx-daily-cluster-3，评分 40〕

**机制**
- 同一天"S&P 收盘高于 K"在至少 5 个地方有报价：Kalshi KXINXU（16:00 档）、Kalshi KXINXDUD（K = 前一日收盘）、Polymarket SPX 涨跌（官方收盘对比前一日官方收盘）、Polymarket "SPY 收盘高于 K"（Pyth 最后一分钟 K 线）、Cboe XSPBW 0DTE（官方收盘 / 10），以及 Hyperliquid HIP-4 的 skew 和 out 部署方（结算用 `xyz:SP500` 的 mark 或成交价时间平均）。
- 价差来源有四个：(1) 场所割裂、参与者不同；(2) 结算口径不同（官方收盘、Kalshi 自记 4pm 值、Pyth 最后一分钟 Close、永续 TWAP）；(3) 行权价网格不同（Kalshi 5 点或 25 点，XSPBW 10 个 SPX 点，PM SPY 5 美元约等于 50 个 SPX 点）；(4) 交易时段不同（XSPBW 只在 RTH，HIP-4 和 PM 24 小时）。

**证据与数字**
- 结算口径的实测差：Kalshi 每天记录的 4pm 值与次日 DUD 行权价（推断为官方收盘）之间的差：11-05 的 7,353.73 对 7,353.80；11-06 的 7,376.86 对 7,376.92；11-09 的 7,549.94 对 7,549.83；11-10 的 7,520.93 对 7,521.12；11-11 的 7,619.38 对 7,619.34。**差额 0.04 到 0.19 点**。DUD 行权价等于官方收盘这一点是推断，**[推断]**。
- 快照结果见下方"快照记录"。
- HIP-4 那个 S&P 二元（out 部署方，"`xyz:SP500` mark 在 21:00 UTC 高于 7,616.2"）的中间价是 0.095，看起来比 Kalshi DUD（高于 7,619.34，0.13/0.18）低了约 6 个百分点。但它的盘口是 0.0035 / 0.17 到 0.19，最优卖价只有 35 份，**价差完全不可执行**，中间价没有意义。

**快照记录**（2026-11-12 14:15 到 15:02 UTC，美股 14:30 开盘；每 5 分钟一次，共 10 次，其中 2 次接口返回空，有效 8 次）：

| 时间 UTC | `xyz:SP500` | Kalshi DUD（>7,619.34）买 / 卖 | PM SPX 上涨 买 / 卖 | Kalshi INXU >7,615 买 / 卖（卖量） | INXU >7,620 买 / 卖（卖量） | HIP-4 >7,616.2 买 / 卖 |
|---|---|---|---|---|---|---|
| 14:15 | 7,564 | 0.13 / 0.18 | 0.14 / 0.17 | 0.16 / 0.21（10 万） | 0.13 / 0.18（10 万） | 0.003 / 0.19 |
| 14:20 | 7,563 | 0.13 / 0.18 | 0.13 / 0.18 | 0.17 / 0.22 | 0.14 / 0.19 | 0.004 / 0.17 |
| 14:31 | 7,563 | 0.11 / 0.16 | 0.11 / 0.13 | 0.17 / 0.22 | 0.14 / 0.19 | 0.004 / 0.29 |
| 14:36 | 7,584 | 0.18 / 0.25 | 0.16 / 0.18 | 0.23 / 0.26（127） | 0.19 / 0.20（1,000） | 0.004 / 0.65 |
| 14:41 | 7,592 | 0.30 / 0.34 | 0.27 / 0.30 | 0.34 / 0.36（148） | 0.30 / 0.32（139） | 0.004 / 0.43 |
| 14:52 | 7,604 | 0.35 / 0.40 | 0.32 / 0.35 | 0.45 / 0.47（172） | 0.40 / 0.42（216） | 0.003 / 0.41 |
| 14:57 | 7,591 | 0.30 / 0.50 | **0.39** / 0.43 | 0.35 / 0.38（149） | 0.31 / **0.33**（142） | 0.004 / 0.35 |
| 15:02 | 7,585 | 0.22 / 0.33 | **0.32** / 0.34 | 0.28 / 0.31（136） | 0.25 / **0.27**（133） | 0.090 / 0.29 |

结论分三类：
- **能吃单的**：PM"SPX 上涨"对 Kalshi INXU >7,620，在 14:57 和 15:02 两次出现交叉。具体做法是在 PM 卖出"上涨"（等于买"下跌"，价格为 1 减 PM 买价），同时在 Kalshi 买 INXU >7,620 的 YES。14:57 成本 0.61 + 0.33 = 0.94，15:02 成本 0.68 + 0.27 = 0.95。只有收盘落在 7,619.34 到 7,620 之间（0.66 点宽）时两腿都输，按日波动约 80 点估算概率约 0.3%。扣掉两边 taker 费（PM 约 0.9 美分，Kalshi 约 1.4 到 1.6 美分），**净约 2.4 到 3.2 美分 / 对**。但 Kalshi 一侧最优价只有 130 到 140 张，一次只能赚几美元。
- **只能挂单的**：Kalshi DUD 对 PM"上涨"在 8 次快照里从未交叉，最好的两次（14:36、14:41）恰好是 PM 卖价等于 Kalshi 买价，毛利 0，扣费为负。开盘前 14:31 那次，PM 卖价 0.13 加 Kalshi INXU >7,620 的 NO 0.86，合计 0.99，扣费后约等于 0。这些价差只有挂单方能赚到。
- **Kalshi 内部**：INXU（>7,575、7,600、7,625）和"同一时点 INX 区间桶加总"在 8 次快照里没有出现无模型套利（INXU 的买卖价一直落在区间桶合计的宽范围内）。
- **HIP-4 不可交易**：最优卖价只有 35 到 416 份，买卖价差 15 到 60 美分。
- 开盘前，Kalshi INXU 每个行权价都有 10 万张的大单；开盘后，大单只在部分价位还在，最优价普遍只剩 130 到 220 张。可以推断大做市商在开盘后把报价撤到了次优价位。

**资金与基础设施**：Kalshi、PM、Hyperliquid 三个账户。对时要精确到秒；要实时算 SPX 与 SPY 的比例（SPY 约等于 SPX/10 减去累计股息，没有核实具体比例）。XSPBW 只有 IBKR 才能做。

**竞争**：Kalshi INX 系列有人在每个桶上挂 10 万张、价差 4 到 5 美分的报价（11-13 事件开盘前实测），推断是专业做市商；PM 金融市场流动性很薄（SPX 涨跌只有约 1,100 美元挂单）。

**风险**
- 结算口径不一致：收盘落在行权价 ±0.2 点以内时，Kalshi 和官方收盘可能判出不同结果；SPY 的 Pyth"最后一分钟 Close"可能和收盘集合竞价价不同；HIP-4 用永续 mark 或 TWAP，可能被尾盘几笔成交带动。
- 腿风险：PM 和 HIP-4 盘口薄，滑点大。
- 时段：XSPBW 美中 15:00 停止交易，Kalshi 16:00 收盘；PM 和 HIP-4 一直开着。

**补贴**：PM SPX 涨跌市场有 CLOB 奖励，`rewardsDailyRate` = 1（推断为每天 1 美元，可以忽略）；PM 金融类 maker 返还 taker 费的 25%；HIP-4 没有 maker 返佣。

**来源**：S1 S6 S14 S27 S28

---

### 2.4 Kalshi 整点 S&P / 纳指（INXU / NASDAQ100U）做市，用 trade.xyz 永续对冲 delta〔id: inxu-mm-perp-4，评分 46〕

**机制**
- KXINXU 每小时一个事件、70 到 90 个行权价；成交集中在 16:00 档（约 38 万到 41 万张）。INX 系列**不收 maker 费**，只有 taker 付 0.07 × P × (1−P)。
- 在多个行权价上同时挂双边，库存的净 delta 用 `xyz:SP500`（50 倍、OI 4.55 亿、增长模式时 maker 0.003%）或 `xyz:XYZ100` 实时对冲。两条腿都按美股现货定价（xyz 在现货时段 oracle 直接取指数）。
- 这就是 06 号"二元做市加永续对冲"思路在股指上的版本。股指成交比 HIP-4 的 BTC 二元大一个数量级，对冲腿也更深。

**证据与数字**
- 成交：KXINXU 每个整点事件中位数 19.1 万张，KXNASDAQ100U 12.8 万张（11-10、11-11 实测）。
- Kalshi maker 的平均收益为正（09 号引用的 Kalshi 数据：maker 平均 +1.12%，taker −1.12%）；Financials 类目也有 favorite-longshot bias（2.1 节）。
- 没找到任何针对 INXU 做市的公开盈利数据。

**资金与基础设施**：5 千到 5 万美元；AWS 东京到 Kalshi（美东）往返大约 150 到 170 毫秒（估算，没有实测），到 Hyperliquid 节点约 100 到 200 毫秒（估算）。整点合约在最后几分钟 gamma 极高，需要在临近整点时撤单或缩小报价。

**竞争**：中到高。FEDS 论文和多家报道都说 Susquehanna 是 Kalshi 的主要做市商之一（S20 S32）。实测 11-13 的 INX 区间上有统一的 10 万张大单报价。

**风险**
- 临近到期的 gamma 与跳空；数据发布（CPI、FOMC）时被知情交易者打穿。
- 永续资金费：当前约 −3% 年化，基线 +5.5%。
- Kalshi 和 Hyperliquid 两个账户分别管理保证金，Hyperliquid 侧有被强平的风险。
- 非美国用户拿不到 LIP，INX 当前也没有 LIP。

**补贴**：无。

**来源**：S1 S3 S20 S27 S28，09 号

---

### 2.5 Polymarket 金融长尾做市（个股涨跌、收盘高于 K、商品），用 xyz 永续对冲〔id: pm-fin-longtail-5，评分 52〕

**机制**
- Polymarket 有一长串以 Pyth 结算的个股、ETF、商品日内和周内合约（NVDA、AAPL、TSLA、META、MSFT、GOOGL、AMZN、MU、ABNB、SPY、黄金、白银、WTI、天然气、汽油……）。每个合约的流动性都只有几百到几千美元，买卖价差常在 3 到 5 美分以上，比如 SPY 收盘高于 760 是 0.12/0.17。
- 标的大多在 trade.xyz 上有同名 24 小时永续（NVDA OI 5.5 亿、TSLA 4,240 万、GOLD、SILVER、CL 等），可以用来对冲 delta。
- 对非美国、无 KYC 的个人来说，这是本板块门槛最低的做市入口。

**证据与数字**
- 规模（实测 11-12）：stocks 标签 146 个事件，24 小时合计 17.5 万美元；commodities 标签 24 小时 30.5 万美元。
- 费用：taker 0.04 × p × (1−p)；maker 0 费，并返还 taker 费的 25%。
- **流动性奖励扫描**（11-12，economy、stocks、fed-rates、commodities 四个标签共 379 个未结算事件）：日奖励不低于 20 美元的市场有 76 个，合计每天 **6,105 美元**。除去 FOMC 的 1,600 美元（2.2B 节），最值得注意的是"NVDA 2026 年末市值"：三个桶分别每天 576、242、152 美元，合计 970 美元/天，可是 Gamma 显示的流动性只有 1.55 万、0.82 万、0.91 万美元，`rewards_max_spread` 4.5 美分，最小 20 份。奖励和挂单量的比例远高于 01 号扫描到的一般水平，而且 NVDA 的 delta 可以用 `xyz:NVDA` 永续（OI 5.51 亿美元）对冲。其余的有："2026 年还会再加息吗"150 美元/天（流动性 14 万美元，可以在 Kalshi 12 月 FOMC 上对冲）；1 月 FOMC 两档合计约 200 美元/天；俄罗斯、韩国、以色列、智利央行决议，各国 GDP 和通胀，每个 50 到 136 美元/天，流动性只有 1 千到 3 千美元，但大多找不到对冲腿；"11 月汽油价格到多少"三档各 100 美元/天。
- 没找到任何公开的做市盈利数据。

**资金与基础设施**：1 千到 1 万美元就够；Polymarket CLOB API 加 Hyperliquid API；要精确理解每类合约的结算定义（Pyth 1 分钟 K 线，最后一分钟 Close；黄金是美东 4:59pm 那根）。

**竞争**：低（成交太小，大做市商不值得来），但也说明能赚的总量很小。

**风险**
- 结算源是 Pyth 的 1 分钟 K 线，而对冲腿是 xyz 永续或现货收盘，存在基差。
- 个股盘前盘后可以大幅跳空（11-12 开盘前 NVDA"上涨"只报 0.003/0.029）。
- "NVDA 年末市值"按市值结算，要用股本把市值换成股价，股本会因回购变化；桶是数字期权，永续只能对冲 delta，对冲不了临近桶边界时的 gamma；11-17 有 NVDA 财报（Polymarket 财报市场显示的日期）。
- 盘口薄，被知情订单流打穿。

**补贴**：maker 返还 taker 费的 25%；CLOB 流动性奖励分布很不均，大多数日内个股和商品合约每天只有 1 美元左右，少数年末或月度市场很高（NVDA 年末市值合计 970 美元/天）。

**来源**：S6 S11 S27 S28

---

### 2.6 Kalshi WTI 日内区间 vs `xyz:CL` 永续和 Polymarket WTI〔id: wti-xvenue-6，评分 40〕

**机制**
- KXWTI 每天成交中位数约 30 万张，以 ICE WTI 近月的**日结算价**结算（市场在美东 14:30 收盘）。`xyz:CL` 永续 OI 1.52 亿、24 小时成交 1.41 亿，可以 24 小时对冲。Polymarket "WTI 收盘高于 K"用 Pyth CLL（ICE WTI 活跃月）的"最后一分钟 Close"。
- 可以在 Kalshi 做区间做市并用永续对冲；也可以做 Kalshi 与 PM 之间的价差。

**证据与数字**：只有规模数据，没有价差实测。KXWTI 11-03 一个事件就成交 133 万张。

**资金与基础设施**：同 2.4 节。

**竞争**：未知。

**风险**
- 三家结算点不同：结算价窗口（14:28 到 14:30）、Pyth 最后一分钟、永续 mark。
- 两家对"近月"的换月规则不同：Kalshi 在到期前 2 个交易日换月，PM 在倒数第 3 个交易日开盘时换月。
- 原油周末和突发地缘事件会跳空（05 号记录过 `xyz:CL` 周末被发现区间限住的情况）。

**补贴**：无。

**来源**：S1 S6 S27，05 号

---

### 2.7 近乎确定的合约当零息债：期限收益 vs T-bill〔id: near-certain-zcb-7，评分 42〕

**机制**：买入价格在 0.95 到 0.995 的"几乎确定"一边，持有到结算。隐含年化 = (1 − p − 费) ÷ (p + 费) × 365 ÷ 天数。

**证据与数字**（实测 11-12，按 taker 价）

| 合约 | 方向与价格 | 剩余天数 | 隐含年化 | 可成交量 |
|---|---|---|---|---|
| Kalshi 2026 年"降息 0 次" | YES 0.982 | 49 | 约 12.7% | 83 张（卖价挂单很少） |
| Polymarket 2026 年"降息 0 次" | YES 0.987 | 49 | 约 9.3% | 流动性 16.3 万美元 |
| Kalshi 11 月 CPI 同比"高于 4.0%" | NO 0.98 | 28 | 约 24.7% | 44,801 张 |
| Kalshi 11 月失业率"高于 4.8%" | NO 0.99 | 22 | 约 15.6% | 200 张 |
| Polymarket 某长期政治事件市场（在持仓奖励名单里） | NO 约 0.982 | 49 | 约 13%，另加 3.25% 持仓奖励 | 流动性约 29.7 万美元 |
| 对照：T-bill | — | — | 约 3.8% 到 3.9% **[推断]** | — |

- 年化看起来是国债的 3 到 6 倍，但这个溢价就是"坏结果"的概率。拿"降息 0 次"来说，0.982 的价格隐含 7 周内有 1.8% 的概率会降息；过去 30 年会间紧急降息集中在 2001、2008、2020 年，月度频率大约 1% 到 2%。所以这个价格**不一定偏离公允价**。
- 支持做多高价合约的实证：Bürgi、Deng、Whelan 的数据（S22）里，Financials 类目 95 美分合约的费前平均利润是 +1.61 美分（约 +1.7%），taker 费约 0.33 美分；Economics 类目斜率 0.034。这是平均值，不是无风险收益。
- 能不能当零息债做期限或利差套利：只能算"带尾部风险的短期票据"。它没有对冲腿，不能和 T-bill 做无风险利差；能对冲的只有那些在别处也有报价的结果（例如降息次数可以用 SOFR 期货对冲方向，但口径不一样）。

**资金与基础设施**：任意；按事件分散。

**竞争**：中。挂在 0.98 到 0.99 的卖单量通常不大。

**风险**：尾部事件；结算争议（PM 走 UMA）；资金锁定；Kalshi 不给非美国用户付利息。

**补贴**：只有 Polymarket 持仓奖励名单里的事件能叠加 3.25%。

**来源**：S1 S6 S7 S22

---

### 2.8 Polymarket 持仓奖励：拿 Yes 和 No 一对锁定 1 美元赚 3.25%〔id: pm-holding-pair-8，评分 30〕

**机制**：在合格市场里用 CTF split 把 1 pUSD 拆成 1 Yes 加 1 No（不收交易费，只付 Polygon gas）。按帮助页的例子，持仓市值把 Yes 和 No 两边按中间价加总，所以这一对的市值约等于 1 美元，能按 3.25% 年化拿奖励，同时没有价格风险。

**证据与数字**
- 帮助页（2026-06-01 版，S7）：3.25%，"可变，由 Polymarket 自行决定"；每小时随机抽样，每天发放；由 Polymarket Treasury 出资；"随时可能对奖励总额设上限"；"今年晚些时候推出新的奖励与预言机结算系统"。2025-09 上线时是 4.00%（S8）。
- 两边都计入只是根据例子推断，帮助页没有写明这是规则，也没写防刷条款。
- 对比：pUSD 本身不付息（S9），T-bill 约 3.8% 到 3.9%，ForecastEx 3.38%，Kalshi 3.50%（只给美国用户）。所以对一个能自由选择资金去处的人来说，3.25% **低于**无风险利率。只有资金本来就要放在 Polymarket 上时（例如给这些长期市场做市的库存）才有意义。
- 金融和宏观市场**都不在**合格名单里，所以对本板块的直接帮助为 0。

**资金与基础设施**：任意；需要监控 Gamma 的 `holdingRewardsEnabled` 字段和名单变化。

**竞争**：不适用（按比例拿）。

**风险**：Polymarket 可单方面改费率、设上限，或者认定这种对冲持仓"滥用"而不发奖励；11-23 起 V2 合约迁移；pUSD 的托管和合约风险。

**补贴**：这一条本身就是补贴。

**来源**：S7 S8 S9

---

### 2.9 ForecastEx 激励息票加跨所对比（经 IBKR 非美国实体）〔id: forecastex-coupon-9，评分 30〕

**机制**：ForecastEx 按持仓的收盘市值付 3.38% APY，并对 IB 香港、新加坡、爱尔兰、加拿大的合格客户开放。持有与 Kalshi 或 Polymarket 同一事件的相反头寸，在锁定跨所价差的同时，ForecastEx 这一腿还能拿息票。

**证据与数字**：息票 3.38%（S17）；YES 加 NO 等于 1.01（含 1 美分费，01 号）；10 月全所成交 1,440 万美元，流动性远低于 Kalshi。

**资金与基础设施**：IBKR 账户。中国大陆居民自 2025-08 起开户要提供境外居住证明（界面新闻，二手，S19）。

**竞争**：低，但成交太薄。

**风险**：1.01 的价格结构让每对的成本多 1 美分；在同一事件里同时持有 YES 和 NO 会不会被自动轧差，**没有核实**；联储、CPI 合约的具体定义要逐个核对。

**补贴**：息票本身。

**来源**：S17 S18 S19，01 号

---

### 2.10 XSPBW 二元 vs XSP / SPX 窄垂直价差（同一家 OCC、同一个结算值）〔id: xspbw-vertical-10，评分 36〕

**机制**：XSPBW 的结算值是官方 SPX 收盘的 1/10（四舍五入到美分），和 PM-settled 的 XSP、SPXW 期权是同一个结算值。一个数字看涨期权约等于 (C(K−h) − C(K+h)) ÷ 2h。二元报价和窄价差之间偏离就可以套利；两条腿在同一个 IBKR 账户、同一家 OCC，没有跨所资金和结算风险。

**证据与数字**：没有任何成交量或价差数据（S14 S16）。**上线时没有 LMM 计划**，这通常意味着报价稀疏、价差宽。Cboe 说之后会用"Quoted Spread Book"推出 XSP 垂直价差，可能会压缩这个机会。

**资金与基础设施**：IBKR 期权权限、OPRA 行情；1 张 XSPBW 付 100 美元，几千美元就能做。

**竞争**：未知；SPX 期权做市商可能顺手报价。

**风险**：XSP 期权的买卖价差和交易所费可能吃光差价；钉在行权价附近的风险；非美国客户能否交易 XSPBW **未核实**。

**补贴**：无。

**来源**：S13 S14 S16

---

### 2.11 Kalshi 宏观合约 vs FedWatch / ZQ / SOFR 期权：多数是模型差异〔id: kalshi-vs-futures-11，评分 18〕

**机制**：用 30 天联邦基金期货（ZQ）或 SOFR 期货期权，对冲 Kalshi 的 FOMC 或"年末利率"头寸。

**证据**
- FEDS 2026-010 和 Dune 都说明，大部分差异来自口径：期货只给均值，FedWatch 按两种结果算；SOFR 与 EFFR 之间约 6bp 的价差会让 SOFR 期权的隐含概率系统性偏向"不降息"；联邦基金期货期权 2008 年后已不交易（S20 S21）。
- Kalshi 自己的研究：10 月中旬 CPI 冲击那几天，期货隐含概率约三分之一，Kalshi 最高约 24%，Kalshi 也承认无法区分这是观点不同还是对冲需求（S35）。
- ZQ 一张合约每 1bp 价值 41.67 美元，25bp 约 1,042 美元，对 1 千到 5 万美元的账户来说颗粒度偏粗，但不是做不了。

**判断**：属于"只是模型差异"，不是可执行的套利；只有在冲击日价差超过 10 个百分点时值得看一眼。

**来源**：S20 S21 S35

---

### 2.12 Kalshi CPI 系列流动性奖励（只给美国用户）〔id: kalshi-cpi-lip-12，评分 14〕

**机制**：11-12 当天，Kalshi 对约 115 个 CPI 相关市场（KXCPI、KXCPIYOY、KXCPICORE、KXCPICOREYOY）各开了一周的流动性奖励，`period_reward` = 1,000,000，按分分单位约 100 美元/市场/周（单位是推断），合计约 1.15 万美元/周；`discount_factor_bps` 是 5000。

**限制**：01 号已核实非美国用户不能领 LIP。对本文画像价值很低；对美国人是这个板块最明确的补贴。

**来源**：S5，01 号

---

### 2.13 其他记录（不单列评分）

- **周末缺口**：trade.xyz 指数和商品永续在周末继续交易，周一 Kalshi INX、INXU 和 PM 合约开盘时，价格会被拉回现货。04、05 号已有实测（Blockworks 研究 199 个"品种-周末"，78.4% 的情况下 xyz 周末最后价更接近周一开盘价），本文不重复。
- **Polymarket "最大公司"系列**（12 月底最大公司，累计 1,045 万美元）：可以用 xyz 上的 NVDA、MSFT、AAPL 等永续构造相对市值对冲，但市值要按股本换算，股本口径的风险大，没有展开。
- **Kalshi APY 和永续 7% 计划**：美国人可以把 Kalshi 当"3.5% 的现金账户加事件头寸"；7% 计划要持有指定永续的仓位，总付到 700 万美元为止，单个用户第一个月上限 1,000 万美元，之后每月翻倍。对非美国个人不可用。

### 不属于套利，已排除

- 为了拿 Polymarket 或 Kalshi 的流动性奖励、持仓奖励而对敲刷量：属于刷量，不是套利。
- 在 HIP-4 或 Polymarket 结算窗口（5 分钟 TWAP、Pyth 最后一分钟）里故意推动永续 mark 或现货成交来改变结算结果：属于操纵结算价，已排除，不写方法。
- 利用数据源机构（BLS、S&P DJI、Kalshi 自己）的内部信息：Kalshi 规则明确禁止，属于内幕交易，已排除。

---

## 3. 已失效的机会

| 机会或事实 | 何时 | 为何 | 来源 |
|---|---|---|---|
| Polymarket 持仓奖励 4% | 2025-09 上线，至迟 2026-06-01 改为 3.25% | 官方下调；现在低于国债利率 | S7 S8 |
| Kalshi 的日内黄金（KXGOLD）、旧版 WTI、INX 周度和 15 分钟、纳指 15 分钟、国际股指日内、10 年期国债日 / 周、SOFR 日度等系列 | 2026-11-12 没有挂单中的市场；元数据大多停在 10-15 到 10-28 | 已下架或暂停（原因未查到）；以后可能重新上架 | S1 |
| `xyz:DXY`、`xyz:VIX` 永续 | 2026-11-12 Hyperliquid API 标记 `isDelisted` | 已下架，不能作为美元或波动率的对冲腿 | S27 |
| HIP-3 多部署方之间的价差（Felix 等） | 2026-06 起 | Felix、Ventuals 等关停（见 05 号） | 05 号 |
| 联邦基金期货期权作为对冲腿 | 2008 年后 | 不再交易（FEDS 2026-010） | S20 |
| "预测市场比 FedWatch 高 20 美分"（2025-11 到 12 月对 2026 年 4 月会议） | 2026-04-28 收敛到 1 美分以内 | 口径差异（路径积分），不是错价（Dune） | S21 |
| HIP-4 S&P 二元按中间价看出的约 6 个百分点价差 | 2026-11-12 实测 | 盘口 0.0035 / 0.17，不可执行 | S27 |
| Kalshi 纳指年度"高于 33,000"看似贵 9 美分 | 2026-11-12 本文自查 | 按 30 天已实现波动率 35% 算，价格基本公允 | 本文脚本 |
| Kalshi INX 系列按官方 S&P 收盘结算 | 合约条款 2026-09-29 版起 | Source Agency 改为 Kalshi 自己记录的 4pm 值；与官方收盘差 0.04 到 0.19 点（推断） | S2 |

---

## 4. 未能核实的内容

1. **SPX/XSP 0DTE、周期权、SPY 期权、CME 期货期权的隐含概率**：Cboe 延迟报价接口被 Cloudflare 拦截，无法访问；CME FedWatch 和 Yahoo 需要 JS 或有反爬。所以原计划的"一周以上、按可吃单 / 只能挂单 / 只是模型差异分开的价差分布"，**期权一侧完全没有测**。2.1 节的 30 天序列只是对数正态模型的结果。
2. 2026-11 当月的 CME FedWatch 和 ZQ 读数（只有 10 月底的二手 85% 到 94%）。
3. XSPBW 的成交量、盘口深度、IBKR 佣金和交易所费，以及非美国 IBKR 客户能不能交易。
4. ForecastEx 金融合约的完整清单（是否有 S&P、黄金、原油、外汇合约）、各合约成交量；同一事件 YES 和 NO 会不会自动轧差；息票对各个 IBKR 实体是否一致。
5. Kalshi INX 结算值的具体采集方法（哪个数据源、哪一秒），以及 DUD 行权价是否就是官方收盘（本文是推断）。
6. Polymarket 持仓奖励的防刷条款、名单怎么确定、Yes 加 No 对冲仓位是否明确计入（只有例子暗示）。
7. Bloomberg 2026-03-09 文章正文（付费墙），包括其中的成交量和做市商细节。
8. Stevens FSC 项目的结果数字（页面已 404，存档站拒绝访问）。
9. Kalshi `period_reward` 的单位（按分分推断为 100 美元）。
10. Kalshi 国际用户能交易哪些具体金融系列（推断与美国用户同一订单簿；中国大陆受限）。
11. Ondo Perps 的官方费率、地区名单、KYC 要求；trade.xyz SP500 是否在增长模式。
12. CME 事件合约、Kalshi 合约经 IBKR 聚合入口对非美国客户是否开放。
13. Robinhood 或 Rothera 有没有股指或商品事件合约。
14. 在 Kalshi INX 系列上挂 10 万张大单的做市方是谁（推断是 Susquehanna 一类专业机构）。
15. AWS 东京到 Kalshi、Polymarket、Hyperliquid 的实际延迟（本文只是估算）。

### 4.1 自我攻击记录（对抗审查）

- **"Kalshi 上涨桶偏贵"会不会只是波动率选错了？** 用 15%、18%、22% 和 30 天已实现波动率（9.6% 到 22.8%）四种口径都试过：7,800 到 8,000 这个桶在每种口径下都比模型贵 10 美分以上（11-12）；30 天序列里"取对 Kalshi 最有利的模型"后仍有 20 天边际超过 2 美分。**撑住了**，但仍然只是相对对数正态的结论。
- **同样的方法用在纳指上就翻车了**："高于 33,000"按 18% 波动率看贵 9 美分，换成 35% 的已实现波动率后几乎公允。**没撑住，已改**：这一条从机会里删掉，写进第 3 节。这也说明 2.1 节的结论对波动率高度敏感，必须用期权链核实。
- **偏斜会不会反过来推翻结论？** SPX 风险中性分布左偏，会让上涨桶更便宜、下跌桶更贵，方向和本文的发现一致。唯一的反例是 ATM 隐含波动率大幅高于 22%，这一点没有数据验证，**未决**。
- **HIP-4 的 S&P 二元比 Kalshi 低约 6 个百分点，是不是套利？** 看了盘口：0.0035 / 0.17，最优卖价只有 35 份。**不是**，已写进第 3 节。
- **FOMC 跨所 0.48 美分 / 1 美元是不是值得做？** 折成年化约 6.6%。考虑到非美国用户在 Kalshi 拿不到 APY、资金要放 27 天，它只比国债多 2 到 3 个百分点，而且 Dune 数据显示价差平均约 1 美分、方向来回变。结论下调为"薄利，只适合已经在两边都有资金的人"。
- **Polymarket 持仓奖励是不是"无风险 3.25%"？** 它比国债低，而且官方保留设上限和改规则的权利，Yes 加 No 计入也只是从例子推断。降为"库存增强"，不当独立机会。
- **近乎确定合约的 10% 到 25% 年化是不是免费的？** 不是，溢价就是尾部概率。用"降息 0 次"核对了历史上会间紧急降息的频率（月度约 1% 到 2%），0.982 的价格可能是公允的。保留，但定性为"卖尾部保险，有 FLB 实证支撑的小正期望"。
- **PM"SPX 上涨"对 Kalshi INXU 的两次交叉是真的吗？** 有三处可能失真：PM 价格取自 Gamma 的 `bestBid` 和 `bestAsk`，可能比 CLOB 慢几秒；PM 那一侧的深度没有抓；PM 的基准是"前一日官方收盘"，我按 DUD 行权价当成 7,619.34。所以只能算"在 5 分钟快照里看到过"，不能算"已证实可成交"。**部分撑住**。
- **"Kalshi 结算值和官方收盘差 0.04 到 0.19 点"可靠吗？** 依据是"次日 DUD 行权价就是官方收盘"这个推断，没有拿到 S&P 官方收盘数据交叉核对，标为 [推断]。

---

## 5. 来源列表

- S1 Kalshi 公开 API（series、markets、events、candlesticks），2026-11-12 实测：https://api.elections.kalshi.com/trade-api/v2
- S2 Kalshi INX 合约条款（PDF 元数据 2026-09-29）：https://assets.kalshi.com/contract_terms/INX.pdf
- S3 Kalshi 费率表（2026-07-07 生效；抓取于 2026-11-12）：https://kalshi.com/docs/kalshi-fee-schedule.pdf
- S4 Kalshi APY 帮助页：https://help.kalshi.com/en/articles/13823847-apy-on-kalshi
- S5 Kalshi 激励计划接口，2026-11-12 实测：https://api.elections.kalshi.com/trade-api/v2/incentive_programs
- S6 Polymarket Gamma API（events、events/keyset），2026-11-12 实测：https://gamma-api.polymarket.com
- S7 Polymarket 持仓奖励帮助页（2026-06-01）：https://help.polymarket.com/en/articles/13364459-holding-rewards （docs.polymarket.com 旧链接 307 跳转到这里）
- S8 4% 上线报道：https://www.blocmates.com/news-posts/polymarket-introduces-4-annualized-yield-for-long-term-market-positions ；https://www.cryptopolitan.com/polymarket-starts-paying-out-4-rewards/ ；https://www.cointribune.com/en/polymarket-rolls-out-4-annual-rewards-for-long-term-market-positions/
- S9 pUSD：https://docs.polymarket.com/concepts/pusd.md ；https://www.kucoin.com/news/flash/polymarket-s-pusd-surpasses-500m-market-value ；https://cryptoslate.com/polymarket-usd-stablecoin-impact-on-usdc-demand/
- S10 The Block，Polymarket 股票涨跌市场（2025-10-15）：https://www.theblock.co/post/374825/polymarket-launches-up-down-equity-markets-letting-users-bet-on-stock-prices
- S11 Pyth 与 Polymarket（2026-04-02）：https://www.pyth.network/blog/polymarket-taps-pyth-pro-to-power-its-traditional-asset-markets ；https://www.theblock.co/post/396200/polymarket-taps-pyth-network-to-resolve-new-us-equity-and-commodity-markets ；https://thedefiant.io/news/defi/polymarket-lets-traders-bet-on-stocks-gold-and-oil-via-pyth-integration
- S13 Cboe 新闻稿（2026-06-23）：https://ir.cboe.com/news/news-details/2026/Cboe-Introduces-Cboe-Predicts-Launching-First-Products-in-New-Prediction-Markets-Suite/
- S14 Cboe XSPBX FAQ（2026-06-08）：https://cdn.cboe.com/resources/membership/XSPBX-Binaries-FAQ.pdf ；规格草案：https://cdn.cboe.com/resources/membership/Mini_SP_500_Index_Binary_Options_Contract_Specifications.pdf
- S15 Cointelegraph（2026-06-24）：https://cointelegraph.com/news/cboe-debuts-prediction-market-sp-500-contracts
- S16 Cboe 2026-10 成交量：https://finviz.com/news/416084/cboe-global-markets-reports-trading-volume-for-october-2026
- S17 IBKR Prediction Markets 与 ForecastTrader（2026-11-12 抓取）：https://www.interactivebrokers.com/predictionmarkets/en/home.php ；https://forecasttrader.interactivebrokers.com/
- S18 IBKR 欧洲 Forecast Contracts：https://www.financemagnates.com/forex/interactive-brokers-brings-yes-or-no-trading-to-europe-with-forecast-contracts/
- S19 IBKR 内地开户收紧（二手）：https://www.stcn.com/article/detail/3333736.html ；https://investors.interactivebrokers.com/cn/accounts/welcome-individuals.php
- S20 FEDS 2026-010，Diercks、Katz、Wright《Kalshi and the Rise of Macro Markets》（2026-02-12）：https://www.federalreserve.gov/econres/feds/files/2026010pap.pdf
- S21 Dune《Pricing the Fed: Kalshi, Polymarket, and CME FedWatch》（2026-05）：https://dune.com/blog/pricing-the-fed-kalshi-polymarket-cme-fedwatch
- S22 Bürgi、Deng、Whelan《Makers and Takers: The Economics of the Kalshi Prediction Market》UCD WP2025_19：https://www.ucd.ie/economics/t4media/WP2025_19.pdf
- S23 Stevens FSC 项目页（2025-05-16；2026-11-12 已 404）：https://fsc.stevens.edu/event-contract-mispricing-via-options-implied-probabilities/
- S24 arXiv 2604.01431，Mohanty、Krishnamachari（2026-04-01），Kalshi 宏观合约预测加密波动率，没有做价差或套利分析：https://arxiv.org/abs/2604.01431
- S25 Bloomberg（2026-03-09，付费墙，只看到标题和导语）：https://www.bloomberg.com/news/articles/2026-03-09/kalshi-polymarket-take-on-stock-options-with-s-p-500-bets
- S26 S&P DJI 与 Kalshi 合作（2026-10-26）：https://press.spglobal.com/2026-10-26-S-P-Dow-Jones-Indices-and-Kalshi-Announce-Collaboration-to-Bring-the-Worlds-Most-Trusted-Benchmarks-to-Prediction-Markets
- S27 Hyperliquid info API（metaAndAssetCtxs dex=xyz、outcomeMeta、allMids、l2Book、candleSnapshot），2026-11-12 实测：https://api.hyperliquid.xyz/info
- S28 trade.xyz 文档全文与费率页：https://docs.trade.xyz/llms-full.txt ；https://docs.trade.xyz/trading/fees
- S29 Ondo Perps：https://coinmarketcap.com/exchanges/ondoperps/ ；https://defillama.com/rwa/perps/venue/ondo
- S30 FedWatch 10 月底读数（二手）：https://www.noradarealestate.com/blog/interest-rates-hike-odds-december-2026-jump-85-after-feds-recent-decision/ ；https://www.kucoin.com/blog/fed-holds-rates-hike-expectations-2026
- S31 Kalshi 受限国家：https://www.coinperps.com/learn/kalshi-restricted-countries ；https://cryptobriefing.com/kalshi-adds-india-restricted-jurisdictions/
- S32 做市商：https://www.risk.net/markets/7963620/will-kalshi-and-polymarket-win-over-prop-shops-don%E2%80%99t-bet-on-it ；https://www.blockhead.co/2026/02/10/jump-trading-stakes-bets-on-prediction-market-boom-with-kalshi-polymarket-deals
- S33 CME 与 FanDuel：https://www.theblock.co/post/378691/cme-fanduel-prediction-market ；https://defirate.com/news/cme-beats-q1-estimates-record-volume-uncertain-prediction-markets-outlook/
- S34 Robinhood 与 Rothera：https://defirate.com/news/robinhood-launches-world-cup-prediction-markets-through-rothera/ ；https://robinhood.com/us/en/support/articles/event-contracts-overview/
- S35 Kalshi Research 10 月 FOMC 前瞻：https://kalshi.com/research/insights/october-fomc-preview
- S36 Kalshi APY 历史：https://kalshi.com/blog/article/interest-cash-open-positions （4.05% 上线）；https://quantcha.com/news/?p=618 （3.25%，未注明日期）
- S37 Kalshi 受限国家与国际用户入金方式（二手）：https://www.datawallet.com/crypto/kalshi-explained ；https://parameter.io/kalshi-expands-restricted-territory-count-to-55-nations-following-indian-ban/
- 内部交叉引用：同目录 01-pm-major.md（Kalshi 和 PM 费率、地区、LIP 限制、ForecastEx）、04-perps-funding.md 和 05-perps-longtail.md（trade.xyz、周末缺口、HIP-3 关停）、06-options-vol.md（二元做市加永续对冲）、09-evidence-infra.md（maker 与 taker 收益）。
