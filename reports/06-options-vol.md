# 期权、二元期权与波动率产品

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-12（调研开始日 2026-11-11；所有数字标注数据日期，来源编号见第 5 节）。
> 一句话结论：期权板块里，"纯 taker 静态套利"（跨 CEX 的 IV 差、看涨看跌平价、日历和蝶式边界、跨所延迟）已有公开实测证明在零售费率下赚不到钱；还活着、个人 bot 有机会的方向有三类。第一类是**跨品类定价楔子**：预测市场和事件合约上的价格类二元合约，尤其是"触及"类和远期尾部合约，系统性高于期权隐含价格，两篇 2026 年论文都有实测，要挂单并在期权上对冲才吃得到。第二类是**新兴、低流动性期权场所的挂单做市**：Derive 的山寨币期权、HIP-4 二元、Hypercall、Paradex、Pacifica、Deribit 的 0 maker 费日期权等，都有官方补贴或零费，但要能自己定价和对冲。第三类是**清算和 keeper 角色**，比如 Derive V3 的清算荷兰拍卖。DOV 周度拍卖、老一代期权 AMM 和 Squeeth 这几条路已经基本死掉。

---

## 0. 读前必看：评估口径与关键假设

- 评估口径（预先设定）：个人、无美国身份、资金 1 千到 5 万美元、能写代码。不因准入受限删掉场所，只如实记录准入条件。
- **[假设]** 本文不预设读者的居住地。地区限制差异很大：Deribit 的官方限制名单（S7，页面显示"1 个月前更新"）**不含中国大陆**，但含美国、加拿大、日本、英国零售、阿联酋零售、俄罗斯等。Polymarket 国际站和 Kalshi 的限制名单见 `01-pm-major.md`：Polymarket 的名单里没有 CN，Kalshi 的限制名单包括 CN、SG、TW、GB、CA 等 55 国。Derive 条款禁止美国人、澳大利亚税务居民、安大略居民和被制裁人士（S14）。OKX Event Contracts 不对美国、英国、EEA 开放（S53）。凡是机会依赖某个场所，都默认"读者所在地不在该场所的限制名单内"。
- **[声明]** 用 VPN 绕过地理限制违反这些场所的条款（Derive 条款 3.1(e) 写明禁止 VPN 和代理，S14），可能导致资金冻结。本文不把它当可行路径。
- 术语：IV 指隐含波动率；PCP 指看涨看跌平价（put-call parity）；digital 指数字（二元）期权；one-touch 指触及期权；DOV 指 DeFi 期权金库；RFQ 指询价。
- 数学式一律纯文本，例如 `二元价格 ≈ [C(K−h) − C(K+h)] / (2h)`、`Polymarket taker 费 = 0.07 × p × (1 − p)`（加密类目，见 01 报告）。
- 数据口径：DefiLlama 的"premium volume"按期权费计，"notional volume"按标的名义计，两者差 10 到 50 倍，表里分别注明。

---

## 1. 场所与产品清单

### 1A. 中心化期权所与传统市场期权

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Deribit**（2025-08 起归 Coinbase） | CEX 期权、期货、永续、DVOL 期货 | 中心化；BTC、ETH 反向期权；USDC 线性期权（BTC、ETH、SOL、XRP、HYPE、AVAX、TRX） | 活跃 | 2026 上半年期权成交份额 49.3%，2026-06 单月降到 41.8%，持仓量份额 80.5%（CoinGlass 口径，ChainCatcher 2026-08-03）。2026-04-25 BTC 期权 OI 269 亿美元（Volmex 数据，二手）。DefiLlama 记录的 CEX 储备约 35.2 亿美元（2026-11-12） | 标准档期权 maker 3bps、taker 3bps，按标的计，封顶为期权费的 12.5%。VIP1（10 万 USDC 权益）2.5/2.5。**线性日期权 maker 0bps，所有档位都适用，期限 2026-11-10 至 2027-01-31**。行权交割费 0.015%（日期权免）。组合单按方向免掉较少一边的费用。大宗交易 3bps。期权清算费 min(0.19%, 25%×期权价) | 中心化订单簿、Block RFQ、组合单，有 MMP | 有公开的 JSON-RPC WS/HTTP API，API 本身免费 | 必须 KYC；限制名单含美、加、日、英零售、阿联酋零售、巴拿马零售、俄、白俄等，不含中国大陆 | S6 S7 S8 S9 S10 S67 |
| **Bybit 期权** | CEX USDT 期权；另有 TradFi 期权（SpaceX、NVIDIA 等，基于自有永续） | 中心化 | 活跃 | 2026 上半年份额 22.4%，2026-06 为 27.7%；ETH 期权份额 38.0%，排第一；OI 从 2026-01 的 15.4 亿美元涨到 2026-06 的 17.7 亿美元（ChainCatcher） | 非 VIP maker 0.02%、taker 0.03%，单张封顶为期权价的 7%。交割费 BTC、ETH 0.015%，SOL、MNT、XRP、DOGE 0.02%，封顶 12.5%，日期权免。清算费 0.2% | 订单簿；另有 RFQ、Position Builder、价差交易 | 有 V5 API（未在本轮细读） | 需 KYC；限制名单未在本轮核实（官方页抓取失败） | S9 S19 |
| **OKX 期权** | CEX 期权 | 中心化 | 活跃 | 2026 上半年份额 13.3%（ChainCatcher） | **来源冲突**：一说 maker 和 taker 都是 0.03%，一说 maker 0.02%、taker 0.05%；行权费 min(0.02%×名义, 12.5%×结算价值)，日期权免（第三方镜像页） | 订单簿 | 有 V5 API | 需 KYC；限制名单未在本轮核实 | S9 S61 |
| **Binance 期权** | CEX 欧式 USDT 期权；2026 年新增黄金、白银期权（经 ADGM 主体） | 中心化 | 活跃 | 2026 上半年份额 13.4%（ChainCatcher） | **来源冲突**：maker 0.02%、taker 0.03% 或 0.04%；2024 年官方档位为 0.03/0.03；黄金白银期权上线促销是 maker 0、taker 0.02%；费率封顶比例未查到（某开源研究假设为 10%，未核实） | 订单簿 | 有 API | 需 KYC；限制名单未核实 | S9 S45 S60 |
| **Bullish 期权** | CEX BTC 期权（USDC 结算，欧式） | 中心化 | 2025-10 上线 | 2026-01 底 OI 约 40 亿美元；2026-04 超过 60 亿美元，全球第二，仅次于 Deribit；累计成交超过 90 亿美元（Cryptobriefing 2026-06-22） | 未查到 | 订单簿；接入 Ripple Prime 等主经纪商 | 未查到公开散户 API | 疑似以机构为主，未核实 | S59 |
| **CME 比特币期权**（含 SOL、XRP 期货期权） | 受监管期货期权 | 中心化 | 活跃 | BTC 期权成交份额约 1.7%（ChainCatcher，2026 上半年） | 交易所费用加 FCM 佣金，未查 | 订单簿 | 经 FCM 或券商接入 | 经券商 KYC；非美个人能否开通取决于券商 [假设] | S9 |
| **IBIT 期权**（美股 ETF 期权，Nasdaq ISE、Cboe、NYSE Arca、MIAX 等） | ETF 美式期权，实物交割 ETF 份额 | 中心化 | 活跃；2026 年持仓限额从 25 万张提高到 100 万张（Nasdaq 2026-04 获批，NYSE Arca 2026-07-15 生效，Cboe 和 MIAX 2026-05） | 2026-04-25 OI 276.1 亿美元，超过 Deribit（Volmex 数据，二手）；另一来源说 2026-01 占全球 BTC 期权 OI 的 52%（Checkonchain） | 券商佣金加交易所费用 | 美股期权订单簿，只在美股交易时段开盘 | 券商 API（例如 IBKR） | 通过美国券商开户；非美个人通常可以开户，需要期权权限 [假设，未逐家核实] | S10 S56 S57 S58 |
| **Delta Exchange、Coincall、Gate、Bitget 等小型 CEX 期权** | CEX 期权 | 中心化 | 未逐个核实 | 未查到 | 未查到 | 订单簿 | 未查到 | 未查到 | 有一篇 2026 年 IEEE 会议论文以 Delta Exchange 的 PCP 偏离为题，本轮只查到标题 |
| **KuCoin 期权** | CEX 期权 | 中心化 | 2025-12-24 发布"期权交易服务更新"公告，**内容没能打开，是否关停未核实** | — | — | — | — | — | S68 |

