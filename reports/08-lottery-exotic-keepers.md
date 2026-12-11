# 链上彩票、博彩、保险、冷门衍生品与 keeper 角色

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-11 至 2026-11-12。每个数字后面都写了日期和来源；DefiLlama API 是 2026-11-12 读的。
>
> 一句话结论：这个板块里"协议付钱请 bot 干活"的岗位很多，但到 2026 年大多数岗位要么盘子太小（PoolTogether v5 全协议 TVL 约 721 万美元），要么已被拍卖机制和专业团队收走（Aave 清算 MEV 有 53% 到 73% 被 Chainlink SVR 拍卖回收；CoW 的 solver 和 1inch 的 resolver 都要公司主体加 KYC），要么场所本身已经死了（YOLO Games 随 Blast 关停，Y2K、Ajna、WINR 归零，Euler Fee Flow 暂停）。对 1 千到 5 万美元的个人 bot，相对值得试的是三类无许可、代码开源、协议自带激励的岗位：ORE 挖矿格子的末段 EV 平衡、Liquity v2 及其分叉的赎回与清算、Uniswap Firepit 的手续费释放。彩票类里，数学上正期望的只有当庄一侧（Megapot backer，官方写的理论边际是每 1 美元票款 12.5 美分）。买票一侧的滚存正期望窗口，在 PancakeSwap 现在的销量下大概率不存在 [推断]。

---

## 1. 场所与产品清单

阅读说明：
- "规模"优先用 DefiLlama 和协议官方数据。DefiLlama 网页 403 时改读 `api.llama.fi`。日期写在数字后面。
- "费率"指参与者付出的费用或协议抽成；keeper 岗位写协议付给 bot 的奖励。
- **[推断]** 是我根据来源推出来的，**[声明]** 是我凭已有知识写、本次没能重新核对原文的内容。

### 1.1 彩票与奖池类

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Megapot | 每日开奖的链上大乐透，LP（官方叫 backer）当庄 | Base | **官方前端 2026-10-29 停售，2026-12-01 关闭**；链上协议继续无许可运行，第三方 app 照常可用 | 官网称 2024-07 以来"开奖总额"超过 2 亿美元、19 位头奖得主；第 20 位头奖 213,017 美元（RootData，日期为 9 月 13 日，年份未写）；2026-03 获 Dragonfly 领投 500 万美元 pre-seed；ChainCatcher 2026-11-04 报道：近 3 个月票销量涨到 3 倍，"过去一个月流动性池首次不靠激励"。TVL 未查到 | 票价 1 美元。backer 边际：**2026-06-25 起每 1 美元票款约 12.5 美分**（之前约 20 美分，差额转去加大奖金）；推荐人另有分成（比例未查到） | 5 个号从 1–30 里选，外加 1 个 bonusball；bonusball 的范围随奖池大小调整，公式 `minNumberTickets = prizePool / ((1 − lpEdgeTarget) × ticketPrice)`。bonusball 取 1–10 时中头奖概率约 1/1.4M。随机数用 Pyth；奖池由 backer 出资 | 合约可直接调用（docs 有 protocol-reference 和 pull-data 两页）；2025-11 做过 Code4rena 审计 | 买票不要 KYC。领奖累计不超过 500 美元只需填基本信息，超过就走 Sumsub 完整 KYC；累计充值满 1 万美元也触发完整 KYC（只适用于 megapot.io 用户）。backer 无 KYC 要求。限制地区未列出 | docs.megapot.io（backer-economics、lottery-mechanism、kyc、how-to-back-the-pool、llms.txt）；chaincatcher.com/en/article/2301536；fortune.com 2026-03-26；rootdata |
| PoolTogether v5 | 无损奖金储蓄：存款的利息变成奖金 | Ethereum、Optimism、Base、Arbitrum | 运行中；核心合约不可升级，主网权限已全部撤销 | TVL 721 万美元（DefiLlama，2026-11-03），30 天降 10.9%；其中 Ethereum 约 495 万、OP 约 123 万、Base 约 35.6 万美元 | 存款人不付费；收益靠 TPDA 拍卖卖给 bot；领奖费从奖金里扣；开奖 RNG 奖励从 reserve 里出 | 金库收益经 LiquidationPair 以 TPDA（目标周期荷兰拍卖）卖成奖池代币；领奖费由 Claimer 的 VRGDA 定价；开奖分 Start RNG 和 Finish RNG 两次拍卖，L2 用 Witnet 随机数 | 全部开源；GenerationSoftware 有 claimer、liquidator、draw-auction 三个 GitHub Action bot 仓库；"维护函数任何人都能调用，并且有激励" | 无 KYC | defillama.com/protocol/pooltogether；dev.pooltogether.com/protocol/design；hackmd.io/@g9-trevor/SJBxuizOC；gov.pooltogether.com PTBR-29 |
| PancakeSwap Lottery v2 | 6 位数字按顺序匹配的彩票 | BNB Chain | 运行中 | DefiLlama 记的"fees"（奖池的 20% 拿去回购销毁）：30 天 18,193 美元，累计 665,397 美元（2026-11-12）。36 小时轮次单轮约 1,000–1,300 美元，12 小时轮次 57–268 美元 | 票价约等于 5 美元的 CAKE，一次买 2–100 张有折扣，100 张最多打 4.95% 的折；奖池的 20% 销毁 | 奖金分档：中 1 位 2%、2 位 3%、3 位 5%、4 位 10%、5 位 20%、6 位 40%，不叠加，同档平分；没人中的档滚存到下一轮；每天开奖，开奖时间在 0 点和 12 点 UTC 之间交替；Chainlink VRF；FAQ 写"每两轮注入 8,000 CAKE"，另一页写"国库平均每周注入 35,000 CAKE"，**两处冲突，2026 年是否还在注入未查到** | 合约 0x5aF6D33DE2ccEC94efb1bDF8f92Bd58085432d2c（BscScan 已验证源码） | 无 KYC；前端有地区限制（未逐项核实） | docs.pancakeswap.finance/play/lottery 与 lottery-faq；api.llama.fi/summary/fees/pancakeswap-lottery |
| LottoPGF（OttoDAO） | 为公共物品筹款的可定制彩票 | 5 条链（Base 等） | **2026 年状态未查到**；最后的数据停在 2024-10 | 截至 2024-10：16,000 多名玩家，40,000 多张票 | 组织者自定票价和分成 | 组织者设奖池与公益的分配比例 | 合约开源（未核实仓库） | 无 KYC | gitcoin.co/mechanisms/lotto-pgf；karmahq；OttoDAO Notion memo |
| ORE（v3 网格，2026-07-29 起为 v4） | 挖矿型彩票：每分钟一轮 5×5 网格，往格子投 SOL，随机抽一格中奖 | Solana | 运行中，活跃 | 每周投入 SOL 约 600–700 万美元，v3 上线时（2025-11）峰值 3,400 万美元（Blockworks，2026-05-21）；2026-10 月挖矿量约 4,500 万美元，周量接近 1,200 万美元，是 2 月以来最高（Crypto Briefing，2026-11）；协议周收入约 60 万美元；v3 上线以来回购 ORE 超过 2,730 万美元 | 来源说法不一：Blockworks 说输家格子的 SOL 抽 10%（vault fee）；Bankless（2026-10-28）说所有投入抽 1% 管理费、输家格子再抽 9.9%。领取 ORE 另收 10% 精炼费，分给持币者 | 输家格子的 SOL 按比例分给中奖格子的投入者；每轮发 1 ORE（v4 开局就标明哪 15 格"按比例分"、哪 10 格"一人独得"），再加 0.2 ORE 进 motherlode 奖池，motherlode 的触发概率从第 335,000 轮起由 1/625 改成 1/500 | 程序开源，ore-api crate 在 docs.rs 上；有 autominer | 无 KYC | blockworks.com/insights/ore-dashboard-primer；bankless.com/read/can-ore-make-hard-money-without-proof-of-work；cryptobriefing.com/ore-mining-volume-highest-since-february；docs.rs/ore-api |
| Shuffle SHFL Lottery | 中心化赌场 Shuffle 的周彩票 | SHFL 代币链上流通；开奖"在 Bitcoin 链上结算" | 运行中 | 奖池：第 77 期约 106 万美元，第 89 期（2026-06-26）约 201 万美元，某期显示 242.8 万美元（日期不明）；2025-12 的第 59 期为 333 万美元 | 奖池来源 = 平台 NGR 的 15% + 单买彩票收入的 85% + 上期滚存 | 每质押 50 SHFL 永久获得 1 张周票；也可单买票（价格未查到）；9 档奖金，同档平分，没人中就滚存 | 无公开 API（中心化） | 平台账户制，KYC 与禁区按 Shuffle 条款（未逐项核实） | somuchpoker.com；thegamehaus.com；tapbit.com 2026-05-11 |
| AveLot | 无损彩票（Aave V3 利息做奖金） | Base | 项目页显示 2025-10 创建；活跃度未查到 | 未查到 | 未查到 | 本金返还，利息进奖池 | 未查到 | 未查到 | karmahq.xyz/project/avelot |
| HyperPools | 无损彩票（黑客松项目，自称已上主网） | Hyperliquid | 未核实 | 未查到 | 未查到 | 用 drand 随机数 | 未查到 | 未查到 | taikai.network HL hackathon |
| Raflux、BitMillions 等 | 小型链上抽奖 | Base | 未核实 | 未查到 | 未查到 | Chainlink VRF 等 | 未查到 | 未查到 | airdropalert；bitmillions 文档 |
| Solana jackpot 类（1ott.fun、RugPot、ScratchIt、Blitz99、Zeebit 的 jackpot） | 房间制 jackpot、刮刮乐、联合曲线彩票 | Solana | 多为小项目，活跃度未核实 | 未查到 | Blitz99 宣称庄家优势从 2.5% 降到 1.5%；Zeebit 把平台优势的 20% 分给 jackpot 彩票 | VRF（Switchboard）或 commit-reveal 用未来 slot hash | 部分开源 | 未查到 | coinranking.com（RugPot）；dappradar（1ott、ScratchIt）；solanacompass（Zeebit） |

