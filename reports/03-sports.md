# 链上体育博彩、交易所型体育盘口与赔率套利

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-11（数字均为当日或标注日期的检索结果）。
> 一句话结论：2026 年链上“庄家池”模式基本崩了（Azuro 2026-10-22 起暂停新下注，Overtime 2026-07-21 起不再接受外部 LP）。对个人 bot 来说，现在真正可做的是**在订单簿型场所挂单做市**（Polymarket 体育/电竞流动性奖励与 maker 返佣、SX Bet maker 奖励、Kalshi 流动性激励），用 Pinnacle 或 Betfair 的去水价格当“公允价”，必要时去另一个场所吃单对冲。两边都吃单的纯套利（taker-taker surebet / 跨场所套利）在 2026 年的费率下基本被手续费吃光，实测利润中位数大约 1 美分甚至更低。

---

## 0. 阅读说明与通用换算

- **[声明]** 本文所有“费率等效成本”都是我按官方公式推导的，没有任何场所直接给出这个数。设 p 为买入价格（0 到 1 的隐含概率），并假设价格公允：
  - Polymarket 体育 taker：每股手续费 = 0.05 × p × (1 − p)，按买入成本算等于 5% × (1 − p)。p=0.5 时为 2.5%，p=0.8 时为 1.0%，p=0.2 时为 4.0%。
  - Kalshi taker：每份合约手续费 = 0.07 × p × (1 − p)（向上取整到美分），等于 7% × (1 − p)。p=0.5 时为 3.5%。
  - Kalshi maker（只在“非标准”系列收，含部分体育系列）：0.0175 × p × (1 − p)，等于 1.75% × (1 − p)。
  - SX Bet taker：只对赢的注收净利润的 1%，期望成本约为 1% × (1 − p)。p=0.5 时约 0.5%。
  - BetDEX：每个市场净利润收 1%，maker 和 taker 一样，期望成本约 1% × (1 − p)。
  - Betfair：基础佣金 5%（各地区和市场不同）收在市场净利润上，期望成本约 5% × (1 − p)；52 周毛利超过 2.5 万英镑后另收 Expert Fee。
- **跨场所吃单套利的最低价差**（p≈0.5，两条腿都吃单）：
  - Polymarket + Kalshi：0.0125 + 0.0175 = 每 1 美元赔付约 3 美分。这和 PredictMarketCap 实测的“约 3 美分最低可行价差”一致。
  - Polymarket + SX Bet：约 0.0125 + 0.005 = 1.75 美分。
  - SX Bet + BetDEX：约 0.5 + 0.5 = 1 美分。
  - 如果其中一条腿改成挂单：Polymarket、SX Bet 和 Kalshi 的大部分系列 maker 免费，最低价差可以降到约 0.5 美分加上你的风险缓冲。**这一点是本板块所有可行策略的核心。**
- **合规提醒 [声明]**：体育博彩在很多司法辖区受管制，有的地方（例如中国大陆）禁止参与境外博彩，个人参与可能违法。本文只记录各场所自己的准入规则，不构成法律意见。用 VPN 绕过地区限制违反所有场所的条款，封号和冻结资金的风险很高。

---

## 1. 场所与产品清单

规模口径：DefiLlama 的“volume”是成交时的下注额。SX Bet 把双方赌注都计入，所以数字偏高。Kalshi 和 Polymarket 用 DeFi Rate 的名义成交额。

### 1.1 链上体育博彩协议（庄家池或预言机定价）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Azuro | 体育博彩基础设施；LP 当庄（Liquidity Tree + vAMM），30 多个前端共用一个池 | Polygon、Gnosis、Arbitrum、Base、Linea、Chiliz | **暂停**：2026-10-22 17:00 UTC 起停止接受新下注，已有注单照常结算 | TVL 约 5.4 万美元（DefiLlama，2026-11-11）。过去一年池子“fees”（池利润）为 −16.7 万美元，即 LP 净亏。官网称 2022–2026 年累计下注额超过 4 亿美元；DefiLlama 只记到 1 年约 958 万美元（适配器覆盖不全，两个数字冲突） | 赔率里含水，池子赚的是下注额减去派彩 | 数据提供方给赔率，vAMM 随下注调价，AzuroDAO 负责争议 | 原本有 SDK、子图和合约；现在暂停 | 无 KYC，前端各自做地区封锁 | azuro.org；gem.azuro.org；DexWin X 帖（2026-10-21）；DefiLlama API |
| Overtime（原 Thales） | 链上体育博彩 AMM，“池对人” | Optimism、Arbitrum、Base（另支持 Polygon 历史数据） | 运行中；**2026-07-21 起只有国库一个 LP**（OIP-265），不再接受外部存款 | 30 天成交 973 万美元，1 年 1.047 亿美元，累计 1.92 亿美元；1 年庄家利润 267 万美元；TVL 约 108 万美元（DefiLlama，2026-11-11） | 文档写协议费“目前 2%”加在预言机赔率上；OIP-255（2026-02 草案）提议降到 1%，是否通过未查到 | 赔率来自 Pinnacle、OpticOdds 等，通过 Chainlink 上链（merkle 树），加 2% 费；每个市场有风险上限，超限即停止该方向接单；Live 下单需 Chainlink 节点复核并设滑点，1 分钟内无回复就失败 | 合约可直接调用（SportsAMMV2 等），但 quote 和 merkle 证明来自 api.overtime.io，**API key 不发给个人或爱好者项目** | 无注册、无 KYC，宣称“不限制赢家”，合约里也没有排除用户的函数 | docs.overtime.io（llms-full.txt）；OIP-265；OIP-255；DefiLlama |
| Divvy.bet | Solana 体育与小游戏，“人人可当庄”的庄家池 | Solana | 网站还能打开；活跃度很低 | TVL 约 3.96 万美元（DefiLlama，2026-11-11）；早年自称累计 420 万美元下注 | 未查到 | 庄家池对赌 | 未查到公开 API | 未查到 | divvy.bet；DefiLlama；Jupiter 论坛 |
| BetSwirl | 链上博彩，以赌场为主，体育通过 Azuro 接入 | 多链（Arbitrum、Polygon、BSC、Base、Avalanche、Unichain） | 体育部分随 Azuro 暂停 **[推断]** | DefiLlama TVL 为 0（2026-11-11） | — | 赌场池加 Azuro 体育 | 有 SDK（历史） | 未查到 | DefiLlama |
| Levr Bet | 单场体育盘口，带 2x–5x 杠杆；有 Vault（庄家池） | Monad | 运行中（DefiLlama 2026 年才收录） | TVL 约 184 万美元（DefiLlama，2026-11-11）；成交量未查到 | 未查到 | 杠杆体育盘加 vault 当对手方（细节未查到） | 未查到 | 未查到 | levr.bet；DefiLlama |
| PredictStreet | 体育等二元 YES/NO 份额，USDC.e 足额抵押 | ADI Chain | 运行中，量很小 | TVL 约 194 万美元；30 天成交 15.9 万美元（DefiLlama，2026-11-11）；累计数字异常偏大，可疑 | 未查到 | 二元份额 | 未查到 | 未查到 | DefiLlama |
| Sport.fun | 足球“球员份额”交易（类似梦幻足球），不是赛果盘 | Base | 运行中 | TVL 约 185 万美元；30 天成交 309 万美元（DefiLlama，2026-11-11） | 未查到 | 份额交易 | 未查到 | 未查到 | DefiLlama |
| Purebet | Solana 上的体育赔率聚合器（曾聚合 Azuro、BetDEX 等） | Solana | **疑似已停**：目录页写“Purebet may be over” | — | — | 聚合路由 | — | — | madeonsol.com/tools/purebet |
| Liquidity House | 给持牌赌场提供“资金池即服务” | Etherlink | 运行中，与体育关系不大 | TVL 约 115 万美元 | 按 GGR 分成 | B2B 资金池 | — | 只对持牌运营商 | liquidity.house；DefiLlama |