### 1B. 链上订单簿、RFQ 型期权（"新一代"）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Derive**（原 Lyra） | 链上期权、永续、现货；可创建无许可金库 | V3：交易所与链合并为一个 ZK 应用，直接结算到以太坊 L1（V2 是自有的 Derive Chain）；有 HyperEVM 桥 | 活跃，是链上期权的绝对龙头 | 期权名义成交 30 天 32.6 亿美元，期权费 30 天 1.139 亿美元（DefiLlama "Derive V3 Options"，截至 2026-11-11）。TVL 1.629 亿美元（2026-11-12）。OAK 说 2026-08 月成交 19.2 亿美元，创历史新高（两者口径和时段不同） | 普通用户期权 maker 0.01%、taker 0.03%（docs）。做市计划最高档 maker −0.005%（返佣）、taker 0.0075%。RFQ 有 maker 和 taker 折扣 | CLOB 加 RFQ（多腿原子成交），组合保证金（PM2），有 MMP 和断线自动撤单；清算用荷兰拍卖 | JSON-RPC over WS/HTTP（api.derive.xyz/v3），session key，EIP-712 签名；V3 起首笔充值自动建户，可以完全程序化 | 条款禁止美国人、澳大利亚税务居民、安大略居民、被制裁人士，禁止用 VPN；平台本身不强制 KYC（部分金库可能要） | S1 S2 S3 S11 S12 S13 S14 S15 S39 |
| **Paradex Options**（Paradigm 系） | 永续期权（无到期，用资金费替代时间价值）加日期期权 | Paradex 自有链（Starknet 系 appchain） | 活跃；2025-04 永续期权全面开放；2026-09 中旬接入 Paradigm RFQ | 期权 OI 在接入 RFQ 后涨 2.6 倍到 2.02 亿美元；公开上线初期日名义成交 1,450 万到 1,760 万美元（Cryptobriefing 2026-09-19）。DefiLlama 记 30 天名义成交 2.682 亿美元，30 天期权费 768 万美元（截至 2026-11-11） | 散户 maker 0、taker 0；Pro（API、RPI）maker 和 taker 都是 0.01%，封顶为期权费的 12.5%；Pro taker 吃散户单打七折；已下市日期期权的结算费 0.0075% | 订单簿加 RFQ；永续期权的多头持续向空头付资金费，资金费以时间价值（mark 减内在价值）计。资金费周期**来源冲突**：概览页写 5 天，mark 价格页写 8 小时 | 有 API | 地区限制未核实 | S2 S20 S21 S22 |
| **Pacifica Options** | 期权（Pacifica 是 Solana 系混合式永续 DEX） | DefiLlama 标为 Off Chain（链下撮合） | 活跃（DefiLlama 2026-11-09 才收录） | 30 天名义成交 5.595 亿美元，累计 36.96 亿美元；30 天期权费 12.2 万美元（截至 2026-11-11）；母协议 TVL 2,467 万美元 | 未查到 | 未查到（产品细节本轮没有核实） | 未查到 | 未查到 | S2 S3 S4 |
| **Rysk V12** | 备兑看涨、现金担保看跌的"固定收益"期权（散户卖方，做市商买方） | HyperEVM，另有以太坊主网 | 活跃 | 30 天名义成交 1.149 亿美元，累计 16.05 亿美元；TVL 4,053 万美元（2026-11-12），30 天跌约 41%（DefiLlama pro 面板，二手转述） | 散户拿到的权利金已经扣掉做市商的价差；协议费率未查到 | 链上"快速拍卖"或 RFQ：做市商对用户的卖单报价，最优价成交；抵押品锁在合约里直到到期，没有清算 | 合约可调用；做市商怎么入驻未查到 | 未查到 | S2 S3 S5 S25 |
| **Aevo**（原 Ribbon） | 期权和永续 CEX 式 L2 交易所 | Aevo L2（OP Stack 系，结算在以太坊） | 活跃，但份额小 | 期权名义成交 30 天 7,837 万美元，期权费 322 万美元（截至 2026-11-11）；TVL 1,482 万美元（2026-11-12）。OAK 说 2026 年中 30 天名义成交约 4,500 万美元 | taker 0.05%、maker 0.03%，封顶为期权价的 12.5%；行权结算费 0.015%，日期权免 | 订单簿 | 有 REST 和 WS API | 未核实（官方地区限制页已 404） | S1 S2 S3 S16 S39 |
| **Hypercall** | 期权（含 SpaceX 等非加密标的），支持零碎下单 | 在 Hyperliquid 上结算；DefiLlama 标为 Off Chain | Mainnet Alpha | 30 天名义成交 7,773 万美元（截至 2026-11-11）；TVL 85 万美元（2026-11-12）；另据自报，2026-06-01 上线后 3 个月累计约 5.92 亿美元，其中 9 月 5.36 亿美元（二手） | 未查到（docs 里有"Fees & Order Rules"页，本轮没读） | 撮合引擎；组合保证金承认 Hyperliquid 永续与期权的对冲 | REST 和 WS，EIP-712 签名；docs 有"做市商"专章 | 未查到 | S2 S3 S23 S24 |
| **CallPut** | 期权 | Base | 活跃 | 30 天名义成交 6,220 万美元，期权费 28.6 万美元（截至 2026-11-11） | 未查到 | 未查到 | 未查到 | 未查到 | S1 S2 |
| **Thetanuts V4、Odette** | V4 是 RFQ 引擎；Odette 是基于 V4 的 0DTE（当日到期）期权 | Base、以太坊、Robinhood Chain | 活跃，规模小。2026-06-15 一个**已弃用**的旧指数金库被利用，损失约 210 万美元，白帽追回大部分（DefiLlama 记为 10.5 万美元，冲突） | Thetanuts 30 天名义成交 57.9 万美元，TVL 21.8 万美元；Odette 30 天名义成交 188 万美元（截至 2026-11-11 或 11-12） | 未查到 | RFQ | 合约可调用 | 未查到 | S1 S2 S3 S32 S71 |
| **Kyan**（Premia 团队） | 订单簿期权加永续，组合保证金 | Arbitrum | 宣称已上线；DefiLlama 30 天成交为 0 或 null | TVL 26.2 万美元（2026-11-12） | 未查到 | CLOB、多腿 | 未查到 | 未查到 | S3 S29 |
| **Stryke RFQ** | RFQ 期权 | Robinhood Chain、Arbitrum | 小 | 30 天名义成交 175 万美元（截至 2026-11-11） | 未查到 | RFQ | — | — | S2 |
| **Ithaca Protocol** | 组合期权和结构化 | Arbitrum | 近乎休眠 | TVL 1.39 万美元；30 天期权费 6,907 美元 | — | — | — | — | S1 S3 |

### 1C. 池子、AMM 或基于 Uniswap LP 的期权

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Panoptic V2** | 基于 Uniswap V3/V4 LP 的永续期权 | 以太坊、Robinhood Chain（2026-04 曾有上线 Base 的博文，未核实） | V2 已在以太坊主网上线（上线日期来源冲突：2025-12 中旬或 2026-01） | TVL 129.8 万美元（2026-11-12）；30 天名义成交 1,168 万美元，期权费 1.83 万美元（截至 2026-11-11） | 开仓手续费为名义的 0.01%，平仓收已实现 streamia 的 0.1%；买方按块支付 streamia；卖方付借款利息 | 卖期权 = 借 PLP 资金去 Uniswap 做 LP；买期权 = 从 Uniswap 移除流动性。有去中心化清算网络（清算奖励），以及强制行权（被强制行权的买方会得到补偿） | 全链上合约 | 无 KYC；前端限制未查 | S1 S2 S3 S27 |
| **Hegic**（Herge） | 期权池（LP 当对手方） | Arbitrum | 活跃但衰退 | TVL 864 万美元（2026-11-12）；30 天名义成交 121 万美元，期权费 5.3 万美元；30 天手续费 27,112 美元（截至 2026-11-09） | 内含在报价里 | 池子报价；一篇论文用 2 状态 GARCH 基准测出 Hegic 报价**平均低于基准**，看涨期权和 WBTC 期权更明显（arXiv 2512.20190） | 合约 | 无 KYC | S1 S2 S3 S64 |
| **Deri V4** | 永续期权（everlasting options）加永续 | Deri Chain | 活跃，小 | TVL 669 万美元；30 天名义成交 639 万美元 | 未查 | 池子 | 合约 | 无 KYC | S2 S3 |
| **Stryke CLAMM**（原 Dopex） | 集中流动性期权 AMM | Arbitrum、Sonic、Base、Blast、Mantle、Robinhood Chain | 安全暂停后已重启（RootData 2026-09-01），但 30 天成交为 0 | TVL 17.2 万美元；SSOV 剩 5,265 美元 | — | 用 Uniswap 式集中 LP 承销期权 | 合约 | — | S1 S3 S30 |
| **Premia V3 Blue** | 期权 AMM、集中流动性 | Arbitrum | **2026-11-01 被利用约 43.7 万美元（提款逻辑缺陷）**，TVL 从约 53.2 万美元跌到约 6.3 万美元 | TVL 6.3 万美元（2026-11-12）；V2 剩 19.9 万美元 | — | — | — | — | S3 S28 |
| **Toros Options** | 期权（Toros 基于 dHEDGE，具体产品形态未核实） | Arbitrum | 活跃，小 | TVL 407 万美元；30 天名义成交 129 万美元 | 未查 | 未查 | — | — | S2 S3 |
| **Smilee Finance** | 基于 LP 的"波动率"产品 | Arbitrum | 休眠 | TVL 41.8 万美元；成交为 null | — | — | — | — | S1 S3 |
| **Moby** | 期权 AMM（Arbitrum，后扩到 Berachain） | Arbitrum、Berachain | 近乎死亡 | TVL 约 0.04 美元（2026-11-12）；累计名义成交 43.3 亿美元 | — | — | — | — | S1 S3 S72 |

### 1D. DOV、备兑与结构化产品

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Hypersurface** | 备兑看涨、现金担保看跌，按周结算 | HyperEVM、Base | 活跃，萎缩 | TVL 56 万美元（2026-11-12），历史高点 685 万美元（2026-09-07）；30 天名义成交 178 万美元 | 未查到 | 每周五 08:00 UTC 自动结算；协议先承接用户卖单，再定期把库存成批拍卖给机构做市商（第三方描述，未在官方 docs 核实） | 合约 | 未查到 | S1 S2 S3 S26 |
| **SOFA.org** | 链上结构化产品（收益和协议收入用来回购销毁 RCH） | 以太坊、Arbitrum、BSC、Polygon、Sei | 活跃，大幅缩水 | TVL 124 万美元（2026-11-12；2024 年时约 2,228 万美元）；30 天期权费 16 万美元 | 未查到 | 具体报价机制本轮没有核实 | 合约 | 未查到 | S1 S3 S74 |
| **Typus DOV** | 期权金库，用改良荷兰拍卖卖期权 | Sui | 期权业务近乎停摆 | TVL 89.5 万美元（2026-11-12），30 天期权费 0 | — | 拍卖中价格逐步下降，买家报数量，所有赢家按最终清算价成交；现金结算 | 合约 | — | S1 S3 S62 |
| **Derive 无许可金库** | 任何人可做 curator 的交易金库（可跑期权策略） | Derive V3 | 活跃 | 未单独统计 | 管理费和业绩费由 curator 设定，协议抽成 | curator 按报价铸造和赎回份额 | API（create_vault 等） | 部分金库可要求 KYC 或白名单 | S12 S14 |
| **CEX 双币投资、鲨鱼鳍、Dual Asset**（Binance、OKX、Bybit、Kraken 等） | 内嵌卖出期权的结构化理财 | 中心化 | 活跃 | 未查到 | 平台定价里已含价差 | 用户卖出期权（APR = 年化权利金），平台是对手方；不可转让 | 部分有 API | 跟随各 CEX | S75 |
| **Ribbon 旧金库（Aevo 遗留）** | DOV | 以太坊 | **已死**：2025-12-12 预言机升级配置错误被利用约 270 万美元，金库永久停用；索赔窗口到 2026-06-12 | DefiLlama 仍显示残留 TVL 355 万美元（2026-11-12，可能是滞留资金） | — | — | — | — | S3 S17 S18 |