### 1.2 链上赌场与庄家池

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| YOLO Games | 链上赌场与抽奖（多人 jackpot、Poke the Bear 等） | Blast | **实质死亡**：Blast 在 2026-10-02 宣布关停 L2，2026-10-26 前须走常规界面提现，之后只能直接和 L1 桥合约交互 | YOLO 代币 FDV 约 35.8 万美元，历史最低价出现在 2026-06-26（CoinGecko）；Blast 宣布关停时 TVL 约 3,200 万美元，比峰值低 98% | — | — | — | — | incrypted.com；forklog.com；coingecko.com/en/coins/yolo-games |
| BetSwirl | 多链链上赌场，bank 池当庄 | Polygon、Avalanche、BSC、Arbitrum、Base | 前端在；池子 TVL 为 0（DefiLlama，2026-11-11，见 03-sports.md） | 累计 fees 165.8 万美元（api.llama.fi，2026-11-12） | 普通游戏庄家优势为派彩的 2.4%–4%（另一版写 3.5%），PvP 为 3.5%–7%；赢的注才收 | 费用拆给 bank、partner、affiliate、分红、国库和团队 | 有 SDK（历史） | 未查到 | api.llama.fi/summary/fees/betswirl；03-sports.md |
| WINR Protocol / JustBet | 赌场流动性协议，LP 存 USDC 拿 jUSDC 当庄 | WINR 链（Arbitrum Orbit，Conduit 提供） | **DefiLlama 标为 Deprecated，JustBet TVL 在 2026-07-17 为 0** | 0 | NGR 分成：LP 40%、WINR 质押者 20%、国库 40%；提现费 7 天内线性降到 0 | 共享 bankroll 对赌 | — | — | defillama.com/protocol/justbet；thegrid.id |
| Rollbit | 中心化加密赌场加 1000 倍合约 | RLB 代币在 Ethereum | 运行中 | 累计销毁 1.127 亿美元（2025-08）；RLB 约 6 美分（Datawallet，2026-08） | 回购用收入：赌场 10%、体育 20%、合约 30%，每小时自动回购销毁 | **无外部庄家池**；RLB 彩票已在 2023-08-08 改成回购销毁（2026 年部分评测站仍说"质押拿彩票"，相互冲突） | 无 | 账户制，受限国家未查到 | benzinga 2023-08；datawallet.com rollbit-review |
| Shuffle（赌场本体） | 中心化加密赌场 | — | 运行中 | 年化 NGR 至少 1 亿美元（Blockworks）；月下注额超过 20 亿美元（2025 年中，CoinStats） | — | **无外部庄家池**；NGR 的 15% 进 SHFL 彩票，另有回购销毁 | 无 | 账户制 | blockworks.com crypto-casinos；coinstats |
| Azuro、Overtime 等体育庄家池 | 体育 | 多链 | 见 03-sports.md（Azuro 自 2026-10-22 起暂停新下注；Overtime 自 2026-07-21 起只剩国库一个 LP） | — | — | — | — | — | 03-sports.md |
| Moonbet、Zeebit、Blitz99 | Solana 小型赌场，部分有共享池 | Solana | 未核实 | 未查到 | 见 1.1 | 共享池对赌 | 未查到 | 未查到 | iamdjen.substack；solanacompass |

### 1.3 保险与脱锚保护

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Nexus Mutual | 链上互助保险（协议、托管、脱锚、vault 等险种） | Ethereum（经 OpenCover 可在多链买） | 运行中 | 资本池：2026-05 从 4.63 万降到 4.61 万 ETH，当月 RAMM 净赎回 −1,158 ETH，账面价值 0.02654 ETH/NXM（2026-05 投委会月报）。2026-11-01 的第三方评测：资本池 40,651.5 ETH 当量（约 9,230 万美元），MCR 6,968 ETH（覆盖率 583%），252 份有效保单约 7,550 万美元，账面价值 0.026136 ETH，NXM 供应 1,555,392。历史累计赔付 1,860 万美元 | 年费按产品和质押池定价，静态页面不显示，**具体费率未查到** | 承保人在质押池里质押 NXM 并给保单定价；NXM 只能通过 RAMM（2023-11 上线的棘轮 AMM）按资本池定价买卖，赎回价会向账面价值靠拢 | 合约开源；有 Dune 面板 | **会员制，必须 KYC**（政府证件加 0.002 ETH 会费）；wNXM 可自由交易，但只有会员能 wrap 和 unwrap | forum.nexusmutual.io（2026-05 投委会月报）；docs.nexusmutual.io/overview/membership；搜索摘要里的 altstreet 评测（原页 403） |
| OpenCover | 保险分销层（容量主要来自 Nexus） | 多链，2026 年扩到 Solana（Kamino、Raydium、Orca、Jupiter） | 运行中；2026-04 上线 Covered Vaults | 未查到 | 未查到 | 打包 Nexus 保单后转售 | 未核实 | 是否要 KYC 未核实 | nexusmutual.io/blog/opencover-covered-vaults；kucoin blog |
| Cork Protocol | 原本做脱锚互换（Depeg Swap）和风险代币化 | Ethereum | **原脱锚市场在 2025-05-28 被攻击，损失约 1,100 万到 1,200 万美元 wstETH，随后暂停**；2026-01 转向机构用的 Cork Phoenix，2026-11 宣称"AI agent 在 Cork 主网交易风险" | DefiLlama API 查不到 slug；TVL 未查到 | 未查到 | Phoenix 面向 RWA、vault、收益型稳定币的流动性或风险缓冲，承保人往 Cork Pools 注资 | 散户入口未查到；官方说"联系我们" | 未查到 | cork.tech/blog；cork.tech/blog/post-mortem；rekt.news |
| Y2K Finance | Earthquake 脱锚保险金库（Hedge 对 Risk） | Arbitrum | **实质死亡** | Y2K v2 的 TVL 约 2,500 美元（api.llama.fi/tvl/y2k-v2，2026-11-12） | — | Premium 金库对 Collateral 金库，按预言机判断是否脱锚 | — | — | api.llama.fi；curve.substack 2024-02-22 |
| InsurAce | 保险协议 | 多链 | 套餐险标注"Not Available"；2026 年状态未查到 | 未查到 | 未查到 | UST 事件中赔了 155 人共 1,170 万美元 | — | 未查到 | insurace gitbook；stablecoininsider |
| Sherlock | 审计竞赛加漏洞保障 | — | 面向协议方，不是散户市场 | — | — | — | — | — | startupik |
| Neptune Mutual | 参数化保险 | 多链 | 2026 年状态未查到 | — | — | — | — | — | startupik |
| Etherisc | USDC 脱锚保险（2023 年推出） | — | 2026 年状态未查到 | — | — | — | — | — | blockworks 2023 |

### 1.4 冷门衍生品：哈希率、区块空间、gas、GPU 算力

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Luxor Hashrate Futures（在 Bitnomial 上市） | 比特币哈希价格期货 | 链下（CFTC 监管的交易所） | 运行中（2024-05 上市） | OI 和成交量未查到 | 未查到 | 每张 1 PH，按月到期，每日盯市，最终按 Luxor Bitcoin Hashprice Index 结算 | 交易所 API（要通过 FCM） | **必须经期货经纪商（FCM）开户**；非美国个人能否开户未查到 | hashrateindex.com 博客；bitnomial.com/market/hashrate；luxor.tech/derivatives |
| Luxor 场外衍生品 | 哈希率远期、hashprice NDF 等 | 链下 OTC | 运行中 | 未查到 | 未查到 | 双边 OTC | 无 | 机构 KYC | luxor.tech/derivatives |
| Alkimiya | 区块空间、gas 收入、哈希率衍生品 | Ethereum、Base | 2026 年 5 月的文章仍称它"实验阶段" | TVL 约 8,740 美元（DefiLlama 搜索摘要，日期未标） | 未查到 | 交易 Base 和 Ethereum 的"累计 gas 收入"敞口（类远期）；早期做过哈希率互换和看涨期权 | 有 devdocs | 未查到 | defillama.com/protocol/alkimiya；nftnewstoday 2026-05-25 |
| ETHGas | 以太坊区块空间期货、预确认 | Ethereum | 2025-12 上线；2026-01 到 02 月扩大部署 | 上线时有 8 亿美元承诺量，种子轮 1,200 万美元（Polychain 领投）；2026-04 与 ether.fi 签了 3 年 30 亿美元的商业协议；GWEI 空投（2026-01-21） | 未查到 | 不同期限的交易期货（预确认），由 builder、relay 和验证者供给 | 未查到 | 面向机构为主（未核实） | cointelegraph；newswire.ca；blockeden.xyz 2026-04-18 |
| Hedgehog Protocol、Gas.Finance | 结构化区块空间衍生品框架 | — | 状态不明 | 未查到 | — | — | — | — | nftnewstoday 2026-05-25 |
| Injective SICI 永续 | GPU 租赁价格指数永续 | Injective | 2026-10-26 当周上线（2025-08 先上过只含 H100 的市场） | OI 和成交量未查到 | 未查到 | 指数是 SICI：H100 占 40%、B200 占 25%，另含 H200、A100、RTX 4090；数据来自各算力市场，LO:TECH 编制，**每小时更新，用过去 7 天的移动平均**；最高 10 倍杠杆；USDC 保证金 | 链上订单簿 | Injective 前端的地区限制未查到 | cointelegraph 2026-10-26 |
| CME 与 Silicon Data | H100、B200 租赁指数期货 | 链下 | 计划 2026-10-05 开始，须监管批准；是否已开始交易未确认 | — | — | 现金结算，每张合约 = 单个 GPU 一个月的租金 | — | 要经 FCM | cmegroup 新闻稿 2026-08-11；cryptobriefing |
| ICE 与 Ornn | GPU 算力期货 | 链下 | 2026-05-19 宣布计划 | — | — | 按 Ornn Compute Price Index（H100、H200） | — | 机构 | marketsmedia；thenextweb |
| Nodal Exchange 与 Compute Desk | GPU 算力期货 | 链下 | 宣布计划 | — | — | Hopper、Blackwell 指数 | — | 机构 | marketsmedia |
| Kalshi 算力远期曲线 | B200、H200、A100 租赁 | 链下 | 据报 2026-07-14 上线（来源质量低） | — | — | — | — | Kalshi 规则 | aiweekly.co |
| Hyperliquid HIP-3 | 建造者自部署永续 | Hyperliquid | 运行中；**没有找到哈希价格或 gas 指数永续**；2026-10-20 Hyperliquid Policy Center 致函 CFTC，请求允许 AI 算力永续 | HIP-3 的 OI 在 2026-08 创下 44 亿美元以上的纪录（单一来源） | 见 05-perps-longtail.md | 部署者自带预言机 | — | — | buildix.trade；coinperps.com |
| Pluto Perps / Pluto Mobile | 常被提到的"Pluto"可能指这两个之一 | Hyperliquid、Solana | Pluto Perps 量很小；Pluto Mobile 宣布 2026-12-05 关停 | Pluto Perps 30 天成交 29.9 万美元、30 天 fees 143 美元（DefiLlama，2026-10 前后） | — | — | — | — | defillama.com/protocol/pluto-perps；thegrid.id |

### 1.5 粉丝代币与球员份额

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Chiliz Fan Tokens（Socios） | 球队和国家队粉丝代币 | Chiliz Chain 为主；**2026-04-28 宣布经 LayerZero OFT 扩到 Solana 和 Base**（总供应统一） | 运行中 | 官方称在 170 多家交易所上架，历史峰值市值超过 10 亿美元，峰值日成交超过 8 亿美元（都是官方口径的峰值）；2026-06-11 在 Solana 上线 4 个国家队代币 | DEX 和 CEX 各自收费 | Solana 上在 Meteora 和 Jupiter，Base 上在 Aerodrome，另有大量 CEX 现货 | 公链合约加 CEX API | Socios app 要 KYC；DEX 无 | etherworld.co；chiliz.com；kucoin blog；solana.com/news（2026-05-27，读时 429） |
| Sport.fun（原 Football.fun） | 足球（及多运动）"球员份额"交易加锦标赛 | Base | 运行中 | 累计成交 1.05 亿美元以上、收入 1,000 万美元以上（blocmates，2026-01-14）；TVL 185 万美元，30 天成交 309 万美元（DefiLlama，2026-11-11，见 03-sports.md） | 买 3%、卖 3%、换仓 5%；持有 FUN 有折扣 | **每个运动一个统一的协议 AMM 池**，储备推测为 USDC；收入 40% 回购销毁 FUN、40% 给各球员补 USDC 流动性 | 合约在 Base 上；无官方交易 API（未核实） | 未查到 | blocmates.com 2026-01-14；dappradar；decrypt |
| Sorare | 足球、NBA、MLB 卡牌 NFT 加梦幻联赛 | **2025 年从 StarkEx 迁到 Solana**（压缩 NFT）；ETH 余额迁到 Base | 运行中 | 2026 年成交量未查到 | 平台和 Magic Eden 各自收费（未查到） | 卡牌可以在 Magic Eden 交易；提到 Ethereum 的卡不能在 Sorare 交易 | Sorare 有 GraphQL API（历史，未核实 2026 年状态） | Sorare 账户制 | thedefiant；nftnewstoday 2025-10-09 |

