# 实证证据、竞争格局、工具与准入

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-12（调研开始日 2026-11-11）。
> 一句话结论：钱确实有人赚到，但高度集中。Polymarket 前 1% 用户拿走约 76.5% 的利润，CEX-DEX 套利前 3 个 searcher 拿走约四分之三。对 1 千到 5 万美元的个人 bot 来说，硬证据支持的方向只有一个：在预测市场上挂单当 maker，吃 taker 的系统性偏差（Kalshi 数据里 maker 平均 +1.12%，taker 平均 −1.12%）。纯 taker 吃价差（NegRisk、跨所、资金费）要么容量只有零售级（NBA 组合套利平均每次只能成交 14.8 份），要么已经被压到接近国债利率（sUSDe 2026 年月均 APY 约 4.3%）。"低流动性 = 小玩家机会"这个前提只部分成立：Kalshi 在低成交期（2021 到 2023）里，业余 maker 反而平均亏 2%。专业做市商要等成交量起来才会进场，而他们 2026 年已经大规模进场。中国大陆居民的准入和法律约束是最大的变量：Kalshi 封锁中国，Bybit 条款排除中国大陆，2026-02-06 的银发〔2026〕42 号文延续"民事无效、损失自担"。

## 0. 读前必看

- 本板块不逐个调研场所，场所细节在 `01-pm-major.md`（Polymarket、Kalshi）、`02-pm-longtail.md`、`03-sports.md`、`04-perps-funding.md`、`05-perps-longtail.md`、`06-options-vol.md`。这里回答三件事：有没有人赚到钱；小玩家还有没有空间；需要什么工具、基础设施和准入。
- 本文的"自测数据"有三组，都由作者在 2026-11-12 通过公开接口拉取：DefiLlama 的 sUSDe 收益率与 Ethena TVL 历史（S13）；Hyperliquid 的 HLP 与全部用户金库（S15）；GitHub API 上各框架和 SDK 的 star 数、最近提交和最新版本（S25）。
- **[假设]** 读者的居住地未知。有几处结论取决于读者是否是中国大陆居民，我在相关位置标了出来。
- **[声明]** 第 1.7 节的法律与税务内容整理自律所解读和媒体报道，不构成法律意见。
- 评分（0 到 100）表示对"个人、无美国身份、1 千到 5 万美元、会写代码"的综合吸引力，不是收益预测。

---

## 1. 场所与产品清单

本板块的"场所"是工具、数据源、研究和主要玩家。表头沿用统一格式。对研究和工具来说，"费率"一栏写价格或许可证，"KYC 与地区限制"一栏写使用门槛。

### 1.1 实证研究与公开数据集（"有没有人赚到钱"的硬证据）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Saguillo、Ghafouri、Kiffer、Suarez-Tangil，"Unravelling the Probabilistic Forest: Arbitrage in Prediction Markets" | 论文（AFT 2025） | Polygon（Polymarket） | 已发表，仍是该领域引用最多的一篇 | 样本：2024-04-01 至 2025-04-01 结算的市场。已实现套利利润合计 3,958.8 万美元，其中 NegRisk 多结果再平衡约 2,902 万；利润最高的地址 200.96 万美元（4,049 笔）；前 10 名每个都超过 38 万 | 论文样本期 Polymarket 大多数市场零手续费 | 单市场 YES+NO 不等于 1、多结果篮子不等于 1、跨市场逻辑依赖 | 链上数据，可复现 | — | S1（细节见 `01-pm-major.md` 2.2） |
| Cheng、Yang、Zou，"Arbitrage Analysis in Polymarket NBA Markets"（arXiv 2605.00864） | 论文（预印本，2026-04-22） | Polygon | 新 | 7,500 万条订单簿快照、173 场 NBA 比赛。单市场可执行套利只有 7 次，中位持续 3.6 秒；组合套利 290 次，集中在比赛最后几分钟，中位收益 101 bps；76.9% 的组合机会平均可执行规模只有 14.8 份。作者原话：无风险提取"严格限于零售规模" | — | 赛中单市场和组合套利 | 链下订单簿快照 | — | S2 |
| Becker，"The Microstructure of Wealth Transfer in Prediction Markets" | 研究报告 + 开源数据集 | Kalshi（中心化） | 2026 年发布 | 7,210 万笔交易、182.6 亿美元成交（2021 到 2025）。taker 平均超额收益 −1.12%，maker +1.12%（未扣手续费）；50 美分价位 taker −2.65%，maker +2.66%；1 美分合约 taker 的实际胜率 0.43%，隐含概率 1%。分类别 maker-taker 差距：Finance 0.17 个百分点，Sports 2.23，Crypto 2.69，娱乐、媒体、世界事件 4.79 到 7.32。**2021 到 2023 年方向相反：taker +2.0%，maker −2.0%**；2024 年第二季度开始反转，大选后差距扩大 | — | maker/taker 角色分解 | 数据集在 GitHub（36 GiB 压缩包） | — | S3 S30 |
| Akey、Grégoire、Harvie、Martineau，"Who Wins and Who Loses in Prediction Markets? Evidence from Polymarket"（SSRN 6443103） | 工作论文（2026，未同行评审） | Polygon | 新 | 约 240 万用户、670 亿美元成交（2022 到 2026）。68.8% 的用户整体亏钱；前 1% 用户拿走 76.5% 的利润；赢家更多用限价单；底部 95% 的用户有 56% 的交易发生在 10 美分以下或 90 美分以上（二手转述） | — | 用户层面盈亏分解 | 链上 | — | S4（SSRN 原文 403，未读到） |
| Galaxy Research Polymarket 散户报告 | 行业研究（2026-10-01） | Polygon | 新 | 290 万个"人类节奏"散户账户：69.2% 亏损，散户合计亏 3.389 亿美元，中位账户亏约 3 美元；被排除的自动化账户合计赚 2.468 亿美元。覆盖 2026 年初加 taker 费之前的历史 | — | 散户与自动化账户分开 | 链上 | — | S5 |
| Bloomberg 的 Polymarket 钱包分析（BlockBeats 转述） | 媒体分析（2026-04-29） | Polygon | — | 2025-01 以来活跃钱包里，约 5% 的"bot 型"钱包贡献 75% 成交；约 823 个高活跃账户合计赚约 1.31 亿美元，其余账户合计亏约 1.31 亿美元；超过 10 万个账户每个亏 1,000 美元以上 | — | 按日成交量把钱包分为 bot 型和非 bot 型（方法粗糙） | — | — | S6 |
| "Polymarket H1 2026 报告"（二手） | 行业报告 | Polygon | **未找到原文** | bot 占钱包数 5.9%、交易笔数约三分之二；bot 群体合计赚约 1.08 亿美元，但只有 27% 的 bot 钱包盈利 | — | — | — | — | 搜索摘要（HTX 转载页无法读取） |
| Telonex，赞助奖励案例（Jesus 市场） | 数据商自研（2026） | Polygon | — | 2026-02-17 有人给该市场加了约 7 万美元赞助奖励，几分钟内：活跃 maker 从 302 增到 639；maker HHI 从 0.164 降到 0.041；前 5 名 maker 成交占比从 56.5% 降到 36.9%；盘口第一档深度变为原来的 23.5 倍；10 万美元 YES 买单可成交的快照比例从 4.3% 升到 100% | — | 激励变化前后的盘口结构断点 | Telonex 卖数据（有免费档） | — | S7 |
| Tsang、Yang，"The Anatomy of a Blockchain Prediction Market"（arXiv 2603.03136） | 论文（v3 2026-09-14） | Polygon | 新 | 2024 大选 Trump 市场 10 月：真实换手 3.91 亿美元，朴素加总的"成交量"9.58 亿（高估约 2.45 倍，原因是交易内的 mint/burn）；把预测推动 5 个百分点要 910 万美元，朴素口径 1,560 万；高估在"薄而新"的市场里最严重 | — | 链上结算账本 | 链上 | — | S8 |
| "Price Discovery and Trading in Modern Prediction Markets"（SSRN 5331995） | 工作论文 | Polymarket 对 Kalshi | 摘要可见 | 2024 大选：Polymarket 在价格发现上领先 Kalshi，流动性高时更明显，"意味着有经济上可观的套利机会"；大单的净订单不平衡能预测后续收益。作者名二手来源为 Ng、Peng、Tao、Zhou | — | 跨所领先滞后 | — | — | S9（只读到摘要） |
| Prediction Arena（arXiv 2604.07355） | 论文（2026-03） | 两所 | — | AI 交易 agent 基准：第一批 agent 同期在 Kalshi 平均 −22.6%，在 Polymarket 平均 −1.1% | — | AI agent 实盘对比 | — | — | 搜索摘要 |
| He、Manela、Ross、von Wachter，"Fundamentals of Perpetual Futures"（arXiv 2212.06888 v7） | 论文（v7 2026-09-17） | Binance | 已多次修订 | 样本：BTC、ETH 2020-01-08 至 2024-03-11（Binance 小时数据）。随机期限套利的 BTC Sharpe：散户级成本下 3.35，零费做市商最高 11.65；扣有效价差后 3.27 和 10.46。**2022 年之后期现偏离平均缩小近 80%**，波动下降一半以上；资金费在收益里的占比随时间下降，作者归因于套利资本和竞争增加 | — | 永续对现货的理论无套利价格 | — | — | S10 |
| Schmeling、Schrimpf、Todorov，"Crypto carry"（BIS WP 1087） | 论文（2023-04 首发，2025-10 修订；Management Science 接收） | CEX 期货 | 已发表 | crypto carry 平均每年 10% 以上，最高可到年化 60%，随时间剧烈波动；成因是小型趋势追随者对杠杆的需求，加上监管与保证金摩擦限制了套利资本；carry 高时预示未来价格崩跌 | — | 现货多 + 期货空 | — | — | S11 |
| Robot Wealth Edge Alchemy，"Hyperliquid Carry Looks Trendy" | 博客实证（2025-09-14） | Hyperliquid、Binance | — | 横截面资金费因子（按 24h 资金费分 20 档，多低空高，无成本）：Binance 自 2024 年初以来累计约 +50%；**Hyperliquid 自 2024 年初以来基本走平**，价格变动持续抵消资金费收益 | — | 资金费横截面 carry | — | — | S12 |
| Wu、Sui、Thiery、Pai，"Measuring CEX-DEX Extracted Value and Searcher Profitability"（arXiv 2507.13023，AFT 2025） | 论文 | 以太坊 | 已发表 | 2023-08 至 2025-03：19 个主要 searcher 通过约 720 万笔 CEX-DEX 套利提取约 2.338 亿美元；前 3 名约占四分之三；独家 searcher 把大部分收入让给关联 builder，有时净亏 | — | 链上 DEX 对 CEX 价差 | — | — | S16 |
| Heimbach 等，"Non-Atomic Arbitrage in DeFi"（arXiv 2401.01622） | 论文（2024-01） | 以太坊 | 已发表 | 两个 searcher 占近一半非原子套利成交；多个 builder 内部集成了 searcher | — | 同上 | — | — | S17 |
| LlamaRisk，Aave V3 Ethereum Core 清算研究 | 治理论坛分析（2026-08-12） | 以太坊 | — | 2025-04 至 2026-06 共 14,006 次清算，约 10.5 亿美元被没收抵押品；2025-10 起 SVR 拍卖覆盖"几乎全部清算价值"，收益 65% 归 Aave、35% 归 Chainlink；清算人利润"很薄" | — | 清算奖金被 SVR 拍卖回收 | — | — | S18 |
| Jon-Becker/prediction-market-analysis | 开源数据集与框架 | Polymarket + Kalshi | 活跃（最近提交 2026-10-29） | 3,940 star；自称"最大的公开 Polymarket 与 Kalshi 市场和成交数据集"，36 GiB 压缩 | 免费 | 索引器 + Parquet + 分析脚本 | 直接下载 | — | S30 S25 |