### 1E. 二元、极速与事件合约（含预测市场上的价格类合约）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Polymarket 加密价格合约**（Bitcoin above X on date、价格区间、What price will BTC hit 触及类、5 分钟、15 分钟和小时涨跌） | 预测市场二元合约 = 数字期权或触及期权 | Polygon | 活跃 | Fabi 等的样本：4,860 个 BTC、ETH 合约，约 440 万笔成交（论文 2026-07-29）；15 分钟加密市场一周内全部 maker 净赚 72.85 万美元（费前，2026-02，见 01 报告 S22） | 加密类目 taker 费 = 0.07 × p × (1−p)，maker 0 费，另有 15–25% 的 maker 返佣（见 01 报告） | CLOB。"Bitcoin above"日度合约按 Binance BTC/USDT 1 分钟 K 线在 12:00 ET 的收盘价结算（2026-06 的镜像规则）；短周期涨跌合约用 Chainlink（见 01 报告） | CLOB API 加合约 | 美、英、法、新加坡、台湾等为 close-only；名单无 CN（见 01 报告） | S42 S43 S48 S70 |
| **Kalshi 加密合约**（KXBTC 区间、KXBTCD 高于或低于、15 分钟、月度触及最低价 KXBTCMINMON 等） | 受监管事件合约 | 中心化 | 活跃 | 见 01 报告 | taker 0.07 × P × (1−P) 向上取整；部分系列收 maker 费（见 01 报告） | 订单簿；按 CF Benchmarks BRTI 收盘前 60 秒均值结算。**冲突**：合约条款写简单平均，部分高于或低于合约写去掉最高和最低各 20% 后的均值 | REST、WS、FIX | 必须 KYC；55 国受限，含 CN | S49 S70 |
| **Hyperliquid HIP-4 Outcomes** | 全额抵押二元合约，按 0 或 1 结算 | Hyperliquid L1（HyperCore） | 2026-05-02 主网；2026-08-29 开放第三方部署 | 第 25 天前后，BTC 合约 24 小时成交 238 万美元，Polymarket 同类为 946 万美元，HIP-4 份额约 20.1%（Galaxy 2026-06-09）；预测市场日成交首次超过 8,000 万美元，2026-06 底 OI 峰值约 2,500 万美元（Cryptobriefing 2026-06-29）；开放部署后 3 天内日成交接近翻三倍，主要靠激励，集中在 Outcome 这个前端（crypto.news） | 开仓免费，平仓、销毁、结算才收费；**测试期全部为 0**（Galaxy 2026-06-09，之后是否开始收费未核实） | 统一保证金账户里的订单簿，YES 和 NO 合并成一个簿；每个市场开盘先跑约 15 分钟的集合竞价；价格限定在 0.001 到 0.999；BTC 日度二元在 06:00 UTC 按 HyperCore BTC mark 结算，由验证者投票，没有外部预言机 | Hyperliquid API | Hyperliquid 条款限制美国等地（本轮未逐条核实） | S50 S51 S52 |
| **OKX Event Contracts** | CEX 二元涨跌合约（BTC、ETH，后加 SOL 和 5 分钟） | 中心化 | 2026-04-20 上线 | 未查到 | 未查到 | 0.01 到 0.99 USDT 的固定成本和固定赔付；按 OKX 价格指数结算；期限 15 分钟到 1 天 | API 未查到 | 只对亚洲、CIS、拉美的合格用户开放；不含美、英、EEA | S53 |
| **Bybit Odds** | CEX 固定收益价格合约（涨跌、目标价、区间），BTC、ETH | 中心化 | 2026-09-15 至 16 上线 | 未查到 | 未查到（下单前展示收益） | 由机构做市商提供定价和流动性；5 分钟到 7 天；最低 5 USDT；无杠杆 | API 未查到 | 未查到 | S54 |
| **Binance 钱包预测市场**（经 Predict.fun） | 第三方事件合约入口 | 链上（Predict.fun） | 2026-04 上线 | 未查到 | 未查到 | Binance 不做对手方；有报道说 Event Rush 用联合曲线定价 | — | 未查到 | S55 |
| **Overtime Speed Markets**（原 Thales） | 极速二元（N 分钟后涨或跌），可串联 2–6 段 | Optimism、Arbitrum、Base 等 | 活跃 | Overtime 整体 TVL 110 万美元（2026-11-12）；30 天手续费 33.1 万美元（截至 2026-10-18，体育与 Speed 合计） | 原始参数（TIP-149）：LP 费 4%、Safebox 费 1%，后来描述为固定 2%；单注 5 到 100 美元，单资产风险上限 5,000 美元（**都是老参数，现值未核实**） | AMM 固定赔率：行权价 = 下单时的现价，名义 50:50，赢了拿约 2 倍减去费用；用 Pyth Benchmarks 和 Chainlink Data Streams | 合约 | 无 KYC | S33 |
| **Buffer Finance** | 链上二元期权 | Arbitrum、Polygon | **实质死亡** | TVL 约 109 美元（2026-11-12） | — | — | — | — | S3 |

### 1F. 波动率指数产品

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Deribit DVOL 与 DVOL 期货** | 30 天 IV 指数及其期货 | 中心化 | 活跃 | 2026 年截至 11 月初 DVOL 均值 42.4（CoinPerps，二手）；DVOL 期货成交未查到 | DVOL 期货交割费 0.05% | 订单簿 | Deribit API | 同 Deribit | S6 S73 |
| **CME 比特币波动率期货（BVX）** | 受监管 VIX 式期货，结算到 CME CF BVX（由 CME 自家 BTC 期权簿计算） | 中心化 | 2026-06 上线（首笔日期来源冲突：06-01 或 06-05）；首笔为 DV Chain 与 Monarq 之间的大宗交易 | 成交未查到 | 乘数 500 美元 × 指数 | 期货 | 经 FCM | 需期货账户 | S36 |
| **Volmex BVIV、EVIV 指数永续** | 30 天 IV 指数的永续合约 | Bitfinex Derivatives（2024-04 起，20 倍）、gTrade（Base、Arbitrum）、Orderly/Raydium（2026-08-14，10 倍）、Hyperliquid HIP-3（Markets by Kinetiq，2026-09-21，5 倍，初始 OI 上限 200 万美元，Seda 预言机） | 活跃，但 Hyperliquid 那个市场**状态冲突**：Oak Research 显示已下市；Buildix 某个快照显示 24 小时成交 3.92 万美元、OI 3.84 万美元、资金费约每小时 +0.029%，折合年化约 +253%（日期无法确认） | gTrade 上两个指数累计成交超过 1,000 万美元（二手） | 资金费每 4 小时（Orderly）或每小时（Hyperliquid） | 没有现货可以搬，只能靠资金费把合约价格拉向指数 | 各平台 API | 各平台规则 | S34 S35 |
| **Cboe VIX 永续**（规划中） | — | — | 探索阶段，没有合约规格，也没有监管申报（2026-10） | — | — | — | — | — | S37 |
| **CVI（COTI 的 Crypto Volatility Index）** | 链上波动率指数代币 | 以太坊、Arbitrum 等 | 休眠 | TVL 11.6 万美元（2026-11-12） | — | — | 合约（GitHub coti-io/cvi-contracts） | — | S3 S69 |

### 1G. 已死、已退役或已停止的场所与产品（死因）

- **Opyn Squeeth 和 Crab**：2024-11-04 关停，所有仓位在关停时点平仓，持有人按当时价值赎回 ETH；团队转向规划中的"Opyn Markets"。DefiLlama 仍有 50.6 万美元残留 TVL，可能是未领取的资金（S3 S31）。另外，2023-11 Opyn 两位联合创始人宣布卸任，理由是近期的 CFTC 执法行动（S31）。
- **Ribbon 旧 DOV**：2025-12-12 预言机配置错误被利用约 270 万美元，金库永久停用（S17 S18）。这是漏洞事件，**不属于套利，已排除**。
- **Friktion**（Solana DOV）：2023-01-26 关闭前端，官方原因是"成本超过收入"（S40）。
- **Cega**（Solana、以太坊、Arbitrum 的奇异期权金库）：2024-11 宣布被收购，年底前关停（S38）。
- **PsyOptions**（Solana 期权订单簿）：2023-04 收购 Katana，2024-06 关停产品（OAK，S39）。残留 TVL 51.5 万美元（S3）。
- **Lyra V1**（Optimism、Arbitrum 上的期权 AMM）：被 Derive 订单簿取代，残留 TVL 13.4 万美元（S3）。2023 年 Lyra 吃不下 1,000 到 10,000 ETH 的大单（S39）。
- **Polynomial**：2026-02-13 停止运营，2026-03 初关闭自有链（OAK）。另一说法是 2026-02-18 强平全部仓位、2026-03-03 完全关停（S39 S41，两个日期并存）。
- **Premia V3 Blue**：2026-11-01 被利用约 43.7 万美元，团队重心转向 Kyan（S28 S29）。
- **Thetanuts 旧指数金库**：2026-06-15 被利用（S32），是漏洞事件，不属于套利，已排除。
- **Moby、Buffer、Arrow Markets、Valorem、Jasper Vault、PancakeSwap Options（CLAMM 版，2025-03-11 归档）**：TVL 和成交接近 0（S1 S3 S30）。没有找到官方关停公告，死因记为"未查到"。
- **Zeta Markets 期权**（Solana）：DefiLlama 上的 zeta TVL 为 0（S3）。**[训练数据，未核实]** Zeta 2023 年停掉期权、专注永续，后来更名 Bullet。
- **KuCoin 期权**：2025-12-24 有一份"服务更新"公告，内容没能读到（S68）。

---

## 2. 套利与类做市机会

> 按对个人 bot 的综合吸引力从高到低排序。每条依次写：机制、证据与数字、资金与基础设施、竞争、风险、补贴、来源。

### 2.1 预测市场价格合约 vs 期权隐含概率：挂单卖出被高估的尾部和触及合约，再用期权对冲〔id: pm-opt-wedge-1〕

**机制**
- 腿一：在 Polymarket（或 Kalshi、HIP-4）上找价格类合约，包括"高于 K"（等价于欧式数字期权）、"区间"（两个数字期权之差）、"触及 K"（Reach，等价于 one-touch）、"跌到 K"（Dip）。只要它的 YES 价格高于期权隐含的风险中性价格，就挂 NO 买单（等价于卖 YES）。
- 腿二：在 Deribit 上用期权静态复制对冲。终值类用窄价差近似数字期权：`数字期权 ≈ [C(K−h) − C(K+h)] / (2h)`。触及类在零漂移下有近似 `P(触及) ≈ 2 × P(S_T > K)`（反射原理），用约 2 倍的数字期权或看涨价差近似，需要动态调整。
- 价差为什么会出现：预测市场的用户结构偏投机，偏好"彩票型"尾部结果；两个场所资金互不相通（抵押品、保证金、结算价都不同）；套利者需要占用资金到结算，存在"慢资本"约束（两篇论文都用 limits-to-arbitrage 来解释）。