### 1.6 协议内置的清算、赎回和拍卖（keeper 岗位）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率或奖励 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Liquity v2（BOLD） | CDP 稳定币；赎回、清算 | Ethereum | 运行中（2025-02 重新部署，2025-05-19 上线） | BOLD 流通量约 3,000 万出头（Yellow.com 引 DefiLlama，2026-09 初，二手来源） | **赎回费 = min(0.5% + baseRate, 100%)**，baseRate 每 6 小时衰减一半；**清算奖励 = 0.0375 WETH + min(抵押品的 0.5%, 2 个单位的 ETH 或 LST)**；Stability Pool 为空时走 JIT 清算，清算人拿 105% | 按利率从低到高赎回 Trove；三个抵押品分支按"外部债务"比例分摊赎回量；最低债务 2,000 BOLD；最高 LTV：ETH 90.91%，wstETH 和 rETH 83.33% | 开源（github.com/liquity/bold）；Dune：dune.com/liquity/liquity-v2#redemptions | 无 KYC | docs.liquity.org（redemptions-and-delegation、borrowing-and-liquidations） |
| Liquity v2 友好分叉（Felix feUSD、Nerite USND、Ebisu ebUSD 等） | 同上 | HyperEVM、Arbitrum、Ethereum 等 | 运行中；已有 15 家以上签了许可 | 分叉合计 TVL 约 3,690 万美元，其中 Felix 约占 84%–85%（DefiLlama 分叉页，日期未标）；feUSD 市值约 7,000 万美元（2026-05） | 机制同 Liquity v2，参数各家不同 | 同上 | 开源 | 无 KYC | docs.liquity.org/v2-documentation/friendly-fork-program；defillama.com/forks/liquity-v2；yellow.com/asset/feusd |
| Sky（原 Maker）Clipper 清算拍卖 | 荷兰拍卖清算 | Ethereum | 运行中 | 未查到 | 发起拍卖的 keeper 拿 `tip`（固定额）加 `chip`（债务的百分比），从系统盈余里出；**2026 年的实际参数未查到**（文档示例值是 100 DAI 和 2%） | `bark` 发起拍卖，价格按 Abacus 曲线递减，`take` 时可带 flash 回调（clipperCallee），不必自带资金 | 开源（dss）；可直接读 `Clipper.tip()` 和 `chip()` | 无 KYC | docs.makerdao.com Liquidation 2.0 |
| Ajna v2 | 无预言机借贷；kicker 押保证金发起清算 | Ethereum 等 | **2026-08-28 到 29 日被攻击，7 个池损失约 77.5 万美元；TVL 4.3 万美元（DefiLlama，2026-11-07）** | — | kicker 的保证金按最终成交价盈亏 | — | — | — | defillama.com/protocol/ajna；cryptotimes.io 2026-08-29 |
| Morpho（Blue / Midnight） | 隔离借贷市场 | Ethereum、Base 及多条 L2 | 运行中 | 未查到（本次没读 TVL） | 清算激励系数 **LIF = min(1.15, 1/(0.3 × LLTV + 0.7))**；LLTV 86% 时约 1.044，文档写约 1.05；协议不另收费；另有 pre-liquidation 和 Oval/API3 的 OEV 回收 | 无许可 `liquidate()` | 官方开源清算 bot（morpho-blue-liquidation-bot，还有 Midnight 版） | 无 KYC | docs.morpho.org/learn/concepts/liquidation；github.com/morpho-org/morpho-blue-liquidation-bot |
| Aave v3（含 Chainlink SVR） | 借贷清算 | 多链 | 运行中 | 从上线到 2026-02 初：31 万多次清算共 46.5 亿美元；2026-01-31 到 02-05 一周 4.29 亿美元，创纪录；2025-10-10 单日超过 2.5 亿美元。Ethereum 占清算金额的 75%（平均每笔 5 万美元以上）；其他链平均每笔 4,000–7,000 美元，但占次数的 80% | 清算奖金按资产设定（本次没逐个核对）；**SVR 把预言机更新后的清算权拿去 Flashbots MEV-Share 拍卖**：2025-03 到 2026-02 初共回收约 1,600 万美元，平均回收率 73%（Aave 口径）；LlamaRisk 口径到 2026-07-24 累计约 2,200 万美元、回收率 52.81%；分成 Aave 65%、Chainlink 31.5%、builder 3.5% | 无许可清算；SVR 预言机更新后的清算要在拍卖里竞价 | 开源 | 无 KYC | aave.com/blog/historical-liquidations；governance.aave.com SVR 扩展帖；kucoin flash（SVR 1,870 万美元） |
| Euler v2 | 模块化借贷 | 多链 | 运行中 | 未查到 | 折扣随健康度下降而变大（反向荷兰拍卖），上限由各 vault 自己设；协议不另收清算费 | 无许可 | 官方开源 liquidation-bot-v2 | 无 KYC | docs.euler.finance/user-guide/liquidation |
| Compound III（Comet） | 借贷；`absorb` 加 `buyCollateral` 店面价 | Ethereum、Base、Arbitrum、Polygon、Optimism、Scroll | 运行中 | TVL 27 亿美元（DefiLlama，2026-04 的二手引用） | `absorb` 把抵押品收进储备；之后任何人都能用 `buyCollateral` 按店面折扣价买走（折扣参数各市场不同，未核对） | 两步：先吸收，再折价卖 | 开源 | 无 KYC | docs.compound.finance/liquidation；rareskills |
| crvUSD 与 LlamaLend 的 LLAMMA | 软清算 AMM | Ethereum 等 | 运行中 | crvUSD TVL 从 2026-06 底的约 4,993 万美元回升到 10 月底的约 1.3725 亿美元（DefiLlama，不含软清算里的抵押品） | 协议**故意**把抵押品定价略低于外部市场，让套利者再平衡；利润来自 AMM 价和外部价的差 | 无许可 `exchange` | 开源 | 无 KYC | help.defisaver.com；news.curve.finance 2026-05~06 月报；defillama crvusd |
| Uniswap 费用开关：TokenJar 加 Firepit | 协议费金库；烧 UNI 换走金库里的资产 | Ethereum 加 OP Stack L2 等 | 运行中（2025-12 下旬启用） | 2026-10-07 一天 16 次释放，共烧 38,000 UNI：13 次 2,000 UNI、3 次 4,000 UNI，约 30.8 万美元（按 UNI 8.11 美元）；单日最多烧过 134,000 UNI（2026-06-05） | 每次释放烧固定数量的 UNI：OP Stack L2 是 **2,000 UNI**；主网阈值 README 没写，社区从链上推测是 4,000 UNI [推断] | 搜索者调用 `release()`，**自己挑要拿走哪些资产**；有顺序 nonce；L2 上烧掉的 UNI 要等 7 天挑战期才在 L1 送进 0xdead | 开源（Uniswap/protocol-fees） | 无 KYC | raw.githubusercontent.com/Uniswap/protocol-fees/main/README.md；developers.uniswap.org protocol-fee；cryptoticker.io 2026-10-07 |
| Euler Fee Flow | 协议费的反向荷兰拍卖，用 EUL 支付 | 多链 | **2026-04 桥升级后暂停**；Euler Labs 有提案要把协议费设成 0 | — | — | 价格跌到低于累计费用价值时，第一个出价的人拿走全部 | 开源 | — | defillama.com/protocol/token-rights/euler（2026-05-06） |
| Reserve Index DTF 再平衡拍卖 | 指数代币再平衡的荷兰拍卖 | Ethereum、Base 等 | 运行中 | 2026 Q2：18 个活跃 DTF，总市值 4,670 万美元 | 无费用；利润 = 拍卖价和市场价之差 | 价格在上下限之间指数衰减；**默认无许可出价**（`getBid()` 然后 `bid()`），治理可以按 Folio 关掉；4.0.0 版起 CoW Swap 是受信任的 filler | 开源 | 无 KYC | reserve-1.gitbook.io index-dtfs rebalancing；mintlify FAQ；yespress.io/reserve |
| Beefy 收获调用 | `harvest()` 调用者拿奖励 | 多链 | 运行中 | — | 收益的 0.05%–0.5%（看链），用原生币支付 | 任何人都能调用 | 开源 | 无 KYC | docs.beefy.finance strategy-contract |

### 1.7 意图撮合：solver 与 relayer

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率或收益 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| CoW Protocol solver | 批量拍卖的 solver | Ethereum、BNB、各 L2 | 运行中 | 未查到 solver 收益数据 | 每周发 COW 奖励；加入 CoW DAO 保证金池满 6 个月后，抽奖励的 15% 作服务费；入职电话里还提到"锁定每周奖励的 25%" | 每批订单由 solver 竞价出结算方案 | 开源 driver；官方托管提交密钥 | **要有公司主体（提交注册资料和股东），提供 1–2 名主要股东或开发者的护照**；保证金：标准池 50 万美元稳定币加 150 万 COW；CIP-44 的缩减池是 5 万美元加 50 万 COW；2026-05-16 的草案提议改成 20 万美元，或 10 万美元加 50 万 COW（是否通过未查到）；走 DAO 池的必须先在 BNB Chain 上跑 | docs.cow.fi/cow-protocol/tutorials/solvers/onboard；forum.cow.fi CIP-44 与 2026-05 草案 |
| UniswapX filler | RFQ 加独占荷兰拍卖 | Ethereum（Dutch V2）；Arbitrum、Base、BNB、Unichain、Avalanche、Monad 等（Dutch V3） | 运行中；**2026-06-13 起 Arbitrum 从公开荷兰拍卖改成 RFQ** | 未查到 | 利润 = 订单价和自己执行成本之差 | quoter（报价方）要许可；**filler 无许可**，可以在独占期过后、或用软独占覆盖时进场 | 订单 API 加 Reactor 合约 | filler 无 KYC；quoter 要申请 | developers.uniswap.org filler overview 与 changelog |
| 1inch Fusion resolver | 荷兰拍卖 resolver | 多链 | 运行中 | 未查到 | 有 Resolver 访问费的提案（1RC，2025-10） | 原来按 Unicorn Power 前 10 名白名单；**现在白名单、farming 和 UP 门槛已按 1IP-89 停用** | Business Portal | **必须 KYC 或 KYB，填合规问卷，拿 Access NFT**；条款 2026-07-27 和 2026-08-14 两版 | business.1inch.com resolver introduction；gov.1inch.network 1RC |
| Across relayer | 跨链意图垫资 | 二十多条链 | 运行中；**V4 文档挂着"即将弃用"**；2026-09-18 宣布协议转给 Across, Inc.，ACX 在 2027-01-08 后失去所有功能 | 二手来源：40 多个活跃 relayer，前 5 名约占 70% 的量；一篇推广评测说 1 万美元 USDC 跨链的有效费率为 2–8 bps | relayer 拿用户输入额减 LP 费；赎回 bundle 至少每约 1.5 小时提一次，资金锁到结算为止 | 先到先得，部分订单有 `exclusivityDeadline` 独占期 | 官方开源 relayer | **relayer 无许可**；dataworker 要白名单 | docs.across.to/introduction/actors；rootdata 2026-09-18；phemex |
| deBridge DLN taker | 跨链限价、市价单垫资 | 24 条链以上（含 Solana） | 运行中 | FAQ 写 taker 利润约 **4 bps** | 同左 | 任何在目标链有流动性的地址都可以填单（官方文档原话）；另有二手来源说 solver 网络要许可，**两说冲突** | 官方开源 dln-taker | 以官方文档为准，是无许可的 | docs.debridge.finance protocol-overview；docs.debridge.com faq |