### 1.2 订单簿型或交易所型体育盘口（P2P）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| SX Bet | P2P 体育交易所（订单簿），支持串关 RFQ | SX Rollup（chainId 4162，Arbitrum Orbit 体系） | 运行中；**2026-08-26 切换到 V3**，V2 API 失效 | 30 天成交 1.376 亿美元，1 年 8.35 亿美元，累计 11.06 亿美元（DefiLlama，双边计入，2026-11-11）；30 天手续费 21.6 万美元 | taker 收**赢注净利润 1%**，maker 0%，串关 5%；V3 可以按账户设费率。2024-02-29 至 2025-10-01 期间零佣金 | 链下撮合加链上托管结算；赔率阶梯 0.125%；**live taker 延迟默认 8 秒**（按联赛 3–10 秒），赛前 0 秒；只加流动性的挂单立即生效 | 有完整 REST 和 WebSocket（Centrifugo）；V3 需要 proxy 钱包和 API key；限频示例：POST /orders-v3 每 60 秒 5,500 次；有 heartbeat 撤单保护 | 不对美国开放，另有受限国家清单（条款页列表未能渲染出来）；链上钱包，基本无 KYC **[推断]** | docs.sx.bet；api.sx.bet/metadata/obv3；DefiLlama；SX 博客 |
| BetDEX | 体育交易所（back/lay） | Solana（Monaco Protocol） | 运行中（首页 2026-11-11 能看到盘口和深度） | 首页单个盘口深度多在几百到几千美元（2026-11-11 抓取）；总成交未查到 | **每个市场净利润 1%**，maker 和 taker 一样（开发者 FAQ）。第三方目录写“3%（Monaco 1% + BetDEX 2%）”，两者冲突，以官方 FAQ 为准 | 交易所撮合 | REST + Stream WebSocket；限频每分钟 5,000 次；**API 要求“Basic Verification”且每周成交至少 500 美元** | 有地区封锁（检测到地区就提示“Limited access due to location”）；当前持 Anjouan 牌照（2022 年是马恩岛牌照） | betdex.com；developers.betdex.com；madeonsol |
| Polymarket 国际站（体育/电竞） | 预测市场 CLOB（二元份额），体育是重点品类 | Polygon（结算资产已转为 pUSD） | 运行中 | 体育周成交 4.99 亿美元（2026-09-07 至 09-13，DeFi Rate）；全站 TVL 约 3.13 亿美元（DefiLlama，2026-11-11）；Polymarket US 当周 13.2 亿美元（没有分品类） | 体育 taker 费率 0.05（2026-07-10 从 0.03 上调），最高每 100 股 1.25 美元；**maker 0 费**，返还 15% 的 taker 费（原来 25%）；Combos 费率 0.05、无返佣 | CLOB；体育市场**开赛时自动撤掉所有挂单**；live 期间可吃单的订单进入“secondsDelay”延迟窗口，延迟中不能撤；有流动性奖励（二次方打分） | CLOB REST/WS、SDK（TS/Python）；POST /order 持续上限每秒 200 次（2026-06-01）；有 Combos RFQ 做市接口 | 链上钱包；美国、英国、法国、德国、意大利、澳大利亚、新加坡、泰国、台湾、波兰、比利时、巴西等为“只能平仓”或完全封锁；**马耳他只限制体育**；日本、韩国、荷兰、爱尔兰是前端只能平仓 | docs.polymarket.com（fees、changelog、geoblock、rewards）；DeFi Rate；DefiLlama |
| Kalshi（体育） | CFTC 监管的 DCM 事件合约交易所，体育占大头 | 中心化；另有通过 DFlow 和 Jupiter 发行到 Solana 的代币化版本 | 运行中 | 体育周成交 32.65 亿美元（2026-09-07 至 09-13，DeFi Rate），占两家体育总量 86.7% | taker 0.07 × C × P × (1 − P)，每 100 份 0.07–1.75 美元；大多数系列 maker 免费；部分体育系列（ATP、德甲、Ballon d'Or 等）收 maker 费 0.0175；Combos 的 maker 费为 taker 的 50% | CLOB + RFQ（串关/组合）；有“流动性激励计划”（按挂单打分，每秒快照） | 完整 REST/WS/FIX；RFQ 接口公开；按等级限频 | **强 KYC**；2025-10 起对约 140 个国家开放，受限清单在会员协议里（PDF 被拦截，没能核对原文；二手来源列出加拿大、法国、波兰、俄罗斯、新加坡、台湾、泰国、英国、委内瑞拉等）；2026-04 巴西封锁 | kalshi.com/fee-schedule；kalshi.com/incentives；help.kalshi.com；DeFi Rate |
| Kalshi 代币化（DFlow、Jupiter） | Kalshi 合约的 Solana SPL 代币，可链上买卖 | Solana | 运行中（2025-12-01 上线） | 2025-12 中旬累计 2,860 万美元（The Block 等）；2026 年数据未查到 | Kalshi 费加路由费（未查到明细） | 链上和链下流动性聚合 | DFlow Prediction Markets API | **买入结果代币需要 Proof KYC**，应用方还必须做地区封锁 | pond.dflow.net；The Block |
| Novig | 体育预测市场（DCM 名为 Ludlow Exchange） | 中心化 | 2026-06 获 CFTC DCM 批准；2026-10 CFTC 要求暂缓部分自认证合约 | 未查到 | 未查到 | 交易所 | 未查到 | 仅美国 | DeFi Rate；Front Office Sports |
| ProphetX | 体育预测交易所 | 中心化 | 2026-06 获 CFTC 批准，几天后全美重新上线 | 未查到 | 未查到 | 交易所 | 未查到 | 仅美国 | Covers；DeFi Rate |
| Sporttrade | 美国体育交易所 | 中心化 | **已退出美国线上体育博彩**（NJ 于 2026-05-25 关闭，AZ、CO、IA、VA 于 06-25 关闭），在等 CFTC 批准 | — | — | — | — | 仅美国 | Yogonet；gambling.com |
| Betfair Exchange | 全球最大体育交易所 | 中心化 | 运行中 | 未查到最新成交 | 基础佣金约 5%（各地区不同；英爱赛马部分 2%）；**Expert Fee**（2025-01-06 起取代 Premium Charge）：52 周毛利低于 2.5 万英镑不收，2.5–10 万英镑收 20%，10 万英镑以上收 40% | 订单簿；in-play 有下注延迟 | 成熟的 API-NG + Stream；**live app key 一次性激活费 499 英镑**，需 KYC | 受限国家含美国、中国、澳门、法国、德国、加拿大、土耳其、波兰等（二手清单，待以官方为准） | Betfair 开发者支持页；Racing Post |
| Smarkets、Matchbook、Betdaq | 欧洲体育交易所 | 中心化 | 运行中 | 未查到 | 二手来源：Smarkets、Betdaq 约 2%；Matchbook 1.5–2%（说法冲突） | 订单簿 | 都有 API（Matchbook 和 Betdaq 需申请） | KYC；主要面向英国和欧洲 | 联盟评测站（弱来源） |
| Orbit Exchange 及亚洲交易所（Sharp Exchange、Piwi247、4casters、Fair999） | 共享 Betfair 流动性的白标交易所，或亚洲 P2P 交易所 | 中心化，经经纪商接入 | 有说法称 Orbit 已从 BetInAsia 下架、由 Sharp Exchange 接替，**未能核实** | 未查到 | Orbit 约 3%，Sharp 约 2.5%（弱来源） | 订单簿 | 经纪商 API | 经纪商 KYC | sharproute；oddspapi 博客（弱来源） |
| Hyperliquid HIP-4 结果市场 | 链上订单簿结果合约 | Hyperliquid | 2026-05-02 主网上线（首批是 BTC 日内二元）；**体育是否上线未能核实** | — | 宣称零费 | 订单簿 | HL API | 无 KYC（前端有地区限制） | Galaxy、blockeden 等二手来源 |
| Predict.fun、Myriad、Limitless、Opinion、Probable、Wager Predict 等 | 通用预测市场，部分有体育 | BNB、Blast、Abstract、Base 等 | 运行中 | Predict.fun TVL 约 996 万美元；Myriad 约 17.8 万美元；Limitless 约 31.4 万美元；Wager Predict 约 17.6 万美元（DefiLlama，2026-11-11） | 未逐个查 | 订单簿或 AMM | 部分有 API | 各不相同 | DefiLlama |
| Hedgehog Markets | Solana 预测市场 | Solana、Eclipse | 半休眠 | TVL 约 4.6 万美元 | — | — | — | — | DefiLlama |