**证据与数字**
- Fabi、Marfè、Ruffo、Schönleber（2026-07-29，美国金融学会提交稿，S43）：4,860 个 Polymarket BTC 和 ETH 合约，约 440 万笔成交，用 Deribit 期权面和 Kou 跳跃扩散模型算出期权隐含价格（OIP）。
  - CLOB 价格与 OIP 的相关系数：Above 0.88、Range 0.77、Reach 0.88、Dip 0.86。
  - 等权平均楔子（Polymarket 减 OIP）**+0.716 个百分点**，72.6% 的合约平均楔子为正。
  - 楔子最大的是 Reach 和 Dip 这类路径依赖、尾部合约；Reach 合约的平均楔子在**合约刚上线时约 3.8 个百分点，临近到期降到接近 0**。Above 和 Range 合约越虚值，楔子越大。
  - 楔子随波动率、恐慌情绪、净买入压力、周末和公告而变大。前 1% 的钱包贡献 73.9% 的成交和 89.2% 的名义额，大钱包更多地交易楔子大的合约。
- Portnaya（arXiv 2606.19517，2026-06-17，S42）：用 2023-09 的 BTC 门槛合约和 Binance 上同行权价、同到期的期权对比，平均楔子 5.6 个百分点（214 个小时观测，t = 6.46）；三个合约合并 6.3 个百分点（287 个观测）；AR(1) 半衰期约 4 小时；**换成 Deribit 作基准楔子是 11 个百分点**；delta 对冲后的套利代理指标扣保守成本后仍盈利，但统计精度"勉强"。注意数据是 2023 年的，今天应该已经收窄。
- 反面证据：
  - GitHub implied-odds（S44，2026-07-14 至 10-05，共 75 天）：Polymarket BTC 日度区间合约在收盘前 24 小时和 12 小时的 Brier 分数显著优于用 DVOL 构造的概率（t = 2.76、3.09），分钟级别没有可测的滞后。说明终值类合约整体很有效率。作者明确写了"无法测试交易盈利"。
  - 另一个 GitHub 项目用 Deribit 微笑曲线做公允价，发现 Polymarket 中间价**没有系统偏差**，单事件平均绝对偏差 0.5 到 2.7 美分，最大 4.4 美分（检索摘要转述，未打开原仓库）。
  - Substack 文章（2025-01，S46）：用 IBIT 看涨价差对冲 Polymarket"BTC 会不会触及 11 万"合约，作者称最低回报 32.2%。但评论指出：一旦提前触及，价差平仓价值不足；IBIT 期权和 Polymarket 合约到期不一致；IBIT 跟踪 BTC 有误差。属于"筛选工具"，不是严格套利。
- 成本估算（**[推断]**，按费率表推算）：Deribit 一个宽 W 的看涨价差，按组合单折扣大约只付一条腿的费用，费用约 0.03% × S。折成概率点数 = 0.0003 × S / W。S = 10 万美元时，W = 2,000 美元约 1.5 个点，W = 5,000 美元约 0.6 个点。Polymarket 端挂单 0 费，吃单 0.07 × p × (1−p)，p = 0.1 时约 0.63 美分。**结论：终值类合约平均 0.7 个点的楔子扣完成本基本没了；能做的只有 Reach、Dip 和远期深虚值合约在早期出现的 3 到 5 个点以上的偏离。**

**资金与基础设施**
- 资金：5 千到 5 万美元。Polymarket 端资金要锁到结算（最长一个月），Deribit 端需要保证金（买价差只付权利金，不需要额外保证金）。
- 基础设施：Deribit 期权链 WS（盘口和 mark IV）、Polymarket CLOB WS；一套能处理跳跃和偏度的定价器（最简单是用 Deribit 微笑曲线做 Breeden–Litzenberger 推风险中性密度，再积分；触及类要用蒙特卡洛或 Kou 模型）；挂单管理和对冲再平衡逻辑。
- 结算差异要建模：Polymarket 用 Binance BTCUSDT 在 12:00 ET 的 1 分钟收盘价；Deribit 期权 08:00 UTC 到期，按指数结算；Kalshi 用 BRTI 60 秒均值。三者之间的时差（12:00 ET 在冬令时等于 17:00 UTC）要用 Deribit 永续或日期权补上 delta 和 gamma。

**竞争**
- Fabi 等发现大钱包恰好集中交易楔子大的合约，说明已经有人在做；高频的 5 分钟、15 分钟合约 maker 被专业队伍占据（01 报告）。
- 远期触及类合约和月度合约的盘口深度有限（Polymarket 单个合约常见几万到几十万美元），机构嫌容量小，个人反而有空间。**[推断]**

**风险**
- 模型风险：触及类合约的价格非常依赖跳跃和波动率假设（论文也承认这类合约推断更依赖模型）。
- 路径风险：价格在到期前触及门槛时，Polymarket 那条腿立刻结算为 1，而对冲用的价差还没到期、价值不足，要尽快平掉对冲，会有滑点。
- 结算价基差（Binance 1 分钟 K 线 vs Deribit 指数），以及极端行情下 Binance 插针。
- Polymarket 的结算争议（UMA，价格类合约很少有争议）、Protocol V2 迁移（2026-11-23 起，见 01 报告）、地区限制。
- 资金占用：Polymarket 抵押品不计息（pUSD），Deribit 端 USDC 也不计息。

**补贴**
- Polymarket 挂单 0 费，按市场拿 taker 费的 15–25% 作返佣；部分市场有流动性奖励（01 报告）。
- Deribit 线性日期权 maker 0 费（2026-11-10 至 2027-01-31），只适合短周期对冲（S6）。

**来源**：S42 S43 S44 S46 S47 S48 S6 S70

---

### 2.2 HIP-4 BTC 日度二元期权做市（零费）+ Hyperliquid 永续 delta 对冲 + 跨场所二元价差〔id: hip4-binary-mm-1〕

**机制**
- 腿一：在 HIP-4 的 BTC 日度二元合约（06:00 UTC 按 HyperCore BTC mark 结算）上双边挂单。
- 腿二：在同一个统一保证金账户里用 Hyperliquid BTC 永续做 delta 对冲。二元期权的 delta = 正态密度 / (S × σ × √T)，临近到期、价格靠近行权价时会急剧放大，所以只对冲到一定阈值，超过阈值就收窄报价或撤单。
- 腿三（可选）：和 Polymarket"Bitcoin above"、Kalshi 高于或低于合约、OKX Event Contracts、Bybit Odds、Deribit 日期权做跨场所比价。它们到期时间都不同（06:00 UTC、12:00 ET、08:00 UTC 等），所以是**近似套利**，不是无风险套利。
- 价差为什么会出现：HIP-4 是新产品，前期零费加激励吸引的是散户和刷量盘；YES 和 NO 合并成一个簿，"名义流动性薄但价差可以很窄"（Galaxy）。

**证据与数字**
- 2026-05-02 上线；上线第 25 天前后，BTC 合约 24 小时成交 238 万美元，约为 Polymarket 同类的 20%；开仓免费，测试期平仓和结算费也是 0（Galaxy 2026-06-09，S50）。
- 2026-06 底预测市场日成交首次超过 8,000 万美元，OI 峰值约 2,500 万美元（S51）。
- 2026-08-29 开放第三方部署，3 天内日成交接近翻三倍，主要靠激励（S52）。
- **没有查到任何公开的做市盈利实测。**

**资金与基础设施**
- 1 千美元就能起步（全额抵押、没有清算）；5 万美元可以同时铺多档行权价。
- 需要 Hyperliquid API（下单和撤单速度快）、二元期权定价器（输入 Deribit 日期权 IV 或 Hyperliquid 已实现波动率）、按 gamma 风险调整报价宽度。

**竞争**
- Hyperliquid 本地的做市队伍很强；激励期的成交有不少是刷量盘。**[推断]**
- 新部署的长尾 outcome 市场（宏观指标、非 BTC 资产）竞争更低，但定价更难。

**风险**
- 结算由验证者按规则投票，没有外部预言机，存在争议窗口（Galaxy）。
- 二元期权在临近到期、价格靠近行权价时有 gamma 和"pin"风险，可能整笔头寸输光。
- 费率可能从 0 开始收费；激励结束后成交下滑。
- 统一保证金：一个市场爆亏会拖累同账户的永续对冲。

**补贴**
- 测试期零费（S50）；第三方前端（例如 Outcome）有交易激励（S52，细节未查到）。

**来源**：S50 S51 S52

---

### 2.3 Derive 山寨币期权订单簿做市 + DRV/USDC 做市奖励 + Hyperliquid 永续对冲〔id: derive-alt-mm-1〕

**机制**
- 腿一：在 Derive 的山寨币期权簿上双边挂单，包括 HYPE，以及 SOL、ZEC、XRP、CC、XAUT、LIT、PUMP、VVV、DRV、NVDA 等"Alts"类别。
- 腿二：在 Derive 自己的永续或 Hyperliquid 永续上做 delta 对冲；vega 风险靠在同一簿上做反向价差或控制净 vega 来管理。
- 收入：价差，加上 USDC 返佣池（每 28 天一个周期，期权 25 万美元），加上 DRV 池（期权订单簿每周期 40 万 DRV，其中 25% 分给 Alts、25% 分给 HYPE）。
- 价差为什么会出现：山寨币期权在 Deribit 和其他 CEX 上很少有，甚至没有，链上簿只有少数做市商；官方为了补流动性而发奖励。

**证据与数字**
- 做市计划（S11，文档写"所有数字可能变动"）：
  - USDC 返佣池每周期最高 50 万美元（期权 25 万）。
  - DRV 池每周期 100 万（期权订单簿 40 万、期权 RFQ 20 万、永续 40 万）。
  - 最高费率档期权 maker −0.005%、taker 0.0075%；普通用户 maker 0.01%、taker 0.03%。
  - **新做市商第一个完整周期可以直接享受最高费率档。**
  - 考核：订单簿每 15 分钟随机快照一次；最小报价 500（单位按文档）；只统计 delta 在 1 到 98 之间的期权；**28 天名义成交至少 5,000 万美元，且成交份额至少 2%**。