### 1.8 通用自动化网络

| 名称 | 类型 | 状态 | 个人能否当执行者 | 来源 |
|---|---|---|---|---|
| Chainlink Automation / CRE | 托管 keeper 网络 | 运行中；Chainlink 2026-05-25 的迁移指南把 CRE 定位成 Automation 的超集 | **不能**：Automation 节点就是 Data Feeds 的那批节点运营商（要许可） | docs.chain.link automation-concepts；cre 迁移指南 |
| Gelato Web3 Functions | 托管自动化 | **2026-03-31 关停**（第三方迁移说明和 Mimic 2026-02-09 的帖子，没找到 Gelato 原帖）；Legacy Automate 更早已关停 | 不能（中心化运营） | docs.keeperhub.com/guides/gelato-migration；eco.com |
| OpenZeppelin Defender | 托管运维与自动化 | **2026-07-01 最终关停**（二手来源） | — | eco.com |
| Keep3r Network | 开放 keeper 市场 | 2026 年状态未查到 | 历史上可以（要质押 KP3R 当保证金） | 未查到 |
| KeeperHub | 新的 keeper 平台，有 Ajna 插件和 Gelato 迁移指南 | 运行中 | 看上去是服务商，不是开放给散户的接单市场 [推断] | docs.keeperhub.com |

---

## 2. 套利与类做市机会

排序按对"个人、无美国身份、1 千到 5 万美元、会写代码"的综合吸引力。每条都写了"怎么亏"。

### 2.1 ORE 网格挖矿：最后几个 slot 补最薄的格子（EV 平衡）

- **机制**：每分钟一轮，25 格各有 4% 的中奖概率。中奖格子上的投入者按比例瓜分其他 24 格的 SOL（扣掉协议抽成），再拿 1 ORE 和偶尔触发的 motherlode。哪个格子中奖跟你押多少无关，但**同一格子上别人押得越少，你中了以后分得越多**。所以各格子的 EV 是不一样的，最后时刻往押得最薄的格子补投就有优势。autominer 大多均匀撒或者按固定策略撒，末段补投实际上把各格子拉平，起的是平衡作用。
- **EV 公式**（纯文本）：设本轮总投入 D，格子 i 上别人已投 S_i，你投 x，其他格合计 L_i = D − S_i − x，管理费 a（约 1%），输家池抽成 v（约 10%），1 ORE 扣掉 10% 精炼费后折成 SOL 的价值 V，motherlode 余额价值 M，触发概率 q = 1/500。
  - 中奖时拿到：x × (1 − a) + x/(S_i + x) × [(1 − v) × L_i + V + q × M]
  - EV(x, i) ≈ (1/25) × 中奖时拿到的 − x
  - 如果 S_i 都等于 D/25（均匀分布）且 x 很小，EV ≈ x × [V/(25 × S_i) − 0.0964]。所以**均匀挖矿要回本，需要 V 大于每轮总投入 D 的约 9.6%** [推断，按上面的费率代入]。
  - 代入实测：2026-10 到 11 月每周约 1,200 万美元，每周 10,080 轮，平均每轮 D ≈ 1,190 美元。所以 1 ORE 的税后价值超过约 114 美元，均匀挖矿才回本（不算 motherlode）[推断]。ORE 现价没查到可靠数，BingX 在 2026-05-06 显示 172 美元，已经过时；Bankless 2026-10-28 说 ORE 三个月涨了约 170%。
- **证据与数字**：Blockworks 2026-05-21 的面板说明：autominer 自 v3 上线以来一直占每周 SOL 投入的 75% 以上；**在 1 天、7 天、30 天、90 天四个窗口里，最后 20 多个 slot 才投的人平均盈亏都更高**，原文推测是"知情玩家先看各格子 EV 再投"。每周 SOL 投入约 600–700 万美元，峰值是 3,400 万美元；2026-10 月约 4,500 万美元。
- **资金与基础设施**：几 SOL 到几百 SOL 就能跑，资金门槛很低。需要 Solana RPC 或 Geyser 实时订阅本轮的格子账户，在最后几个 slot 内落地交易（优先费或 Jito bundle），还要能读 v4 每格的"按比例分"或"独得"标记和 motherlode 余额。ORE 程序开源（ore-api 在 docs.rs 上）。
- **竞争**：已经有第三方工具（refinORE）公开展示实时 EV 和 EV 过滤，说明末段狙击的人不少。最后一个 slot 的竞争和落地成功率决定了优势 [推断]。
- **风险**：(1) 奖励是 ORE，要承担币价风险，而且精炼费 10%；(2) 协议规则变得频繁：2026-07-29 上了 v4，motherlode 概率在第 335,000 轮也改过，模型要跟着改；(3) 交易落地失败或晚到下一轮；(4) 方差大，单轮 96% 的概率全亏投入；(5) 管理费和抽成的口径两个来源对不上，必须按程序源码核对；(6) 本质上是博彩性质的游戏，在一些司法辖区可能有合规问题。
- **补贴**：ORE 增发本身就是补贴。质押 ORE 年化约 17%，精炼年化约 70%（2026-05 面板，30 天滚动）。
- **来源**：blockworks.com/insights/ore-dashboard-primer；bankless.com/read/can-ore-make-hard-money-without-proof-of-work；cryptobriefing.com/ore-mining-volume-highest-since-february；docs.rs/ore-api（round.rs）；implexa.ai refinORE 介绍。

### 2.2 Liquity v2 及友好分叉：赎回套利加清算

- **机制**：
  - 赎回：稳定币（BOLD、feUSD、USND 等）在 DEX 上跌破 1 美元时，买进来向协议赎回 1 美元的抵押品，扣掉赎回费。每 1 个币的利润 ≈ (1 − 赎回费) − 市价 − gas − 卖抵押品的滑点。赎回费 = 0.5% + baseRate，baseRate 随赎回量上升，半衰期 6 小时。所以只有市价大约低于 0.995 减去成本时才赚钱。
  - 清算：Trove 超过最高 LTV 后任何人都能清算，奖励是 0.0375 WETH 加上 min(抵押品的 0.5%, 2 个单位)。举例：清算一个有 10 ETH 抵押的 Trove，奖励 ≈ 0.0375 + 0.05 = 0.0875 ETH，再扣 gas [计算]。Stability Pool 空了时可以做 JIT 清算：自己带 BOLD 还债，拿 105% 的抵押品。
- **证据与数字**：Liquity 官方 FAQ 明说赎回"只在 BOLD 低于 1 美元时有利可图"，并且预期主要由专业 bot 来做。分叉合计 TVL 约 3,690 万美元，Felix 约占 84%–85%（DefiLlama 分叉页，日期未标）。feUSD 市值约 7,000 万美元（2026-05）。BOLD 流通量约 3,000 万出头（2026-09，二手来源）。**2026 年的赎回量和 bot 利润未查到**，官方指向 Dune 面板 dune.com/liquity/liquity-v2#redemptions。
- **资金与基础设施**：赎回可以用闪电贷做成一笔原子交易（借稳定币或者在 DEX 买，赎回，卖抵押品，还款）[推断]，资金门槛低。需要监控各分叉的 DEX 价格、baseRate、各分支的"外部债务"比例（决定拿到哪种抵押品），合约开源。
- **竞争**：主网 BOLD 有专业 bot。HyperEVM 上的 Felix、Arbitrum 上的 Nerite 等分叉，生态里的 MEV 基础设施没那么成熟，**竞争可能更低 [推断，未见实测]**。
- **风险**：赎回费在大额赎回后会跳高；赎回拿到的是一篮子抵押品，要承担卖出滑点；分叉合约和参数各不相同（审计质量参差）；HyperEVM 等链的出块和预言机特性不一样；清算抢跑会失败、白付 gas。
- **补贴**：清算的 gas 补偿是协议内置的。赎回没有补贴，靠价差。
- **来源**：docs.liquity.org/v2-faq/redemptions-and-delegation；docs.liquity.org/v2-faq/borrowing-and-liquidations；docs.liquity.org/v2-documentation/friendly-fork-program；defillama.com/forks/liquity-v2；yellow.com/asset/feusd。

### 2.3 借贷协议的长尾清算：Morpho、Euler、Aave、Compound III 店面价

- **机制**：借款人健康度跌破 1 后，任何人都能替他还债，按折扣拿抵押品，然后在 DEX 卖掉，赚折扣减滑点减 gas。
  - Morpho 的激励系数按 LLTV 算：LIF = min(1.15, 1/(0.3 × LLTV + 0.7))。代入几个值 [计算]：LLTV 94.5% 时约 1.017，86% 时约 1.044，77% 时约 1.074，62.5% 时约 1.127。
  - Euler v2 的折扣随健康度恶化而变大，上限由各 vault 设定。
  - Compound III 分两步：先有人 `absorb`，再有人用 `buyCollateral` 按店面折扣价从储备里买走，可以原子地买进再去 DEX 卖。
- **证据与数字**：Aave 从上线到 2026-02 初共 31 万多次清算、46.5 亿美元。**Ethereum 以外的链平均每笔只有 4,000–7,000 美元，但占次数的 80%**，Polygon 一条链就占 46% 的次数（Aave 官方博客）。Chainlink SVR 把"预言机更新后马上能做的清算"拿去拍卖：到 2026-07-24 累计回收约 2,200 万美元，回收率 52.81%（LlamaRisk 口径），共 6,775 次；Aave 自己的口径是前 9 个月 73%。到 2026-03 有 93 个不同的搜索者赢过 SVR 拍卖。Morpho 和 Euler 都有官方开源清算 bot。
- **资金与基础设施**：用闪电贷可以几乎不带本金 [推断]。需要自己的节点或可靠 RPC，维护全量仓位的健康度表，走私有交易通道。有一篇 2026 年的博客（低权威）说头部搜索者跟踪 20 万以上的仓位，又说 1 千到 5 万美元的小仓位"散户搜索者也能拿到"——**这一说法未经验证**。
- **竞争**：主网大单的激励基本被 blockspace 拍卖吃光；SVR 进一步把预言机触发的那部分收给了协议。个人机会主要在：新链和新市场（Morpho 和 Euler 在新 L2 上的长尾市场）、长尾抵押品（DEX 深度差、大户不愿碰）、不由预言机更新触发的清算（例如利息累积慢慢推过阈值）[推断]。
- **风险**：gas 竞价失败；抵押品卖不出去（长尾资产滑点大，这正是激励高的原因）；预言机和 DEX 价格偏离；坏账市场里不该接的单；在 Polygon 这类链上竞争方式是刷 gas。
- **补贴**：清算折扣就是补贴。
- **来源**：docs.morpho.org/learn/concepts/liquidation；github.com/morpho-org/morpho-blue-liquidation-bot；docs.euler.finance/user-guide/liquidation；aave.com/blog/historical-liquidations；governance.aave.com SVR 帖；docs.compound.finance/liquidation。