### 1.2 开源 bot 框架与官方 SDK（GitHub API 2026-11-12 实测）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Hummingbot | 开源做市与套利框架（Python） | CEX 与 DEX 均有 | 活跃，v2.17.0（2026-09-22），最近提交 2026-11-11 | 21,180 star、5,143 fork | Apache-2.0 | 连接器覆盖 Binance、Bybit、OKX、Hyperliquid、Lighter、dYdX、Derive、Injective、XRPL、GRVT、Pacifica、Kalshi 等；官方脚本 `v2_funding_rate_arb.py` 默认连接 `hyperliquid_perpetual` 加 `binance_perpetual`；AMM 走 Gateway（Uniswap、Jupiter、Raydium 等）。连接器页**没有** Polymarket | 自己部署；新增连接器要走 HBOT 治理（20 万 HBOT 提案门槛），或付 1 万美元以上 bounty | 框架本身无限制，受各场所限制 | S25 S27 |
| NautilusTrader | 事件驱动交易引擎（Rust 核心 + Python） | 多场所 | 活跃，v1.231.0（2026-08-02），最近提交 2026-11-12 | 31,475 star | LGPL-3.0 | 集成状态：Polymarket stable（2026-04-29 的 v1.226.0 已迁到 CLOB V2 与 pUSD）；Kalshi beta；Hyperliquid stable（含 HIP-3、HIP-4）；Lighter stable；Betfair、Deribit、Derive、dYdX、Binance、Bybit、OKX、Tardis 都是 stable | 回测与实盘同一套代码，适合做跨所策略 | — | S25 S26 |
| ccxt | 统一交易 API（JS/Python/PHP 等） | 100 多家 CEX | 活跃，v4.5.92（2026-11-04） | 44,866 star | MIT | 2026 年起 README 列入预测市场：Polymarket、Kalshi、Limitless、Myriad、Opinion | REST/WS 统一封装 | — | S25 S28 |
| pmxt | "预测市场版 ccxt" | Polymarket、Kalshi 等 | 活跃，2026-01-08 创建，最近提交 2026-09-30 | 2,208 star | 未核实 | 统一接口 | — | — | S25 S29 |
| Synpath、dr-manhattan（TS/Rust） | 统一预测市场 API（社区） | Kalshi、Polymarket、Polymarket US、Opinion、Limitless 等 | 活跃但小众 | 211 / 56 star | 未核实 | 同上 | — | — | S25 |
| Polymarket 官方：py-clob-client / clob-client / rs-clob-client（v1） | 官方 SDK | Polygon | **已归档**（2026-05-25 / 05-25 / 05-11） | 1,226 / 515 / 681 star；最后版本 v0.34.6、v5.8.2、v0.4.4 | MIT | CLOB v1 签名订单在 2026-04-28 失效，旧代码不能再下单 | — | — | S25 |
| Polymarket 官方：py-clob-client-v2、clob-client-v2、rs-clob-client-v2、py-sdk、ts-sdk | 官方 SDK（v2） | Polygon | 活跃（py-sdk、ts-sdk 最近提交 2026-11-11） | 168 / 76 / 147 / 154 / 47 star | MIT | v2 CLOB、pUSD、Protocol V2 | 另有 real-time-data-client、builder-relayer-client、polymarket-cli（2,907 star）、uma-ctf-adapter-sdk、ctf-exchange-v2 合约 | 受 Polymarket geoblock 约束（见 1.6） | S25 |
| Polymarket US 官方 SDK（polymarket-us-python / typescript） | 官方 SDK | 美国受监管站 | 活跃（2026-10-09） | 35 / 17 star | — | 美国站 | — | 需要美国 KYC，无美国身份的个人不可用 | S25 |
| Polymarket/agents | 官方 AI agent 示例 | Polygon | **已归档**，最后提交 2024-11-05 | 3,816 star | MIT | 基于 v1 接口，已不可用 | — | — | S25 |
| hyperliquid-python-sdk | 官方 SDK | Hyperliquid | 活跃，0.24.0（2026-06-04） | 1,882 star | MIT | REST/WS、签名 | — | 见 1.6 | S25 |
| hyperliquid-rust-sdk | 官方 SDK | Hyperliquid | 更新慢，最近提交 2025-10-21，无正式 release | 476 star | MIT | — | — | — | S25 |
| nktkas/hyperliquid | 社区 TS SDK | Hyperliquid | 活跃，v0.33.3（2026-08-02） | 454 star | MIT | — | — | — | S25 |
| elliottech/lighter-python | 官方 SDK | Lighter | 活跃，v1.1.8（2026-10-19） | 342 star | Apache-2.0 | — | — | — | S25 |
| drift-labs/keeper-bots-v2 | Drift 官方 keeper/清算 bot | Solana | **已归档**（Drift 2026-04-01 被盗约 2.85 亿美元） | 149 star | Apache-2.0 | — | — | — | S25（另见 `04` 1.6） |
| pendle-finance/arbitrage-with-crossex | Pendle 官方实验工具 | Arbitrum（Boros）+ Gate CrossEx | 新（2026-07-03 创建，最近提交 2026-11-11） | 90 star | 免费，"按现状提供" | 四条腿：两条 Boros 腿锁定固定资金费，两条 CrossEx 永续腿（一所多、一所空）抵消浮动资金费，剩下的是锁定价差 | 本地运行，用自己的 API key | 自述"受限地区不可用" | S31 |
| godzilla.dev community | 自托管资金费套利与做市基础设施（C++/Python） | CEX | 活跃（2026-10-25） | 389 star | 未核实 | 自述"超低延迟" | — | — | S25（未读代码） |
| freqtrade / jesse | 通用 CEX 量化框架 | CEX | 活跃（freqtrade 2026.10） | 56,797 / 8,798 star | GPL-3.0 / MIT | 偏方向性策略，不针对套利 | — | — | S25 |
| flashbots/mev-boost | MEV 基础设施 | 以太坊 | 活跃，v1.12（2026-02-23） | 1,458 star | MIT | 验证者侧 | — | — | S25 |
| flashbots/simple-arbitrage、paradigmxyz/artemis | MEV bot 教学模板 | 以太坊 | **停更**（最后提交 2024-02、2024-03） | 2,120 / 2,977 star | — | 模板化策略早已没有竞争力 | — | — | S25 |