- Derive 期权 30 天名义成交 32.6 亿美元（S2），2% 约等于 6,500 万美元。
- CryptoRank 报告 Derive 2026 年前 9 个月期权手续费增长 86% 到约 185 万美元，费率降到名义的约 0.013%（一年前约 0.026%）（检索摘要，原文被验证码挡住）。

**资金与基础设施**
- 要达到奖励门槛（28 天 5,000 万美元名义），按 2 万到 5 万美元资本加组合保证金，大约要日均 180 万美元名义的成交。对个人来说**偏难但不是不可能**，前提是主做短期期权，名义额大、资金占用小。**[推断]**
- 达不到门槛也可以单纯赚价差，但没有奖励。
- 需要 Derive V3 API（session key、MMP、断线自动撤单）、自建波动率面（山寨币没有现成的 Deribit 面，只能用已实现波动率加 Hyperliquid 资金费和偏度来估）、Hyperliquid 对冲。

**竞争**
- 按 S2 计算，Derive 占 30 天链上期权名义成交的约 73%（32.6 亿 / 44.5 亿美元，截至 2026-11-11）；DefiLlama 面板另有"85% 到 90%"的说法（检索摘要，口径不明，冲突并列）。BTC 和 ETH 簿被专业做市商把持；山寨币簿的竞争明显更少，但具体有多少家做市商查不到。

**风险**
- 山寨币跳空（PUMP、VVV 这类可能一天波动 30% 以上），卖出期权被打穿。
- 对冲场所和期权场所分离（Hyperliquid 和 Derive），会有资金调拨和保证金错配。
- 奖励参数随时改；DRV 价格下跌会让奖励缩水。
- 智能合约和 ZK 证明系统的风险（V3 是新架构）。

**补贴**：见上（S11）。

**来源**：S1 S2 S11 S12 S13 S15

---

### 2.4 Derive V3 清算荷兰拍卖竞拍（keeper）〔id: derive-liq-auction-1〕

**机制**
- 腿一：订阅 `auctions.watch` 或轮询 `public/get_live_auctions`，拿到每个正在进行的清算拍卖：最大可拍比例、所需现金、账户 mark-to-market、**预期折价利润**、可接手的余额。
- 腿二：用自己的子账户调用 `private/liquidate`，接手被清算账户的一部分（比例是 0.01% 的整数倍，有限价）；随后在订单簿或 Hyperliquid 上平掉或对冲接手的期权和永续仓位。
- 资不抵债的拍卖价格为负，由 Security Module 付钱给竞拍者（S13）。
- 价差为什么会出现：荷兰拍卖的折价随时间增加，第一个愿意接手的人拿到折价。

**证据与数字**
- 接口和机制见官方 API 文档（S13）。有 `public/get_liquidation_history` 可以查历史拍卖次数、偿付和资不抵债的比例，**本轮没有拉数据，频率和利润未知**。

**资金与基础设施**
- 可以按比例部分竞拍，1 千到 5 万美元都能参与小拍卖。
- 需要能为一整个组合（期权、永续、抵押品）实时估值和对冲的引擎；要和对手比速度。

**竞争**
- 未知。Derive 的做市商大概率也在跑清算。**[推断]**

**风险**
- 接手的是一个已经爆掉的组合，可能带着方向性很强的短 gamma 头寸；在剧烈行情里对冲滑点会吃掉折价。
- 限价比较的是"整个剩余账户的折价价格"，而不是实际支付的现金（文档特别提醒），参数理解错会亏钱。

**补贴**：折价本身即补贴；资不抵债拍卖由 Security Module 付款（S13）。

**来源**：S12 S13

---

### 2.5 Deribit 线性日期权 0 maker 费期间的小规模挂单做市（山寨币日期权）〔id: deribit-daily-mm-1〕

**机制**
- 在 BTC、ETH、SOL、XRP、HYPE、AVAX、TRX 的 USDC 线性日期权（非周五到期）上挂单。2026-11-10 至 2027-01-31 期间 maker 费 0，所有档位都适用；taker 不变（3bps，封顶 12.5%）。
- 用 Deribit 自家的 USDC 永续（例如 HYPE_USDC）做 delta 对冲；日期权没有交割费。
- 价差为什么会出现：山寨币日期权的簿比 BTC 和 ETH 薄得多；Deribit 免掉 maker 费，就是想补这里的流动性。

**证据与数字**
- 费率与期限见 S6、S8。HYPE 期权 2026-06-23 上线，每个周期有 2 个日期权、2 个周期权、1 个月期权、1 个季期权，乘数 10 HYPE（S67）。
- 没有查到山寨币日期权的成交和点差数据。
- 反面证据：Deribit、Binance、Bybit 之间的延迟套利实测没有 edge，S2 那 17 万多次交叉每一次都小于成本（S45）。这说明 BTC 和 ETH 的主簿已经非常有效率。

**资金与基础设施**
- 1 万到 5 万美元。需要 Deribit WS（期权链和 mark IV）、MMP、低延迟服务器（Deribit 撮合在伦敦 LD4，**[背景知识，未在本轮核实]**）。

**竞争**
- Deribit 主簿是全球期权做市最卷的地方，80% 的成交和 OI 来自机构（Bitfinex 博客，二手）。山寨币日期权相对好一点，但仍要面对专业做市商。

**风险**
- 逆向选择：散户 taker 少，吃你单的大多是更快的机构。
- 0 费只到 2027-01-31。
- 山寨币跳空，日期权 gamma 大。

**补贴**：0 maker 费（S6）；Deribit 另有手续费余额活动（fee balance），以活动公告为准。

**来源**：S6 S8 S45 S67

---

### 2.6 CEX 庄家定价二元合约 vs 期权或 HIP-4 公允价〔id: cex-binary-vs-vanilla-1〕

**机制**
- 腿一：OKX Event Contracts（0.01 到 0.99 USDT，按 OKX 指数结算，期限 15 分钟到 1 天）或 Bybit Odds（做市商定价，5 分钟到 7 天，有涨跌、目标价、区间三种）。当它们的报价相对公允价偏离超过费用和误差时下单。公允价用 Deribit 日期权 IV 推出的数字期权价，或 HIP-4、Polymarket 的同类合约价。
- 腿二：用 Deribit 价差、HIP-4 反向头寸或永续部分对冲；短周期合约也可以不对冲、只赚统计优势（这就不算套利，只是"正期望下注"）。
- 价差为什么会出现：庄家式定价通常会给热门方向加价，冷门方向可能偶尔给出慷慨赔率；不同场所之间的结算指数和时点也不同。

**证据与数字**
- **没有查到任何实测。** OKX 2026-04-20 上线，Bybit 2026-09-15 上线（S53 S54）。

**资金与基础设施**
- 1 千到 1 万美元；单笔金额受平台限额约束（Bybit 最低 5 USDT，最高未知）。
- API 是否开放未查到；如果只能手动或 App 下单，bot 化有困难（也可能违反条款）。

**竞争**
- 未知；平台自己就是对手方，或者对手方是平台签约的做市商。

**风险**
- **庄家可以限制赢钱的账户**（体育博彩里很常见，见 03 报告），容量可能非常小。
- 结算指数（OKX 指数）不透明；费用不透明。
- 地区限制：OKX Event Contracts 不对美、英、EEA 开放。

**补贴**：未查到。

**来源**：S53 S54 S55

---

### 2.7 小型链上期权场所的盘口扫描与做市（Hypercall、Paradex、Pacifica、Aevo、CallPut 等）〔id: onchain-small-venue-mm-1〕

**机制**
- 腿一：在流动性薄的链上期权所做两件事。一是扫描**静态无套利边界的违例**：同一场所内的 PCP（C − P 应等于 F − K 的贴现值），看涨价格随行权价单调且凸（蝶式 C(K1) − 2C(K2) + C(K3) ≥ 0），同行权价远月不应比近月便宜（日历）。二是在报价稀疏的行权价上挂单做市。
- 腿二：用 Deribit 期权（对冲 vega）加 Hyperliquid 或场所自身的永续（对冲 delta）。
- 价差为什么会出现：这些场所的做市商少，报价更新慢，散户单可能直接穿越多档；零费或低费吸引散户（Paradex 散户 0 费），这些单正好是做市商想要的"无知流"。

**证据与数字**
- 规模（30 天名义成交，截至 2026-11-11，S2）：Pacifica 5.595 亿、Paradex 2.682 亿、Aevo 7,837 万、Hypercall 7,773 万、CallPut 6,220 万、Panoptic 1,168 万美元。
- Paradex：接入 Paradigm RFQ 后期权 OI 涨 2.6 倍到 2.02 亿美元（S21）；Pro maker 0.01%，散户 0 费（S20）。
- **没有查到任何链上期权所无套利边界违例的公开实测。** 唯一相关的是 CEX 之间的实测：S45 的 S2 策略统计到 17 万多次"交叉"，全部小于成本，说明 CEX 之间不赚钱，但没有覆盖链上。
- Paradex 永续期权是新品类：多头持续向空头付资金费，资金费以时间价值计。它和 Deribit 日期权之间存在"资金费 vs theta"的相对价值关系，**没有查到实测**（S22）。

**资金与基础设施**
- 每个场所 5 千到 2 万美元；需要多场所的资金调拨（Paradex 链、Hyperliquid、Solana）。
- 自建统一的波动率面和无套利检查器（这是标准工程，难度中等）。

**竞争**
- Hypercall docs 专门写了做市商章节，说明官方在主动招做市商；具体有几家查不到。
- Paradex 的期权流动性靠 Paradigm 网络里的机构做市商（RFQ），订单簿上的竞争未知。

**风险**
- 场所风险：Hypercall 还是 Alpha；Pacifica Options 才刚被 DefiLlama 收录，产品细节没有核实。
- 跨链桥和提现延迟；小场所的结算价或预言机异常。
- Paradex 资金费周期两份文档说法冲突（5 天 vs 8 小时），先按实盘参数确认。

**补贴**
- Paradex 散户零费（主要利好 taker，不利好做市商）；其他场所未查到。

**来源**：S2 S20 S21 S22 S23 S24 S45

---

### 2.8 链上备兑或结构化产品的对手方：在 RFQ 或拍卖里买入散户卖出的期权〔id: onchain-rfq-maker-1〕