### 2.4 Uniswap Firepit：烧 UNI 换走 TokenJar 里攒下的协议费

- **机制**：Uniswap 协议费存在每条链的 TokenJar 里。谁往 Firepit 烧固定数量的 UNI（OP Stack L2 是 2,000 UNI，主网推测是 4,000 UNI），谁就能把 TokenJar 里**自己指定的那些资产**全部拿走。利润 = 拿走的资产价值 − 阈值 × UNI 价格 − gas − 把这些资产换回来的成本。
- **证据与数字**：2026-10-07 一天 16 次释放：13 次各 2,000 UNI，3 次各 4,000 UNI，共 38,000 UNI，约 30.8 万美元（按 UNI 8.11 美元），"大多由自动程序领取"。单日最多烧过 134,000 UNI（2026-06-05）。官方 README 明写"当释放资产价值超过 UNI 成本时搜索者获利"，"烧的数量固定，所以没有 MEV 提取"。**单次利润率没有任何公开数据**。
- **资金与基础设施**：每次要持有 2,000 UNI（约 1.6 万美元）或 4,000 UNI（约 3.2 万美元）的库存 [计算，按 8.11 美元]，正好落在 1 千到 5 万美元区间的上沿。需要给 TokenJar 里每种资产实时估值，包括 V2 LP 代币和长尾代币，还要有拆 LP 和换币的路由。可以用 UNI 永续空单对冲库存的价格风险（要付资金费）。
- **竞争**：本质是"谁先发现金库价值越过阈值谁赢"的竞速，一笔释放只有一个赢家。边际利润会被压到接近"每个区块新增的费用"加上估值误差 [推断]。个人的优势只能来自给长尾资产估值更准、只挑能卖得掉的资产。
- **风险**：UNI 价格（库存期间）；竞速失败的 gas；顺序 nonce 意味着别人先释放后你的交易会作废；拿到的长尾代币卖不出去；L2 路径上 UNI 要等 7 天才在 L1 烧掉（对你没影响，但桥停摆时金库会冻结）；治理可以改阈值。
- **补贴**：没有额外补贴，价差本身就是协议设计的激励。
- **来源**：raw.githubusercontent.com/Uniswap/protocol-fees/main/README.md；developers.uniswap.org/docs/protocols/protocol-fee/overview；cryptoticker.io/en/uniswap-firepit-burn-uni-price；kucoin flash（单日 134,000 UNI）；gov.uniswap.org UNIfication 提案。

### 2.5 crvUSD 与 LlamaLend 的 LLAMMA 软清算套利

- **机制**：LLAMMA 是一个把借款人抵押品分段挂单的 AMM。价格下跌时，它故意以略低于外部市场的价格卖出抵押品，让套利者买走并存回 crvUSD；反弹时反向操作。套利者赚的就是 AMM 价和外部价的差，这笔钱由借款人承担（"套利者拿到好价，就是借款人拿到坏价"）。
- **证据与数字**：Curve 2026 年 5–6 月的月报把 LLAMMA 软清算、PegKeeper 和 YieldBasis V3 的需求列为 crvUSD 稳定的原因之一。crvUSD TVL 从 2026-06 底约 4,993 万美元回升到 10 月底约 1.3725 亿美元（DefiLlama，不含软清算中的抵押品）。**2026 年的套利利润没有找到公开统计**。
- **资金与基础设施**：可以和外部 DEX 或 CEX 组成原子套利，资金门槛低。需要监控每个 LLAMMA 市场的 band 和价格。
- **竞争**：Curve 生态里的老牌套利 bot 很多，主流市场竞争很激烈 [推断]；新上的 LlamaLend 长尾市场可能有空间。
- **风险**：外部流动性不足（LlamaRisk 指出利润高度依赖能吸收清算的流动性深度）；预言机问题；LlamaLend 长尾市场的坏账。
- **补贴**：机制本身就是补贴。
- **来源**：help.defisaver.com（What is LLAMMA）；news.curve.finance/curve-monthly-recap-may-june-2026；defillama.com/protocol/crvusd；LlamaRisk debt-ceiling-methodology。

### 2.6 PoolTogether v5：领奖 bot、收益清算 bot、开奖拍卖 bot

- **机制**：三类维护工作都由协议付费，任何人都能做：
  1. 领奖：替中奖者领奖，从奖金里抽领奖费。费率由 VRGDA 定：领得比计划快就降价，慢就涨价；开奖后用开奖周期的四分之一时间完成。
  2. 收益清算：每个金库的收益通过 LiquidationPair 用 TPDA 卖成奖池代币，价格从高处衰减。在价格低于市价时用奖池代币买走收益，就是套利；有 flash liquidator，可以不带本金。
  3. 开奖：Start RNG 和 Finish RNG 两次拍卖（抛物线式分数荷兰拍卖），奖励从 reserve 出；L2 用 Witnet，结果通常在 5–10 分钟后出；`auctionTargetTime` 在 Optimism、Base、Arbitrum 上都是 1 小时。
- **证据与数字**：全协议 TVL 721 万美元（2026-11-03）。按 3%–5% 的底层年化粗算，一年需要清算的收益只有约 22 万到 36 万美元；bot 能赚的只是其中的折扣部分，加上领奖费和开奖奖励，**全行业 bot 收入大约是每年几千到几万美元的量级 [推断]**。PTBR-29 写明 Pooltime 的 bot 仓库"处理了大部分开奖、清算和领奖"，说明主要岗位已有人常驻。官方 bot README 建议 relayer 账户上不要放超过 100 美元。
- **资金与基础设施**：100 美元到几千美元的 gas 钱就够；官方有 GitHub Action 版 bot 可以直接改。
- **竞争**：少数常驻 bot（Pooltime 等），盘子太小，大团队没兴趣 [推断]。
- **风险**：L2 公共内存池里领奖会被抢跑（审计 issue 73），要用私有 RPC 并先模拟；恶意 prize hook 可以做 gas 炸弹让整批领奖回滚；金库所有者能随时换 Claimer 合约；Witnet 慢的时候会多付拍卖奖励；在 Base 和 Arbitrum 上 `canStartDraw` 有已知错误；奖金太小时 gas 都不够。
- **补贴**：协议费本身就是补贴；早期还有用 POOL 或 WETH 发的清算激励（PTBR-15）。
- **来源**：dev.pooltogether.com/protocol/design；hackmd.io/@g9-trevor/SJBxuizOC；gov.pooltogether.com PTBR-15 与 PTBR-29；github.com/GenerationSoftware（claimer、liquidator、draw-auction bot）；defillama.com/protocol/pooltogether。

### 2.7 Reserve Index DTF 再平衡荷兰拍卖

- **机制**：指数代币（Folio）再平衡时，对要卖的成分开荷兰拍卖，价格在上下限之间指数衰减。出价者在拍卖价低于 DEX 可成交价时买入，再到 DEX 卖出（或者反过来）。默认无许可出价：调用 `getBid()` 看当前状态，然后 `bid()`。TTL 长于启动延迟时，拍卖还可以由任何人无许可地启动，但启动者不能影响目标和价格曲线。
- **证据与数字**：2026 Q2 共 18 个活跃 DTF，总市值 4,670 万美元。4.0.0 版起 CoW Swap 是受信任的 filler，CoW 的 solver 可以直接出价。**单次拍卖的利润和竞争数据未查到**。
- **资金与基础设施**：要能原子地出价再卖出，或者持有一定库存；资金需求取决于拍卖规模（总市值才 4,670 万美元，单次规模不会大 [推断]）。
- **竞争**：CoW 的 solver 网络是主要对手；治理可以按 Folio 关掉无许可出价。
- **风险**：长尾成分代币的 DEX 深度；价格衰减太慢时可能被别人先出价；Folio 设置的变化。
- **补贴**：无，价差就是激励。
- **来源**：reserve-1.gitbook.io/docs/core-components/index-dtfs/rebalancing；mintlify.wiki reserve-index-dtf FAQ；reserve-docs.pages.dev/reserve-index/rebalancing/4-0-0；yespress.io/reserve。

### 2.8 Sky（Maker）Clipper 清算拍卖：发起拍卖拿 tip 和 chip，接拍卖赚价差

- **机制**：金库抵押不足时，任何人调用 `bark` 发起荷兰拍卖，从系统盈余里拿 `tip`（固定额）加 `chip`（债务的百分比）作为奖励。拍卖价按 Abacus 曲线下降，`take` 时可以用 `clipperCallee` 闪电回调，先拿抵押品去卖再付款，不必自带资金。价格太低时可以用 `redo` 重启拍卖，也有奖励。
- **证据与数字**：**2026 年各抵押品的 `tip` 和 `chip` 实际值没有查到**（文档示例值是 100 DAI 和 2%）。可以直接在链上读 `Clipper.tip()` 和 `Clipper.chip()`。拍卖收入进入 Sky Protocol Buffer，用于回购 SKY。
- **资金与基础设施**：用闪电回调时资金门槛低；需要监控 Vat 里的金库状态和 OSM 预言机的价格更新节奏（OSM 有延迟，能提前一小时看到下一个价格）。
- **竞争**：未查到。Sky 的清算量在 2026 年相对借贷市场小 [推断]。
- **风险**：参数随治理变动；拍卖竞价失败；`tip` 和 `chip` 如果太高，会引来"自己开金库再自己清算"的刷奖励行为（这属于条款外的滥用，见 2.18）。
- **补贴**：`tip` 和 `chip` 就是协议付给 keeper 的补贴。
- **来源**：docs.makerdao.com/smart-contract-modules/dog-and-clipper-detailed-documentation；reports.chainsecurity.com Sky Lockstake 审计。

### 2.9 跨链 relayer 和 taker：Across、deBridge DLN

- **机制**：用户在源链存款，relayer 用自己的资金在目标链先付钱给用户，之后协议在指定链上还款，relayer 赚用户付的费减去 gas 和资金占用成本。这是给各链之间"搬流动性"的类做市角色。
- **证据与数字**：Across 的 relayer 是无许可的，官方有开源 relayer；还款 bundle 至少每约 1.5 小时提一次。二手数据：40 多个活跃 relayer，前 5 名约占 70% 的量，"先到先得，利润很薄"。deBridge 官方 FAQ 写 taker 利润约 4 bps。2026-07 据报 Across 在 Solana 一侧出过 relayer 事故，损失限于 Risk Labs 自有 relayer，净损失不到 400 万美元（二手来源）。
- **资金与基础设施**：至少要在几条主要链上各备一份稳定币或 ETH 库存，1 万到 5 万美元只能覆盖少数几条路线 [推断]。需要各链 RPC 低延迟监听存款事件、自动再平衡库存。
- **竞争**：激烈，头部做市商主导。4 bps 的利润在 5 万美元库存、每天周转一次的乐观假设下，一年约 7,300 美元，还没扣 gas 和失败成本 [计算，假设]。
- **风险**：链重组（relayer 费要覆盖它）；源链存款被判无效时垫资收不回；还款延迟；跨链再平衡成本；**Across 的结构正在变：V4 文档写着即将弃用，协议已转给 Across, Inc.，ACX 在 2027-01-08 后失去功能**，relayer 的规则可能跟着改；Solana 一侧出过事故。
- **补贴**：Across 早年给过 ACX 奖励，2027 年后肯定没有了。deBridge 未查到补贴。
- **来源**：docs.across.to/introduction/actors；rootdata.com/news/761941；phemex 新闻；eco.com Across solver architecture；docs.debridge.finance；docs.debridge.com/home/resources/faq。