### 1.3 数据源、监控面板与延迟监测

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| DefiLlama | 链上 TVL、费用、永续 OI、收益率面板 | 多链 | 活跃 | 本文用它的免费接口拉了 sUSDe 和 Ethena 的历史（2026-11-12） | 免费接口可用；Pro 价格页 403，未查到 | 聚合 | `api.llama.fi`、`yields.llama.fi` 免费 | 无 | S13 |
| Dune | 链上 SQL 面板 | 多链（含 Polygon） | 活跃 | — | 看面板免费；付费档 Free/Analyst/Plus/Enterprise，价格表未渲染出来；7 天试用 | SQL 查询 | API 按请求数计，超额会限流 | 无 | S37 |
| Coinglass | 衍生品数据（资金费、OI、清算） | CEX + 部分 DEX | 活跃 | — | API 年付（黑五价，截至 2026-12-01）：Hobbyist 273 美元/年（每分钟 30 次）、Startup 741、Standard 2,956、Professional 6,856 | 聚合 | REST | 无 | S33 |
| Tardis.dev | tick 级历史数据（L2 增量、成交、资金费、清算） | 50 多家 CEX，含 Hyperliquid | 活跃 | — | 月价：Perpetuals 350（Academic）/ 700（Solo）/ 1,000 / 3,000 美元；All Exchanges 650 / 1,200 / 2,200 / 6,000；最低订单 300 美元；有免费样本 | 原始 tick 数据 | 下载 + 开源回放库 | 无。**不含 Polymarket、Kalshi** | S34 |
| Laevitas | 期权与衍生品分析 | CEX 期权 | 活跃（2026-04 接入 Bullish 期权数据） | 15 家以上交易所、1,000 个以上标的 | 免费档有一周历史；API 需要企业订阅（二手说法 500 美元/月，未核实） | — | REST | 无 | S36 |
| Velo | 期货与期权市场结构数据 | CEX | 活跃（2026-06-26 接入 OpenBB） | — | API 要付费 premium；二手说法约 99 美元/月起（未核实） | — | REST + Python 库 | 无 | S36 |
| Amberdata | 机构级衍生品数据（含 GVOL） | CEX + 链上 | **2026-06-02 被 Kaiko 收购** | 合并后约 250 到 260 家机构客户 | 无自助价格，要先约 demo | — | — | 面向机构 | S35 |
| Kaiko | 机构数据 | CEX + 链上 | 活跃（2026 年连续收购 Cometh、Amberdata） | — | 机构定价 | — | — | 面向机构 | S35 |
| Telonex | 预测市场历史数据（链上成交、报价、25 档快照） | Polygon | 活跃 | — | 有免费档，价格未列 | — | SDK + API | 无 | S7 |
| polymarketanalytics.com | Polymarket 交易者与市场分析 | Polygon | 活跃（2026 年仍有评测；本次抓取返回 429） | — | 未查到 | 主要服务 Polymarket，有有限的 Kalshi 比价 | 未查到 | 无 | S56 |
| Predicting Top、Arkham Prediction Market Elo（2026-06-29 上线） | 交易者排行榜 | Polymarket、Kalshi、Hyperliquid | 活跃（二手） | — | 免费（二手） | Arkham 按准确率排名，不按利润 | Predicting Top 自称有公开 API | — | S56 |
| Hyperliquid 官方列出的工具：ASXN、Hypurrscan、Hyperdash、Artemis、Flowscan、Allium、Hydromancer、HypeDexer、SonarX | 浏览器、分析、索引 | HyperCore | 活跃 | — | 多数免费 | — | 各家不同 | — | S55 |
| Hyperliquid 公开接口 `info` 与 `stats-data` | 官方数据 | HyperCore | 活跃 | 本文用它拉了 9,478 个金库（含已关闭）的数据（2026-11-12） | 免费 | 任意地址的持仓、金库 PnL 都公开 | POST `api.hyperliquid.xyz/info` | 无 | S15 |
| Glassnode Latency Monitor | 延迟监测 | 多场所 | 活跃 | 每 5 秒刷新；探针分布在东京、首尔、香港、新加坡、阿姆斯特丹、都柏林、伦敦、法兰克福、阿什本、俄亥俄、芝加哥、圣何塞、圣保罗、悉尼、约翰内斯堡 | 免费 | REST 往返时间与 TCP/TLS 分解 | 网页 | — | S38 |
| ccxt 博客"How far is your exchange?" | 一次性延迟测量 | 多场所 | 2026-07-16 | 见 1.5 | 免费 | 各城市 TTFB 中位数 | — | — | S39 |
| Gate CrossEx | 跨所统一账户（工具型场所） | 中心化 | API 首发 2026-01-20 | — | 未查到 | 一个账户在 Binance、OKX、Gate、Bybit、Kraken、Hyperliquid、Deribit、Lighter、Aster 上交易，提供跨所保证金模式和隔离模式；Kraken、Hyperliquid、Lighter 不支持现货与杠杆单 | Gate API v4（HMAC-SHA512），有 Python、Go、Node 等 SDK | 需要开 CrossEx 账户；KYC 与地区规则**未核实** | S32 |

### 1.4 主要做市商与套利机构（竞争者画像）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Susquehanna（SIG） | 自营做市商 | Kalshi | 活跃。2024 年成为 Kalshi 第一家官方做市商，2026 年组建预测市场专门团队 | — | 换取更低费率和更高持仓上限（具体数未公开） | 做市 + 找"错误的公允价值" | FIX/REST | 美国机构 | S20 S21 |
| Jump Trading | 自营做市商 | Kalshi、Polymarket | 约 2026-02 以做市服务换取两家股权（Kalshi 固定比例，Polymarket 按提供的交易容量浮动）；预测市场团队 2026 年翻倍到约 20 人；2026-05 促成 Kalshi 第一笔机构大宗交易 | — | — | 双边报价 | — | — | S20 S19 |
| DRW | 自营 | Polymarket、Kalshi | 2026-01 起组建预测市场专门团队，交易员底薪最高 20 万美元 | — | — | 跨平台套利 + 做市 | — | — | S21 |
| Wintermute | 加密做市商 | 预测市场（场所未点名）；Hyperliquid | 2026-05-29 开始在"头部预测市场场所"双边报价；在 Hyperliquid 上 2026-04 报道为 96 个币提供流动性，另一来源说 111 个；2026-04-29 一天亏约 110 万美元 | 自称年成交超过 3.5 万亿美元 | — | 做市 | — | — | S19 S23 S24 |
| Galaxy Digital | 机构 | Polymarket、Kalshi | 2026 年"正在探索"流动性合作；The Block 称已在事件合约上提供流动性 | — | — | — | — | — | S19 |
| Flow Traders、Kirin、Anti Capital、Sfermion、G-20 Advisors | 自营与基金 | 预测市场 | 2026 年在事件市场上加大活动（无细节） | — | — | — | — | — | S21 |
| Kalshi 关联做市商（Kalshi Trading）与 DLP 计划 | 交易所关联做市 | Kalshi | 活跃。Kalshi 2026-10 提议把关联交易限制在每季度 5%；做市计划已改名为 Designated Liquidity Provider（DLP）计划；CFTC 工作人员发过关于关联做市利益冲突的 advisory | — | DLP 的费率优惠未公开 | 交易所关联方做对手 | — | 美国 | S22 S57 |
| Auros、Jump Crypto、Selini、Abraxas、Flowdesk | 加密做市商 | Hyperliquid | 一份对前 450 个钱包（占总成交 78%）的链上分析认出了 Jump Crypto、Selini、Wintermute、Abraxas；Bitwise 的 HL ETF 方案把 Wintermute、Flowdesk 列为授权交易对手（2026-04）；Auros 2026-04-29 一天亏约 40 万美元 | — | — | 做市 | — | — | S23 S24（二手） |
| HLP（Hyperliquidity Provider） | 协议金库：做市 + 清算后备 | HyperCore | 活跃，资金在流出 | TVL 1.497 亿美元（2026-11-12）；一个月前约 1.81 亿；接口 `apr` 字段 24.6%（口径未在文档中查到）；近 30 天 PnL +216 万；历史累计 PnL 1.408 亿美元（2023-05 起）；子金库 HLP Strategy X 约 1.01 亿、HLP Liquidator 2 约 3,000 万 | 无管理费 | 多策略做市 + 清算接管 | vault API | 存款锁定 4 天 | S15（另见 `05` 1 节） |
| Ethena | 全网最大的资金费套利资金池 | 以太坊 + CEX | 活跃，规模大幅缩小 | Ethena TVL：2025-09 约 144.9 亿美元，2026-11 约 49.0 亿；sUSDe 池 2025-09 约 60.2 亿，2026-11 约 12.05 亿；2026-03 部署在基差上的资金约 7.91 亿（比峰值少 85% 以上，二手） | — | 现货多 + 永续空 | 合约 | — | S13 S14 |
| Titan、BuilderNet（beaverbuild 等）、rsync | 以太坊区块 builder | 以太坊 | 活跃 | 2026 年约 92% 的 MEV-Boost 区块来自三家（二手，glossary 来源） | — | 部分 builder 自己集成 CEX-DEX searcher | — | — | S16（二手补充） |
| Chainlink SVR 拍卖 | 清算价值回收 | 以太坊（Aave） | 2025-10 起覆盖 Aave 几乎全部清算价值 | — | 收益 65% 给 Aave、35% 给 Chainlink | 清算人在拍卖里把利润出价让掉 | — | — | S18 |

### 1.5 基础设施：各场所机房位置与延迟

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Polymarket CLOB | 撮合引擎位置 | Polygon 结算 | — | 源站在 AWS eu-west-2（伦敦），前面是 Cloudflare。TTFB 中位数：伦敦 17 ms、法兰克福 32 ms、纽约 87 ms、东京 252 ms、新加坡 178 ms（2026-07-16）。VPS 商宣称都柏林到伦敦不到 2 ms（利益相关，未核实） | — | 链下撮合 | REST/WS | **英国（GB）在前端和 API 上都是 close-only**，所以在伦敦机房跑 bot 下新单会被拒。爱尔兰（IE）、荷兰（NL）、日本（JP）、韩国（KR）只在前端 close-only，API 不受限（官方 geoblock 文档） | S38 S39 S40 |
| Kalshi | 撮合引擎位置 | 中心化 | — | 源站 AWS us-east-2（俄亥俄），前面是 CloudFront | — | — | REST/WS/FIX | 见 1.6 | S38 |
| Hyperliquid | 验证者与 API 位置 | HyperCore | — | 24 个验证者在 AWS ap-northeast-1（东京）；东京 TTFB 6 ms、新加坡 90 ms、伦敦 274 ms、纽约 161 ms。Glassnode 2026-03 从 AWS 东京实盘下市价单，下单到成交的中位数 884 ms（120 个样本，范围 695 到 1,634 ms），其中网络只占约 5 ms，其余是服务端处理；文档给的同地延迟中位数是 0.2 秒。自建非验证节点能加快行情读取，但下单仍走同一个 API | — | — | — | — | S38 S39 |
| Binance、Bybit、OKX、Bitget、KuCoin、Gate | CEX 机房（按最快城市推断） | 中心化 | — | Binance 东京 8 ms；Bybit 新加坡 10 ms；OKX 香港 29 ms；Bitget 东京 16 ms；KuCoin 东京 21 ms；Gate 东京 7 ms。Binance 和 Bybit 对纽约 IP 返回 451 或 403 | — | — | — | — | S39 |
| Coinbase、Kraken | CEX 机房 | 中心化 | — | Coinbase 纽约、伦敦都是 10 ms；Kraken 伦敦 16 ms | — | — | — | — | S39 |