### 1.3 传统庄家、经纪商与比价工具

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Pinnacle | 低水位“尖锐”庄家，是行业公允价的基准 | — | 运行中 | — | 水位约 2–4%（OddsPapi 实测 2026-10-13：胜负盘中位 4.02%） | 庄家报价，限额随市场和时间变化 | **公开 API 自 2025-07-23 起关闭**，只给“高价值客户、商业伙伴、学术”定制数据；第三方转售 Pinnacle 赔率（pinnapi、PinnWire、SharpAPI 等，有付费也有免费档） | 不接受美国、英国、法国、荷兰、西班牙、德国、新加坡等（二手清单）；“Winners Welcome”，但违反条款、AML 或 ATL 仍会被限 | pinnacleapi GitHub；odds-api.io；OddsPapi |
| PS3838 及亚洲盘（Singbet/Crown、SBOBet、IBC/Maxbet） | 亚洲尖锐庄家 | — | 运行中 | — | 亚盘水位低 | 只能经代理或经纪商 | 经纪商 API（Mollybet/BLACK 等） | 经纪商 KYC；地区各异 | vip-grinders（联盟评测）；SBR 论坛 |
| BetInAsia（BLACK）、Sportmarket（Molly）、AsianConnect | 下注经纪商，聚合亚洲庄家和交易所 | — | 运行中 | — | 经纪商加点；BetInAsia 每月 1 次免费提现，之后收 2%（用户评论） | 一个账户分单到多个庄家 | Mollybet API（BLACK 是其白标，2018 年的说法） | KYC；有用户投诉提现纠纷（Trustpilot 3/5） | Trustpilot；SBR |
| 加密软庄（Stake、Cloudbet、Sportsbet.io、Thunderpick、Duelbits、Rollbit 等） | 中心化加密体育博彩 | — | 运行中 | — | 水位高（bet365 实测 6.7%，可作软庄参照） | 庄家 | 一般没有下注 API | 会限制或封禁套利者和 +EV 玩家 **[声明，行业常识，未逐个核实]** | OddsPapi（水位对比） |
| OddsJam | 套利、+EV、middle 扫描工具；另有“Prediction Insiders”专门覆盖 Kalshi 和 Polymarket | — | 运行中 | 2026-03 其预测市场信号中 88% 是体育 | Prediction Insiders Gold 199.99 美元/月；Positive EV Global 399.99 美元/月；最高 999 美元/月（BettorEdge 评测，2026-05） | 扫描与提醒 | 有 odds API（另付费） | — | bettoredge.com |
| RebelBetting | 欧洲 surebet 和 value bet 扫描 | — | 运行中 | 官方宣传 value betting 收益率 3.7%/注（自我宣传） | 89 欧元/月起，Pro 169 欧元/月（第三方 2026-03 核对；另有 119 欧元的说法） | 扫描 | — | — | hiltonsoftware；tothe92 |
| 赔率数据 API（OddsPapi、The Odds API、OpticOdds、odds-api.io、SharpAPI） | 原始数据源 | — | 运行中 | OddsPapi 称覆盖 346+ 家，含 Polymarket、Kalshi、SX、Overtime | OddsPapi 免费档每月 250 次请求；SharpAPI Sharp 档 399 美元/月 | REST/WS | API key | — | oddspapi.io；sharpapi.io |

---

## 2. 套利与类做市机会

按“对个人 bot 的综合吸引力”从高到低排列。score 是对个人 bot 综合吸引力的 0–100 自评分。

### 2.1 Polymarket 体育/电竞冷门市场：流动性奖励 + maker 返佣 + 公允价对冲（score 72）

**机制**
- 第一条腿：在 Polymarket 体育/电竞市场挂双边限价单，离中间价不超过最大价差（通常 2.5–4.5 美分），单笔不小于最小规模（20–1,000 股）。收益来自三块：每日流动性奖励（二次方打分）、成交后从 taker 费里分到的返佣（体育是 15%），以及买卖价差。
- 第二条腿（可选）：成交后去 Betfair、SX Bet、BetDEX 或 Pinnacle（经经纪商）吃单对冲，或者在同一个市场反向挂单把库存出掉。
- 价差的来源：冷门期货盘（例如“下一场对手是谁”“赛季 MVP”“电竞赛事冠军”）的奖励预算和实际成交量严重不成比例，预算是官方按市场定的。

**证据与数字**
- 2026-11-11 实测公开接口 `GET clob.polymarket.com/rewards/markets/multi?q=sports`（前 1,000 条结果）：963 个市场的奖励率合计约每天 4,060（单位应为 pUSD/USDC **[推断]**）。其中 **685 个市场 24 小时成交不到 1,000 美元，合计奖励率约每天 2,087**。
  - 例子：“Will Johnny Walker fight Curtis Blaydes next?”，奖励每天 224，24 小时成交约 160 美元，最小 20 股，最大价差 4.5 美分。
  - 例子：“Will Bilibili Gaming win Worlds 2026?”，奖励每天 406，24 小时成交约 1.6 万美元。
  - 例子：“UMass vs. Toledo”，奖励每天 50，最小 1,000 股，最大价差 2.5 美分。
  - 注意：文本检索“sports”会混进非体育市场（如“超级碗广告”）。