**机制**
- 腿一：在 Rysk V12（HyperEVM）、Hypersurface（库存定期拍给做市商）、Thetanuts V4 RFQ、Derive RFQ 等平台上，当散户卖出备兑看涨或现金担保看跌期权的对手方，报出低于公允价的买价，用户收到的权利金是预付的。
- 腿二：在 Deribit 或 Derive 上卖出同等期权锁定 vega，或者用永续动态对冲 delta、持有 gamma。
- 价差为什么会出现：散户卖方需要"固定收益"的体验，愿意接受低于公允价的权利金；平台用拍卖或 RFQ 让做市商竞价。

**证据与数字**
- Rysk V12 30 天名义成交 1.149 亿美元，累计 16.05 亿美元（S2 S5）。分析文章说做市商"只付权利金、不需要交抵押，就能拿到自己想要的期权敞口"（检索摘要）。
- 历史参考：2021 到 2022 年 DOV 拍卖的研究结论不统一。Ribbon 自己的研究按 10-delta 比较时，Deribit 的 IV 比拍卖清算 IV 低 2.34 个点；按固定行权价比较时反过来，Deribit 高 1.72 个点（S63）。也就是说**拍卖并不总是"便宜卖给做市商"**。Deribit Insights 提到过做市商在拍卖前先在 Deribit 卖出，再在拍卖里以折扣买回的"抢跑"（S63）。
- 没有查到 2026 年这些 RFQ 的成交价相对 Deribit 的系统数据。

**资金与基础设施**
- 做市商要付权利金（例如每周几万美元），并在 Deribit 维持对冲保证金：5 万美元是下限。
- 多数平台的做市商要审核或白名单（Rysk 入驻方式未查到；Hypersurface 描述为"机构做市商"）。

**竞争**
- 机构做市商（这些平台的 RFQ 网络里通常有几家固定参与者）。**[推断]**

**风险**
- 买入期权后若 IV 下跌，对冲端又不完美，就会亏；平台规模在萎缩（Hypersurface TVL 从 685 万美元跌到 56 万美元，Rysk 30 天跌 41%）。
- 合约风险（Thetanuts 旧金库、Ribbon 旧金库都出过事）。

**补贴**：Derive RFQ 有 maker 折扣（S11）；其他未查到。

**来源**：S2 S3 S5 S11 S25 S26 S63

---

### 2.9 波动率指数永续（BVIV）资金费套利与跨场所波动率基差〔id: bviv-funding-1〕

**机制**
- 腿一：BVIV 或 EVIV 永续（Hyperliquid HIP-3、Bitfinex、gTrade、Orderly）。当资金费极端为正（多头付空头）时做空永续，收资金费。
- 腿二：在 Deribit 上买入 30 天左右的平值跨式或 DVOL 期货，对冲 vega。也可以和 CME BVX 期货（500 美元 × 指数）做基差。
- 价差为什么会出现：波动率指数没有现货，不能做传统的期现搬砖，只能靠资金费和"用期权复制"来锚定（S35）。Hyperliquid 上的盘口很薄，散户偏爱做多波动率。

**证据与数字**
- Buildix 某个快照显示 Hyperliquid 的 mkts:BVIV 24 小时成交 3.92 万美元、OI 3.84 万美元、资金费约每小时 +0.029%，年化约 +253%（S35，**日期无法确认**）。Oak Research 同时显示该市场已下市（冲突）。初始 OI 上限 200 万美元，最高 5 倍杠杆，Seda 预言机（S34 S35）。
- gTrade 上 BVIV 和 EVIV 累计成交超过 1,000 万美元（二手，S34）。
- **没有查到 BVIV 与 DVOL 或 BVX 之间的基差实测。**

**资金与基础设施**
- 容量极小（OI 只有几万美元），1 千到 1 万美元就会占满。需要 Hyperliquid API、Deribit 期权或 DVOL 期货账户。
- 注意 BVIV（Volmex，基于多场所期权）、DVOL（Deribit）、BVX（CME 期权）三个指数的构造不同，不能直接互相对冲，存在指数基差。

**竞争**：盘口太小，机构不感兴趣；竞争低，但容量也低。

**风险**
- 预言机（Seda 把 Volmex 指数搬上链）出错或延迟；HIP-3 部署方风险（可能被下市，Oak 已显示下市）。
- 波动率跳升时空头被强平（5 倍杠杆）；用跨式对冲 vega 会带来 gamma 和 theta 错配。

**补贴**：未查到。

**来源**：S34 S35 S36 S6

---

### 2.10 重定价慢的期权 AMM 或池（Hegic、Panoptic、Deri V4）vs Deribit IV〔id: amm-option-iv-1〕

**机制**
- 腿一：当池子报价隐含的 IV 明显低于 Deribit 同期限同行权价时，在池子买入期权（Hegic 是固定期限期权；Panoptic 是永续期权，买方支付的 streamia 由时间内价格在区间内的频率决定，本质上和已实现成交、手续费挂钩，而不是 IV）。
- 腿二：在 Deribit 卖出等价期权锁定差价；Panoptic 的多头头寸可以在 Deribit IV 高于"Uniswap 手续费隐含波动率"时，用来对冲 Deribit 的空头 vega。
- 价差为什么会出现：OAK 总结第三代期权 AMM 失败的原因是"池子长期做空波动率，重定价太慢，被更快的买家抽走价值"（S39）。这一点本身就说明 AMM 报价落后时，买家（套利者）会赚钱。

**证据与数字**
- arXiv 2512.20190：Hegic 报价平均低于 GARCH 基准，看涨期权和 WBTC 期权更明显；价差随订单规模、行权价、期限和波动率上升，随成交量下降（S64）。注意基准是 GARCH，不是 Deribit，所以不能直接推出"能套利"。
- 容量：Hegic TVL 864 万美元、30 天名义成交 121 万美元；Panoptic V2 TVL 130 万美元；Deri V4 TVL 669 万美元（S2 S3）。

**资金与基础设施**
- 1 千到 2 万美元。链上调用加 Deribit 对冲，需要一个比较两边 IV 的扫描器。

**竞争**：低（场所在萎缩）；但正因为萎缩，可用的定价偏差也可能已经被 LP 撤资后修正。

**风险**
- 合约风险（这一代协议漏洞频发：Premia V3 2026-11-01 刚出事）。
- Hegic 期权到期结算依赖预言机；Panoptic 的多头可能被强制行权（会得到补偿）。
- 到期和结算价不一致：Deribit 08:00 UTC，Hegic 按购买时长到期，需要用永续补上。

**补贴**：Panoptic 清算和强制行权有奖励（S27）。

**来源**：S2 S3 S27 S39 S64

---

### 2.11 IBIT 期权 vs Deribit（偏度、持有成本楔子）〔id: ibit-deribit-rv-1〕

**机制**
- 腿一：IBIT 期权（美式，实物交割 ETF 份额，只在美股时段交易）。
- 腿二：Deribit BTC 期权（欧式，24/7）。在两者 IV、偏度或隐含远期出现显著差异时做相对价值交易。例如 IBIT 看跌期权偏贵时，卖 IBIT 看跌、买 Deribit 看跌。
- 价差为什么会出现：ETF 持有人做空不便，需求集中在买入看跌（Volmex 的解释）；两个体系的抵押品和保证金互不相通。

**证据与数字**
- Mallory（arXiv 2605.29309，2026-05）：用 PCP 从 IBIT 期权反推隐含远期，再和 CME 期货的持有成本比较，386 个观测平均楔子 **2.58 个年化百分点**，中位数 2.52（S57）。
- Kaiko：某日 BTC 偏度 23.5% vs IBIT 13.6%；另一来源说偏度差在某年 7-01 达到峰值（IBIT 33.4% vs Deribit 18.1%），到 9 月底收窄到 0.2 个点以内（年份不明，可能是 2025 年）（S58）。
- 持仓限额 2026 年提高到 100 万张（S56）。

**资金与基础设施**
- 两边都要保证金：美股期权要 Reg-T 或组合保证金账户，Deribit 也要单独保证金。5 万美元偏紧。

**竞争**：美国的大型做市商（这两个市场的流动性提供者高度重合）。

**风险**
- 交易时段错配（周末 BTC 大波动，IBIT 停盘）、美式提前行权、ETF 份额与 BTC 的跟踪误差、两边分别追加保证金。

**补贴**：无。

**来源**：S56 S57 S58

---

### 2.12 CEX 之间的静态套利（IV 差、PCP、日历、蝶式、延迟）——列在这里作为反例〔id: cross-cex-static-arb-1〕

**机制**：Deribit、Bybit、OKX、Binance、Bullish 之间同标的、同到期、同行权价的期权价差；或者同一场所内的 PCP 和无套利边界违例。

**证据与数字**
- GitHub CRYPTO-OPTIONS-LATENCY-ARB（S45）：
  - 先录了 4 小时三场所同步数据，然后跑了 23.6 万笔模拟交易，**只有 4 笔盈利**；单笔净亏 20.76 到 44.43 美元。
  - 领先者是永续，不是 Deribit；Binance 和 Bybit 的期权在 50 到 100 毫秒内就跟上；Deribit 的行情到达本地时，另外两家已完成 65% 到 85% 的变动。
  - "延迟的价值"约为交易成本的 2%；纯交叉套利 17 万多次，**每一次都小于成本**。
  - 作者结论："没有 edge"。
- Králik 和 Váradi（Finance Research Letters 2024）：Binance ETH 期权扣除点差、交易成本和资金成本后仍有显著 PCP 偏离（S65；样本期本轮没有核实，大概率是 2022 到 2023 年）。
- Deribit 反向期权的 PCP 公式和标准形式不同（Zaitsev 2019，S66）。用错公式会把"看起来的违例"当成机会。

**资金与基础设施**：需要多所保证金；要拿到 VIP 费率才可能有机会。

**竞争**：极其激烈（专业做市商和高频团队）。

**风险**：腿风险；费用封顶规则在各所不同（Bybit 7%、Deribit 12.5%）。

**补贴**：无（VIP 费率要求很高的成交量）。

**来源**：S45 S65 S66

---

### 2.13 其他小机会（不进前 12）