读法：
1. **Hyperliquid 对 Binance 或 Bybit 的资金费套利，天然的机房是东京**，两条腿都在 10 ms 以内。资金费套利不拼毫秒，所以普通东京 VPS 足够。
2. **Polymarket 对 Binance 的"加密涨跌市场对现货"类策略，两条腿相隔约 230 到 250 ms**，无论放在哪里都有一条腿很远。这是结构性劣势，也解释了 Polymarket 为什么要用 taker 费和 taker 延迟来堵这类策略（见第 3 节）。
3. **Polymarket 的延迟最优地点伦敦，按官方 geoblock 不能用于下新单**。延迟上的近邻选择是都柏林或阿姆斯特丹（官方 geoblock 文档写这两地只限前端、API 不受限；是否符合使用条款未核实），但这两地监管在收紧：爱尔兰博彩监管机构已经威胁起诉，Polymarket 对爱尔兰做了前端封锁（S40 及 Irish Examiner 报道），随时可能升级为 API 封锁。
4. Polymarket 对 Kalshi 的跨所策略，伦敦对俄亥俄约 80 到 90 ms，对非高频的跨所比价影响不大。

### 1.6 主要场所的个人准入速查（非美国身份个人）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Polymarket 国际站 | 预测市场 | Polygon | 活跃 | 见 `01` | 见 `01` | CLOB | 有 | 一般**不要求 KYC**：2026-05-27 有报道称要强制 KYC，Polymarket 工程副总裁 5-28 否认，称 KYC 只用于"少数用户的新 beta 产品"。完全封锁 7 个（伊朗、叙利亚、古巴、朝鲜、克里米亚、顿涅茨克、卢甘斯克）；前端加 API close-only 约 38 个（含 US、GB、FR、DE、IT、PL、BE、AU、NZ、BR、AR、SG、TW、TH、RU，以及加拿大 BC、ON、AB、QC 四省）；只限前端的 IE、JP、NL、KR、MT（仅体育）。**名单里没有 CN、HK**。官方提供 `GET polymarket.com/api/geoblock` 自查接口 | S40 S41 |
| Kalshi | 预测市场 | 中心化 | 活跃 | 见 `01` | 见 `01` | CLOB + RFQ | REST/WS/FIX | 必须 KYC；55 个国家受限，**含中国、新加坡、台湾、英国、加拿大、印度**；非美国用户拿不到 LIP 奖励 | S42（转引 `01`） |
| Hyperliquid | 永续 DEX | HyperCore | 活跃 | 见 `04` | 见 `04` | CLOB | 有 | 不要 KYC；条款排除美国、安大略和受制裁地区；中国大陆**未见于名单**（二手，条款原文未读到）；靠前端 IP 封锁执行，但绕过前端不免除条款责任 | S43 |
| Binance | CEX | 中心化 | 活跃 | — | — | — | 有 | 必须 KYC；2021 年起把识别出的中国大陆用户账户改为"只能提现、撤单、平仓"模式；对纽约 IP 返回 451 | S44 S39 |
| Bybit | CEX | 中心化 | 活跃 | — | — | — | 有 | 必须 KYC；服务协议 11.3 条（2026-05 版，二手）列出的受限地区**含中国大陆**；有报道说它在给海外华人开户，与条款并不矛盾 | S44（二手） |
| OKX | CEX | 中心化 | 活跃 | — | — | — | 有 | 必须 KYC；二手来源对中国大陆是否在禁止名单上说法冲突（一说 2026-01-05 的名单不含中国，另一说中国大陆是最严格的受限地区）；条款都禁止在当地违法的使用 | S44（二手，冲突） |
| Deribit | 期权 CEX | 中心化 | 活跃 | 见 `06` | 见 `06` | — | 有 | 必须 KYC；官方限制名单**不含中国大陆**，含美国、加拿大、日本、英国零售等 | 转引 `06` |
| Gate CrossEx | 跨所账户 | 中心化 | 活跃 | — | — | — | 有 | **未核实** | S32 |

### 1.7 中国大陆居民：法律风险与税务要点 **[声明：整理自律所解读与媒体，不是法律意见]**

**(a) 监管文件**
- 2026-02-06，中国人民银行等八部门发布《关于进一步防范和处置虚拟货币等相关风险的通知》（银发〔2026〕42 号），同时废止 2021 年的银发〔2021〕237 号。同日证监会发布 RWA 代币发行监管指引（S45）。
- 延续的部分：虚拟货币不具有货币属性；境内虚拟货币相关业务属于非法金融活动（"一刀切"）；投资虚拟货币及相关衍生品违背公序良俗的，"民事法律行为无效，损失自担"（汉坤的概括）。
- 调整的部分：表述从"禁止向境内居民服务"改为"禁止非法向境内主体服务"，汉坤认为监管核心不变，境外主体仍不得面向境内居民展业。境内主体明知或应知境外主体违法提供服务仍提供协助的（例如导流、技术协助），可以依第（十八）条追责（S45）。
- 本次检索**没有找到**把"个人在境外平台交易虚拟货币衍生品"本身规定为刑事或行政违法的条款。可以确认的风险是三类：合同无效、亏损和被盗不受保护；向境外平台引流、代理或做技术协助可能被追责；出入金环节的外汇和"涉案资金"风险（见下）。

**(b) 出入金与外汇**
- 境内居民每人每年有 5 万美元便利化购汇额度。光明网 2026-07-05 报道的一起案件里，被告人以"私人银行"名义用虚拟货币做中介，把境内人民币资产换成境外外币，涉案超过 2 亿元，被追究刑事责任（S46）。通过 U 商出入金时，收到涉诈或涉赌的上游资金会导致银行卡被冻结。律所文章指出，2026 年 OTC 专项执法已转为大数据驱动的主动整治，重点罪名是帮信罪和掩隐罪（S45 同批律所文章）。

**(c) 预测市场和体育盘口的额外风险：赌博相关法律**
- 刑法第 303 条（赌博罪、开设赌场罪）。2021-03-01 施行的刑法修正案（十一）新增第三款：组织中国公民参与国（境）外赌博，数额巨大或者有其他严重情节的，依照开设赌场罪处罚；开设赌场罪基本档最高刑提高到 5 年（S47）。
- **[声明：凭已有知识写，本次没有核实]** 个人单纯参与赌博，一般按《治安管理处罚法》处理（行政处罚），以营利为目的、聚众或以赌博为业的才可能构成赌博罪。预测市场是否会被认定为"赌博"，本次没有查到国内判例或官方定性。
- 财新的报道认为，Polymarket 用 USDC 结算本身就是境内参与者的一大法律风险（S59）。周边地区先例：韩国警方调查过参与 Polymarket 的本国个人用户；印尼以网络赌博法封锁；法国、巴西也封锁了 Polymarket（S59）。
- 对 bot 作者的含义：**[推断]** 即使只用自己的钱做做市或套利，也至少有"资金不受保护"和"出入金"两类风险，预测市场还可能被认定为赌博（见上条）；如果把 bot 做成产品、给别人用、拉人入金，就落到"组织参与境外赌博"和 42 号文第（十八）条"提供协助"的范围，风险等级完全不同。

**(d) 税务**
- 中国税收居民负有全球所得纳税义务。2025 年底起，各地税务机关陆续提醒个人自查申报境外所得。上海、浙江、山东、湖北等地发布过检查警示，补税金额从十几万到上百万（EY 2025）。国家税务总局官员称重点是过去 3 到 5 年的境外所得（财新 2026-01-17）（S48）。
- 境外加密收益的所得类别和税率，本次**没有找到官方文件**。常见的说法是按"财产转让所得"适用 20%，标为 **[声明：未核实]**。
- CARF（加密资产报告框架）：首批国家 2026-01-01 开始收集数据，2027 年首次自动交换；OECD 2025-06 的名单上 2027 年首批有 52 个辖区；二手来源称香港、新加坡在 2028 年批次。**中国大陆是否承诺未查到**（S49）。实际含义是：在承诺 CARF 的辖区注册的交易所，会把用户数据交换给用户的税收居民国，前提是两国之间有交换关系。
- 非中国居民也要注意：预测市场的收益在很多国家按博彩或资本利得处理，不同类别的税负差别很大。本次没有逐国核实。

### 1.8 已死、归档或换代（工具层面）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Polymarket v1 SDK 三件套 | SDK | Polygon | 归档（2026-05） | CLOB v1 订单 2026-04-28 失效 | — | — | — | — | S25 |
| Polymarket/agents | 示例 | Polygon | 归档 | 最后提交 2024-11 | — | — | — | — | S25 |
| Drift keeper-bots-v2 | keeper | Solana | 归档 | Drift 2026-04-01 被盗约 2.85 亿美元后改名 Velocity，白名单私测 | — | — | — | — | S25（另见 `04`） |
| Amberdata（独立公司） | 数据商 | — | 2026-06-02 被 Kaiko 收购 | — | — | — | — | — | S35 |
| flashbots/simple-arbitrage、paradigm artemis | MEV 模板 | 以太坊 | 停更 | 2024 | — | — | — | — | S25 |

---

## 2. 套利与类做市机会

本板块只收有硬证据的条目，并把各板块已有的机会用证据重新校准。

### 2.0 证据总览：钱流向了谁

| 证据 | 赢家 | 输家 | 对个人 bot 的含义 |
|---|---|---|---|
| Kalshi 7,210 万笔（S3） | maker +1.12% | taker −1.12% | 当 maker，不当 taker |
| Kalshi 2021 到 2023 年（S3） | taker +2.0% | 业余 maker −2.0% | 低成交量市场里，业余 maker 反而亏钱 |
| Polymarket 240 万用户（S4） | 前 1% 拿 76.5% 的利润 | 68.8% 的用户 | 赢家集中，赢家多用限价单 |
| Polymarket 290 万散户（S5） | 自动化账户 +2.468 亿 | 散户 −3.389 亿 | 机器整体赢人 |
| Polymarket bot 群体（二手） | bot 合计 +1.08 亿 | 73% 的 bot 钱包是亏的 | 写个 bot 不等于赚钱 |
| Polymarket 套利（S1） | 1 年 3,959 万，头部地址 201 万 | — | 套利真实存在，但前 10 名拿走很大一块 |
| NBA 盘口（S2） | 组合套利中位 101 bps | — | 平均每次 14.8 份，零售规模 |
| Hyperliquid 金库（S15，自测） | HLP 与少数金库 | TVL 至少 10 万美元的 75 个开放金库里 59% 的 `apr` 为负，名字带 neutral/arb/hedge/funding 的 9 个中位 −5.2%（2026-12-11 复查：这个数字不稳健，同口径重算只匹配到 4 个金库且中位为正，按名字匹配还会误中，勿引用。） | 名字带"中性"的金库样本太少，无法下结论 |
| Ethena（S13） | 2024 年 sUSDe 月均 APY 17.6% | 2026 年降到 4.3% | 大资金规模的资金费套利 ≈ 国债利率加 1 个百分点左右 |
| CEX-DEX MEV（S16） | 前 3 名 searcher 拿约四分之三 | 独家 searcher 有时净亏 | 不适合个人 |
| Aave 清算（S18） | SVR 拍卖回收几乎全部清算价值 | 清算人利润很薄 | 不适合个人 |