- 官方 changelog：2026-03-17 March Madness 发了 200 万美元以上的奖励，挂单要存活至少 3.5 秒才算；live 阶段整场独赢盘每天 6 万美元。另有二手摘要称 2026 年 4 月体育和电竞奖励超过 500 万美元，世界杯奖励期是 06-11 到 07-19（来自 docs.polymarket.com/cn 摘要，未逐字核对）。
- 打分方式（官方）：每分钟在随机时刻采样一次，单笔得分 S = ((v − s) / v)² × 规模，其中 v 是最大价差，s 是你离调整后中间价的距离。中间价在 0.10–0.90 之间时，单边挂单也能得分，但要除以 c=3。超出这个区间必须双边挂单。每天最多 1,440 个样本，按你占全体的比例分配。
- maker 返佣：按 fee_equivalent = C × 0.05 × p × (1 − p) 在**同一个市场内**按比例分配，每天以 pUSD 发放，满 1 美元才发。
- **没有找到**小型做市商的已审计收益数据，只有博客自称“一晚赚 340 美元”这类不可信的说法。

**资金与基础设施**
- 每个市场 200–2,000 美元库存就够拿到奖励门槛。1–5 万美元可以覆盖几十个冷门市场。
- 需要：CLOB 签名下单（官方 Python/TS SDK）、PolyBolt 或 WebSocket 行情（RTDS 将于 2026-11-30 停用）、奖励配置轮询、Pinnacle 或 Betfair 公允价源（Pinnacle 只能用第三方 feed）、按开赛时间的风控。

**竞争**
- 热门市场（独赢、大小分）聚集了专业做市商和 Overtime 这类机构。冷门期货和电竞道具盘竞争明显更少。“competitiveness”字段可以从奖励 API 读出来，用来筛选。

**风险**
- 逆向选择：“下一场对手”“转会”类市场有人掌握内幕。消息一出你的挂单会被吃掉，单笔可能亏掉 80% 以上。
- 体育市场开赛时官方会自动撤单，但开赛时间可能提前，撤单不及时就会被扫。live 期间对手 taker 有延迟，这对 maker 有利。
- 结算争议（UMA 预言机）、pUSD 或 Polygon 链风险、长期盘资金占用（几个月）。
- 地区：你所在国家如果是“只能平仓”，就不能新开仓。
- 规则：奖励条款禁止“明显的滥用行为”，自成交或对敲刷分**不属于套利，已排除**。

**补贴**：流动性奖励（每个市场有每日预算）加 maker 返佣（体育 15%）。maker 不付费。

**来源**：docs.polymarket.com/programs/liquidity-rewards；/trading/fees；/changelog/predictions；clob.polymarket.com/rewards/markets/multi（实测）；docs.polymarket.com/api-reference/geoblock

### 2.2 SX Bet 挂单做市 + Maker Rewards（score 66）

**机制**
- 在 SX Bet 主盘挂限价单。maker 0 费，taker 只收赢注净利润的 1%。
- 官方“Maker Rewards”在指定市场按以下公式给 USDC 奖池积分：挂单规模 × (你给 taker 的赔率 / 全球共识赔率 − 1) × 最优价倍数（最高 5 倍）。订单**不需要成交**，存活至少 10 秒、单笔通常不少于 100 美元即可累积积分。
- 第二条腿：成交后去 Polymarket（挂单）、BetDEX 或 Betfair 对冲，也可以只靠公允价做无对冲做市。
- **[推断]** 为什么挂单可以同时拿奖励又是正期望：“Global Line”是含水的共识赔率（例如 Pinnacle 大分 1.97 / 小分 1.93）。按这组数去水后，大分公允赔率约 2.02。你给 taker 2.00 就已经“优于 Global Line”，可以拿积分；而你自己站在小分一边拿到的是约 2.00 的赔率，比公允的 1.98 还好，所以成交了也是正期望。也就是说，在“含水线”和“公允线”之间存在一个既拿奖励又正期望的区间。前提是 Global Line 确实接近 Pinnacle 的含水价。如果它用的是各家最优价，这个区间会变窄。

**证据与数字**
- SX Bet 30 天成交 1.376 亿美元（DefiLlama，双边计入，2026-11-11），30 天手续费 21.6 万美元。DefiLlama 的方法论写明 maker 不分佣金，“USDC maker rewards 是独立的激励预算”。
- 实测 api.sx.bet/metadata/obv3（2026-11-11）：live taker 延迟默认 8,000 毫秒（各运动 5–10 秒，个别联赛 3–6 秒），赛前 0 毫秒；最小下单和最小挂单都是 1 USDC；赔率阶梯 0.125%。延迟期间 maker 可以撤单，**taker 撤单无效**。这是专门为 maker 设计的防毒性流机制。
- 每个市场奖池金额：**未查到**（奖励页在调研时的访问地区不显示）。

**资金与基础设施**
- 1,000–20,000 美元。需要 V3 proxy 钱包、API key 和 EIP-712 签名，Centrifugo WebSocket 行情，heartbeat 防断线，公允价源。
- 限频足够做市：下单每 60 秒 5,500 次，撤单每 60 秒 10,000 次，盘口快照每 300 秒 27,500 次。

**竞争**
- 历史上 SX Bet 大部分流动性来自几家大做市商（oddspapi 博客引述）。奖励市场有 5 倍“最优价”倍数，会和专业做市商正面竞争。冷门联赛和网球挑战赛应该好一些 **[推断]**。

**风险**
- SX Rollup 是独立链，出入金走跨链桥（Arbitrum 原生桥、Glide 等），有桥风险。大额提现可能被多签锁定（V3 公告）。
- 平台风险：SX 代币已于 2026 年停用，链架构在迁移。V2 到 V3 时所有挂单被强制取消，API 也不兼容。
- 结算争议：按 SX 规则结算，可能与其他场所规则不同（加时、腰斩），对冲腿可能出现规则错配。
- 地区：不对美国开放，条款里有受限国家清单。

**补贴**：Maker Rewards 的 USDC 奖池（开赛后或完赛后可领，领取需要少量 SX 作 gas，可去水龙头领）；锦标赛（Tournaments）。

**来源**：docs.sx.bet/user-guides/rewards/maker-rewards；/user-guides/trading/fees；/developers/betting-delays；/developers/rate-limits；api.sx.bet/metadata/obv3；DefiLlama API

### 2.3 跨场所“挂单 + 吃单对冲”（maker-taker），统一用公允价（score 60）

**机制**
- 选一个 maker 免费或有返佣的场所挂单：Polymarket、SX Bet、Kalshi 大部分系列。
- 成交后立刻去另一个 taker 便宜的场所吃对冲单：SX Bet（期望成本约 0.5%）、BetDEX（约 0.5%）、Pinnacle（含水）、Betfair（约 2.5%）。
- 价差来自几个方面：不同用户群体（Polymarket 散户偏好热门队）、不同币种和资金壁垒、费率结构不对称（Polymarket taker 贵、maker 免费）、更新速度不同。