### 2.10 意图撮合 solver 和 filler：UniswapX 可以做，CoW 和 1inch 有门槛

- **机制**：用户签一个意图（"我要用 X 换 Y，最差价格 P"），solver 或 filler 竞争执行，赚的是"执行价和用户最差价之间"的剩余。
- **准入现状**：
  - UniswapX：quoter 要许可；**filler 无许可**，可以在独占期过后进场，或者用软独占覆盖。2026-06-13 起 Arbitrum 从公开荷兰拍卖改成 RFQ，留给公开 filler 的只剩独占期结束后没成交的订单。
  - CoW：要公司主体加主要股东的护照 KYC，再加保证金。缩减池最低 5 万美元加 50 万 COW，走 DAO 池要先在 BNB Chain 上跑。
  - 1inch Fusion：要 KYC 或 KYB 加合规问卷才能拿 Access NFT；Unicorn Power 的门槛已经停用。
- **证据与数字**：solver 的收益分布没有找到公开数据。
- **资金与基础设施**：filler 需要库存或闪电贷路由，以及对多个 DEX 的报价引擎。
- **竞争**：做市商和专业 solver 主导；公开荷兰拍卖剩下的订单多半是专业 filler 不想要的 [推断]。
- **风险**：执行失败的 gas；库存风险；订单被别人抢先成交。
- **补贴**：CoW 每周发 COW 奖励，要扣 15% 的服务费。
- **个人可达性结论**：UniswapX filler 是唯一不要 KYC 的，但剩下的机会很薄；CoW 和 1inch 对没有公司的个人基本关门。
- **来源**：developers.uniswap.org/docs/liquidity/uniswapx/filling/overview；UniswapX changelog（2026-06-13）；docs.cow.fi solvers/onboard；forum.cow.fi CIP-44；business.1inch.com resolvers introduction。

### 2.11 Megapot 当庄（backer LP）

- **机制**：backer 的 USDC 组成奖池，玩家每买 1 美元的票，backer 在期望上赚约 12.5 美分（2026-06-25 起，之前约 20 美分）。头奖概率随奖池大小自动调整（bonusball 的范围由公式算出），所以**无论卖多少票，每张票的期望派彩都约等于 (1 − 12.5%) × 票价**，backer 的边际不靠销量；销量只决定总收入和波动的相对大小 [推断，按官方公式]。
- **证据与数字**：官方 backer-economics 页给出 12.5 美分，并附了收益模拟的 Jupyter notebook。年化收益：二手的投资备忘录说"早期 100% 以上，后来约 46%"，**未经证实**。可以用公式自己算：年化 ≈ 0.125 × 日票销量 × 365 / 池子大小。例如日销 2 万美元、池子 200 万美元时约 45.6% [示例，不是实测]。2026-11-04 报道近 3 个月票销量涨到 3 倍，"上个月首次不靠激励"。
- **资金与基础设施**：存入 USDC 即可，不需要复杂 bot。可以写监控脚本，跟踪每期销量、奖池和中奖情况，在销量下滑时退出 [推断]。存款下一期生效；取款要先申请、等本期开完奖再领取。
- **竞争**：不是竞速，所有 backer 按份额分。
- **风险**：(1) **方差**：头奖由池子付，一次中奖就能吃掉大量本金；(2) **官方前端 2026-12-01 关闭**，之后销量全靠第三方 app，可能下滑；官方文档还"建议 backer 在那之前撤出"，这是很强的信号；(3) 合约风险（2025-11 Code4rena 审计）；(4) Base 链风险；(5) 推荐分成和团队收入的具体比例未查到。
- **补贴**：各期 backer 奖励计划（早期、夏季、秋季）已结束，积分计划已暂停。
- **来源**：docs.megapot.io/learn/backer-economics.md；docs.megapot.io/learn/lottery-mechanism.md；docs.megapot.io/guides/how-to-back-the-pool.md；chaincatcher.com/en/article/2301536；portfolio-indiebuidl.vercel.app 投资备忘录。

### 2.12 PancakeSwap Lottery：检测奖池滚存后的正期望窗口

- **机制**：每档奖金由同档中奖者平分，没人中的档滚存到下一轮，国库还会注资。如果某一轮的奖池 P 相对卖出的票数 N 足够大，每张票的期望价值就可能超过 5 美元。
- **公式**（纯文本）：设第 k 档奖金比例为 s_k（2%、3%、5%、10%、20%、40%），恰好落在第 k 档的概率约为 0.9 × 10^(−k)，可分配奖池为 0.8 × P。
  - 每张票的期望 ≈ Σ_k s_k × 0.8 × P × [1 − (1 − 0.9 × 10^(−k))^N] / N
  - 代入 N = 1,000 [计算]：期望 ≈ 0.0724 × P / N。所以每张票期望超过 5 美元，需要 **P 超过约 69 × N 美元**，也就是卖 1,000 张票时奖池要超过约 6.9 万美元。
  - 代入 N = 200：需要 P 超过约 2.3 万美元。
  - 你自己买的票也会让 N 变大、稀释每张票的期望，最优买量要按边际算。
- **证据与数字**：DefiLlama 记的销毁额（奖池的 20%）在 36 小时轮次约 1,000–1,300 美元（2026-11-04 到 11-10）。如果这个数是"整个奖池的 20%"，单轮奖池只有约 5,000–6,500 美元，远低于正期望门槛 [推断]；如果只是"票款的 20%"，单轮票款约 5,000–6,500 美元（约 1,000–1,300 张）[推断]。两种理解下目前都不太可能出现正期望。**国库在 2026 年是否还在注资未查到**（文档两处说法冲突）。
- **[声明]** 据已有了解，PancakeSwapLottery.sol 的逻辑是：开奖时 20% 的国库费按本轮全部 `amountCollectedInCake`（包括上轮滚存和注资）计算，没人中的档通过 `pendingInjectionNextLottery` 滚到下一轮。如果是这样，滚存每轮都会被扣 20%，奖池很难越滚越大。本次没能重新打开源码核对，用之前请在 BscScan 上读一遍。
- **资金与基础设施**：一个只读脚本，每轮开奖前调用合约的 `viewLottery(id)` 读出奖池和已售票数，代入公式，期望大于票价才买。资金几十到几千美元。
- **竞争**：几乎没有人这样做（盘子太小）[推断]。
- **风险**：方差极大，期望来自低概率高奖档；CAKE 价格；临近开奖时别人加买会稀释期望；这本质上是博彩。
- **补贴**：国库注资（如果还在）。
- **来源**：docs.pancakeswap.finance/play/lottery/lottery-faq；docs.pancakeswap.finance/play/lottery；api.llama.fi/summary/fees/pancakeswap-lottery；BscScan 合约 0x5aF6D33DE2ccEC94efb1bDF8f92Bd58085432d2c。

### 2.13 Shuffle SHFL 周彩票（中心化，只做记录）

- **机制**：奖池 = NGR 的 15% + 单买彩票收入的 85% + 滚存。质押 SHFL 的人每 50 枚永久获得 1 张票，可以随时申请解押，本期开完奖后退回。所以有一种"开奖前买币质押、开奖后卖出"的思路：赚彩票期望减去 SHFL 价格风险和交易成本 [推断]。单买彩票的人由于奖池里有 NGR 补贴，**理论上**可能接近或超过 100% 回报率；评测站说质押票"100% RTP"，含义不清。
- **证据与数字**：第 89 期（2026-06-26）奖池约 201 万美元；第 59 期（2025-12）约 333 万美元。9 档的比例、中奖概率、单张票价都没查到。
- **资金与基础设施**：要在 Shuffle 平台开户（中心化），API 未查到。
- **风险**：SHFL 价格；平台账户风险；地区和 KYC 限制；这是博彩。
- **补贴**：NGR 的 15% 就是补贴。
- **结论**：数据不够，无法判断期望是否为正；而且是中心化平台，不适合写 bot。列在这里只是为了完整。
- **来源**：somuchpoker.com/news/shfl-lottery-shuffle-casino；thegamehaus.com SHFL 彩票评测。

### 2.14 粉丝代币多链价差：Chiliz Chain、Solana、Base、CEX

- **机制**：2026-04 起粉丝代币通过 LayerZero OFT 在 Chiliz Chain、Solana、Base 之间互通，总供应统一，没有包装币。同一个代币同时在 Solana（Meteora、Jupiter）、Base（Aerodrome）、Chiliz Chain 上的 DEX 和 170 多家 CEX 交易，各处流动性很薄，比赛日和新闻会带来单边冲击，价差可能频繁出现 [推断]。Chiliz 官方路线图明写跨链是为了"实现跨链交易和套利"。
- **证据与数字**：**2026 年各场所之间实际价差没有找到任何公开测量**。
- **资金与基础设施**：各链各备库存（有 OFT 时不必每次都跨链），监控 DEX 池子和 CEX 盘口。几千美元起步。
- **竞争**：未知；小币种 CEX 之间常有做市商盯着 [推断]。
- **风险**：OFT 跨链有延迟和桥合约风险；CEX 充提延迟和暂停；薄池的滑点；粉丝代币本身波动大。
- **补贴**：未查到做市补贴。
- **来源**：etherworld.co/chiliz-expands-fan-tokens-to-solana-base；crypto-economy.com；chiliz.com 2026-06-11 新闻；kucoin blog CHZ 2026。

### 2.15 GPU 算力永续和其他冷门指数：薄订单簿做市

- **机制**：Injective 的 SICI 永续用"每小时更新、取过去 7 天移动平均"的 GPU 租赁指数。这类平滑指数变化很慢，下一次更新有相当一部分可以从已有的公开数据推出来 [推断]。订单簿又很薄。可以在指数附近挂双边单赚点差和资金费，按指数漂移的方向调整报价。
- **证据与数字**：OI、成交量、费率都没查到。CME、ICE、Nodal 的算力期货要经 FCM 开户，几乎不对散户开放；Kalshi 只服务部分地区。所以**没有可以对冲的第二条腿**，这其实是方向性加做市，不是套利。
- **资金与基础设施**：几千美元；要接 Injective 的订单簿 API，再抓各 GPU 市场的公开租赁价格来复现指数。
- **竞争**：可能很少，但流动性也少。
- **风险**：指数方法变更；10 倍杠杆被清算；对手盘少，存货风险大；Injective 前端的地区限制未查到。
- **补贴**：未查到。
- **来源**：cointelegraph.com（Injective GPU 永续，2026-10-26）；silicondata.com/blog/gpu-futures；marketsmedia（ICE Ornn、Nodal）。

### 2.16 Nexus Mutual：wNXM 和 RAMM 之间的价差，以及承保