### 2.1 预测市场挂单做市，吃 taker 的系统性偏差（乐观税）加返佣〔id: pm-maker-1〕

**机制**
- 只挂限价单，不主动吃单。taker 群体系统性高估"YES"和低概率结果（longshot bias），maker 站在对面就有正的期望超额收益。
- 两条腿：一是被动成交赚的偏差和价差；二是 Polymarket 给 maker 的返佣（按市场拿 taker 费的 15% 到 25%，见 `01` 2.1）和流动性奖励。库存通过 merge（YES+NO 换回 1 pUSD）或反向挂单平掉。

**证据与数字**
- Becker 的 Kalshi 数据（S3）：maker 平均 +1.12%，taker −1.12%，未扣手续费；80 个价位上 taker 为负、maker 为正。按方向拆分，maker 买 YES 时 +0.77 个百分点，买 NO 时 +1.25 个百分点，差别很小（Cohen's d 约 0.02 到 0.03），说明 maker 的收益不是来自会预测，而是来自站在偏差流的对面。
- 分类别差距：Finance 只有 0.17 个百分点（接近有效），Sports 2.23，Crypto 2.69，娱乐、媒体、世界事件 4.79 到 7.32。**偏差最大的是情绪化、门槛低的类别**。
- Polymarket 方面：Akey 等（S4）发现赢家更多使用限价单，底部 95% 的用户有 56% 的交易发生在 10 美分以下或 90 美分以上。Becker 引用的 Reichenbach 与 Walther（2025，SSRN 5910522）对 Polymarket 也得出"maker 迁就偏差流，而不是预测得更准"的结论。
- 反面证据：2021 到 2023 年 Kalshi 低成交期，maker 平均 −2.0%。Becker 的解释是那时的 maker 是业余个人，被相对有信息的 taker 收割。2024 年第四季度成交从 3,000 万美元涨到 8.2 亿美元后，专业 maker 进场，方向才反转。

**[推算] 收益量级**
- 假设扣掉逆向选择后，每成交 1 美元仍有 0.5% 到 1% 的超额收益，资金每年周转 10 到 20 次，年化毛收益约 5% 到 20%，再加返佣。这只是量级估计，受逆向选择（新闻冲击时被聪明 taker 扫单）的影响极大，没有实测支撑。

**资金与基础设施**
- 1 千到 5 万美元够在几十个中小市场上双边挂单。需要：WebSocket 盯盘、按新闻事件自动撤单、库存与风险上限、merge/split 合约调用。用 v2 SDK（py-clob-client-v2 或 NautilusTrader 的 Polymarket 适配器）。
- 机房：都柏林或阿姆斯特丹（见 1.5，伦敦不能下新单；这两地前端被封，是否符合使用条款未核实）。做市需要快速撤单，但不需要微秒级。

**竞争**
- 大事件和主流体育：SIG、Jump、DRW、Wintermute、Kalshi 关联做市商都在（1.4）。
- 长尾市场：专业机构因为容量太小不来，这是个人的空间。但 Becker 的数据提示，长尾里如果 taker 是有信息的人，maker 就是被收割的一方。所以要挑"情绪化、taker 不专业"的类别（娱乐、世界事件、加密涨跌），避开 Finance 这类接近有效的类别。

**风险**
- 逆向选择：赛中、突发新闻时挂单被扫光。NBA 论文显示组合套利集中在比赛最后几分钟，说明那段时间盘口最乱（S2）。
- 结算争议：UMA 争议需要 4 到 6 天，"50/50"结算会让做市的库存同时贬值（`01`）。
- 法律：预测市场在中国大陆的赌博法律风险（1.7）。
- 平台规则变化：费率和返佣在 2026 年改过多次（`01` 第 3 节）。

**补贴**：Polymarket maker 返佣 15% 到 25%、流动性奖励、赞助奖励（见 2.3）。Kalshi 的 LIP 不给非美国用户（`01`）。

**评分**：60，置信度中。证据是硬的（数千万笔交易），但收益数字来自 Kalshi，Polymarket 国际站的同类拆分只有二手转述，且没有扣逆向选择后的实测。

**来源**：S3 S4 S5 S30，`01-pm-major.md` 2.1

### 2.2 NegRisk 与组合套利：真实存在，但容量是零售级〔id: pm-combo-2〕

**机制**：多结果市场 YES 合计不等于 1、赛中多个关联盘口之间的逻辑约束被违反。细节见 `01` 2.2 和 2.3。

**证据与数字**
- Saguillo 等（S1）：2024-04 至 2025-04 已实现利润合计 3,958.8 万美元，其中 NegRisk 多结果约 2,902 万；头部地址 200.96 万美元。
- Cheng 等（S2，2026-04）：NBA 单市场可执行套利只有 7 次，中位持续 3.6 秒；组合套利 290 次，中位收益 101 bps，76.9% 的机会平均只能成交 14.8 份。**[推算]** 14.8 套 × 约 1 美元 × 1.01% ≈ 每次 0.15 美元；290 次合计约 40 多美元。即使样本外放大十倍，也只是零售级。
- Saguillo 的样本期是零费率时代，2026 年 Polymarket 已经按 rate × p × (1 − p) 收 taker 费（`01`），不能外推。

**资金与基础设施**：资金要求低；全市场扫描加多腿同时下单；3.6 秒的窗口要求亚秒级响应。

**竞争**：大事件上头部地址有几千笔交易，明显是 bot（S1）。中小事件竞争较低，但容量也小。

**风险**：腿风险（只成交一部分就成了裸方向头寸）；augmented NegRisk 里 Other 定义会变；结算争议；taker 费吃掉薄利。

**补贴**：taker 返佣阶梯（`01`）。

**评分**：48，置信度中。机会存在已被证实，但扣费后的容量很小，适合当做市 bot 的附加模块，不适合当主业。

**来源**：S1 S2，`01-pm-major.md` 2.2

### 2.3 追逐新增的流动性奖励和赞助奖励〔id: pm-reward-3〕

**机制**：Polymarket 的流动性奖励按 maker 的报价质量（深度、价差、在线时长）在所有 maker 之间归一化分配；赞助奖励任何人都可以加，加了不能撤回（Polymarket 文档）。新奖励刚出现时，先到的 maker 分得多。

**证据与数字**
- Telonex（S7）：2026-02-17 某市场加了约 7 万美元赞助奖励，**几分钟内** maker 数从 302 翻倍到 639，前 5 名占比从 56.5% 降到 36.9%，深度变为 23.5 倍。2-18 新进场的 987 个钱包，盯市 PnL 中位数 +7.52 美元，56.6% 盈利；奖励之前就在的 maker 中位数 +30.10 美元，65.6% 盈利。
- 解读：奖励池会被瞬间稀释，单个 maker 的奖励份额与报价质量成正比。先到、报价稳定的 maker 赚得更多，但绝对金额很小（中位数几美元到几十美元）。

**资金与基础设施**：监控奖励变化（奖励配置接口），自动在新奖励市场上挂双边单；资金分散到多个市场。

**竞争**：极激烈，几分钟内翻倍。

**风险**：为拿奖励挂在中间价附近，被有信息的 taker 扫单；奖励计分规则在 Protocol V2 迁移期（2026-11-23 至 12-01）可能出问题（`01`）。

**补贴**：本身就是补贴。

**评分**：45，置信度中。证据只有一个市场的案例研究，作者是卖数据的厂商。

**来源**：S7，`01-pm-major.md` 2.1

### 2.4 Hyperliquid 对 CEX 的资金费溢价（中性对冲）〔id: fund-hlcex-4〕

**机制**：空 Hyperliquid 永续、多 Binance 或 Bybit 永续（或现货），收两边资金费的差。详细机制和 90 天自测数据见 `04` 2.1A。

**证据与数字**
- `04` 的自测：90 天里 15 个币中 14 个是 HL 资金费高于 Binance，主流币高 3 到 4 个百分点；但 15 个币的平均价差从第二个 30 天段的 6.6 个百分点降到最近 30 天的 2.6 个百分点。
- **拥挤的旁证**：He 等（S10）发现 2022 年后期现偏离缩小近 80%；Ethena 的 sUSDe 收益（S13，自测）2024 年月均 17.6%、2025 年 6.5%、2026 年 1 到 11 月 4.3%，Ethena TVL 从 2025-09 的约 145 亿美元降到 2026-11 的约 49 亿美元。BIS（S11）把 carry 的高点归因于"套利资本受摩擦限制"，这些摩擦在 2024 到 2026 年被 ETF、机构托管和 Ethena 大幅缓解。
- **横截面 carry 在 HL 上不灵**：Robot Wealth（S12）发现 2024 年以来 HL 上的资金费 carry 因子走平，价格变动持续抵消资金费。这和"同币跨所对冲"不是同一个策略，但提醒：只做一条腿的 carry 在 HL 上基本无效。

**[推算] 资金回报**
- 名义本金 N，两边各用 L 倍杠杆，占用资金约 2N/L（不含缓冲）。年化价差 s 对应的资金回报 = s × L / 2。
- 用最近 30 天的 2.6 个百分点、两边各 2 倍：资金回报约 2.6%；3 倍约 3.9%。都低于 sUSDe 的约 5%（2026-11），也低于国债利率。只有长尾币价差在 10 个百分点以上时才有意义，但长尾币的价差也最不稳定（`04` 回测显示"追近期价差"在两期里一期跑输）。
- Gate CrossEx 这类跨所统一保证金工具可以把"两边各押一份"的资金占用降下来，代价是把资金集中托管在一家 CEX（S32）。