**证据与数字**
- OddsPapi 2026-10-13 对 88 场的统计：Polymarket 和 Kalshi 胜负盘水位中位约 1.00% 和 1.02%，Pinnacle 4.02%，bet365 6.70%。去水后 Polymarket 距 Pinnacle 公允概率中位 0.59 个百分点，Kalshi 0.75 个百分点。也就是说，**价格平均很接近，偏差小于 taker 费，只有挂单才吃得到**。
- OddsPapi 2026-10-01 扫了 28 个盘口板，Polymarket 对庄家的 surebet：去重后 42 个，中位利润 0.44%，最高 1.53%，Polymarket 那档深度中位 4,023 美元。**未扣除手续费**，扣掉 Polymarket 2026-07 之后的 taker 费基本就没了。

**资金与基础设施**
- 两个场所都要备资金，例如 Polymarket 5,000 美元 + SX Bet 5,000 美元，并且要定期在链之间搬钱再平衡。
- 需要：统一的赛事和盘口映射（各场所 ID 不同，规则也不同：90 分钟还是含加时、平局退款等）、低延迟对冲执行、未对冲敞口上限。

**竞争**：中等。这类策略要求跨平台工程能力，散户少，但专业做市商在做。

**风险**
- 腿风险：挂单成交时多半是行情在动（逆向选择），对冲腿可能已经变价。SX 的 live 8 秒延迟会让对冲成交不确定。
- 规则错配：Polymarket 二元份额和交易所三项盘或亚盘的对应关系，取消、延期的处理不同。
- 资金在多条链之间的桥风险，以及某个场所冻结资金。

**补贴**：叠加 2.1 和 2.2 的奖励。

**来源**：oddspapi.io/blog/polymarket-arbitrage-local-bookmakers/；oddspapi.io/blog/polymarket-api-kalshi-api-vs-sportsbooks-the-developers-guide/

### 2.4 Kalshi 体育期货的流动性激励（Liquidity Incentive Program）（score 55）

**机制**
- Kalshi 按市场发奖励池。挂单不需要成交，每秒快照一次，按挂单规模和离最优价的距离打分；每个时段有 Target Size，两边都要有挂单，那次快照才算。
- 第二条腿：用 Polymarket 同一事件的价格或 Pinnacle 期货价对冲或定价。

**证据与数字**（kalshi.com/incentives，2026-11-11 抓取，第一页 50 个市场）
- 体育类例子：
  - NFL Players Traded：6,600 美元（11-10 至 11-17，竞争 High）
  - NHL 40+ 进球赛季：4,100 美元（Low）
  - Heisman 决赛圈：3,320 美元（Low）
  - 欧冠金靴：3,200 美元（High）
  - Tarik Skubal 下一支球队：3,100 美元（Low）
  - NHL 90+ 分：3,000 美元（Low）
  - ATP 总决赛资格：2,090 美元（High）
- 官方页面直接给出每个市场的“Competition: Low/Medium/High”，可以用来筛选。
- 奖励向下取整到美分，单个计划不到 1 美元不发。

**资金与基础设施**：每个市场几百到几千美元；Kalshi API（REST/WS/FIX，限频分等级）。

**竞争**：页面自己标注 Low 的市场是明确的低竞争目标。

**风险**
- 准入：强 KYC，只限约 140 个非受限国家。受限清单原文没能核实，以会员协议为准。非美国用户只能用借记卡、电汇（最少 1,000 美元）或加密货币入金。
- 监管：CFTC 正在审查各家的激励计划，Kalshi 的成交量奖励已经提前终止（见第 3 节），流动性奖励也可能随时调整。
- “下一支球队”“转会”类市场的内幕风险同 2.1。
- 部分体育系列收 maker 费 0.0175。

**补贴**：就是本条本身。另有 Combos 激励计划（help.kalshi.com 有专页，未细读）。

**来源**：kalshi.com/incentives；help.kalshi.com/incentive-programs/liquidity-incentive-program；kalshi.com/fee-schedule；help.kalshi.com/en/articles/14026044

### 2.5 Polymarket Combos（串关）RFQ 报价做市（score 48）

**机制**
- 用户请求串关报价，做市商在 400 毫秒内回价，用户在 10 秒内接受，做市商有 1 秒的 last look。
- 你用各条腿的公允价加上相关性模型给串关定价。成交后可以拆成单腿去 CLOB 或其他场所对冲。
- 串关天然高水位，因为散户偏好串关，这也是做市商利润的来源。

**证据与数字**
- 官方文档开放给任何 Polymarket 账户（需要 Relayer API key 和交易授权），没有写白名单。
- Overtime 用国库资金在 Polymarket 上为 Combos 报价（Overtime 文档和 OIP-265），说明已有机构在竞争。
- Combos taker 费率 0.05，无 maker 返佣。
- 利润数据：**未查到**。

**资金与基础设施**：串关单个敞口小，但相关性尾部风险大，建议至少 5,000 美元；需要 WebSocket RFQ 会话、亚秒级报价引擎和相关性模型（同场串关最难）。

**竞争**：Overtime 加上专业串关做市商。冷门联赛组合可能有空间 **[推断]**。

**风险**：相关性定价错误（例如同场独赢 + 大分）；last look 规则；整组串关的结算争议。

**补贴**：未查到 Combos 专属补贴（Kalshi 有 Combo Incentive Program）。

**来源**：docs.polymarket.com/trading/combos/market-makers；/trading/combos/overview；docs.overtime.io

### 2.6 BetDEX（Solana）交易所做市与跨交易所对冲（score 42）

**机制**：BetDEX 盘口薄（2026-11-11 首页单个价位几百到几千美元），而且 maker 和 taker 一样只收净利润 1%，适合挂双边单，并对 SX Bet、Betfair、Polymarket 做价差对冲。

**证据与数字**：官方 FAQ 写明 1% 净利润佣金、不区分 maker 和 taker；API 门槛是 Basic Verification 加上每周成交至少 500 美元（新用户有 2 周宽限期）；限频每分钟 5,000 次。成交量和做市商收益：**未查到**。

**资金与基础设施**：2,000–10,000 美元；REST + Stream API。

**竞争**：低到中 **[推断]**（流动性薄，说明做市商不多）。

**风险**：地区封锁（官方会检测 VPN）；牌照从马恩岛换成了 Anjouan（监管更弱）；单个盘口深度小，容量有限；提现与托管风险。

**补贴**：未查到做市补贴。

**来源**：developers.betdex.com；developers.betdex.com/faqs；betdex.com

### 2.7 对预言机定价的链上庄家做 +EV 下注（Overtime 及同类）（score 38）

**机制**
- Overtime 的赔率来自 Pinnacle 或 OpticOdds，经 Chainlink 上链，再加约 2% 协议费。
- 当主流庄家已经变价、而 Overtime 链上 merkle 根还没更新时，或者 OpticOdds 共识与 Pinnacle 出现分歧时，在 Overtime 下注可能是正期望。它宣称不限制赢家，只有每个市场的风险上限。
- 另一种用法：把 Overtime 当作 surebet 中“不会被封号”的那条腿，另一条腿用软庄。

**证据与数字**
- OIP-255（2026-02）：协议过去一年“实现边际约 1–2%”，LP“长期净亏”，外部 LP 大量撤离。这说明有人在系统性地从池子里赚钱（价差或信息优势）。但这是全体下注者的合计，不能说明个人能稳定赚到。
- OIP-265 之后，池子只有国库一个对手方，过去一年庄家利润 267 万美元（DefiLlama），说明整体流向对庄家有利。
- 赔率数据刷新：/liquidity 接口约每 5 分钟刷新一次；live 交易必须经 Chainlink 节点复核并设滑点，1 分钟不回复就失败，延迟套利基本被堵住。