- **CEX 双币投资、结构化产品促销 vs Deribit 公允价**：结构上用户只能卖期权给平台，平台定价已含价差，正常情况下没有套利。只有平台为拉新给出超高 APR 时，才可能出现"促销 APR 高于公允权利金"，可以在 Deribit 买入同等期权锁定差额。容量受活动额度限制；多账户薅羊毛属于违规，不考虑。没有查到实测（S75 只说明产品机制）。**[推断]**
- **Overtime Speed Markets vs Polymarket 5 分钟涨跌**：Overtime 是固定赔率（约 2 倍减去 LP 费和 2% Safebox 费），按费用算一边的隐含成本约 0.53 以上；Polymarket 一边约 0.5 再加 taker 费。两边加起来大于 1；而且行权价不同（Overtime 用下单时的价格，Polymarket 用窗口起点价格），**结构上没有无风险套利**（S33，参数是老版本）。
- **Typus DOV 荷兰拍卖竞拍**：机制是所有赢家都按最终清算价成交，理论上有"在价格降到公允价以下时买入"的空间；但 Typus 30 天期权费为 0，基本停摆（S1 S62）。
- **Panoptic 清算和强制行权 keeper**：机制存在（S27），但 V2 TVL 只有 130 万美元，收入天花板很低。

---

### 2.14 不属于套利，已排除

- **利用 pull 型预言机的"选价窗口"或过期价格对 AMM 下单**（例如在极速二元或期权 AMM 上挑对自己有利的价格更新）：本质是利用预言机设计缺陷向 LP 抽取价值，不属于套利，已排除。
- **Ribbon 旧金库（2025-12）、Thetanuts 旧金库（2026-06）、Premia V3（2026-11）的事件**：都是合约或预言机配置漏洞被利用，不属于套利，已排除。
- **为了 HIP-4、Derive、Polymarket 的交易激励而对敲刷量**：对敲刷量，Derive 明文规定会取消所有奖励资格（S11），不属于套利，已排除。

---

## 3. 已失效的机会

| 机会 | 何时失效 | 为什么 | 来源 |
|---|---|---|---|
| DOV 周度拍卖抢便宜期权（Ribbon、Friktion、Cega、Katana、Stryke SSOV） | 2023 到 2025 年逐步失效；Ribbon 旧金库在 2025-12 被利用后永久停用 | 权利金被压缩、风险不变，资金逐年流出；Friktion 2023-01 关前端，Cega 2024 年底关停，Stryke SSOV TVL 只剩 5,265 美元；即使在高峰期，按 delta 比较时拍卖 IV 和 Deribit 也只差约 ±2 个 vol 点 | S3 S17 S38 S39 S40 S63 |
| 拍卖前在 Deribit 先卖、拍卖时折价买回（"抢跑"DOV） | 随 DOV 规模萎缩而消失 | 拍卖量太小，已不值得 | S63 |
| 对 Lyra V1 一类期权 AMM 做 IV 套利 | 2023 到 2024 年 | LP 系统性亏损后撤资，产品被订单簿取代；Lyra 自己 2023 年就拒接大单 | S39 |
| Opyn Squeeth 的 funding 与 ETH² 理论价差、Crab 再平衡拍卖 | 2024-11-04 关停 | 产品关停，仓位强制平仓 | S31 |
| Premia V2/V3、Moby、Buffer、Arrow、Smilee 等池子定价偏差 | 2025 到 2026 年 | TVL 接近 0（Premia V3 在 2026-11-01 被利用后只剩 6.3 万美元） | S3 S28 |
| Deribit 领先、Binance 和 Bybit 期权滞后的延迟套利 | 实测时点：2026 年左右的 GitHub 研究（具体日期未给出） | 永续才是领先者；零售延迟追不上；费用是滞后价值的 10 到 50 倍 | S45 |
| CEX 之间期权的直接交叉（一边买价高于另一边卖价） | 同上 | 17 万多次交叉每一次都小于成本 | S45 |
| Polymarket 终值类价格合约与期权临近到期时的价差 | 2026 年的研究 | Fabi 等：楔子随到期临近收敛到接近 0；implied-odds 项目：分钟级别没有滞后；终值类平均偏差 0.5 到 2.7 美分 | S43 S44 |
| 2023 年 Polymarket 与 Binance、Deribit 期权的大楔子（5.6 到 11 个点） | 2023 年的样本；2026 年 Fabi 测得的平均值只有 0.716 个点 | Polymarket 规模扩大，专业资本进入 | S42 S43 |
| Overtime Speed vs 其他极速二元的跨场所套利 | 结构性不存在 | 固定赔率扣费后两边加总大于 1，行权价也不同 | S33 |
| Hypersurface 和 Rysk 的高收益备兑"买方"红利 | 2026-09 至 11 月规模迅速萎缩 | Hypersurface TVL 从 685 万美元跌到 56 万美元，Rysk 30 天跌约 41% | S3 |

---

## 4. 未能核实的内容

- **OKX、Binance、Bybit 期权的当前完整费率表和费用封顶**：OKX 有两种说法（0.03/0.03 vs 0.02/0.05）；Binance 费用封顶比例未查到；三家的地区限制名单都没有逐条核实（官方页面抓取失败）。
- **Bullish 期权的准入条件、费率、散户能否用**：未查到。
- **Pacifica Options、CallPut、Odette、Toros Options、Hypercall** 的产品细节、费率、做市安排、地区限制：只有 DefiLlama 的成交数字。
- **Rysk、Hypersurface、Thetanuts V4 的做市商入驻条件**，Hypersurface 的拍卖频率：未查到官方文档。
- **SOFA.org 的报价机制**：未核实。
- **Zeta Markets 期权何时、为何停止**；**Buffer、Arrow、Ithaca、Moby、Valorem 的死因**；**KuCoin 2025-12-24 期权公告的内容**：未查到。
- **HIP-4 当前（2026-09 之后）的费率与成交量**：零费是 2026-06 的描述。
- **BVIV 在 Hyperliquid 上是否仍在交易**：Oak 说已下市，Buildix 显示在交易，日期都不明。
- **Deribit DVOL 期货、CME BVX 期货的成交量和 OI**：未查到。
- **Deribit 是否有对外公开的做市商计划**：未查到（只查到 MMP 工具和日期权 0 maker 费）。
- **Derive 散户交易奖励（stDRV、OP）的当前条款**：只看到旧文档链接。
- **Paradex 永续期权的资金费周期**：两份文档冲突（5 天 vs 8 小时）。
- **Kalshi 加密合约的结算口径**：简单平均还是去极值均值，不同合约文本冲突。
- **Polymarket 加密价格合约的当前规则**：引用的是 2026-06 镜像页，11 月的合约可能已改为 Chainlink 或 V2 Oracle。
- **CEX 双币投资定价与 Deribit 公允价的偏差**：没有任何公开研究。
- **链上期权所的无套利边界违例频率**：没有任何公开实测。
- **Derive 清算拍卖的频率与利润**：接口存在，本轮没有拉历史数据。
- **Aevo、Paradex、Hyperliquid、Hypercall 的地区限制**：未核实。
- **T3 BitVol、GammaSwap、Infinity Pools、Delta Exchange、Coincall、Gate、Bitget、MEXC 期权**：未覆盖。
- 需要登录才能看的 X、Discord、Telegram 内容（项目方公告、做市商群）：没有覆盖。
- CryptoRank 关于 Derive 手续费的研究（被验证码挡住），只用了搜索摘要。

---

## 5. 来源列表

（访问日期均为 2026-11-12，除非注明）