**资金与基础设施**：东京 VPS；Hummingbot 有现成脚本 `v2_funding_rate_arb.py`（默认就是 Hyperliquid 加 Binance）（S27）。

**竞争**：Ethena、CEX 自带的"套利机器人"产品、量化基金、Hummingbot 用户。主流币极度拥挤。

**风险**：价差反转（SOL、LIT、AVAX 最近 30 天已经反向，`04`）；一条腿被清算或 ADL；提现与转账延迟（HL 提现到 Arbitrum 约 5 分钟、1 USDC 手续费，S54）；CEX 对手方风险；中国大陆居民在 Binance、Bybit 上的账户风险（1.6）。

**补贴**：HL maker 返佣阶梯（`04` 2.2）。

**评分**：40，置信度中高（数据扎实，结论是"已拥挤"）。

**来源**：S10 S11 S12 S13 S27 S32 S54，`04-perps-funding.md` 2.1A

### 2.5 Boros 加 CrossEx 锁定资金费价差（Pendle 官方开源工具）〔id: boros-crossex-5〕

**机制**：Boros 上两条腿把两家场所的浮动资金费换成固定利率；CrossEx 上两条永续腿（一所多、一所空）抵消浮动资金费。四条腿合起来锁定的是"两所固定利率之差"，到期前不受资金费波动影响（S31）。Boros 的 spread market（2026-10-15 上线，首批 BTC、ETH，Hyperliquid 对 Gate）见 `04` 2.5。

**证据与数字**：Pendle 2026-07 开源了这个工具，说明确实有人在做这个交易。**收益数字未查到**，工具没有附回测。

**资金与基础设施**：Boros 合约（Arbitrum）加 Gate CrossEx 账户；本地运行。

**竞争**：未查到。工具是开源的，会把价差压平。

**风险**：四条腿的执行风险；Boros 的 implied APR 保证金下限与清算；Gate 托管风险；CrossEx 的 KYC 和地区规则未核实；Boros OI 只有约 1.6 亿美元（`04`），深度有限。

**补贴**：未查到。

**评分**：33，置信度低。

**来源**：S31 S32，`04-perps-funding.md` 2.5

### 2.6 HLP 等协议金库：作为被动基准，而不是机会〔id: hlp-bench-6〕

**机制**：存 USDC 进 HLP，分享协议做市和清算接管的盈亏。这不是 bot 策略，但它是个人 bot 必须跑赢的基准：如果自己写的做市或清算 bot 赚不过 HLP，不如直接存 HLP。

**证据与数字（S15，2026-11-12 自测）**
- HLP TVL 1.497 亿美元，一个月前约 1.81 亿；接口 `apr` 字段 24.6%；近 30 天 PnL +216 万（按平均余额约 1.65 亿算，月化约 1.3%，年化约 16%）；历史累计 PnL 1.408 亿美元。
- `05` 引用 CoinGecko：2025-10-10 和 2026-01-31 两次大清算贡献了 HLP 历史总利润的约 41%，收益高度依赖极端行情。
- 对比用户金库：全部 9,478 个金库（含已关闭）里，开放且 TVL 至少 10 万美元的有 75 个，`apr` 的四分位数为 −14.6%、−1.8%、+29.3%，只有 41% 为正。名字含 neutral、arb、hedge、funding、delta、basis 的 9 个，中位 −5.2%。（2026-12-11 复查：这个数字不稳健，同口径重算只匹配到 4 个金库且中位为正，按名字匹配还会误中，勿引用。）

**资金与基础设施**：无。存款锁定 4 天。

**竞争**：不适用。

**风险**：HLP 曾因价格操纵事件出现坏账（`05` 列出了 JELLYJELLY、POPCAT 等事件）；收益集中在少数极端行情。

**补贴**：无管理费。

**评分**：30，置信度中（它是被动投资，不符合"bot 套利"的定义，评分只代表作为基准的参考价值）。`apr` 字段的计算口径没有在文档里找到 **[声明]**。

**来源**：S15，`05-perps-longtail.md`

### 2.7 Polymarket 对 Kalshi 跨所套利〔id: pm-xvenue-7〕

**机制**：同一事件在两家的价格不同时，一边买 YES、一边买 NO。细节见 `01`。

**证据与数字**
- SSRN 5331995（S9）：2024 大选期间 Polymarket 在价格发现上领先 Kalshi，"有经济上可观的套利机会"。只读到摘要，没有价差数字。
- 2026 年没有找到系统测量两所匹配价差的论文。从业者与 tracker 普遍说：高成交事件上的价差很少持续几个小时以上；3 美分的毛价差扣费后可能是 0（二手）。
- 结算不一致是这条的核心风险（见 2.10）。

**资金与基础设施**：两边各放一份资金；Kalshi 需要 KYC 加国际入金。

**竞争**：DRW 明确把跨平台套利作为目标（S21）；SIG、Jump 两边都在。

**风险**：结算规则不一致；资金锁到结算；Kalshi 对中国、新加坡、台湾、英国等 55 国封锁。如果你是中国大陆居民，这条不可做。

**补贴**：无。

**评分**：28，置信度中。

**来源**：S9 S21 S42，`01-pm-major.md`

### 2.8 DeFi 借贷清算（Aave 类）〔id: liq-aave-8〕

**机制**：抵押率跌破阈值时替借款人还债，拿清算奖金。

**证据与数字**
- LlamaRisk（S18）：Aave V3 Ethereum Core 2025-04 至 2026-06 共 14,006 次清算、约 10.5 亿美元抵押品。2025-10 起 Chainlink SVR 拍卖覆盖几乎全部清算价值，WBTC、WETH、wstETH 上 Aave 自己拿到约每美元清算额 173 bps，清算人的利润"很薄"。
- 二手说法（来源不明，未核实）：2025 年以来以太坊三大借贷协议的清算利润约 2.076 亿美元，前 5 个 bot 拿走约 87%。

**资金与基础设施**：闪电贷可以解决资金问题；关键是 gas 竞价和私有订单流。

**竞争**：极激烈，并且清算价值正在被协议通过拍卖收回。

**风险**：gas 战失败的成本；合约风险。Hyperliquid 上清算先打盘口，只有盘口接不住时才由 HLP 接管，个人没有直接清算的入口（`05` 2 节）。

**补贴**：无。

**评分**：15，置信度中。

**来源**：S18，`05-perps-longtail.md`

### 2.9 CEX-DEX 与链上 MEV 套利〔id: mev-9〕

**机制**：链上 AMM 价格滞后于 CEX，searcher 在区块里抢先成交，通过 builder 打包。

**证据与数字**：19 个 searcher 在 2023-08 至 2025-03 提取约 2.338 亿美元，前 3 名约占四分之三；独家 searcher 把大部分收入交给关联 builder，有时净亏（S16）。早期研究发现两个 searcher 占近一半成交（S17）。二手来源：2026 年约 92% 的 MEV-Boost 区块来自三家 builder，searcher 常把 90% 以上的毛收入付给 builder。

**资金与基础设施**：需要 CEX 侧的低延迟执行、链上库存、和 builder 的关系。

**竞争**：寡头垄断。

**风险**：几乎全部利润付给 builder。

**补贴**：无。

**评分**：8，置信度高（结论是不适合个人）。

**来源**：S16 S17

### 2.10 假套利与隐性成本清单（不是机会，是陷阱）

1. **结算规则不一致**（跨所套利的头号杀手）
   - 2026-03 美以打击伊朗事件：Kalshi 的"Khamenei 下台"合约有"死亡例外条款"，哈梅内伊死亡确认后停止交易、按事件前最后成交价结算，而不是 YES 全额兑付；Kalshi 事后退还手续费并补足净亏损（S50）。如果另一边在 Polymarket 上有对应的反向头寸，两条腿的兑付就不是镜像的。
   - 2026-02-08 超级碗中场秀（Cardi B）市场：两家给出了相反的结算（二手，原文 403 未读到）（S51）。
   - 2024 年政府停摆：二手来源称 Polymarket 结算为 YES，而实际没有停摆，Kalshi 结算为 NO（S51，未核实）。
   - 应对：逐字比对两边的规则（数据源、截止时间、平局、"死亡或战争"例外），不要只按标题匹配。
2. **腿风险**：NBA 单市场机会中位只持续 3.6 秒（S2）；一边成交、另一边没成交，就留下裸方向头寸。
3. **"成交量"高估容量**：Polymarket 的朴素成交量把交易内的 mint/burn 算了进去，2024 大选 10 月高估约 2.45 倍，在薄而新的市场里最严重（S8）。用成交量估算可做容量会严重高估。
4. **手续费吃掉价差**：Polymarket taker 费 rate × p × (1 − p)，Kalshi 0.07 × C × P × (1 − P)（`01`）。3 美分的毛价差扣两边 taker 费后常常归零。
5. **资金占用与机会成本**：预测市场资金锁到结算，UMA 争议延迟 4 到 6 天；资金费对冲两边各押一份保证金，资金回报只有名义价差的 L/2 倍（2.4）。基准是 sUSDe 约 5%（2026-11，S13）。
6. **提现与跨链延迟**：Hyperliquid 提现到 Arbitrum 约 5 分钟、1 USDC 手续费；到以太坊主网要再桥接，约 20 到 60 分钟（S54，二手）。CEX 会在行情剧烈时暂停某链提现。需要再平衡的策略要按"最慢一环"估算。
7. **价格收敛风险被忽视**：资金费套利的收益里，价格收敛的部分可能比资金费本身更大（He 等，S10）；在 HL 上做单腿 carry，价格变动持续抵消资金费（S12）。
8. **自称的收益截图**：媒体流传的"313 美元一个月变 41.4 万美元"之类说法，是 2026-01 加 taker 费之前的、自称且未核实的数字（`01` 第 3 节）。Galaxy 的数据显示 bot 群体整体赚钱，但二手报告称 73% 的 bot 钱包是亏的。
9. **"市场中性"金库未必中性（所依据的数字已失效，见括注）**：HL 上名字带 neutral、arb、hedge 的 9 个大金库中位 `apr` −5.2%（S15）。（2026-12-11 复查：这个数字不稳健，同口径重算只匹配到 4 个金库且中位为正，按名字匹配还会误中，勿引用。）
10. **恶意开源 bot（安全风险）**：2026 年出现了大量伪装成 Polymarket 交易或套利 bot 的恶意仓库和 npm 包。例如 OSV 收录的 `polymarket-bot`（MAL-2026-4211，2026-05-21 发布）会读取 `.env` 里的 `PRIVATE_KEY` 发给攻击者，是 9 个包的协同攻击之一；SlowMist 2026-07-01 预警的假套利 bot 把恶意代码藏在依赖 `clob-client-math` 里；还有被劫持的 GitHub 组织用机器人刷 star、删除受害者的警告 issue（S53）。原则：只用官方组织的 SDK；新代码先在没有私钥的环境里读一遍；交易用的热钱包只放必要资金；API key 与提现权限分离。