- **机制**：NXM 只能通过 RAMM 按资本池定价买卖：买价高于账面价值，赎回价低于账面价值并会向账面价值棘轮靠拢。wNXM 在 DEX 和 CEX 自由交易。如果 wNXM 市价低于"RAMM 赎回价减去成本"，就可以买 wNXM，解包成 NXM，再向 RAMM 赎回 ETH。另一个方向是承保：在质押池里质押 NXM 赚保费。
- **证据与数字**：账面价值 0.02654 ETH/NXM（2026-05 末），2026-11-01 为 0.026136 ETH（第三方）。2026-05 当月 RAMM 净赎回 1,158 ETH，说明有人一直在赎回 [推断：可能就是这种价差交易，也可能是正常退出]。**wNXM 现价和价差没查到**。
- **资金与基础设施**：几千美元以上；只需 Ethereum 合约交互。
- **准入**：**必须成为 KYC 会员才能解包 wNXM 和使用 RAMM**。个人无美国身份可以做 KYC，但这意味着要交证件。
- **竞争**：未知；RAMM 的棘轮设计会让价差在大约一天内被压回去。
- **风险**：会员 KYC；RAMM 的价格冲击；资本池缩水；保险事件导致赔付。
- **补贴**：无。
- **来源**：docs.nexusmutual.io/overview/membership；forum.nexusmutual.io 2026-05 投委会月报；nexusmutual.io/blog/members-vote-to-upgrade-nexus-mutual-protocols-token-model。

### 2.17 收获调用费（Beefy 等）

- **机制**：Beefy 的 `harvest()` 任何人都能调用，调用者拿收获收益的 0.05%–0.5%（看链），用原生币支付。
- **证据与数字**：比例来自 Beefy 文档和治理提案（日期不详）；Beefy 自己也在跑收获 bot [推断]，个人能拿到的只是官方 bot 没顾上的部分。
- **资金与基础设施**：只需要 gas。
- **竞争与风险**：收益很小，可能连 gas 都不够；适合当练手项目。
- **来源**：docs.beefy.finance/developer-documentation/strategy-contract；gl.app beefydao 提案。

### 2.18 不属于套利，已排除

- **Cork Protocol 2025-05-28 的攻击**：利用 Uniswap v4 hook 的访问控制漏洞和伪造代币操纵汇率。这是攻击合约漏洞，不属于套利，已排除。
- **Ajna v2 在 2026-08-28 到 29 日的攻击**：利用清算记账逻辑，约 77.5 万美元。这是攻击合约漏洞，不属于套利，已排除。
- **LlamaLend sDOLA 市场的事件**：先操纵预言机，再逼仓位进入软清算获利。这是操纵预言机，不属于套利，已排除。
- **PancakeSwap 2025 年交易赛的抽奖**：约 850 个获奖钱包互相转钱、对敲刷量来达到门槛。这是对敲刷量，不属于套利，已排除。
- **"自己开仓位再自己清算"来刷 keeper 奖励**（Sky 的 `tip`/`chip`、Ajna 的 kicker 奖励等）：违背协议本意，属于激励滥用，不属于套利，已排除。
- **用自己的推荐链接买彩票来拿回推荐费**（Megapot 等）：违反推荐计划条款，不属于套利，已排除。

---

## 3. 已失效的机会

| 机会或场所 | 何时 | 为什么失效 | 来源 |
|---|---|---|---|
| YOLO Games 的庄家池和抽奖 | 2026-10-02 宣布，2026-10-26 后只能走 L1 桥提现 | Blast L2 因成本超过收入关停；YOLO 代币 FDV 只剩约 35.8 万美元 | incrypted.com；coingecko |
| Y2K Finance 脱锚金库 | 2024 年后逐渐停止 | 需求消失；2024 年还出过 crvUSD 预言机误报争议；v2 TVL 只剩约 2,500 美元（2026-11-12） | api.llama.fi/tvl/y2k-v2；curve.substack 2024-02-22 |
| Cork 的散户脱锚互换市场 | 2025-05-28 | 被攻击后暂停；2026 年转向机构用的 Phoenix 和 Protected Loops | cork.tech/blog |
| Ajna v2 的 kicker 和 taker | 2026-08-28 到 29 | 被攻击，TVL 跌到 4.3 万美元（2026-11-07） | defillama；cryptotimes.io |
| WINR、JustBet 的 LP 当庄 | 2026-07 前后 | DefiLlama 标为 Deprecated，TVL 为 0（2026-07-17） | defillama.com/protocol/justbet |
| Euler Fee Flow 拍卖 | 2026-04 | 桥升级后暂停；有提案把协议费设为 0 | defillama token-rights（2026-05-06） |
| Megapot 的保底奖、backer 奖励和积分 | 2026 年内陆续结束；官方前端 2026-10-29 停售、2026-12-01 关闭 | 团队转做面向合规大客户的 Prizerail；官方文档建议 backer 在 12-01 前撤出 | chaincatcher 2301536；docs.megapot.io |
| 1inch Fusion 靠 Unicorn Power 拿 resolver 资格 | 1IP-89 之后（具体日期未查到） | 白名单和 UP 门槛停用，改成 KYC 或 KYB 加 Access NFT | business.1inch.com |
| UniswapX 在 Arbitrum 上的公开荷兰拍卖 | 2026-06-13 | 改成 RFQ 加独占期 | developers.uniswap.org changelog |
| Across 的 ACX 奖励和治理 | 2026-09-18 宣布，2027-01-08 生效 | 协议转给 Across, Inc.，代币作废；V4 也将弃用 | rootdata 761941；phemex |
| Gelato Web3 Functions 和 OpenZeppelin Defender | 2026-03-31；2026-07-01 | 两家都关停，自动化需求转向 Chainlink CRE、KeeperHub | keeperhub；eco.com |
| Rollbit 的 RLB 彩票 | 2023-08-08 | 改成每小时回购销毁 | benzinga 2023-08 |
| Aave 预言机触发型清算的大部分 MEV | 2025-03 起逐链推开，2026 Q1 扩到 Arbitrum 和 Base | Chainlink SVR 拍卖回收了 53%–73%，只有赢了拍卖的人能做 | aave.com/blog；governance.aave.com |
| Liquity v2 最初的部署 | 2025-02 | 重新部署，旧版成为 legacy | liquity.org 公告 |
| Pluto Mobile | 2026-12-05 关停 | 宣布停止服务 | thegrid.id |
| Azuro、Overtime 体育庄家池 | 2026-10-22；2026-07-21 | 见 03-sports.md | 03-sports.md |

---

## 4. 未能核实的内容

1. **PoolTogether v5 bot 的实际收入**：没有任何公开统计，第 2.6 节的"每年几千到几万美元"是我粗算的。
2. **Sky Clipper 在 2026 年的 `tip` 和 `chip` 参数**，以及 Sky 现在的清算量。
3. **PancakeSwap Lottery**：当前单轮奖池、售出票数、国库是否还在注资；20% 国库费是否也扣在滚存上（第 2.12 节的 [声明]）。
4. **ORE**：现价（各来源冲突）；管理费和输家池抽成的准确口径（1% 加 9.9%，还是 10%）；v4 拆分格和独占格的规则以程序源码为准。
5. **Megapot**：TVL、单期销量、backer 历史年化（46% 是未核实的二手说法）、推荐和团队分成比例、受限地区。
6. **Nexus Mutual**：保单的实际年费、wNXM 当前价格和价差；OpenCover 买保险是否要 KYC。
7. **Uniswap Firepit**：主网阈值（推测 4,000 UNI）、单次释放的利润分布、参与搜索者的数量。
8. **Liquity v2 及分叉**：2026 年的赎回量、利润和 bot 集中度；Nerite、Ebisu 的上线状态和规模；分叉 TVL 的数据日期。
9. **Across 的 relayer 利润率**：2–8 bps 来自推广文章；40 多个 relayer、前 5 名占 70% 来自第三方。2026-07 Solana 事故的细节没有一手来源。
10. **CoW、UniswapX、1inch 的 solver 和 filler 收益分布**：未查到。CoW 2026-05 的保证金草案是否通过：未查到。
11. **冷门衍生品**：Bitnomial 哈希率期货的 OI 和非美国个人能否开户；CME 算力期货是否已在 2026-10-05 开始交易；Injective SICI 永续的 OI 和手续费；Kalshi 算力远期（来源质量低）；ETHGas 的实际成交量和散户准入；Alkimiya TVL 的日期。
12. **粉丝代币和球员份额**：跨场所价差没有测量数据；Sorare 2026 年的成交量和手续费；Sport.fun 的锦标赛奖池规模。
13. **博彩**：Rollbit 和 Shuffle 的受限国家清单；Shuffle 单张票价和各档比例；Solana 各 jackpot 小项目的规模和审计情况；LottoPGF 在 2026 年的状态。
14. **"Pluto"指哪个项目**：不确定是 Pluto Perps（Hyperliquid）、Pluto Mobile（Solana，将关停）还是别的项目。
15. **Keep3r Network** 在 2026 年的状态；**Chainlink Automation** 节点运营商怎么准入（只知道和 Data Feeds 是同一批节点）。
16. 本次没有登录任何网站，也没看需要登录的 X 和 Discord 内容。DefiLlama 网页 403，Blockworks 动态面板会跳转，有几处只能用搜索摘要（已标注）。

### 4.1 对抗式自查记录

- **"协议付钱请 bot 干活，所以个人能赚"——撑不住**：逐个核对后，付费最多的岗位（主网清算、CoW、1inch）已经被拍卖、KYC 或资金门槛挡住；剩下无许可的岗位（PoolTogether、Beefy）盘子很小。结论已改成按"无许可 × 盘子大小 × 竞争"三项排序。
- **"彩票滚存会产生正期望"——基本撑不住**：用 PancakeSwap 的分档公式算出来，需要奖池超过约 69 倍的票数（以美元计），按 DefiLlama 的数据推算现在差一个数量级；Megapot 的公式更是从设计上保证每张票都是负期望。只有"当庄"一侧成立，已据此改写。
- **ORE 的"末段补投有优势"——部分撑住**：一手面板显示四个时间窗口里末段投入者的平均盈亏都更高，但没给数值；整体期望还取决于 ORE 币价，而现价没查到可靠数。所以只给了回本公式，没给收益数字。
- **Firepit——撑住但利润未知**：机制和每天的释放次数有一手数据；利润率没有数据，只能定性为竞速型，标成中等置信度。
- **数据日期混用**：DefiLlama 分叉 TVL、Alkimiya TVL 和部分 Nexus 数据没有明确日期，或来自第三方，表里都已标注；不同日期的数字没有拿来相加。
- **把 03-sports 的数字当成一手来源**：BetSwirl 和 Sport.fun 的 TVL 引自同目录的 03-sports.md（它引的是 DefiLlama 2026-11-11 的数据），本次没有重读，已注明出处。

---

## 5. 来源列表