**资金与基础设施**：小（单个市场上限通常只有几百到几千美元，从 /liquidity 接口的 maxStake 示例看）。**bot 化的主要障碍是 API key 不发给个人项目**。抓取前端的私有接口可能违反条款，不建议。

**竞争**：不透明。

**风险**：赔率错误时官方有权取消（条款写明“Obvious odds errors may be cancelled”）；中奖 90 天内不领取就作废；合约风险；国库池容量小。

**补贴**：联盟返佣（最多 50% 协议费），但用来给自己刷返佣涉及多账户，**不属于套利，已排除**。

**来源**：docs.overtime.io/llms-full.txt；OIP-255；OIP-265；DefiLlama

### 2.8 Polymarket ↔ Kalshi 同一赛事或期货的纯套利（taker-taker）（score 35）

**机制**：两边都是二元合约。在 A 买 YES、在 B 买 NO，只要 价格A + 价格B + 双边手续费 < 1，就能锁定利润。

**证据与数字**（PredictMarketCap 2026-08-30 研究，有公开数据集，CC BY 4.0）
- 只选报价新鲜的配对：价差中位 0.78 美分，90 分位 2.5 美分，最大 7.5 美分。
- 价差持续至少 2 美分的“事件段”共 385 个（2026 年 3 月到 8 月）：峰值中位 2.9 美分，90 分位 5.7 美分；持续时间中位 4.5 小时，最长 26 天（一个世界杯冷门期货，要锁定资金约 96 美分/股）。
- 最低可行价差：中间价位约 3 美分，冷门（价格低于 15 美分）约 1 美分。Polymarket 2026 年开始收费后，最低可行价差约翻了一倍。
- 结论原话：“Arbitrage exists. Free money mostly does not.” 136 个新鲜配对里只有 68 个扣费后账面盈利，中位约 1 美分。
- 另有开发者自建 bot 后报告“几乎没有可观的套利，出现的也在 10 秒内关闭”（dev.to）。
- 体育单场：赛前几小时到开赛这段，盘口变化快。上面的研究只跟踪了两个事件（世界杯冠军和巴西大选），体育单场的数据**未查到**。

**资金与基础设施**：资金锁到结算。期货盘年化回报可能低于美债（研究里有一个案例：约 2.4 美分锁两年）。需要事件映射，以及两个场所的账户（Kalshi 要 KYC）。

**竞争**：高（OddsJam、Prediction Hunt、laikalabs 等工具都在推这个）。

**风险**：结算规则不一致（Kalshi 规则和 UMA 结算可能不同），提现和托管，Kalshi 账户准入。

**补贴**：用 maker 单代替其中一条 taker 腿就退化为 2.3。

**来源**：predictmarketcap.com/analysis/prediction-market-arbitrage-study；dev.to/michaelmustopo/built-a-prediction-market-arbitrage-no-sizable-arbitrage-found-36cf

### 2.9 交易所或预测市场 ↔ 软庄的经典 surebet（score 32）

**机制**：软庄（含加密软庄）某个选项赔率偏高，另一边去交易所、Polymarket 或 Pinnacle 下注，锁定利润。

**证据与数字**
- 2026-10-01 OddsPapi 扫描：中位 0.44%，最高 1.53%，未扣手续费。
- 学术证据：Kaunitz、Zhong、Kreiner（2017，arXiv 1710.02824）用公开赔率的“共识”做 value betting，5 个月实盘 256 注，每注 50 美元，盈利 957.5 美元，收益率 8.5%。但真钱下注**几周到几个月内账户就被严重限额**，最低被限到 1.25 美元一注。
- 工具：RebelBetting 89 欧元/月起，OddsJam 199.99–999 美元/月。

**资金与基础设施**：资金分散在很多家庄家账户里。软庄基本没有下注 API，自动下单通常违反条款。

**竞争**：极高，工具普及。

**风险**：**软庄限额和封号是必然的**（那条腿活不长）；软庄可能事后作废“明显错误赔率”的注单；KYC 和提现审核。

**补贴**：无。

**来源**：arxiv.org/abs/1710.02824；oddspapi.io/blog/polymarket-arbitrage-local-bookmakers/

### 2.10 代币化 Kalshi（Solana / DFlow）↔ Polymarket 或链上其他场所（score 30）

**机制**：Kalshi 合约以 SPL 代币形式在 Solana 上交易，和 Polymarket（Polygon）同一事件之间可能出现价差。

**证据**：2025-12 上线，2025-12 中旬累计 2,860 万美元成交。2026 年的价差研究**未查到**。

**风险与准入**：买入结果代币需要 Proof KYC，应用方还必须做地区封锁，所以它并不是“免 KYC 的 Kalshi”。路由费和延迟未查到。

**来源**：pond.dflow.net/build/prediction-markets/kyc；The Block

### 2.11 欧洲交易所之间的价差（Betfair ↔ Smarkets / Matchbook / Betdaq / Orbit）（score 28）

**机制**：同一盘口在不同交易所的 back 和 lay 价交叉，或者在一家挂单、另一家对冲。

**证据**：没有找到 2026 年的实测数字。Betfair 的 API 最成熟，相关工具生态有 20 多年。

**门槛**：Betfair live key 一次性 499 英镑；Expert Fee 让高盈利账户额外交 20–40%；英国或欧盟以外的人很难开户。

**竞争**：极高（几十年的专业交易者和量化团队）。

**来源**：Betfair 开发者支持页；Racing Post（Expert Fee）

### 2.12 当链上庄家池的 LP（Azuro / Overtime / Divvy / Levr Vault）（score 12）

**机制**：存款进庄家池，赚水位，承担赛果方差和被尖锐玩家套利的风险。

**证据**
- Azuro 过去一年池利润为 −16.7 万美元（DefiLlama），TVL 跌到约 5.4 万美元，2026-10-22 暂停新下注。
- Overtime 的 LP“长期净亏”，外部 LP 撤离（OIP-255），之后彻底关闭外部 LP（OIP-265，2026-07-21）。
- Divvy TVL 约 4 万美元。Levr Bet Vault 的收益数据未查到。

**结论**：以“被套利”的一方入场，历史收益为负，主要协议已经关门。**不推荐**。

**来源**：DefiLlama API；OIP-255；OIP-265；azuro.org

### 2.13 开赛前后与 live 延迟（score 20）

- **价格陈旧窗口**：Polymarket 开赛自动撤单，live 吃单有延迟；SX Bet live taker 延迟 3–10 秒且 maker 可在延迟内撤单；Overtime live 必须经 Chainlink 节点复核；Betfair in-play 也有延迟。四个主要场所都已经在机制层面保护 maker、限制 taker 的延迟套利。
- **反过来是机会**：在这些场所当 live maker 的人受保护，可以挂得更紧（见 2.2）。
- **边界**：用场边人员获取比转播更快的比分（courtsiding）违反多数赛事和场所的规则，部分地区可能违法，**不属于本文定义的合法套利，已排除**。用合法采购的低延迟官方数据流（如 Sportradar 官方数据）做 live 定价属于正常做市。

### 2.14 明确排除