### 2.11 不属于套利，已排除

- **内幕交易**：2026-02 美国打击伊朗前，Bubblemaps 发现 6 个新账户押注"2-28 前美国打击"赚了约 100 万美元，有人在德黑兰爆炸前几小时买入（S50）。利用非公开信息下注不属于套利，已排除。
- **对敲刷量、刷积分或奖励**：自己和自己成交来骗取奖励或空投，属于刷量，已排除。
- **价格操纵与预言机操纵**：例如通过操纵薄盘口价格让 HLP 接下坏仓位（`05` 列出的 JELLYJELLY、POPCAT 等事件），属于市场操纵，已排除。

---

## 3. 已失效的机会

1. **Polymarket 15 分钟加密市场的零费延迟套利**：2026-01 初开始收 taker 费，费用在 50% 附近最高，正好是延迟策略最活跃的价位；2026-03-06 扩展到所有加密时间框架（S52，`01`）。
2. **Polymarket 500 ms taker 延迟窗口的纯延迟套利**：约 2026-02-18 被移除，之后延迟改为 250、50、150 ms（`01`）。
3. **Polymarket CLOB v1 和基于它的全部开源 bot**：2026-04-28 v1 签名订单失效，官方 v1 SDK 2026-05 归档，Polymarket/agents 停在 2024（S25）。网上的旧教程和旧仓库都不能直接用。
4. **在伦敦机房跑 Polymarket bot**：英国在前端和 API 上都是 close-only（S40）。
5. **Drift 的 keeper 与清算 bot**：Drift 2026-04-01 被盗约 2.85 亿美元，官方 keeper 仓库归档（S25，`04`）。
6. **2024 年那种高资金费 carry**：sUSDe 月均 APY 从 2024-03 的 37.7% 降到 2026 年的 3.5% 到 5%；Ethena 的基差头寸 2026-03 比峰值少 85% 以上（S13 S14）。
7. **Binance 期现偏离套利的"老红利"**：2022 年后平均偏离缩小近 80%（S10）。
8. **Hyperliquid 上的横截面资金费 carry**：2024 年初以来走平（S12）。
9. **Aave 清算奖金**：2025-10 起被 SVR 拍卖回收几乎全部（S18）。
10. **UMA 开放提案赚奖励**：2025-08 起只允许白名单地址（`01`）。
11. **"在低成交量预测市场当业余 maker"**：Kalshi 2021 到 2023 年的数据里这类 maker 平均 −2.0%（S3）。这条不是被"堵上"的，而是提醒低流动性本身不等于机会。
12. **MEV 模板 bot**（simple-arbitrage、artemis）：2024 年起停更，模板策略早已没有竞争力（S25 S16）。

---

## 4. 未能核实的内容

1. SSRN 6443103（Akey 等）和 SSRN 5331995 的全文：SSRN 返回 403，只用了摘要和二手转述。
2. "Polymarket H1 2026 报告"（bot 占 5.9% 钱包、27% 盈利、1.08 亿美元）的原始出处。
3. Polymarket 国际站 KYC 推进到了什么程度（只知道 2026-05 时用于"少数用户的 beta 产品"）。
4. Hyperliquid、OKX、Binance 当前条款里对中国大陆的原文表述；Bybit 服务协议 11.3 条只有二手来源。
5. Gate CrossEx 的 KYC、地区限制和费率。
6. 《治安管理处罚法》对个人参与境外赌博或预测市场的具体条款与处罚幅度；预测市场在中国是否会被认定为赌博，没有判例。
7. 境外加密收益在中国的所得类别与税率（20% 只是常见说法）；中国大陆是否承诺 CARF。
8. Dune、DefiLlama Pro 的具体价格（页面未渲染或 403）；Laevitas、Velo 的 API 价格只有二手来源。
9. Hyperliquid 官方关于 API 延迟的文档页（404）；`stats-data` 接口里 `apr` 字段的计算口径。
10. Kalshi 关联做市 5% 上限是否已被 CFTC 采纳。
11. 二手来源"2025 年以来清算利润 2.076 亿美元、前 5 个 bot 拿 87%"的原始数据。
12. Polymarket 上做市商钱包层面的奖励集中度（只有 Telonex 的单市场案例）。
13. 2026 年 Solana（Jito）MEV 和 searcher 竞争的数据。
14. X、Discord、Telegram 上需要登录才能看的从业者讨论（本次没有登录）。

**附：对抗式自查记录**
- 攻击"maker 一定赚钱"：Becker 的数字未扣手续费、来自 Kalshi，而且早期反向。已在 2.1 写明，并把评分压到 60。
- 攻击"HL 金库数据说明中性策略不赚钱"：样本只有 9 个，`apr` 口径未知，可能是近 30 天年化。已标 [声明]，只作旁证。（2026-12-11 复查：这个数字不稳健，同口径重算只匹配到 4 个金库且中位为正，按名字匹配还会误中，勿引用。）
- 攻击"sUSDe 代表资金费套利收益"：sUSDe 收益还包括稳定币和国债收益、储备金补贴，而且只算质押者份额。它代表的是"大资金规模的资金费套利净收益"，不代表小币种的价差。已在 2.4 区分。
- 攻击"伦敦不能部署"：官方 geoblock 文档把 GB 列为前端加 API close-only，结论撑住。但都柏林、阿姆斯特丹只限前端，这一点可能随监管变化，已注明。
- 攻击"中国居民的法律结论"：没有找到把个人交易境外虚拟货币衍生品本身定为违法的条款（预测市场若被认定为赌博，个人参与可能受治安处罚，见 1.7(c)），所以没有写"违法"，只写了能确认的三类风险，推断部分已标注。
- 没撑住、已修正：最初想把 HLP 列为高分机会，但它是被动投资，不符合"bot 套利"的定义，改为"基准"并降到 30 分。

---

## 5. 来源列表