彩票与奖池
- Megapot 文档总索引：https://docs.megapot.io/llms.txt
- Megapot backer 经济学：https://docs.megapot.io/learn/backer-economics.md
- Megapot 开奖机制与概率：https://docs.megapot.io/learn/lottery-mechanism.md
- Megapot backer 指南：https://docs.megapot.io/guides/how-to-back-the-pool.md
- Megapot KYC：https://docs.megapot.io/learn/kyc.md
- Megapot 官方前端关闭（ChainCatcher，2026-11-04）：https://www.chaincatcher.com/en/article/2301536
- Megapot 融资（Fortune，2026-03-26）：https://fortune.com/2026/03/26/exclusive-megapot-raises-5-million-to-create-a-crypto-powered-global-lottery/
- Megapot 投资备忘录（二手）：https://portfolio-indiebuidl.vercel.app/blog/megapot-investment-memo-global-lottery-infrastructure-for-the-internet-era
- Megapot 审计：https://code4rena.com/audits/2025-11-megapot
- PoolTogether DefiLlama：https://defillama.com/protocol/pooltogether
- PoolTogether 设计文档：https://dev.pooltogether.com/protocol/design/
- PoolTogether bot 注意事项（hackmd）：https://hackmd.io/@g9-trevor/SJBxuizOC
- PoolTogether PTBR-29：https://gov.pooltogether.com/t/rfc-ptbr-29-pooltime/3403
- PoolTogether PTBR-15：https://gov.pooltogether.com/t/rfc-ptbr-15-g9-software-inc-pooltogether/3196
- PoolTogether 领奖 bot：https://github.com/GenerationSoftware/pt-v5-prize-claimer-gh-action-bot
- PancakeSwap Lottery FAQ：https://docs.pancakeswap.finance/play/lottery/lottery-faq
- PancakeSwap Lottery 指南：https://docs.pancakeswap.finance/play/lottery
- PancakeSwap Lottery 费用（DefiLlama API）：https://api.llama.fi/summary/fees/pancakeswap-lottery?dataType=dailyFees
- PancakeSwap 交易赛抽奖疑似对敲（Cointelegraph，2025-09-12）：https://cointelegraph.com/news/half-pancakeswap-random-prize-winners-connected
- LottoPGF：https://gitcoin.co/mechanisms/lotto-pgf
- ORE 面板说明（Blockworks，2026-05-21）：https://blockworks.com/insights/ore-dashboard-primer
- ORE（Bankless，2026-10-28）：https://www.bankless.com/read/can-ore-make-hard-money-without-proof-of-work
- ORE 挖矿量：https://cryptobriefing.com/ore-mining-volume-highest-since-february/
- ore-api 源码：https://docs.rs/crate/ore-api/3.8.8/source/src/state/round.rs
- SHFL 彩票：https://somuchpoker.com/news/shfl-lottery-shuffle-casino
- AveLot：https://www.karmahq.xyz/project/avelot/about

赌场与庄家池
- Blast 关停：https://incrypted.com/en/blast-announced-its-shutdown-due-to-unprofitable-economic-model/
- Blast TVL 跌 98%：https://forklog.com/en/news/blast-to-shut-down-l2-network-after-98-drop-in-tvl
- YOLO Games：https://www.coingecko.com/en/coins/yolo-games
- BetSwirl 费用（DefiLlama API）：https://api.llama.fi/summary/fees/betswirl?dataType=dailyFees
- JustBet / WINR：https://defillama.com/protocol/justbet
- WINR 介绍：https://thegrid.id/profiles/winr_protocol
- Rollbit 回购销毁（2023）：https://www.benzinga.com/markets/cryptocurrency/23/08/33662731/rollbit-to-buy-back-and-burn-rlb-tokens-daily-what-does-this-mean-for-the-price
- Rollbit 评测（2026）：https://www.datawallet.com/zh/crypto/rollbit-review
- 加密赌场商业（Blockworks）：https://blockworks.com/news/crypto-casinos-blockchains-business

保险
- Nexus Mutual 2026-05 投委会月报：https://forum.nexusmutual.io/t/investment-committee-newsletter-may-2026/1851
- Nexus Mutual 会员：https://docs.nexusmutual.io/overview/membership
- Nexus Mutual 代币模型升级：https://nexusmutual.io/blog/members-vote-to-upgrade-nexus-mutual-protocols-token-model
- Nexus Mutual 脱锚险：https://nexusmutual.io/product-index/depeg-cover
- 2026 Q2 加密保险报告：https://nexusmutual.io/blog/the-state-of-crypto-insurance-q2-2026
- OpenCover Covered Vaults：https://nexusmutual.io/blog/opencover-covered-vaults
- 第三方 Nexus 评测（403，用了搜索摘要）：https://altstreet.investments/platforms/reviews/nexus-mutual
- Cork 博客：https://www.cork.tech/blog
- Cork 事后复盘：https://www.cork.tech/blog/post-mortem
- Cork Phoenix：https://www.cork.tech/blog/cork-phoenix-is-live-on-ethereum-mainnet
- Y2K TVL（DefiLlama API）：https://api.llama.fi/tvl/y2k-v2
- Y2K 问题（Curve，2024-02-22）：https://curve.substack.com/p/february-22-2024-the-y2k-problem
- 稳定币脱锚保险综述：https://stablecoininsider.org/stablecoin-depeg-insurance/

冷门衍生品
- Luxor 哈希率期货规格：https://hashrateindex.com/blog/bitcoin-mining-hashrate-futures-what-they-are-why-they-matter-how-to-trade-them/
- Bitnomial 哈希率：https://bitnomial.com/market/hashrate
- Luxor 衍生品：https://luxor.tech/derivatives
- Alkimiya：https://defillama.com/protocol/alkimiya
- 区块空间期货 2026：https://nftnewstoday.com/2026/05/25/blockspace-futures-how-ethereums-most-valuable-commodity-is-being-financialized-in-2026
- ETHGas 上线：https://cointelegraph.com/news/ethgas-raised-12m-as-it-launches-buterin-proposed-gas-futures
- ETHGas 与 ether.fi：https://blockeden.xyz/blog/2026/04/18/ethgas-etherfi-3b-blockspace-forward-market-ethereum-gas-futures/
- Injective GPU 永续：https://cointelegraph.com/news/injective-launches-onchain-futures-market-tracking-nvidia-gpu-rental-costs
- CME 算力期货：https://cryptobriefing.com/cme-group-compute-futures-launch/
- ICE 与 Ornn：https://www.marketsmedia.com/ice-ornn-to-offer-gpu-compute-futures/
- Nodal：https://www.marketsmedia.com/nodal-exchange-compute-desk-to-launch-compute-futures/
- Silicon Data：https://www.silicondata.com/blog/gpu-futures
- Kalshi 算力远期：https://aiweekly.co/alerts/kalshi-launches-gpu-compute-forward-curves-for-ai-hedging
- AI 算力永续与 CFTC：https://www.buildix.trade/blog/ai-compute-perpetual-futures-cftc-hyperliquid-policy-center-2026
- Pluto Perps：https://defillama.com/protocol/pluto-perps

粉丝代币与球员份额
- Chiliz 扩展到 Solana 和 Base：https://etherworld.co/chiliz-expands-fan-tokens-to-solana-base/
- Chiliz 多链发行：https://crypto-economy.com/chiliz-group-expands-fan-tokens-to-solana-and-base-for-first-multi-chain-launch/
- Chiliz 与 Solana：https://solana.com/news/chiliz-sports-industry-on-solana
- Sport.fun 指南（blocmates，2026-01-14）：https://blocmates.com/articles/a-complete-guide-to-sport-fun-why-it-will-win-beyond-tge
- Football.fun 首月（DappRadar）：https://dappradar.com/blog/football-fun-scores-2m-fees-in-first-month-on-base
- Sorare 迁到 Solana：https://thedefiant.io/news/nfts-and-web3/sorare-migrates-to-solana-from-starkex

keeper 与清算
- Liquity v2 赎回：https://docs.liquity.org/v2-faq/redemptions-and-delegation
- Liquity v2 清算：https://docs.liquity.org/v2-faq/borrowing-and-liquidations
- Liquity 友好分叉：https://docs.liquity.org/v2-documentation/friendly-fork-program
- Liquity v2 分叉 TVL：https://defillama.com/forks/liquity-v2
- feUSD：https://yellow.com/asset/feusd
- Sky / Maker Clipper：https://docs.makerdao.com/smart-contract-modules/dog-and-clipper-detailed-documentation
- Ajna DefiLlama：https://defillama.com/protocol/ajna
- Ajna 被攻击：https://www.cryptotimes.io/2026/08/29/ajna-v2-loses-775k-on-ethereum-after-attacker-exploits-liquidation-math/
- Morpho 清算：https://docs.morpho.org/learn/concepts/liquidation
- Morpho 清算 bot：https://github.com/morpho-org/morpho-blue-liquidation-bot
- Aave 历史清算：https://www.aave.com/blog/historical-liquidations
- Aave SVR 扩展：https://governance.aave.com/t/arfc-svr-expansion-next-phase-of-multi-network-expansion/25332/2
- Euler 清算：https://docs.euler.finance/user-guide/liquidation
- Euler Fee Flow：https://docs.euler.finance/concepts/advanced/fee-flow
- Euler 代币权益（Fee Flow 暂停）：https://defillama.com/protocol/token-rights/euler
- Compound III 清算：https://docs.compound.finance/liquidation/
- LLAMMA：https://help.defisaver.com/protocols/curveusd/what-is-llamma-in-curveusd
- Curve 2026 年 5–6 月月报：https://news.curve.finance/curve-monthly-recap-may-june-2026/
- crvUSD DefiLlama：https://defillama.com/protocol/crvusd
- Uniswap protocol-fees README：https://raw.githubusercontent.com/Uniswap/protocol-fees/main/README.md
- Uniswap 协议费文档：https://developers.uniswap.org/docs/protocols/protocol-fee/overview
- Firepit 单日烧毁（2026-10-07）：https://cryptoticker.io/en/uniswap-firepit-burn-uni-price/
- UNIfication 提案：https://gov.uniswap.org/t/unification-proposal/25881
- Reserve 再平衡：https://reserve-1.gitbook.io/docs/core-components/index-dtfs/rebalancing
- Reserve 2026 概况：https://yespress.io/reserve
- Beefy 策略合约：https://docs.beefy.finance/developer-documentation/strategy-contract

solver 与 relayer
- CoW solver 入职：https://docs.cow.fi/cow-protocol/tutorials/solvers/onboard
- CoW CIP-44：https://forum.cow.fi/t/cip-44-reduced-bonding-requirements/2424
- CoW 保证金池草案（2026-05）：https://forum.cow.fi/t/cip-draft-simplifying-the-operations-of-the-cow-dao-bonding-pool/3455
- UniswapX filler：https://developers.uniswap.org/docs/liquidity/uniswapx/filling/overview
- UniswapX 在 Base 和 Arbitrum 改 RFQ：https://developers.uniswap.org/docs/changelog/completed-notifications/uniswapx-rfq-auctions-on-base-and-arbitrum
- 1inch resolver 入门：https://business.1inch.com/portal/assets/docs-v2/resolvers/introduction.md
- 1inch 1RC：https://gov.1inch.network/t/1rc-update-to-resolver-access-requirements-for-fusion-order-flow/836
- Across 参与方：https://docs.across.to/introduction/actors
- Across 转给公司（RootData，2026-09-18）：https://www.rootdata.com/news/761941
- Across 转型（Phemex）：https://phemex.com/news/article/across-protocol-transitions-to-acrossco-acx-token-to-be-deprecated-by-january-2027-97087
- Across solver 架构（二手）：https://eco.com/support/en/articles/14799839-across-protocol-solver-architecture-deep-dive
- deBridge DLN：https://docs.debridge.finance/dln-the-debridge-liquidity-network-protocol/protocol-overview
- deBridge FAQ：https://docs.debridge.com/home/resources/faq

自动化网络
- Chainlink Automation 概念：https://docs.chain.link/chainlink-automation/concepts/automation-concepts.md
- 从 Gelato 迁到 Chainlink CRE：https://docs.chain.link/cre/reference/gelato-migration-ts.md
- 从 Gelato 迁到 KeeperHub：https://docs.keeperhub.com/guides/gelato-migration
- 自动化服务关停汇总（二手）：https://eco.com/support/support/en/articles/17698132

同目录交叉引用
- 03-sports.md（Azuro、Overtime、BetSwirl、Sport.fun 的 DefiLlama 数据，2026-11-11）
- 05-perps-longtail.md（HIP-3 等长尾永续）