- 利用合约或预言机漏洞（例如结算 bug、merkle 证明伪造）：**不属于套利，已排除**。这是攻击。
- 操纵结算预言机或 UMA 投票：**不属于套利，已排除**。这是操纵。
- 对敲或自成交刷流动性奖励、成交量奖励、返佣：**不属于套利，已排除**。这是欺诈性刷量，违反各场所规则。
- 多账户薅新户奖励或联盟返佣：**不属于套利，已排除**。违反条款，属于身份欺诈。
- 利用伤病、阵容、转会等未公开信息下注：**不属于套利，已排除**。这是内幕交易，CFTC 监管下的 Kalshi 明确禁止。
- 用 VPN 绕过地区限制：**不属于套利，已排除**。违反条款，可能违法，资金会被冻结。

---

## 3. 已失效的机会

| 机会 | 何时失效 | 为何失效 | 来源 |
|---|---|---|---|
| Azuro 上的所有下注、LP、跨场所对冲 | 2026-10-22 17:00 UTC | 官方“operational pause”，正在“重新评估模式”；LP 一年净亏 | azuro.org；gem.azuro.org；DexWin X |
| Overtime 外部 LP 收益 | 2026-07-21（OIP-265，2026-06 通过） | 国库成为唯一 LP，关闭外部存款；此前 LP 长期净亏、外部 LP 撤离（OIP-255） | OIP-265；OIP-255；Overtime docs |
| 个人用 Overtime API 跑 bot | 至少到 2026-11 | API key 明确不发给“实验、爱好者或小型个人项目” | docs.overtime.io |
| Polymarket 体育免费吃单 | 2026-02-18 起 NCAAB 和意甲收费；2026-03-30 起 Fee Structure V2 覆盖所有体育；2026-07-10 费率从 0.03 提到 0.05，返佣从 25% 降到 15% | 官方开始收 taker 费，跨场所 taker-taker 的最低可行价差约翻倍 | Polymarket changelog；PredictMarketCap |
| Kalshi 成交量奖励（Volume Incentive Program） | 原定 2027-10-01 结束，2026-09-28 申请提前到 2026-10-13 | 没有公布原因，时间点与 CFTC 审查激励计划吻合 | DeFi Rate |
| SX Bet 零佣金 | 2025-10-01 结束（2024-02-29 起零佣金） | 恢复收费：taker 赢注净利润 1%，串关 5% | DefiLlama 方法论；SX docs |
| SX Bet V2 API 和 SX 代币 | V3 于 2026-08-26 上线，V2 挂单全部取消、客户端失效；SX 代币快照 2026-05-15，Bet Credits 须在 2026-08-15 前领取 | 引擎重构，代币停用 | SX 博客；SX docs |
| Pinnacle 公开 API（拿尖锐价格或自动下注） | 2025-07-23 | 对公众关闭，只给定制客户 | pinnacleapi GitHub |
| Betfair Premium Charge 的旧规则 | 2025-01-06 | 改为 Expert Fee（52 周毛利超过 2.5 万英镑收 20%，超过 10 万英镑收 40%） | Racing Post |
| Sporttrade（美国） | 2026-05-25 NJ 关闭，06-25 其余州关闭 | 退出线上体育博彩，转向申请 CFTC 预测市场 | Yogonet |
| Purebet 聚合器 | 2026 年（具体日期未查到） | 目录页写“may be over” | madeonsol |
| 跨场所 live 延迟套利（对陈旧挂单抢单） | 各场所陆续上线延迟机制 | SX live 延迟 3–10 秒、Polymarket 体育 secondsDelay 和开赛自动撤单、Overtime 节点复核 | SX metadata；Polymarket docs；Overtime docs |
| 软庄 value bet 和 surebet 长期账户 | 一直如此 | 软庄几周到几个月内就会限额（Kaunitz 2017） | arXiv 1710.02824 |

---

## 4. 未能核实的内容

- Kalshi 会员协议里的受限国家原文：PDF 被 Vercel 安全检查拦截，只拿到二手清单。
- SX Bet 受限国家清单：条款页的列表没能渲染出来；每个市场的 Maker Rewards 奖池金额也看不到（奖励页在调研时的访问地区不显示）。
- Azuro 暂停的具体原因、是否重启、LP 能否全额提取，以及累计成交的真实数字（官方 4 亿美元以上，DefiLlama 只记到约 958 万美元，Messari 和其他资料说 2.5 亿美元或 10 亿美元，互相冲突）。
- Overtime 协议费到底是 2%（文档）还是 1%（OIP-255 提案）。
- Polymarket 奖励 API 里 `rate_per_day` 的单位（推断是 pUSD/USDC），以及“q=sports”检索的覆盖范围（会混入非体育、遗漏未打 sports 标签的市场）。
- Polymarket 2026 年 4 月体育和电竞 500 万美元奖励（只看到二手摘要）。
- Hyperliquid HIP-4 是否已上线体育结果市场。
- Levr Bet 的杠杆机制、清算规则、vault 收益和成交量。
- BetDEX 总成交量、有没有做市商计划、受限国家清单。
- Orbit Exchange 现在在亚洲经纪商的状态（有说法称被 Sharp Exchange 取代）；4casters、Fair999、Piwi247 的费率和准入。
- Smarkets、Matchbook、Betdaq 的 2026 年官方费率（只有联盟评测站的冲突数字）。
- Novig、ProphetX 的成交量和费率；Polymarket US 的体育细分。
- 任何“个人小型做市商在 Polymarket、SX、Kalshi 体育市场赚多少”的可信数字：只有不可审计的博客。
- Pinnacle 2026 年的官方受限国家清单和限额政策原文。
- PredictStreet 累计成交（DefiLlama 显示 2.5 亿美元，和 30 天 15.9 万美元严重不符，疑似数据异常）。

---

## 5. 来源列表