- S1 DefiLlama 期权费成交 API：https://api.llama.fi/overview/options?excludeTotalDataChart=true&excludeTotalDataChartBreakdown=true&dataType=dailyPremiumVolume
- S2 DefiLlama 期权名义成交 API：https://api.llama.fi/overview/options?excludeTotalDataChart=true&excludeTotalDataChartBreakdown=true&dataType=dailyNotionalVolume
- S3 DefiLlama TVL API（逐个 slug）：https://api.llama.fi/tvl/derive 等（derive、rysk-v12、hypersurface、hegic、premia-v3、panoptic-v2、stryke-clamm、moby、thetanuts-finance、sofa.org、overtime、typus-dov、kyan、aevo、ithaca-protocol、arrow-markets、hypercall、buffer-finance、opyn-squeeth、ribbon、psyoptions、derive-v1、smilee-finance、jasper-vault、deri-v4、toros、zeta、cvi-finance、stryke-ssov、premia-v2、pacifica）
- S4 DefiLlama Pacifica Options：https://api.llama.fi/summary/options/pacifica-options?excludeTotalDataChart=true&excludeTotalDataChartBreakdown=true&dataType=dailyNotionalVolume
- S5 DefiLlama Rysk V12：https://api.llama.fi/summary/options/rysk-v12?excludeTotalDataChart=true&excludeTotalDataChartBreakdown=true&dataType=dailyNotionalVolume
- S6 Deribit Fees：https://support.deribit.com/hc/en-us/articles/25944746248989-Fees
- S7 Deribit Restricted Jurisdictions：https://support.deribit.com/hc/en-us/articles/25944487427741-Restricted-Jurisdictions
- S8 Deribit Insights（"0 bps Maker Fees on Linear Daily Options"，2026-11-02）：https://insights.deribit.com/?p=116325
- S9 ChainCatcher，"The options market enters a new paradigm"（2026-08-03，数据来自 CoinGlass）：https://www.chaincatcher.com/en/article/2279514
- S10 KuCoin 博客，IBIT 与 Deribit OI 对比：https://www.kucoin.com/blog/ibit-options-oi-vs-deribit-wall-street-bitcoin
- S11 Derive 机构交易奖励计划：https://docs.derive.xyz/integrators/programs/institutional-trading-rewards.md
- S12 Derive V3 改进说明：https://docs.derive.xyz/migrating/v3-improvements.md
- S13 Derive 清算接口：https://docs.derive.xyz/api-reference/liquidations/privateliquidate.md
- S14 Derive 使用条款：https://www.derive.xyz/terms-of-use
- S15 Derive 新费率页：https://www.derive.xyz/mm-fees
- S16 Aevo Options Fees：https://www.aevo.xyz/docs/aevo-products/aevo-exchange/fees/options-fees
- S17 The Block，Ribbon 旧金库被利用：https://www.theblock.co/post/382461
- S18 Halborn，Aevo/Ribbon 事件解析：https://www.halborn.com/blog/post/explained-the-aevo-ribbon-finance-hack-december-2025
- S19 Bybit 期权费率：https://www.bybit.com/en/help-center/article/Bybit-Option-Fees-Explained
- S20 Paradex Trading Fees：https://docs.paradex.trade/documentation/trading/trading-fees
- S21 Cryptobriefing，Paradex 期权 OI（2026-09-19）：https://cryptobriefing.com/paradex-options-oi-surge-rfq-launch/
- S22 Paradex 永续期权文档：https://docs.paradex.trade/trading/perpetual-options/understanding-perpetual-options ；https://docs.paradex.trade/documentation/perpetual-options/perp-vs-dated-options ；https://docs.paradex.trade/documentation/perpetual-options/mark-price-calculation
- S23 Hypercall docs：https://docs.hypercall.xyz/docs/introduction/
- S24 Cryptobriefing，Hypercall 成交（二手）：https://cryptobriefing.com/hypercall-sp500-options-volume-hyperliquid/
- S25 Rysk docs：https://docs.rysk.finance/
- S26 Hypersurface 第三方解析：https://hashnode.com/posts/how-hypersurface-works-under-the-hood-of-on-chain-covered-calls/68a538a5462f523c835ae7e2
- S27 Panoptic FAQ：https://panoptic.xyz/docs/faq ；主页：https://panoptic.xyz/
- S28 Premia V3（DefiLlama）：https://defillama.com/protocol/premia-v3 ；crypto.news：https://crypto.news/premia-labs-464k-arbitrum-exploit-chainflip-near-intents/
- S29 Block Scholes，Kyan 介绍：https://www.blockscholes.com/research/premia-x-block-scholes-introducing-kyan
- S30 Stryke（RootData）：https://www.rootdata.com/projects/detail/Stryke?k=ODAz ；PancakeSwap 归档页：https://docs.pancakeswap.finance/archive/legacy-products/archived-options/clamm-options
- S31 Opyn，"Squeeth has shutdown"：https://medium.com/opyn/squeeth-has-shutdown-a8a3c2869eaa ；Opyn 创始人离开：https://www.theblock.co/post/262952/opyn-co-founders-to-step-down-citing-recent-cftc-action
- S32 Thetanuts 事件：https://www.dextools.io/news/thetanuts-finance-2-1m-exploit-deprecated-vault-june-2026 ；https://www.halborn.com/blog/post/month-in-review-top-defi-hacks-of-june-2026
- S33 Overtime（DefiLlama）：https://defillama.com/protocol/overtime ；Speed Markets（DappRadar）：https://dappradar.com/dapp/speed-markets ；TIP-149 治理提案（Goverland）：https://gl.app/dao/thalesgov.eth/proposals/0xad79616287c6f9de92f07cb5ded8df86fc02bb373dcda656f43d04f902e3e39d
- S34 Volmex 交易场所：https://volmex.finance/venues ；Orderly 上线：https://volmex.finance/press/bviv-perpetual-live-on-orderly ；Hyperliquid 上线：https://cryptobriefing.com/volmex-bitcoin-volatility-futures-hyperliquid/
- S35 Buildix BVIV：https://www.buildix.trade/hyperliquid/mkts-BVIV ；https://www.buildix.trade/blog/vix-perpetual-futures-cboe-bviv-hyperliquid-funding-2026 （2026-10-03）；Oak Research：https://oakresearch.io/en/hyperliquid/hip-3/markets/mkts:BVIV
- S36 CME BVX：https://www.cmegroup.com/media-room/press-releases/2026/5/05/cme_group_to_launchbitcoinvolatilityfuturescontracts.html ；首笔成交：https://www.cmegroup.com/media-room/press-releases/2026/6/05/cme_group_announcesfirsttradesfornewbitcoinvolatilityfutures.html
- S37 Cboe VIX 永续规划：https://cryptobriefing.com/cboe-vix-perpetual-futures-plan/
- S38 Cega 关停：https://www.theblock.co/amp/post/328514/defi-derivatives-protocol-cega-to-sunset-platform-by-end-of-year-following-acquisition
- S39 OAK Research，"Why on-chain options never took off"（2026-10-12）：https://oakresearch.io/en/reports/sectors/why-on-chain-options-never-took-off-anatomy-five-generations-failure
- S40 Friktion 关停：https://cointelegraph.com/news/solana-defi-project-friktion-shuts-down-its-user-platform
- S41 Polynomial 关停：https://www.kucoin.com/news/flash/defi-derivatives-protocol-polynomial-to-cease-operations-and-shut-down-chain-and-trading-products
- S42 Portnaya，arXiv 2606.19517（2026-06-17）：https://arxiv.org/abs/2606.19517
- S43 Fabi、Marfè、Ruffo、Schönleber，"Market Efficiency in Prediction Markets: A Comparison with Derivatives"（2026-07-29）：https://afajof.org/management/viewp.php?n=262528
- S44 GitHub implied-odds：https://github.com/ivanalonso-dev/implied-odds
- S45 GitHub CRYPTO-OPTIONS-LATENCY-ARB：https://github.com/ayushk2s/CRYPTO-OPTIONS-LATENCY-ARB
- S46 Substack，"Polymarket overprices volatility"（2025-01-21）：https://podshopguy.substack.com/p/polymarket-overprices-volatility
- S47 Quantmemo 跨市场套利（只有示例数字，2026-02-24）：https://quantmemo.com/strategies/cross-market-arbitrage
- S48 Polymarket"Bitcoin above"规则（镜像页，2026-06）：https://www.frenzycap.com/predictions/event/polymarket/bitcoin-above-on-june-20-2026
- S49 Kalshi 加密市场帮助：https://help.kalshi.com/en/articles/13823838-crypto-markets ；BTC 合约条款：https://kalshi-public-docs.s3.amazonaws.com/contract_terms/BTC.pdf ；触及最低价合约：https://kalshi.com/markets/kxbtcminmon/btc-one-touch-minimum/kxbtcminmon-btc-26jan31
- S50 Galaxy Research，HIP-4（2026-06-09）：https://www.galaxy.com/insights/research/hyperliquid-hip-4-prediction-markets-polymarket-kalshi-analysis
- S51 Cryptobriefing，HIP-4 日成交 8,000 万美元（2026-06-29）：https://cryptobriefing.com/hyperliquid-prediction-markets-80m-daily-volume/
- S52 crypto.news，HIP-4 开放部署后成交翻三倍：https://crypto.news/hyperliquid-hip-4-volume-triples-after-open-rollout/
- S53 OKX Event Contracts：https://www.okx.ac/learn/okx-event-contracts ；https://news.bitcoin.com/okx-launches-simplified-event-contracts-for-bitcoin-and-ether-price-predictions
- S54 Bybit Odds（2026-09-16）：https://crypto.news/bybit-launches-odds-for-fixed-return-btc-and-eth-price-trades/
- S55 Binance 预测市场：https://www.theblock.co/post/395817/binance-tests-prediction-market-feature
- S56 IBIT 持仓限额：https://cdn.cboe.com/resources/regulation/circulars/regulatory/RC26-011-Position-and-Exercise-Limit-Increases-for-Options-on-iShares-Bitcoin-Trust-IBIT-.pdf ；https://www.nyse.com/publicdocs/nyse/markets/nyse-arca/rule-filings/sec-approvals/2026/(SR-NYSEARCA-2026-76)_34-105920.pdf ；https://www.miaxglobal.com/alert/2026/05/19/miax-exchange-group-option-markets-position-and-exercise-limits-increase
- S57 Mallory，arXiv 2605.29309：https://arxiv.org/abs/2605.29309
- S58 Kaiko，IBIT 与 Deribit 尾部风险分化：https://www.kaiko.com/news/kaiko-research-highlights-tail-risk-divergence-between-ibit-and-deribit-options ；ETF Express（2026-06-11）：https://etfexpress.com/2026/06/11/new-research-finds-bitcoin-options-markets-converging-across-tradfi-and-crypto/
- S59 Cryptobriefing，Bullish 期权 OI 第二（2026-06-22）：https://cryptobriefing.com/bullish-second-btc-options-open-interest/
- S60 Binance 黄金白银期权：https://tradersunion.com/news/brokers-news/show/2888782-binance-launches-usdt-settled-gold-options/
- S61 OKX 期权费（第三方，冲突）：https://cryptoticker.io/en/okx-fees/ ；https://www.bitdegree.org/crypto/tutorials/okx-fees
- S62 Typus docs：https://docs.typus.finance/modified-dutch-auction ；https://docs.typus.finance/vault-bidder-option-buyer
- S63 Ribbon 拍卖表现分析：https://www.research.ribbon.finance/blog/ribbon-auction-performance-analysis ；Paradigm，"DOVs - A Tale of Two Auctions"：https://paradigm.co/blog/dovs-a-tale-of-two-auctions ；Deribit Insights 抢跑讨论：https://insights.deribit.com/?p=8072
- S64 arXiv 2512.20190（Hegic 定价）：https://arxiv.org/abs/2512.20190
- S65 Králik 和 Váradi（2024），Finance Research Letters：https://ideas.repec.org/a/eee/finlet/v61y2024ics1544612323012461.html
- S66 Zaitsev（2019），反向期权 PCP：https://www.arxiv.org/pdf/1901.04770
- S67 Deribit HYPE 期权：https://tradersunion.com/news/brokers-news/show/2464516-deribit-unveils-hype-usdc-derivatives/ ；Deribit 合约上线政策：https://support.deribit.com/hc/en-us/articles/25944688876957-Contract-Introduction-Policy
- S68 KuCoin 期权服务公告（2025-12-24，没能打开）：https://www.kucoin.com/announcement/kucoin-option-trading-notice-251224
- S69 CVI 合约：https://www.github.com/coti-io/cvi-contracts
- S70 本目录 `01-pm-major.md`（Polymarket 与 Kalshi 的费率、地区限制、15 分钟市场 maker 数据及其原始来源）
- S71 Thetanuts V4 和 Odette（MEXC 新闻）：https://www.mexc.com/news/1149001
- S72 Moby 扩展到 Berachain：https://prnewswire.co.uk/news-releases/moby-a-leading-options-protocol-expands-to-berachain-mainnet-302377647.html
- S73 CoinPerps 期权统计：https://www.coinperps.com/learn/crypto-options-statistics
- S74 SOFA.org（DefiLlama）：https://defillama.com/protocol/sofa.org
- S75 Binance 双币投资 FAQ：https://www.binance.com/sl/support/faq/what-is-binance-dual-investment-09911be9f5754c34806bd3ab4a427e0e ；Kraken Dual Investments：https://www.kraken.com/gb/features/dual-investments