- S1 Saguillo、Ghafouri、Kiffer、Suarez-Tangil，"Unravelling the Probabilistic Forest"，arXiv 2508.03474（AFT 2025）：https://arxiv.org/abs/2508.03474 ；Flashbots 论坛讨论：https://collective.flashbots.net/t/arbitrage-in-prediction-markets-strategies-impact-and-open-questions/5198 （数字转引自 `01-pm-major.md`）
- S2 Cheng、Yang、Zou，"Arbitrage Analysis in Polymarket NBA Markets"，arXiv 2605.00864（2026-04-22）：https://arxiv.org/abs/2605.00864
- S3 Becker，"The Microstructure of Wealth Transfer in Prediction Markets"：https://www.jbecker.dev/research/prediction-market-microstructure （通过 r.jina.ai 读取，2026-11-12）；Reichenbach 与 Walther（2025）：https://ssrn.com/abstract=5910522
- S4 Akey、Grégoire、Harvie、Martineau，"Who Wins and Who Loses in Prediction Markets?"，SSRN 6443103：https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6443103 （403）；二手：https://www.pymnts.com/markets/2026/most-polymarket-users-lose-money-as-top-accounts-win-big ；https://gigazine.net/gsc_news/en/20260525-polymarket-win-or-lose/
- S5 Galaxy Research 散户报告（Crypto Briefing 转述，2026-10-01）：https://cryptobriefing.com/galaxy-research-polymarket-retail-losses/
- S6 Bloomberg 钱包分析（KuCoin 转 BlockBeats，2026-04-29）：https://www.kucoin.com/news/flash/most-polymarket-traders-report-losses-while-a-small-group-of-bots-earns-131m
- S7 Telonex，赞助流动性奖励案例：https://telonex.io/research/sponsored-liquidity-rewards-jesus-market ；Polymarket 流动性奖励文档：https://docs.polymarket.com/market-makers/liquidity-rewards
- S8 Tsang、Yang，"The Anatomy of a Blockchain Prediction Market"，arXiv 2603.03136：https://arxiv.org/abs/2603.03136
- S9 "Price Discovery and Trading in Modern Prediction Markets"，SSRN 5331995：https://papers.ssrn.com/abstract=5331995
- S10 He、Manela、Ross、von Wachter，"Fundamentals of Perpetual Futures"，arXiv 2212.06888 v7：https://arxiv.org/abs/2212.06888 ；HTML：https://arxiv.org/html/2212.06888v7
- S11 Schmeling、Schrimpf、Todorov，"Crypto carry"，BIS WP 1087：https://www.bis.org/publ/work1087.htm
- S12 Robot Wealth Edge Alchemy，"Hyperliquid Carry Looks Trendy"（2025-09-14）：https://edgealchemy.robotwealth.com/p/hyperliquid-carry-looks-trendy
- S13 DefiLlama 接口（作者 2026-11-12 拉取）：sUSDe 池 https://yields.llama.fi/chart/66985a81-9c51-46ca-9977-42b4fe7bc6df ；Ethena TVL https://api.llama.fi/protocol/ethena-usde
- S14 Ethena 部署资金下降（The Defiant、Messari，2026-03）：https://thedefiant.io/news/research-and-opinion/ethena-s-deployed-capital-slumps-as-demand-for-leverage-dries-up ；https://messari.io/report/ethena-s-next-act
- S15 Hyperliquid 公开接口（作者 2026-11-12 拉取）：POST https://api.hyperliquid.xyz/info （`vaultDetails`，HLP 地址 0xdfc24b077bc1425ad1dea75bcb6f8158e10df303）；https://stats-data.hyperliquid.xyz/Mainnet/vaults
- S16 Wu、Sui、Thiery、Pai，"Measuring CEX-DEX Extracted Value and Searcher Profitability"，arXiv 2507.13023：https://arxiv.org/html/2507.13023v3 ；AFT 2025：https://drops.dagstuhl.de/storage/00lipics/lipics-vol354-aft2025/html/LIPIcs.AFT.2025.26/LIPIcs.AFT.2025.26.html
- S17 Heimbach 等，"Non-Atomic Arbitrage in Decentralized Finance"，arXiv 2401.01622：https://arxiv.org/pdf/2401.01622.pdf
- S18 LlamaRisk，Aave 清算协议费提案分析（2026-08-12）：https://governance.aave.com/t/arfc-liquidation-protocol-fee-increase-for-wbtc-weth-and-wsteth-on-aave-v3-ethereum-core/25470
- S19 The Block，Wintermute 进入预测市场（2026-05-29）：https://www.theblock.co/post/403029/wintermute-extends-trading-infrastructure-into-prediction-markets
- S20 Crypto Briefing，Jump Trading 加码预测市场（2026-07-16）：https://cryptobriefing.com/jump-trading-prediction-markets-wall-street/
- S21 Finance Magnates，华尔街量化进入预测市场（2026-01-14）：https://www.financemagnates.com/fintech/wall-street-quants-move-into-prediction-markets-to-hunt-for-arbitrage-not-to-bet
- S22 Kalshi 关联交易 5% 上限（SCCG，2026-10-07）：https://sccgmanagement.com/sccg-articles/2026/10/07/kalshi-proposes-5-percent-quarterly-cap-on-affiliate-trading-to-address-cftc-conflict-rules/ ；CFTC 对做市与返佣计划的审查：https://www.financemagnates.com/forex/cftc-puts-prediction-market-rewards-under-the-microscope/
- S23 Hyperinsight 监测 Wintermute 与 Auros 亏损（KuCoin 转 ChainCatcher，2026-04-29）：https://www.kucoin.com/news/flash/market-volatility-hits-hyperliquid-s-key-market-makers-wintermute-and-auros-global-report-losses
- S24 Bitwise HL ETF 做市商：https://crypto.jobs/news/bitwise-expands-hyperliquid-etf-trading-infrastructure-with-new-market-maker-partnerships ；前 450 钱包分析（二手）：https://www.kucoin.com/blog/top-market-makers-altcoins-2026
- S25 GitHub API（作者 2026-11-12 拉取）：https://api.github.com/repos/{owner}/{repo} 。涉及仓库：hummingbot/hummingbot、nautechsystems/nautilus_trader、ccxt/ccxt、Polymarket/*（py-clob-client、clob-client、rs-clob-client、py-clob-client-v2、clob-client-v2、rs-clob-client-v2、py-sdk、ts-sdk、agents、polymarket-cli、polymarket-us-python）、hyperliquid-dex/hyperliquid-python-sdk、hyperliquid-dex/hyperliquid-rust-sdk、nktkas/hyperliquid、elliottech/lighter-python、drift-labs/keeper-bots-v2、flashbots/mev-boost、flashbots/simple-arbitrage、paradigmxyz/artemis、freqtrade/freqtrade、jesse-ai/jesse、pmxt-dev/pmxt、godzilla-foundation/godzilla-community
- S26 NautilusTrader 集成列表：https://nautilustrader.io/docs/latest/integrations
- S27 Hummingbot 连接器列表：https://hummingbot.org/exchanges/ ；资金费套利脚本：https://github.com/hummingbot/hummingbot/blob/master/scripts/v2_funding_rate_arb.py
- S28 ccxt README：https://github.com/ccxt/ccxt
- S29 pmxt：https://github.com/pmxt-dev/pmxt
- S30 Jon-Becker/prediction-market-analysis：https://github.com/Jon-Becker/prediction-market-analysis
- S31 Pendle arbitrage-with-crossex：https://github.com/pendle-finance/arbitrage-with-crossex
- S32 Gate CrossEx API 文档：https://www.gate.com/docs/developers/crossex/en/
- S33 Coinglass 价格页（2026-11-12 读取，黑五价）：https://www.coinglass.com/pricing
- S34 Tardis.dev 价格：https://tardis.dev/#pricing
- S35 Kaiko 收购 Amberdata（2026-06-02）：https://kaiko.com/news/kaiko-acquires-amberdata-in-landmark-digital-asset-data-consolidation
- S36 Laevitas（Bullish 期权数据，2026-05）：https://www.bullish.com/news-insights/bullish-options-data-now-live-on-laevitas-and-the-block ；Velo（OpenBB，2026-06-26）：https://openbb.co/blog/velo-brings-digital-assets-market-data-to-OpenBB/
- S37 Dune 价格页：https://dune.com/pricing
- S38 Glassnode Latency Monitor：https://latency.glassnode.com/prediction-markets/about ；Hyperliquid 成交延迟：https://latency.glassnode.com/hyperliquid/fill-latency ；报道：https://invezz.com/news/2026/03/30/hyperliquid-traders-in-tokyo-gain-200ms-edge-over-global-rivals/
- S39 ccxt 博客"How far is your exchange?"（2026-07-16）：https://docs.ccxt.com/blog/how-far-is-your-exchange
- S40 Polymarket geoblock 文档：https://docs.polymarket.com/developers/CLOB/geoblock ；爱尔兰封锁报道：https://www.irishexaminer.com/news/courtandcrime/arid-41883400.html
- S41 Cointelegraph，Polymarket KYC 报道与澄清（2026-05-27/28）：https://cointelegraph.com/news/polymarket-kyc-sanctions-insider-trading-prediction-markets
- S42 Kalshi 国际准入（转引 `01` S32、S33）：https://help.kalshi.com/en/articles/14026044-international-access-eligibility
- S43 Hyperliquid 受限地区（二手）：https://www.datawallet.com/crypto/hyperliquid-supported-and-restricted-countries
- S44 Binance 2021 限制中国用户：https://www.theblock.co/news/markets/2021-10-13-binance-halt-china-crypto-yuan-otc-120367 ；Bybit 受限地区（二手）：https://www.coinperps.com/learn/bybit-restricted-countries ；OKX（二手）：datawallet 中文页（原链接路径乱码，已移除）
- S45 汉坤律师事务所 42 号文解读：https://www.hankunlaw.com/portal/article/index/cid/8/id/16251.html ；中伦：https://www.zhonglun.com/research/articles/55699.html ；虎嗅：https://www.huxiu.com/article/4856696.html
- S46 光明网（2026-07-05）：https://m.gmw.cn/2026-07/05/content_1304520512.htm
- S47 最高人民法院跨境赌博调研与典型案例：https://www.court.gov.cn/zixun/xiangqing/409222.html ；中新网（刑法修正案十一）：https://www.chinanews.com/gn/2021/02-23/9416837.shtml
- S48 财新，境外所得征管范围（2026-01-17）：https://www.caixinglobal.com/2026-01-17/china-limits-offshore-tax-push-to-recent-years-102404665.html ；EY 2025 税务提示：https://www.ey.com/content/dam/ey-unified-site/ey-com/zh-cn/technical/china-tax-alerts/documents/ey-hr-tax-alert-2025001-zh.pdf ；Bloomberg Tax：https://news.bloombergtax.com/daily-tax-report/china-intensifies-tax-crackdown-on-vast-wealth-stashed-overseas
- S49 CARF：https://cointelegraph.com/news/crypto-tax-data-carf-oecd-begins ；https://www.vixio.com/insights/pc-crypto-firms-48-jurisdictions-face-new-tax-reporting-rules-under-oecd
- S50 Finance Magnates，伊朗事件与 Kalshi 死亡例外条款（2026-03-02）：https://www.financemagnates.com/cryptocurrency/us-military-action-against-iran-exposes-split-between-polymarket-and-kalshi-models
- S51 结算分歧案例（二手）：https://www.gamblinginsider.com/news/110468/kalshi-polymarket-cardi-b-halftime-settlement-cftc-complaint （403）；https://michaellwy.substack.com/p/prediction-markets-cant-agree-on
- S52 The Block，Polymarket 15 分钟市场加 taker 费：https://www.theblock.co/post/384461/polymarket-adds-taker-fees-to-15-minute-crypto-markets-to-fund-liquidity-rebates
- S53 OSV MAL-2026-4211：https://osv.dev/vulnerability/MAL-2026-4211 ；copy-trading bot 恶意代码：https://www.kucoin.com/news/flash/polymarket-copy-trading-bot-project-found-to-contain-malicious-code-stealing-private-keys ；Corgea 通报：https://corgea.com/advisories/malware/GHSA-9x4c-gq65-ggmc
- S54 Hyperliquid 提现（Chainstack 文档）：https://docs.chainstack.com/reference/hyperliquid-exchange-withdraw ；以太坊主网时长（二手）：https://onekey.so/blog/ecosystem/hyperliquid-withdrawal-limits-times/
- S55 Hyperliquid 官方工具列表：https://hyperliquid.gitbook.io/hyperliquid-docs/builder-tools/hypercore-tools
- S56 polymarketanalytics 评测：https://www.bonus.com/prediction-markets/tools/polymarket-analytics/ ；Arkham Elo：https://news.bitcoin.com/arkham-intelligence-ranks-polymarket-traders-by-skill-top-forecaster-hits-66-1-win-rate/
- S57 Kalshi 散户亏损与关联做市争议（倡导与批评性报道）：https://prospect.org/2026/08/26/house-always-wins-kalshi-prediction-markets/
- S58 Prediction Arena，arXiv 2604.07355：https://arxiv.org/abs/2604.07355
- S59 财新 USDC 结算风险（老虎转载）：https://www.itiger.com/news/2626168927 ；韩国警方调查：https://www.kucoin.com/news/flash/south-korean-police-investigate-polymarket-users-for-illegal-gambling ；亚洲监管综述：https://cointelegraph.com/features/prediction-markets-testing-legal-limits-asia
- 板块交叉引用：`01-pm-major.md`、`04-perps-funding.md`、`05-perps-longtail.md`、`06-options-vol.md`