一手（官方文档、接口、提案）
1. Polymarket 费率：https://docs.polymarket.com/trading/fees
2. Polymarket changelog（2026 年费率、限频、tick、taker 延迟）：https://docs.polymarket.com/changelog/predictions
3. Polymarket maker 返佣：https://docs.polymarket.com/polymarket-learn/trading/maker-rebates-program
4. Polymarket 流动性奖励（打分公式）：https://docs.polymarket.com/programs/liquidity-rewards ；完整文档 https://docs.polymarket.com/llms-full.txt
5. Polymarket 奖励市场接口（2026-11-11 实测）：https://clob.polymarket.com/rewards/markets/multi?q=sports
6. Polymarket 地区限制：https://docs.polymarket.com/api-reference/geoblock
7. Polymarket Combos 做市：https://docs.polymarket.com/trading/combos/market-makers
8. Kalshi 费率表：https://kalshi.com/fee-schedule
9. Kalshi 激励市场列表：https://kalshi.com/incentives
10. Kalshi 流动性激励说明：https://help.kalshi.com/incentive-programs/liquidity-incentive-program
11. Kalshi 境外访问：https://help.kalshi.com/en/articles/14026044-international-access-eligibility
12. Kalshi API 索引（RFQ 等）：https://docs.kalshi.com/llms.txt
13. SX Bet 费率：https://docs.sx.bet/user-guides/trading/fees
14. SX Bet Maker Rewards：https://docs.sx.bet/user-guides/rewards/maker-rewards
15. SX Bet 下注延迟：https://docs.sx.bet/developers/betting-delays ；元数据接口 https://api.sx.bet/metadata/obv3
16. SX Bet V3 迁移：https://docs.sx.bet/developers/migrate-to-v3 ；限频 https://docs.sx.bet/developers/rate-limits
17. SX Bet V3 公告：https://blog.sx.bet/news/v3-goes-live-august-25-rebuilt-for-speed-and-reliability/ ；代币停用 https://blog.sx.bet/news/sunsetting-the-sx-token-and-new-infrastructure-plans/
18. SX Bet 条款：https://help.sx.bet/en/articles/3613372-terms-and-conditions
19. Azuro 官网（暂停公告）：https://azuro.org/ ；文档 https://gem.azuro.org/
20. DexWin 关于 Azuro 暂停（2026-10-21）：https://x.com/DexWin_Sports/status/2112922231705612672
21. Overtime 文档（完整导出）：https://docs.overtime.io/llms-full.txt
22. OIP-265：https://github.com/thales-markets/overtime-improvement-proposals/blob/main/OIPs/OIP-265.md
23. OIP-255：https://github.com/thales-markets/overtime-improvement-proposals/blob/main/OIPs/OIP-255.md
24. BetDEX 开发者文档：https://developers.betdex.com/ ；FAQ https://developers.betdex.com/faqs ；首页 https://www.betdex.com/
25. Betfair API 入门（499 英镑激活费）：https://support.developer.betfair.com/hc/en-us/articles/115003864651-How-do-I-get-started
26. Pinnacle API 关闭声明：https://github.com/pinnacleapi/pinnacleapi-documentation
27. DFlow KYC：https://pond.dflow.net/build/prediction-markets/kyc

数据面板
28. DefiLlama SX Bet 成交：https://api.llama.fi/summary/dexs/sx-bet ；手续费 https://api.llama.fi/summary/fees/sx-bet
29. DefiLlama Overtime：https://api.llama.fi/summary/dexs/overtime ；https://api.llama.fi/summary/fees/overtime
30. DefiLlama Azuro：https://api.llama.fi/summary/fees/azuro ；https://api.llama.fi/tvl/azuro
31. DefiLlama 协议总表（Divvy、Levr、PredictStreet、Sport.fun 等 TVL）：https://api.llama.fi/protocols
32. DeFi Rate 周报（2026-09-07 至 09-13）：https://defirate.com/news/volume-report-surge-14-1-billion-nfl-kickoff/

研究与实测
33. PredictMarketCap，Polymarket vs Kalshi 套利实测（2026-08-30）：https://predictmarketcap.com/analysis/prediction-market-arbitrage-study
34. OddsPapi，Polymarket 对庄家 surebet（2026-10-01 扫描）：https://oddspapi.io/blog/polymarket-arbitrage-local-bookmakers/
35. OddsPapi，Polymarket/Kalshi 与 Pinnacle 水位对比（2026-10-13）：https://oddspapi.io/blog/polymarket-api-kalshi-api-vs-sportsbooks-the-developers-guide/
36. Saguillo 等，Polymarket 套利约 4,000 万美元（2024-04 至 2025-04）：https://arxiv.org/abs/2508.03474
37. Kaunitz、Zhong、Kreiner（2017）：https://arxiv.org/abs/1710.02824
38. 开发者自建 Kalshi-Polymarket bot 的负结果：https://dev.to/michaelmustopo/built-a-prediction-market-arbitrage-no-sizable-arbitrage-found-36cf

新闻与二手
39. Kalshi 终止成交量奖励：https://defirate.com/news/kalshi-volume-rewards-cftc-scrutinizes-prediction-markets/
40. Kalshi 140 国扩张：https://regional-front.cointelegraph.com/news/kalshi-300-million-raise-prediction-markets-140-countries
41. Novig、ProphetX 获 CFTC 批准：https://defirate.com/news/novig-receives-cftc-approval-as-prophetx-launches-sports-prediction-markets-days-after-designation/ ；CFTC 要求暂缓：https://frontofficesports.com/novig-prophetx-told-to-pause-scorigami-micro-contract-plans/
42. Sporttrade 退出：https://www.yogonet.com/international/news/2026/05/19/121042-sporttrade-to-exit-us-online-sports-betting-markets-while-awaiting-cftc-decision
43. Betfair Expert Fee：https://www.racingpost.com/news/britain/betfair-exchange-to-introduce-new-commission-system-for-2025-as-premium-charge-is-dropped-a7wbg0v4GCAJ
44. Kalshi 代币化上线：https://www.theblock.co/amp/post/380983/kalshi-tokenizes-thousands-of-its-prediction-markets-using-solana
45. Hyperliquid HIP-4：https://www.galaxy.com/insights/research/hyperliquid-hip-4-prediction-markets-polymarket-kalshi-analysis （只看过检索摘要）
46. Trepa、Fireplace 关停：https://thedefiant.io/news/defi/two-prediction-markets-shut-down-hours-apart-as-kalshi-and-polymarket-take-93-of-volume
47. Purebet 状态：https://madeonsol.com/tools/purebet ；BetDEX 目录页：https://madeonsol.com/tools/betdex
48. OddsJam 价格：https://bettoredge.com/post/oddsjam-prediction-insiders-review
49. RebelBetting 价格：https://hiltonsoftware.pages.dev/compare/oddsjam-vs-rebelbetting ；https://tothe92.co.uk/links/best-value-betting-software.html
50. Pinnacle API 替代品：https://odds-api.io/blog/pinnacle-api-shutdown-alternatives
51. BetInAsia 评测（联盟站，弱来源）：https://www.vip-grinders.com/best-bookmakers/betinasia-review/ ；Trustpilot https://uk.trustpilot.com/review/betinasia.com?page=2
52. Orbit 与亚洲交易所（弱来源）：https://sharproute.pages.dev/compare/orbitx-vs-betfair/ ；https://oddspapi.io/blog/?p=2851

---

### 对抗式自查记录

- **攻击“挂单 + 奖励就能赚钱”**：奖励是按比例分的。冷门市场一旦被发现，就会挤进更多做市商，单人份额会被摊薄。而且冷门的“下一场对手”“转会”类市场内幕风险最高。**没撑住的部分**：我没有任何可信的个人收益数据，score 72 只是“相对最好”，不是“确定赚钱”，已在正文写明。
- **攻击 SX 奖励“正期望区间”的推导**：前提是 Global Line 接近 Pinnacle 含水价。如果 Global Line 用的是各家最优价，这个区间会变窄甚至消失。已标为 [推断]。
- **攻击“taker-taker 套利已死”**：PredictMarketCap 只跟踪了两个期货事件，体育单场赛前的快速变动可能有更多瞬时机会。但开发者实测“10 秒内关闭”，OddsPapi 未扣费的中位数也只有 0.44%。结论保留，但写明了体育单场数据缺失。
- **攻击数字口径**：SX Bet 双边计入；Azuro 的几个数字冲突；PredictStreet 累计数字异常。都已标注，没有混用。
- **攻击可达性**：Kalshi、Polymarket、SX、BetDEX、Betfair 都有地区限制，读者所在地可能哪个都用不了。已在每条机会里写明，并提醒不要用 VPN。
