# 预测市场·长尾与新平台

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-11（链上与 API 数据为当日抓取的快照）。一句话结论：长尾预测市场里，"纯无风险跨场所价差"大多又薄又锁资金，真正能让 1 千到 5 万美元的个人 bot 赚到钱的是"做市 + 官方返佣 / 积分 + 场外对冲"。按 2026-11 的流量和准入条件看，最值得先做的是 Hyperliquid HIP-4、Predict.fun、SX Bet V3、XO Market。Limitless、Myriad、Opinion 的流量在 2026 年下半年大幅萎缩或被质疑刷量，曾经的激励红利基本已经退潮。

---

## 1. 场所与产品清单

### 1.0 数据口径说明（先读）

- "30 天成交"、"30 天费用"、"TVL"、"OI" 如果没有另外注明，都来自 DefiLlama 公共 API，2026-11-11 抓取：`api.llama.fi/protocols`、`/overview/dexs`、`/overview/fees`、`/overview/open-interest`，筛选分类为 Prediction Market。DefiLlama 的成交量口径各家适配器不一（有的计名义金额，有的计单边），**不同平台之间只能看量级，不能精确比较**。
- "费用 ÷ 成交"是我用上面两个数相除得到的"实际费率"粗估，用来交叉验证官方费率表。
- 美国人基本被所有链上离岸场所排除。下表"KYC 与地区限制"一栏写的是对"非美国身份个人"的可达性；中国大陆是否被单独列入限制，只有 Limitless 在条款里明确写了（"Republic of China"，原文如此），其他平台**未核实**。
- 标注 **[二手]** 的数据来自聚合站或媒体，没有在一手来源核对；标注 **[推断]** 的是我的推理，不是事实。

### 1.1 活跃的长尾订单簿（CLOB）场所

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Predict.fun | 二元 / 多结果预测市场 | BNB Chain（DefiLlama 还列了 Blast） | 活跃，长尾里量最大 | 30 天成交 4.04 亿美元，24h 758 万；30 天费用 807 万；TVL 996 万（2026-11-11 DefiLlama）。2026-03-04 收购 Probable | Maker 0；Taker 原始费 = 2% × min(p, 1−p) × 股数，按成交额算最高 2%（p≤0.5 时），开邀请折扣再打 9 折；最小单 1 USDT | CLOB（链下撮合、链上结算），支持 split/merge 和 NO→YES 转换；2026-03 起新市场全部用 UMA 乐观预言机结算；未平仓的 USDT 抵押品路由到 Venus 生息，平台抽 10% 管理费 | REST + WebSocket（`wss://ws.predict.fun/ws`），需要从 developers.predict.fun 申请 API key；有官方 TS/Python SDK 和第三方 Rust SDK | 无 KYC（钱包或邮箱）。据 CoinStats 的二手资料，限制美国、英国、法国、安大略、新加坡、波兰、泰国、澳大利亚、比利时、台湾等地 **[二手]** | docs.predict.fun 费率页、收益页、结算页；dev.predict.fun；DefiLlama |
| Opinion (opinion.trade, Opinion Labs) | 宏观 / 事件预测市场 | BNB Chain | 活跃但大幅萎缩，刷量争议大 | 30 天成交 2.17 亿美元（较前 30 天 −21%），24h OI 275 万，TVL 274 万，30 天费用只有 3.59 万（2026-11-11 DefiLlama）。2026-01 月成交 80.8 亿，之后下降超过 90% | 只有 Taker 付费：fee = 成交额 × p × (1−p) × r，基准 r=4%，所以最高约 1%（p=0.5 时）；最小单 5 美元，最低手续费 0.25 美元；各种折扣叠加最多免 100%（0.25 美元底线保留） | CLOB；多数市场由 "Opinion AI" 预言机结算，有 2 小时争议窗口（质押 OPN 发起争议）；平台代付撮合 gas | Open API（每秒 15 次请求）+ WebSocket + CLOB Python SDK | 无 KYC（多家媒体称）；受限地区名单**未核实**（只看到镜像站条款的片段） | docs.opinion.trade 费率、返佣、积分、限速、争议页；DefiRate；DefiLlama |
| Hyperliquid HIP-4 Outcomes | 全额抵押的二元 / 多结果"结果合约" | Hyperliquid L1（HyperCore） | 活跃，2026-08-29 起对外部部署方开放 | 30 天成交 1.25 亿美元（较前 30 天 +233%），24h 635 万，30 天费用 14.9 万（2026-11-11 DefiLlama）；2026-11-11 `outcomeMeta` 返回 305 个 outcome、27 个 question | 开仓免费，平仓 / 销毁 / 结算时收费。2026-08-15 起开始收费（此前测试期为零费）；按 DefiLlama 数据推算实际费率约 0.12%；部署方可设 deployerFeeScale；Outcome 书上没有 maker 返佣 **[二手，Chainstack]** | 与永续、现货共用一个保证金账户的 CLOB；YES/NO 两本书合并（买 YES@p 等价于卖 NO@1−p）；Question 内部支持 negate/merge；开盘前约 15 分钟清算竞价；验证者或部署方结算（部署方需质押 50 万 HYPE，可被罚没） | 公开 info / exchange API（`outcomeMeta`、`l2Book`、EIP-712 签名，与现货类似），公共端点约每分钟 100 次 **[二手]** | 无 KYC；前端和 API 屏蔽美国 **[二手，Chainstack]**；Outcome 前端明确禁止美国用户交易 | HL 文档 HIP-4 页；Galaxy 2026-06-09；crypto.news；iq.wiki；HL API 实测 |
| XO Market | 用户创建 + 平台市场，含 5 分钟 BTC "Pulse" | 自有链 "XO"（入金支持 Base / ETH / BNB 上的 USDC） | 活跃（beta） | 30 天成交 8644 万美元（较前 30 天 +114%），24h 359 万，30 天费用约 2963 美元（2026-11-11 DefiLlama） | 只收 USDC：fee = C × feeBps/10000 × p × (1−p)，费率按品类不同（用 `GET /fee-rate` 查）；奖励市场上 maker 费率为 0 | 原来用 LS-LMSR AMM（现在标为 "Legacy AMM"），现以 CLOB 为主；**Taker 延迟默认 500ms，体育赛中 3 秒**；MODRA 预言机（AI + 质押挑战 + 陪审） | Orderbook REST/WS API + Data API；智能账户（ERC-1271） | 资格按地区和账户实时检查，具体名单**未核实**；早期需要邀请码 | docs.xo.market 费率、返佣、流动性奖励、资格页；Blocmates 2025-11-11；DefiLlama |
| SX Bet V3 | 体育对赌交易所（P2P 订单簿） | SX Rollup（Arbitrum Orbit） | 活跃且快速增长 | 30 天成交 1.38 亿美元（较前 30 天 +667%），30 天费用 21.6 万，24h OI 26 万（2026-11-11 DefiLlama） | V3 按账户设 5 种费率，只对赢单利润收（maker/taker 分开），另有 refundFee；实际约 0.16%（费用 ÷ 成交） | 订单簿，maker 挂单、taker IOC/FOK；赔率阶梯步长 0.125%；有资金效率退款机制 | REST `/orders-v3` + Centrifugo WS；需要 API key（`x-sx-api-key`）；用 EOA 签名 + 代理钱包 | KYC 和地区**未核实** | docs.sx.bet V3 迁移、费率、maker 奖励页；DefiLlama |
| OmenX | 杠杆预测市场 | Base（DefiLlama 记为 "Off Chain"） | 2026-05-19 主网上线 | 30 天成交 1.92 亿美元，24h 1359 万，7 天 1.06 亿（2026-11-11 DefiLlama） | **未查到** | 宣称最高 5x（后续 10x）杠杆做多做空事件；订单簿是自有的还是镜像 Polymarket **未核实**；有针对其他平台持仓者的 "Hedge-to-Earn" 活动 | **未查到** | **未查到** | The Block 新闻稿 2026-05-19；Bitrue；DefiLlama |
| Limitless Exchange | 短周期加密 / 股票涨跌 + 事件 | Base | **流量崩塌**（未关停） | 2026-04 月成交 16.6 亿美元的峰值（Dune，据 DefiRate）→ 30 天成交 58.7 万（较前 30 天 −89%）（2026-11-11 DefiLlama）。2026-11-11 API 实测：311 个活跃市场，成交最高的一个只有 178.5 美元，BTC 日线 114.6 美元 | 老 CLOB 场所：买 0.40%–3.00%、卖 0.42%–1.50%；**新场所：Taker 付 5% × (1−p) × USDC 金额**，maker 0；AMM 0.40%；用户自建市场池费 2% 归创建者 | CLOB + NegRisk + AMM + 自建市场；多数市场由 Pyth 自动结算（短周期加密用 Chainlink 60 秒 TWAP）；实测 BTC 日线市场 `takerDelayMs=250` | REST/WS + 官方 TS/Python/Go SDK + MCP 服务器 + 开源 agents-starter（含 cross-market-mm 策略） | 条款禁止美国、"Republic of China"、安大略、阿尔伯塔交易，另封制裁地区；美国实体已于 2026-05-01 申请 CFTC DCM | docs.limitless.exchange 各页；api.limitless.exchange 实测；DefiRate 2026-05-05 |
| Myriad Markets | 媒体导流型预测市场 | Abstract、Linea、BNB Chain | **流量崩塌** | 30 天成交 15.7 万美元（较前 30 天 −94%），1 年 1.84 亿；TVL 17.8 万（2026-11-11 DefiLlama） | AMM 买入费 0%–2%（每个市场不同，另加 0.0085 美元 gas 费）；订单簿 taker 费 = 1.5% × min(p, 1−p)/0.5，maker 0，上线时 100% 返给 maker | AMM（"更线性的流动性曲线"，公式没公开；论文 2601.01706 把它归为 CPMM）+ 部分市场有混合订单簿 | Myriad API + CLI（带 agent skills）+ JS SDK | **未核实** | docs.myriad.markets AMM 页、订单簿页；arXiv 2601.01706；DefiLlama |
| TurboFlow Prediction Markets | 短周期黄金 / BTC / ETH 预测 + 永续 | BSC（媒体还称有 Solana） | 活跃 | 30 天成交 5882 万美元（较前 30 天 +42%）（2026-11-11 DefiLlama）；2026-06 Pantera 领投 600 万美元种子轮 | **未查到** | Chainlink 预言机驱动的"连续"预测市场 | **未查到** | 香港团队，牌照不明 **[二手]** | The Block；Cryptobriefing；DefiLlama |
| MagicMarkets | 体育 P2P 交易所 | 链下 | 活跃 | 30 天成交 1.03 亿美元（较前 30 天 +69%）（2026-11-11 DefiLlama） | 目前不收佣金 **[二手，pm.wiki]** | 用户之间对赌，或对赌"授权流动性提供方" | **未查到** | 无牌照，地区受限 **[二手]** | pm.wiki；DefiLlama |

### 1.2 AMM / 对赌池 / 联合曲线 / 条件市场类

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| PancakeSwap Prediction | 5 分钟 UP/DOWN 对赌池（parimutuel） | BNB Chain（zkSync、Arbitrum 已暂停） | 活跃 | 30 天成交 1056 万美元，30 天费用 31.7 万（正好 3%），1 年 1.45 亿（2026-11-11 DefiLlama） | 每轮总奖池抽 3% 给国库，用于回购销毁 CAKE | 奖池对赌：赔率 = 总池 / 本方池 × 0.97；锁定价和收盘价都取 Chainlink；平局或无对手盘算庄家赢；投注不可撤销 | 合约直接调用：BNBUSD `0x18b2a687610328590bc8f2e5fedde3b582a49cda`，BTCUSD `0x48781a7d35f6137a9135Bbb984AF65fd6AB25618`，ETHUSD `0x7451F994A8D510CBCB46cF57D50F31F188Ff58F5` | 无 KYC（DEX） | docs.pancakeswap.finance 预测页、FAQ；DefiLlama |
| MetaDAO Futarchy AMM（含提案条件市场） | futarchy 治理市场 + 发币台现货池 | Solana | 活跃 | Futarchy AMM 30 天成交 1818 万美元，30 天费用 9.2 万（约 0.51%），1 年 4.63 亿（2026-11-11 DefiLlama） | 交易费 0.5%（Pine Analytics 2026-01-19）；分析文档写的是 0.25%，两者冲突。DefiLlama 推算的费率约 0.51%，更支持 0.5% | 每个提案从现货池抽走一半流动性，放进 PASS / FAIL 两个条件市场，交易期 3 天；TWAP 前有 24 小时延迟，TWAP 带滞后限幅；通过门槛：团队提案 −3%，非团队提案 +3% | 链上程序（GitHub metaDAOproject/programs）+ api-docs.metadao.fi | 无 KYC | docs.metadao.fi；Pine Analytics；DefiLlama |
| Seer | 分类 / 标量 / futarchy 市场 | Gnosis Chain、Ethereum | 活跃但很小 | 30 天成交 10.7 万美元，TVL 31.3 万（2026-11-11 DefiLlama） | 取决于 Swapr v3 池子的费率 **[推断]** | Gnosis 条件代币（ERC1155 包装成 ERC20）+ Swapr v3 集中流动性池；Reality.eth + Kleros 结算；futarchy 生成 YES_GNO、NO_GNO、YES_wstETH、NO_wstETH 四种代币，配成两个池 | 开源 GitHub seer-pm | 无 KYC | Seer 文档；arXiv 2601.01706；DefiLlama |
| Omen / Presagio（含 AIOmen） | AI agent 为主的 FPMM 预测市场 | Gnosis Chain | 活跃但美元成交很小 | Olas Omenstrat：2026-06-14 有 362 个日活 agent，累计交易超过 1400 万笔（Olas 自报）；Gnosis 链预测市场 7 天成交约 2.87 万美元 **[二手，Manifold 帖子引用 DefiLlama，日期不明]** | 论文按 2% 假设（arXiv 2601.01706 表 3） | FPMM（定积做市商，CPMM 的一种）；Reality.eth + Kleros | Subgraph / GraphQL；Gnosis prediction-market-agent-tooling | 无 KYC | Olas 博客；Gnosis PMAT README；arXiv 2601.01706 |
| Trueo（原 Truemarkets） | 二元预测市场 | Base → 正迁往 Ethereum 主网（2026-09-21 宣布） | 活跃但小 | 30 天成交 82.4 万美元，TVL 174 万（2026-11-11 DefiLlama） | 论文按 0.8% 假设 | Uniswap v3 YES/NO 池 + 乐观预言机加代币投票；Base 上的老市场会跑到到期，平台建议不要再碰 2027-01-31 之后到期的新 Base 市场 | 链上合约 | 无 KYC | The Block 2026-09-22；Cointelegraph；DefiLlama |
| Overtime（含 Thales Speed Markets） | 体育 AMM 博彩 + 1 分钟到 24 小时的 BTC/ETH 涨跌 | Arbitrum、Base、Optimism、Polygon 等 | 活跃 | 30 天成交 973 万美元，30 天费用 18.6 万（约 1.9%）（2026-11-11 DefiLlama） | 赔率内含抽水 | 体育：庄家式 AMM，赔率来自数据源（OpticOdds）；Speed：全额抵押，Pyth Benchmarks / Chainlink Data Streams 定价，"连串"玩法 2–6 连 | 合约 + 前端 | 无 KYC | Alchemy dapp 页；DefiLlama |
| Azuro | 体育博彩流动性协议 | Polygon、Gnosis、Base 等 | 很小 | 30 天成交 14.2 万美元（2026-11-11 DefiLlama） | **未查到** | LP 资金池对赌 | 合约 + SDK | 无 KYC | DefiLlama |
| Sport.fun（原 Football.fun） | 球员"份额"交易 / 奇幻体育 | Base | 活跃但萎缩 | 30 天成交 309 万美元，30 天费用 9.9 万（约 3.2%），TVL 185 万（2026-11-11 DefiLlama）；FUN 代币 2026-01 TGE | 二手来源称 5%–20% 动态费（Datawallet）或 5% 基础费（Blocmates），互相冲突 | 联合曲线式的球员份额 + 积分奖励 | **未查到** | **未查到** | DappRadar；games.gg；DefiLlama |
| Zeitgeist | 专用链预测市场 | Polkadot 平行链 | 半死 | 2026-04 快照显示 30 天 GitHub commit 为 0 **[二手]** | **未查到** | LMSR + 标量市场 + Court | 链上 | 无 KYC | predictionmarketindex；pm.wiki |
| Melee Markets | 创作者发起的联合曲线预测市场 | Solana | alpha / open beta，两种说法冲突 | **未查到** | 创建者最多可分 20% | 每个结果一条联合曲线，早买的人便宜；新的 "PMM" 模型宣称有最低回报保证 | **未查到** | 等候名单 **[二手]** | Melee 文档 FAQ；Variant 博客 |
| PNP Exchange（Predict and Pump） | 无许可联合曲线预测市场 | Solana | 活跃（30 天在线率 83%）**[二手]** | **未查到** | **未查到** | 每个市场一条联合曲线 | 链上 | 无 KYC | MadeOnSol |
| 42.space（Binance Wallet "Event Rush"） | 多结果事件代币化，联合曲线定价 | BNB Chain | 活跃，2026-05-25 接入 Binance Wallet | **未查到** | **未查到** | 每个结果是一个 ERC20 Outcome Token，在联合曲线上定价（"事件版 pump.fun"） | 合约 | Binance Wallet 路径需要验证用户 **[二手]** | Bitcoin.com News；Odaily |
| Rain | 无许可预测市场，V2 将加入 AMM 和订单簿 | Arbitrum | 活跃但当前流量≈0 | TVL 753 万美元（较 7 天前 −32%），30 天成交≈0，1 年费用 139 万（2026-11-11 DefiLlama）；官方宣称注入 1 亿美元流动性（一半 USDT、一半 RAIN） | **未查到** | **未查到** | **未查到** | **未查到** | The Block 新闻稿；DefiLlama |
| Noise | "注意力"永续（多空 mindshare 指数） | 原属 MegaETH Megamafia，据 PANews 改投 Base **[二手]** | beta 于 2026-04-01 上线 | 二手称原油市场 24h 约 20 万美元 | 入场费 5 美元 **[二手]** | 类永续，标记价格来自预言机指数（第一个数据源是 Kaito mindshare），最高 5x | **未查到** | **未查到** | The Block 2026-01-14；KuCoin 快讯；Delphi |
| Kaito × Polymarket 注意力市场 | 二元 mindshare / 情绪市场 | Polygon（Polymarket） | 2026-02-11 试点 | 试点市场截至 2026-02-11 成交 130 万美元 | 跟 Polymarket 费率 | 按 Kaito 的 mindshare / 情绪分数结算 | Polymarket API | 跟 Polymarket 规则 | The Block；DefiRate |

### 1.3 DefiLlama 上能看到、但机制未细查的其他长尾（只做登记）

| 名称 | 链 | 2026-11-11 DefiLlama 数据 | 备注 |
|---|---|---|---|
| Closer | Solana | 30 天成交 1691 万美元，30 天费用 16.8 万；24h 为 0 | 新出现，机制未查 |
| world | Solana | 30 天成交 1587 万美元；TVL 19.1 万 | 机制未查 |
| Alpha Arcade | Algorand | 30 天成交 264 万美元；TVL 16 万 | |
| PRED | Base | 30 天成交 136 万美元 | |
| PredictEX | Base | 30 天成交 48.8 万美元；TVL 23.9 万 | |
| Meridian Predict | Robinhood Chain | 30 天成交 16.2 万美元；TVL 104 万；30 天 OI 143 万 | Robinhood Chain 上的新场所 |
| PredictStreet | ADI | 30 天成交 15.9 万美元（较前 30 天 −99.75%），1 年 2.5 亿；TVL 194 万 | 崩塌 |
| Pascal | Solana（Fortune 没提链，有冲突） | TVL 204 万美元 | 2026-07 完成 900 万美元 A 轮；"更像永续"的预测产品，2026-07-28 公测 |
| Levr Bet | Monad | TVL 184 万美元 | |
| Kizzy | Monad | TVL 4.5 万美元 | |
| Wager Predict | BNB | TVL 17.6 万美元，30 天成交 718 美元 | |
| cro.trade Predict | Polygon | 30 天成交 14 万美元 | |
| Aster Predictions | 链下 | 30 天成交 2.8 万美元，1 年 271 万 | Aster DEX 的预测板块 |
| Overcall / Hoodbets / PFWA / EL Predict | Robinhood Chain | 都很小 | Robinhood Chain 上的一批小场所 |
| Hermes Trade | Monad | 30 天成交 4.1 万美元 | |
| Daejin | BNB / ETH | 30 天成交 3.2 万美元 | |
| Worm / Seeryx / Divvy.Bet | Solana | 都很小 | |
| Polkamarkets | 多链 | TVL 1.1 万美元 | 基本停摆 |
| Precog Markets | Base / Arbitrum | TVL 4244 美元 | |
| Hedgehog Markets | Solana / Eclipse | TVL 4.6 万美元；到 2026-10-24 为止 30 天无交易 **[二手]** | 半死 |
| Gnosis Protocol v1 / Augur | Ethereum | TVL 81 万 / 125 万美元 | 都是历史遗留的锁仓，不代表活跃 |

### 1.4 受监管 / 法币 / 博彩交易所（多数对非美国个人不可达或需要 KYC）

| 名称 | 类型 | 状态 | 费率 | API | 准入 | 来源 |
|---|---|---|---|---|---|---|
| Betfair Exchange | 体育 / 政治博彩交易所 | 活跃 | 净赢佣金 2%–5%（二手来源冲突）；另有针对长期盈利账户的 "Expert Fee" **[声明：未核实]** | 有；实时 key 的费用说法冲突（一说一次性 299 英镑，一说 499 英镑激活费） | 需要 KYC，按国家开放，中国大陆是否可用**未核实** | betfairsquare（二手）；OddsPapi（二手） |
| Smarkets | 博彩交易所 | 活跃 | 净赢 2%（Pro 1%、Select 3%）**[二手]** | 有，据称免费 | 需要 KYC | pm.wiki（二手） |
| Novig（Ludlow Exchange） | 美国 CFTC DCM，体育事件合约 | 2026-06 获批，2026-08-04 首日成交 1800 万美元 | — | — | 只服务美国，需要 KYC | SBC Americas；DefiRate |
| ProphetX | 美国 CFTC DCM + DCO | 2026-06 获批后上线；2026-10-22 CFTC 要求暂停 "Scorigami" 和微型合约计划 | — | — | 只服务美国 | Covers；Front Office Sports |
| Railbird | CFTC DCM | 2025-10 被 DraftKings 收购（报道约 2.5 亿美元） | — | — | 只服务美国 | DefiRate |
| Sporttrade | 美国体育博彩交易所 | 2026-06-26 退出美国在线体育博彩，等待 CFTC 审批 | — | — | 只服务美国 | Yogonet 2026-05-19 |
| Pluto（PMEX Markets） | GPU 算力事件和期货 | 已申请 DCM/DCO，未上线 | — | — | 将来只服务美国监管体系内用户 | DefiRate；YC |
| Futuur | 混合 CLOB / LMSR 的法币和加密预测市场 | 状态**未查到** | 论文按 6% 费率假设 | 有 | 需要 KYC **[推断]** | arXiv 2601.01706 |
| Insight Prediction | 加密预测市场 | 2026 年状态**未查到** | — | — | — | — |
| Kalshi on Solana（DFlow / Jupiter 代币化）、Jupiter 内嵌 Polymarket | 主流场所的链上入口 | 2025-12 / 2026-02 上线 | 跟 Kalshi / Polymarket | DFlow API | DFlow 有合规页（细节未核） | The Block |

### 1.5 不可交易或已死

| 名称 | 状态 | 死因或说明 | 来源 |
|---|---|---|---|
| Manifold | 只有游戏币 Mana | Sweepcash 真钱层 2024-09 上线、2025-03-28 关闭；Mana 不能提现 | tech-insider（二手） |
| Metaculus | 纯预测打分，不能交易 | 没有可套利的价格 | — |
| Probable | 实质已死 | 2026-03-04 被 Predict.fun 收购；DefiLlama 30 天成交 427 美元（1 年 29.7 亿） | KuCoin；DefiLlama |
| Drift BET | 大概率停摆 | Drift 主协议 2026-04-01 因管理员密钥泄露被盗约 2.85 亿美元，暂停存取；DefiLlama 上 Drift AMM 和 Drift Trade 的 30 天成交、费用都是 0；BET 自身状态**未核实** | Decrypt；Chaos Labs；DefiLlama |
| Augur（原版） | 死 | 2024 年起 augur.net 下线；Lituus 基金会推动复活，2026-01-27 发布 Lituus 预言机；REP "Moon Fork" 迁移截止 2026-08-01；新预测市场的上线情况**未核实** | The Defiant；edgeX 新闻 |
| Trepa | 死 | 2026-08-12 关闭，自述没有找到产品市场契合，认为"真实活跃用户远小于行业宣称" | The Defiant |
| Fireplace（Polymarket 交易终端） | 死 | 2026-08-15 停止交易，9 月底关站 | Cryptobriefing |
| Forkast.gg | 死 | 2026-11-09 关站，未到期市场退款 | win.gg |
| Ventuals AI 市场 | 关闭 | 2026-06 关闭 AI 相关市场 **[二手]** | 搜索摘要 |
| PlotX | 疑似停止 | 2026 年没检索到任何活动 | — |
| Hedgehog | 半死 | 见 1.3 | — |

---

## 2. 套利与类做市机会

先说结论框架：长尾场所里的机会分四类。

1. 场所给 maker 的返佣、积分是正的，外部有流动性更好的对冲腿（Polymarket、永续、Pinnacle / Betfair）。这是主线。
2. 同题跨场所价差（买 A 的 YES，同时买 B 的 NO）。存在，但扣完费用通常只剩 1–2 美分，还要锁仓到结算，年化低。
3. 场所内部的组合约束套利：多结果之和不等于 1、NO→YES 转换、split/merge、futarchy 条件代币。
4. 对赌池截止前注入、短周期 AMM 赔率滞后、keeper（结算提议和争议）。

每条机会的 score 是对"非美国个人、1 千到 5 万美元、会写代码"的综合吸引力打分（0–100），分高优先。

### 2.1 O1：Hyperliquid HIP-4 价格二元合约做市 + 永续 Delta 对冲（score 70）

**机制**
- HIP-4 的价格类结果合约，例如 `binaryPrice`："BTC 永续 1 分钟 K 线在某时刻是否高于 73400"，或验证者发的每日 06:00 UTC `Recurring` 二元合约。它们按 Hyperliquid 自己的永续或标记价格结算，和 HL 永续在同一个保证金账户里。
- 两条腿：
  - 腿 A：在 HIP-4 二元书上双边挂单。
  - 腿 B：把成交带来的方向敞口用 HL 永续做 delta 对冲。二元看涨在数学上近似"窄价差期权"，它的 delta 可以用期权隐含波动率估出来。
- 价差为什么会出现：HIP-4 的定价方大多是散户和少数部署方，二元合约价和期权（Deribit / Derive）隐含的数字期权价格、Polymarket / Limitless 同类"BTC 高于 X"市场之间会有偏差。合并订单簿和"价格-方向-时间"优先级让窄价差可以在很薄的名义流动性上成立（Galaxy 2026-06-09）。

**证据与数字**
- 2026-11-11 DefiLlama：30 天成交 1.25 亿美元，较前 30 天 +233%；30 天费用 14.9 万，实际费率约 0.12%。
- 2026-11-11 `outcomeMeta`：305 个 outcome。按部署方统计：skew 61 个 binaryPrice；out（Outcome）有 49 个 sportsContestWinner、40 个 sportsContestParticipant2、26 个赛事冠军、17 个 priceTouch 等；txyz、fox 各若干；验证者 Recurring 若干。
- 2026-08 日均约 54.5 万美元，2026-08-31 当天 197 万，之后滚动日均约 275 万；Outcome 一家占约 85%（crypto.news，引用 Hyperliquid Research Collective 2026-09-03 的数据）。
- 首个市场 2026-05-02 开盘概率 62%，头几小时成交 54026 美元，OI 79938 美元（Chainstack）。
- 2026-05-27 前后，HIP-4 的 BTC 预测 24h 成交 238 万美元，Polymarket 同类 946 万（Galaxy）。
- **没有查到任何公开的 HIP-4 对冲做市实盘收益数据。**

**资金与基础设施**
- 资金 3 千到 2 万美元就能起步：二元腿全额抵押，永续腿要保证金。
- 需要：HL API（注意官方 Python SDK 需要打补丁才能识别 HIP-4 币种，见 Chainstack）；BTC 期权隐含波动率数据源；二元定价模型；风控（临近到期 gamma 和 pin 风险极大）。
- 公共端点限速约每分钟 100 次 **[二手]**，频繁报价需要用 WS。

**竞争**
- HL 生态里专业做市商密集；Outcome、Skew 这些部署方本身很可能自己做市 **[推断]**。
- 但 HIP-4 刚开放约两个半月，模板多（价格、体育、IPO、利率），长尾市场挂单稀疏，个人仍有窗口 **[推断]**。

**风险**
- 结算规则风险：结算价取"1 分钟 K 线"等特定定义，和期权或 Polymarket 的结算源（Binance、Chainlink）不同，存在基差。
- 部署方或验证者结算有挑战窗口，会推迟最终结算。
- 临近到期 delta 剧烈跳变，对冲滑点大。
- 部署方可以设置费用系数（deployerFeeScale）。
- 美国 IP 和身份被封。
- 2026-08-15 起开始收费，零费红利已经结束。

**补贴**
- Outcome（部署方）2026-08-29 起有"最高 100 万美元"的返利活动，约每 1 美元成交返 1 美分（crypto.news）。截至 iq.wiki 页面，累计只发了 4812 美元，第二期 4723.54 美元分给 272 个钱包。
- **警告**：按成交量返利会诱导对敲刷量，对敲不属于套利，已排除。正常做市成交顺带拿返利是合规的，但要确认活动规则是否排除做市商或 API 用户。
- HL 自身协议级费率档位会把结果合约成交计入。

**来源**：HL 文档 HIP-4 页；Galaxy Research 2026-06-09；Chainstack；crypto.news；iq.wiki/wiki/outcome；DefiLlama API；HL info API 实测。

### 2.2 O2：Predict.fun 做市 + 积分（PP）+ maker 返佣 + Venus 收益，Polymarket 对冲（score 66）

**机制**
- 腿 A：在 Predict.fun 上双边挂单，赚价差、PP 积分和 maker 返佣。
- 腿 B：被成交后到 Polymarket 吃单对冲同题市场。两边都用 UMA 乐观预言机，结算规则不一致的风险比"Opinion AI"类场所低。
- Predict.fun 的独特优势是未平仓抵押品放在 Venus 生息（平台抽 10%），能部分抵消"资金锁到结算"的机会成本。

**证据与数字**
- 2026-11-11 DefiLlama：30 天成交 4.04 亿美元，较前 30 天 +29%，是长尾里最大的；30 天费用 807 万；TVL 996 万。费用 ÷ 成交≈2.0%，高于按官方费率表推算的水平，可能 DefiLlama 计入了其他收入或成交量口径不同 **[推断]**。
- Taker 费：p=0.5 时每股 0.01 美元（约为成交额的 2%）；p=0.2 时每股 0.004 美元。
- Maker 返佣：成交时直接拿到 taker 费的最多 30%。品类比例：UP/DOWN 和加密 25%，金融、政治、科技、经济、文化、天气 30%。
- 换算：政治市场 p=0.5 时，每股返 0.003 美元，相当于 0.6% 名义金额。
- 官方写"试行到 10 月下旬，可能延长"，所以 **2026-11-11 是否还有效需要核实**。
- PP 积分：多数分给 LP，按挂单深度、价差和双边与否计算；会频繁快照，并对"不可成交的单、余额操纵、撤单滥用"清零；有 Boosted PP 市场。
- PREDICT 代币：总量 10 亿（KuCoin 说 100 亿，冲突）；TGE 解锁 16%；第一季空投 7000 万枚（7%），可选"立刻领 35%"或"12 个月线性领取 100%"；2026-10-29 在 Binance Wallet 做 TGE 前发售。确切 TGE 日期**未核实**。
- RootData 2026-11-04 的文章标题称"TVL 暴跌、积分退潮"，正文无法抓取。
- **没有公开的 Predict.fun 与 Polymarket 同题价差实测数据。**

**资金与基础设施**
- 资金 2 千到 2 万美元。
- 需要 API key（从 developers.predict.fun 申请，属于注册行为，本次调研没有执行）；BNB 链上 USDT；Polymarket 的 pUSD 和存款钱包；两边的 WS 订阅；市场配对（标题和结算规则人工核对）。

**竞争**
- 积分期必然有大量刷分 LP，挂单拥挤 **[推断]**。
- TGE 之后积分的边际价值下降，做市商可能撤离，那时纯价差和返佣反而可能变好 **[推断]**。

**风险**
- 积分价值不确定：每周分配，总量不变，大家分摊。
- 返佣试行可能已经结束。
- Venus USDT 池可能出现流动性危机（官方披露过这一风险）。
- 跨链对冲有资金分散和再平衡成本。
- 同题不同规则（截止时间、"由谁宣布"）的风险。
- 地区限制（二手名单包括英国、法国、新加坡、澳大利亚、台湾等）。

**补贴**：maker 返佣 25%–30%（试行）；PP 积分 → PREDICT 空投；邀请返佣；Venus 生息。

**来源**：docs.predict.fun 费率页、maker 返佣页、积分页、收益页、结算页；dev.predict.fun；RootData；Bitrue；DefiLlama。

### 2.3 O3：SX Bet V3 体育做市（报价优于 Pinnacle 共识线拿奖励）+ 外部对冲（score 58）

**机制**
- SX Bet 的 Maker Rewards：挂出比"全球共识线"（Pinnacle 等主流书的共识，订单簿上的橙线）更好赔率的限价单，就能按时间从每个市场的 USDC 奖池里累积积分。积分 = 挂单量 × (taker 赔率 / 共识赔率 − 1) × 顶档倍数（最高 5x）。**不需要成交，甚至成交了就停止计分。**
- 两条腿：
  - 腿 A：在 SX 上挂"略优于共识线"的单，赚奖励。
  - 腿 B：一旦成交，到 Betfair、Pinnacle 或 Polymarket 体育市场反向对冲，或者接受小幅负 EV 的敞口。

**证据与数字**
- 2026-11-11 DefiLlama：SX Bet V3 30 天成交 1.38 亿美元，较前 30 天 +667%；30 天费用 21.6 万（约 0.16%）。
- V3 费用按账户设定，只对赢单利润收，maker 和 taker 分开。官方另写明"做市商不分佣"（DefiLlama V3 页面）。
- 奖励规则：挂单至少存活 10 秒；最低 100 美元（各市场不同）；只限主盘口；随机时点检查。
- **没有公开的奖池总额、APR 或实盘收益数据。**

**资金与基础设施**
- 资金 3 千到 3 万美元，体育对冲需要两边都有资金。
- 需要：赔率数据源（Pinnacle 或 OddsPapi 一类）；SX V3 API key；代理钱包；EIP-712 签名；Centrifugo WS。
- 订单 expiry 必须签名，所以改单要重签，延迟敏感。

**竞争**：体育 maker 是专业玩家的地盘；但奖励按"优于共识线的幅度 × 时长"给，个人可以选冷门联赛 **[推断]**。

**风险**
- 被"有信息的人"吃单（伤病、阵容、滚球延迟）。
- 共识线本身在变。
- 对冲场所有 KYC 限制（Betfair 需 KYC，Pinnacle 对很多国家不开放）。
- 滚球市场延迟。
- SX 代币正在退役（2026-05-15 快照），gas 需要少量 SX。
- 地区限制**未核实**。

**补贴**：Maker Rewards 的 USDC 奖池；比赛（tournaments）；Bet Credits。

**来源**：docs.sx.bet maker 奖励页、费率页、V3 迁移页；DefiLlama。

### 2.4 O4：HIP-4 事件 / 体育市场 vs Polymarket 跨场所做市或套利（score 57）

**机制**
- HIP-4 上 Outcome 等部署方发的体育、利率、IPO 市场，和 Polymarket、Kalshi 同题。
- 两条腿：在流动性更差的一边（多数情况是 HIP-4）挂单，成交后在 Polymarket 吃单对冲；或者直接锁定"HIP-4 YES + Polymarket NO < 1 − 费用"的组合。
- Question 内部的 `negate` / `merge` 允许"持有所有结果的 NO 提前赎回"，这给多结果套利提供了原生工具，见 O7。

**证据与数字**
- 2026-11-11 `outcomeMeta`：英超、欧冠、NFL 等 27 个 question，大量欧国联单场。
- Polymarket 和 Kalshi 之间（不在本板块）2026-03 到 08 的实测：新鲜报价配对的中位价差 0.78 美分，盈亏平衡约 3 美分（中间价附近），只有 5.1% 的配对价差 ≥3 美分（PredictMarketCap 2026-08-30）。可以作为"主流场所之间"的下限参照：长尾和主流之间价差更大，但深度更薄 **[推断]**。
- HIP-4 和 Polymarket 之间的价差**没有公开实测**。

**资金与基础设施**：资金 2 千到 2 万美元；HL + Polygon 两边资金；配对表；WS。

**竞争**：Outcome 自己有返利活动，吸引做市；体育二元合约在 Polymarket 端有专业做市 **[推断]**。

**风险**
- 结算规则差异：HIP-4 验证者或部署方结算，规则写在模板里；Polymarket 走 UMA。
- 部署方被罚没或结算延迟。
- 体育临场信息风险。
- 资金分散在两条链。

**补贴**：Outcome 返利（约 1 美分 / 美元，总额封顶 100 万美元，实际发放很少）；部署方最多可分 50% 费用，这是给部署方的，不是给交易者的。

**来源**：HL info API 实测；iq.wiki；crypto.news；PredictMarketCap；The Block 2026-07-20。

### 2.5 O5：XO Market 做市（35% maker 返佣 + USDC/CP 流动性奖励 + taker 延迟保护）（score 55）

**机制**
- XO 在奖励市场上 maker 费率为 0，taker 费的 35% 返给 maker；另外有每日 USDC 和 CP（Conviction Points）流动性奖池，**挂单不需要成交也计分**。
- 关键结构优势：可成交订单（taker）默认延迟 500ms 才撮合，体育赛中 3 秒。这让 maker 有时间撤掉"过期报价"，显著降低被信息型 taker 狙击的概率。这是对做市商非常友好的设计。
- 可选对冲腿：同题的 Polymarket 市场，或 BTC 5 分钟 Pulse 用永续对冲。

**证据与数字**
- 2026-11-11 DefiLlama：30 天成交 8644 万美元，较前 30 天 +114%；但 30 天费用只有约 2963 美元，说明大部分成交在零费或低费市场 **[推断]**，返佣池很小。
- 文档示例：PONS 市场价差上限 ±10 美分，最小 5 股，每日 30 美元 USDC 池 + 250 CP，单边 1x、双边 3x。
- 早期 alpha 宣称"测试成交 13 亿美元"（Blocmates 2025-11-11，测试资金，不可信）。

**资金与基础设施**：资金 1 千到 1 万美元（奖池小，资金大了边际收益递减）；Orderbook API；智能账户签名。

**竞争**：奖池以每天几十美元的量级为主，个人可以拿到份额，但上限低 **[推断]**。

**风险**
- XO 是自有链：入金和出金经过桥，有"Tainted / Failed"等状态。
- MODRA AI 预言机结算争议。
- CP 的价值不确定（没有代币）。
- 地区资格实时检查，可能突然被限制。
- 用户自建的 Conviction 市场规则质量参差。

**补贴**：35% maker 返佣、每日 USDC 和 CP 流动性池、邀请。

**来源**：docs.xo.market 费率、返佣、流动性奖励、taker 延迟、资格页；DefiLlama。

### 2.6 O6：MetaDAO Futarchy AMM 与外部 DEX 价差、条件市场 split/merge（score 52）

**机制**
- (a) 现货套利：MetaDAO 发币台的每个代币在 Futarchy AMM 里有一个永久的协议自有流动性池（费率 0.5%），同时在 Meteora 等外部 DEX 有池子。价格偏离超过费用加滑点时搬砖。Pine Analytics 指出，成熟代币在 Futarchy AMM 的成交"大部分是套利而不是自然流量"。
- (b) 提案期条件市场：提案期间一半现货流动性被搬进 PASS / FAIL 两个条件市场。1 个 USDC 可以 split 成 1 个 pass-USDC + 1 个 fail-USDC（代币同理），结束时只有一边兑现。如果 pass 价和 fail 价都显著高于（或都低于）现货价，就可以做 "split → 两边各卖 → 结算后 merge" 的组合。另外 pass 市场和外部现货之间也有"条件价差"可交易，但这有方向风险，不是无风险。

**证据与数字**
- 2026-11-11 DefiLlama：Futarchy AMM 30 天成交 1818 万美元，30 天费用 9.2 万（约 0.51%）；1 年成交 4.63 亿。
- Pine（2026-01-19）：自上线以来日均费用 1.64 万美元（年化约 600 万）；提案市场约 50% 的流动性借自现货池。
- 治理参数：TWAP 有 24 小时延迟；观测值每次更新只能移动有限幅度；团队提案门槛 −3%，非团队 +3%。
- Bid Wall 已弃用（只在一次募资中用过），见第 3 节。

**资金与基础设施**：资金 1 千到 1 万美元；Solana RPC、Jito bundle（原子化多腿）；了解 Autocrat 程序和条件 vault。

**竞争**：Solana 上 MEV 和搬砖 bot 非常成熟，现货搬砖属于红海；条件市场的组合套利更冷门 **[推断]**。

**风险**
- 条件代币在"失败的一边"归零，必须精确配对。
- 提案期流动性被抽走，现货变薄。
- 发币台代币本身流动性差、波动大。
- 拉高 pass 的 TWAP 去影响治理结果属于操纵，不属于套利，已排除。

**补贴**：无直接补贴；交易费由 MetaDAO 的永久 LP 位置收取。

**来源**：docs.metadao.fi 交易提案页、TWAP 页、Bid Wall 页；Pine Analytics 2026-01-19；DefiLlama。

### 2.7 O7：场所内的组合约束套利（NegRisk 之和、NO→YES 转换、split/merge、HIP-4 negate）（score 50）

**机制**
- 多结果的"赢家通吃"市场里，所有结果的 YES 价格之和理论上等于 1。
  - 如果所有结果 YES 的卖价之和 < 1 − 费用：全买，结算时必有一个赔付 1。
  - 如果 YES 的买价之和 > 1 + 费用：先 split 出完整组合，再逐个卖出。
  - NO 侧同理：持有 N−1 个 NO 等价于 1 个 YES 加若干现金，可以通过"转换"操作实现。
- 各场所的原生工具：
  - Limitless：NegRisk 和 "Converting Shares"。
  - Predict.fun："NO → YES 转换"和 split/merge。
  - Hyperliquid：Question 的 `negate` / `merge`，持有不同结果的 NO 可以在结算前赎回 quote token。
  - Myriad：订单簿 API 支持 split/merge。
  - Seer：条件代币。
- 为什么会出现价差：长尾场所的多结果市场里，每个结果是独立订单簿或池子，散户只交易热门结果，冷门结果的报价陈旧 **[推断]**。

**证据与数字**
- 学术上，arXiv 2601.01706 统计了 1123 个 negative-risk 构造（2771 个市场），发现"执行调整后平价"的偏离中位数在 2%–4%（包括较流动的构造），最大偏离持续至少 1 小时。但这是跨场所加场所内的混合统计，不是专门针对长尾场所内部。
- 长尾场所内部的组合价差**没有公开实测**。

**资金与基础设施**：资金 1 千到 1 万美元；需要每个场所的完整组合操作（split/merge/convert）接口；单笔原子性很难保证，需要按"最薄一腿"控制规模。

**竞争**：Polymarket 上这类机会已被大量 bot 收割（本板块不展开）；长尾场所流量小，竞争者也少 **[推断]**。

**风险**
- 腿风险：多腿不能原子成交。
- 规则里的"其他 / fallback"结果。
- 结果作废（void）或 50-50 结算（Limitless 有 50-50 规则）。
- 多结果市场新增结果，会稀释"之和 = 1"的前提。

**补贴**：无，但做这些操作的同时可以挂单拿返佣。

**来源**：Limitless NegRisk 文档；Predict.fun 文档；HL HIP-4 文档；arXiv 2601.01706。

### 2.8 O8：长尾 vs Polymarket / Kalshi 同题跨场所价差（锁定型）（score 46）

**机制**：在场所 A 买 YES、在场所 B 买 NO，总成本 + 双边费用 < 1，就锁定 1 − 成本的收益，持有到结算。

**证据与数字**
- arXiv 2601.01706（数据覆盖到 2025-08）：约 10.2 万个事件里约 6% 有跨平台关系；Polymarket 约 8% 的市场在别处有等价市场，Kalshi 约 2%；Myriad 相对重叠度高，主要是作为下游场所跟随别人的题目；Limitless 和 PredictIt 重叠极少。偏离中位数 2%–4%。一个"每次做最优交易"的朴素策略从 2022 年起 800 天累计 +1218.66%，但只有 15 笔完成交易，容量极小。不收敛的原因：资金锁定、结算语义不同（例如 2024 大选：Polymarket 和 Limitless 按媒体宣布结算，Kalshi 和 Myriad 按就职结算）、监管分割、费用。
- PredictMarketCap（2026-08-30，只看 Polymarket 和 Kalshi）：新鲜报价配对的中位价差 0.78 美分，P90 2.5 美分；385 个 ≥2 美分的持续价差事件，峰值中位 2.9 美分，持续中位 4.5 小时；2026-03 到 07 两家先后开征费用，"最低可行价差翻倍"。
- 示例（非实测）：Predict YES 卖价 0.55，Polymarket NO 卖价 0.42，合计 0.97。Predict taker 费 = 2% × 0.45 = 0.009；Polymarket 按 4% 基准估算 = 0.04 × 0.42 × 0.58 ≈ 0.0097。总成本约 0.9887，毛利约 1.13 美分 / 股。60 天后结算，年化约 0.0113 / 0.9887 × 365 / 60 ≈ 7%。这说明"价差看起来 3 美分，扣完费用年化只有个位数"。

**资金与基础设施**：资金 5 千到 5 万美元（锁仓型，资金周转慢）；跨链资金；人工核对规则。

**竞争**：主流场所之间已经很卷；长尾场所之间深度太薄，大资金进不来，个人反而有相对优势 **[推断]**。

**风险**
- 结算语义不一致（最大风险，可能两边都输）。
- 长尾场所倒闭或停止结算（Hedgehog、Forkast 这类团队休眠或关站），也有跑路风险。
- 提现和桥接延迟。
- 资金占用的机会成本。

**补贴**：在长尾那一腿用挂单代替吃单，可以拿 maker 返佣，把锁定型套利变成 O2 型做市。

**来源**：arXiv 2601.01706；PredictMarketCap。

### 2.9 O9：Opinion 做市（50% maker 返佣 + PTS 积分）（score 42）

**机制**：所有市场自动参加 maker 返佣，比例为 taker 费的 50%；PTS 积分奖励挂单（离市价越近、单越大、挂越久，分越多）、交易和持仓。

**证据与数字**
- 费率：基准 r=4%，fee = V × p(1−p) × r，p=0.5 时 1% → maker 返 0.5% 名义金额；最低手续费 0.25 美元。
- 2026-11-11 DefiLlama：30 天成交 2.17 亿美元，但 30 天费用只有 3.59 万，费用 ÷ 成交≈0.017%，远低于费率表。说明绝大多数成交几乎不付费（折扣或特定市场零费），或者是刷量 **[推断]**。**对做市商意味着返佣池极小。**
- DefiRate 的刷量证据（2026-02）：1 月平均单笔约 2525 美元（Kalshi 175、Polymarket 147）；成交份额 31%，但交易笔数份额不到 3%；Dune 仪表盘写明"没有过滤刷量"。
- OPN 代币 2026-03 上线（有早期用户空投）；之后月成交一直在 4.5 亿美元以下，比 1 月下降超过 90%（CoinStats 2026-10-28）。

**资金与基础设施**：资金 1 千到 1 万美元；Open API（每秒 15 次）+ WS + Python SDK。

**竞争**：刷分大户主导，真实 taker 流量少 **[推断]**。

**风险**
- 积分转代币的比例不透明（"没有固定兑换率"）。
- "Opinion AI"预言机结算和 Polymarket 不同，对冲会有规则风险。
- 2 小时争议窗口：只能有一人争议，需要质押 OPN。
- 地区限制**未核实**。

**补贴**：50% maker 返佣；PTS；VIP；邀请返 5%。

**来源**：docs.opinion.trade 费率、返佣、积分、限速、结算、争议页；DefiRate；CoinStats；DefiLlama。

### 2.10 O10：PancakeSwap Prediction 对赌池截止前注入（score 38）

**机制**
- 奖池对赌：赔率 = 总池 / 本方池 × 0.97。只要某一方的池子占比明显低于"真实获胜概率 × 0.97"，在锁定前最后一刻押那一方就是正期望。
- 押注那一方 S 为正 EV 的条件（忽略自身注额的影响）：S 池 / 总池 < 0.97 × P(S 赢)。当 P=0.5 时，S 池占比要小于 48.5%。
- 自己的注额 b 会稀释赔率：赔率变为 (总池 + b) / (S 池 + b)。所以最优注额有上限，而且同一区块里别人的注也会进来。
- 第二种信息来源：锁定价取锁定交易时 Chainlink 的最新价格，官方 FAQ 说"可能滞后最多 20 秒"。如果中心化交易所价格已经明显偏离 Chainlink 最新报价，下一轮的方向概率就不是 50/50。**这是利用公开信息的延迟优势，不是操纵；但主动影响预言机更新或打包顺序属于越界，已排除。**

**证据与数字**
- 2026-11-11 DefiLlama：30 天成交 1056 万美元，费用正好 3%（31.7 万）。
- 示例（非实测）：总池 10 BNB，UP 3、DOWN 7，假设 P(UP)=0.5，押 0.5 BNB UP → 赔率 10.5 / 3.5 = 3.0 → EV = 0.5 × 3.0 × 0.97 × 0.5 = 0.7275 BNB，相对本金 +45.5%。但这种极端失衡在最后一刻会被其他 bot 抹平。
- GitHub 上有开源 bot（如 kallydev/pancakeswap-prediction-bot：最后几秒跟大池），说明这一策略早就被广泛使用。**没有可信的盈利统计。**

**资金与基础设施**：资金 500 到 5000 美元（池子小）；BSC 低延迟 RPC 或私有节点；交易所行情 WS；精确到区块的提交时机。BSC 当前约 0.75 秒出块 **[声明：未核实]**。

**竞争**：极其拥挤的老策略；最后一个区块的竞争近似拍卖 **[推断]**。

**风险**
- 平局或单边无人押时算庄家赢。
- 预言机或后端故障导致暂停（可退款但要付 gas）。
- 结算价在轮次结束后"翻转"（官方 FAQ 承认）。
- 交易卡在内存池超过 15 个区块会导致暂停。
- 3% 抽水很重。

**补贴**：无（有排行榜，没有返佣）。

**来源**：PancakeSwap 预测页和 FAQ；GitHub kallydev；DefiLlama。

### 2.11 O11：结算 keeper（UMA 提议者 / 争议者、Opinion 争议、Reality.eth 答题）（score 33）

**机制**
- Predict.fun 自 2026-03 起所有新市场走 UMA 乐观预言机。任何人都可以质押 bond 提议结果；无人挑战时，提议者拿回 bond 并获得奖励；错误的提议会被别人争议并没收 bond。
- Opinion 允许质押 OPN 在 2 小时窗口内争议，成功拿回质押加等额奖励，但每个结算只允许一个争议。
- Seer 和 Omen 用 Reality.eth：答题需要质押，被推翻的错误答案的 bond 归正确答题者。

**证据与数字**：奖励金额**未查到**（Predict.fun 文档只说"bond + 奖励"）；Polymarket 上 UMA 提议是成熟的 bot 赛道，据 Chainstack 约 98.5% 的请求无需升级 **[二手]**。

**资金与基础设施**：资金 1 千到 5 千美元，用作 bond；需要结果数据源和自动化监控。

**竞争**：高，提议奖励是"先到先得"。

**风险**：提议错误会被罚没 bond；规则歧义；UMA 投票升级需要 48–72 小时。

**补贴**：提议奖励本身就是补贴。

**来源**：Predict.fun 结算页；Opinion 争议页；Seer 文档；Chainstack。

### 2.12 O12：Limitless 官方 cross-market-mm（Limitless 挂单 + Polymarket FAK 对冲）（score 30）

**机制**：Limitless 官方开源策略。在 Limitless 双边挂 BUY YES / BUY NO，比 Polymarket 订单簿内移一个价位；被成交后立刻在 Polymarket 用 FAK 买入对侧，保持 delta 近似为零。收入来源三块：跨场所价差、maker 返佣、LP 奖励。

**证据与数字**
- 官方写明：当前配置对 Daily、Hourly Crypto、15 分钟 Crypto 市场返还 100% 的合格 taker 费；新场所的 taker 费是 5% × (1−p)，p=0.5 时 2.5%，所以每笔 taker 成交给 maker 的返佣很丰厚。
- LP 奖励单市场每天封顶 5000 美元。
- **但是**：2026-11-11 API 实测，311 个活跃市场中成交最高的只有 178.5 美元；BTC 日线 114.6 美元，`dailyReward=0`，`rebateRate=1`，`takerDelayMs=250`。DefiLlama 30 天成交 58.7 万美元，较前 30 天 −89%。官方自己也承认"约束是成交率而不是费用"。

**资金与基础设施**：资金 1 千美元就够；clone agents-starter → dry-run → live；Base + Polygon 两条链。

**竞争**：竞争少，但流量也几乎为零。

**风险**：没有 taker 就没有收入；Polymarket 那一腿付 taker 费；智能钱包模式会导致签名被拒；平台在美国和 Republic of China（条款原文）不可用。

**补贴**：100% 返佣（短周期加密）+ LP 奖励（当前抽样市场为 0）。

**来源**：docs.limitless.exchange 跨市场做市页、返佣页、LP 奖励页、费率页、迁移页；API 实测；DefiLlama。

### 2.13 O13：Overtime / Thales Speed Markets / Azuro 等 AMM 庄家型的赔率滞后（score 30）

**机制**：这类场所自己报价（AMM 或 LP 池对赌），赔率来自外部数据源或预言机。当主流书（Pinnacle、Betfair）或 CEX 价格已经变动、而 AMM 还没更新时，吃 AMM 的过期报价，再到交易所对冲。

**证据与数字**：Overtime 2026-11-11 30 天成交 973 万美元，费用约 1.9%；Azuro 30 天 14.2 万。**没有公开实测。**

**资金与基础设施**：资金 1 千到 1 万美元；赔率数据源；多链。

**竞争**：AMM 方普遍设有单笔上限、限额和"过期赔率保护" **[推断]**，长期下注赢钱的账户可能被限额。

**风险**：被限额；体育结算争议；内含抽水约 2%。

**补贴**：Overtime 有免费下注（free bets）等活动 **[二手]**。

**来源**：Alchemy dapp 页；DefiLlama。

### 2.14 O14：Omen / Presagio 与 AI agent 流量（score 26）

**机制**：Olas 的 Omenstrat agent 每天数百个在 Omen 的 FPMM 小池里买卖（2026-06-14 日活 362）。它们用大模型预测加付费 Mech 调研，价格信号噪声大。在 FPMM 池里把价格往"Polymarket 同题价或你自己的模型"方向纠正，或者作为 LP 赚手续费。

**证据与数字**
- 每笔交易很小；Gnosis 链预测市场 7 天成交约 2.87 万美元 **[二手]**。
- 一篇 2026 研究（Zhang 等，转引自 arXiv 2605.00420）显示，前沿大模型用真钱交易 57 天，在 Kalshi 平均亏 22.6%、在 Polymarket 亏 1.1%。说明 AI agent 流量整体偏"无信息"，对手方有利 **[推断]**。

**资金与基础设施**：资金 500 到 3000 美元；Gnosis 链，gas 极低；subgraph。

**竞争**：少，但容量极小。

**风险**：Reality.eth 结算慢；市场质量参差；FPMM 做 LP 有无常损失。

**补贴**：Gnosis / Olas 可能有 agent 激励，但那是给 agent 运营者的，**未核实**。

**来源**：Olas 博客；Gnosis PMAT；arXiv 2605.00420。

### 2.15 O15：Seer / Gnosis futarchy 条件代币 split/merge（score 22）

**机制**
- Seer 的 futarchy 结构：YES_GNO / YES_wstETH 一个池，NO_GNO / NO_wstETH 一个池。1 GNO 可以 split 成 YES_GNO + NO_GNO，1 wstETH 同理。
- 如果两个池子的隐含价格和现货 GNO/wstETH 价格之间的关系被破坏（例如两个池子都高于现货），可以 split → 卖出 → merge 赚差价。

**证据与数字**：Seer 30 天成交 10.7 万美元（2026-11-11）。**容量极小，没有实测。**

**资金与基础设施、竞争、风险**：资金很少就够；容量和竞争都小；风险是池子极薄、滑点大、Kleros 仲裁慢。

**补贴**：无。

**来源**：Seer 文档 futarchy 页；DefiLlama。

### 2.16 O16：联合曲线 / 发币台型预测市场（Melee、PNP、42.space、Sport.fun）（score 18）

**机制**：每个结果一条联合曲线，早买便宜。这本质是"早期注入 + 被后来者抬价"，不是套利。唯一类似套利的做法是：当某个结果代币价格隐含的概率显著偏离 Polymarket 同题时反向持有，但曲线的买卖价差和费用通常很大，而且结算前可能不能卖出。

**证据与数字**：几乎没有可信数据；Sport.fun 实际费率约 3.2%。

**资金与基础设施、竞争、风险**：资金很少；风险是成为后来者的退出流动性、创建者自定规则，以及项目方停摆。

**补贴**：创建者分成（Melee 最多 20%），给创建者而非交易者。

**来源**：Melee 文档；MadeOnSol；Bitcoin.com；DefiLlama。

### 2.17 O17：注意力市场 Noise 永续 vs Kaito × Polymarket mindshare 二元（score 12）

**机制**：两者都用 Kaito 的 mindshare 数据，理论上可以用 Noise 永续对冲 Polymarket 的 mindshare 二元合约。

**证据与数字**：Noise beta 单个市场 24h 约 20 万美元 **[二手]**；Kaito 试点市场 130 万美元。指数定义、取样窗口都不一致，**不是同一个标的**。

**风险**：数据源被单一公司控制；Noise 改链；产品存活不确定。

**来源**：The Block；DefiRate；Delphi。

### 2.18 激励对净收益的影响（横向小结）

| 场所 | Maker 费 | Maker 返佣 | 积分或代币 | 2026-11 状态 |
|---|---|---|---|---|
| Predict.fun | 0 | taker 费的 25%–30%（试行"到 10 月下旬"） | PP → PREDICT（第一季 7%） | TGE 前后，积分边际价值下降 |
| Opinion | 0 | 50%（所有市场） | PTS → OPN（已发币） | 实际费用池极小 |
| Limitless | 0 | 短周期加密 100% | LMTS（2025-10 已发币） | 流量崩塌，抽样市场 LP 奖励为 0 |
| XO Market | 奖励市场为 0 | 35% | CP（无代币） | 奖池每天几十美元量级 |
| Myriad | 0 | 100%（上线时） | MYR Points | 流量崩塌 |
| SX Bet V3 | 按账户 | 做市商不分佣，但有"优于共识线"奖池 | — | 增长快 |
| Hyperliquid HIP-4 | 开仓免费 | 无 maker 返佣 **[二手]** | 部署方活动（Outcome 约 1 美分 / 美元） | 收费已开启 |

- 净收益粗算：做市净收益 ≈ 价差收入 + 返佣 + 奖励 − 逆向选择损失 − 对冲腿的 taker 费 − 资金成本 − 桥接和 gas。
- 在 Opinion 这类"费用池极小"的场所，返佣比例再高也是 0 × 50%。
- 在 Limitless 这类"返佣 100% 但没有 taker"的场所，返佣同样是 0。
- 真正值钱的是"返佣比例 × 真实 taker 费用池"。按 2026-11-11 的 DefiLlama 30 天费用看：Predict.fun 807 万 ≫ SX Bet V3 21.6 万 ≈ Hyperliquid 14.9 万 ≫ Opinion 3.6 万 ≫ XO 0.3 万 ≈ Limitless 0.4 万。
- 灰色地带（**不属于套利，已排除**）：
  - 用多账户对敲刷成交来拿"按成交量返利"（如 Outcome 的 1 美分 / 美元）或积分：属于对敲刷量，各平台条款明令禁止（Limitless 负责任交易页把刷量、spoofing、多账户规避都列为违规）。
  - 只为拿积分而挂"不打算成交"的单再快速撤掉：Predict.fun 明确会把这类账户的 PP 清零。
  - 持有 YES+NO 完整组合来刷"持仓积分"（Opinion 有持仓积分）或收益：没有市场风险，但很可能被平台视为刷分；是否计分**未核实**，不建议依赖。

---

## 3. 已失效的机会

| 机会 | 何时失效 | 原因 | 来源 |
|---|---|---|---|
| Hyperliquid HIP-4 零费期间的跨场所费用差 | 2026-08-15 | 开始在平仓 / 结算时收费；部署方还可加收 | DefiLlama 方法论；HL 文档 |
| Limitless 积分期和 LP 奖励期的做市红利 | 2026 年下半年（4 月峰值 16.6 亿美元/月 → 11 月 30 天 58.7 万） | 流量崩塌；抽样市场 LP `dailyReward=0`；新场所 taker 费提高到 5% × (1−p)，进一步劝退 taker **[推断]** | DefiRate；DefiLlama；API 实测 |
| Myriad AMM 做市 / LP | 2026 年下半年（30 天成交较前 30 天 −94%） | 流量消失 | DefiLlama |
| Opinion 积分期做市 | 2026-03 OPN 上线后，月成交一直在 4.5 亿美元以下，比 1 月下降超过 90% | 发币后激励退潮；真实费用池极小 | CoinStats；DefiLlama |
| Probable（BNB）做市 | 2026-03-04 | 被 Predict.fun 收购，流量归零 | KuCoin；DefiLlama |
| PredictStreet | 2026-10 到 11 月（−99.75%） | 流量崩塌 | DefiLlama |
| Drift BET | 2026-04-01 | Drift 被盗约 2.85 亿美元后暂停，DefiLlama 上 Drift 成交为 0 | Decrypt；DefiLlama |
| MetaDAO Bid Wall（按 NAV 卖回销毁） | 只用过一次，已弃用 | 官方弃用 | docs.metadao.fi |
| Manifold sweepcash 真钱市场 | 2025-03-28 | 关闭，回到纯游戏币 | 二手 |
| PancakeSwap Prediction 的 zkSync / Arbitrum 和 AI Prediction（Allora） | 已暂停或归档 | 官方暂停或归档 | PancakeSwap 文档 |
| Polymarket–Kalshi 低价差跨场所套利（参照） | 2026-03 到 07 | 两家先后加费，最低可行价差翻倍（约 3 美分） | PredictMarketCap |
| Trepa / Fireplace / Forkast 上的任何策略 | 2026-08 到 2026-11-09 | 关站 | The Defiant；Cryptobriefing；win.gg |
| Augur v2 | 2024 年左右 | 前端下线、开发停滞；2026 年新版本未见上线 | The Defiant；edgeX |
| Novig、ProphetX 的"微型合约"（对非美国人本来就不可达） | 2026-10-22 | CFTC 致函要求暂停 | Front Office Sports |

---

## 4. 未能核实的内容

1. Opinion、XO、SX Bet、Myriad 的官方受限地区名单；Predict.fun 的名单只有 CoinStats 的二手版本。中国大陆是否可用都没有核实（Limitless 条款写的是 Republic of China）。
2. Predict.fun 的 maker 返佣试行（写的是"到 10 月下旬"）在 2026-11-11 是否仍有效；PREDICT 的确切 TGE 日期和积分兑换比例；RootData 2026-11-04 文章正文（被验证码拦截）。
3. Hyperliquid HIP-4 收费开启后的精确费率表、是否有 maker 返佣；官方 HIP-4 页面仍写"测试期零费"，和 DefiLlama 的"2026-08-15 起收费"冲突。
4. OmenX 的定价来源（自有订单簿还是镜像 Polymarket）、杠杆和清算机制、费率；MagicMarkets、TurboFlow、Closer、world、Pascal、Levr Bet 等新场所的费率和 API。
5. Limitless 流量崩塌的原因：激励停止、刷量退出、还是 DefiLlama 适配器口径问题。不过 API 实测与 DefiLlama 方向一致。
6. Myriad AMM 的具体公式（论文归为 CPMM，官方只说"更线性"）；Myriad 与 Polkamarkets 的技术关系。
7. 长尾场所与 Polymarket 同题价差的实测：全网没有找到公开研究。arXiv 2601.01706 的数据只到 2025-08，没有覆盖 Predict.fun、Opinion、HIP-4。
8. Drift BET 在 2026-04 被盗事件后的状态；Insight Prediction、Futuur、PlotX 的 2026 年状态；Melee 是否正式上线；42.space 的成交量。
9. Betfair Expert Fee 的现行细则；Betfair 和 Smarkets 的 API 收费（二手说法冲突）。
10. MetaDAO Futarchy AMM 的费率：0.25%（分析文档）和 0.5%（Pine）冲突，DefiLlama 推算约 0.51%，更支持 0.5%。
11. Predict.fun 在 DefiLlama 上费用 ÷ 成交约 2%，高于费率表推算值，原因未核实。
12. BSC 当前出块时间。
13. SX Bet 奖池规模、XO 奖池总量、各场所 LP 奖励的历史 APR：没有公开数据。

### 4.x 自我对抗审查记录

- 攻击"激励越高越好"：用 DefiLlama 的 30 天费用池去乘返佣比例，发现 Opinion 50% 和 Limitless 100% 的返佣乘出来都接近 0。已在 2.18 和各条机会里改为"返佣比例 × 真实费用池"的口径。**没撑住、已修。**
- 攻击"Limitless 是长尾里第三大"：二手资料停留在 2026-04 的 16.6 亿美元/月。用 2026-11-11 的 API 实测和 DefiLlama 交叉验证，结论反转为"流量崩塌"。**已修。**
- 攻击"论文说 Myriad 价差最大"：搜索摘要里有这句话，打开原文核对，发现那只是"最大偏离"指标的定义，没有这个结论。**已删。**
- 攻击"跨场所价差 3 美分 = 好机会"：用费率公式加锁仓天数换算，年化只有个位数。已降低 O8 的分数，并指出把它改造成"挂单 + 对冲"的做市才有意义。**撑住。**
- 攻击"HIP-4 零费"：发现 2026-08-15 已开始收费，官方文档滞后。**已修。**
- 攻击"返利活动 = 套利"：Outcome 按成交量返利的结构会诱导对敲。已单列为"不属于套利，已排除"，只承认正常做市成交顺带拿返利。**撑住。**
- 没能攻击到的：各场所的真实逆向选择损失（没有成交级数据）；一旦这些场所关停，资金能否安全取出（只能靠各自的历史记录推断）。

---

## 5. 来源列表

**统计与研究**
- DefiLlama API（2026-11-11 抓取）：https://api.llama.fi/protocols ；https://api.llama.fi/overview/dexs ；https://api.llama.fi/overview/fees ；https://api.llama.fi/overview/open-interest
- PredictMarketCap，Prediction Market Arbitrage, Measured（2026-08-30）：https://predictmarketcap.com/analysis/prediction-market-arbitrage-study
- arXiv 2601.01706，Semantic Non-Fungibility and Violations of the Law of One Price in Prediction Markets：https://arxiv.org/html/2601.01706v1
- arXiv 2605.00420（Foresight Arena，转引 Zhang 等 2026）：https://arxiv.org/html/2605.00420v1

**Limitless**
- 文档索引：https://docs.limitless.exchange/llms.txt
- 费率：https://docs.limitless.exchange/user-guide/fees.md
- Maker 返佣：https://docs.limitless.exchange/user-guide/maker-rebates.md
- LP 奖励：https://docs.limitless.exchange/user-guide/lp-rewards.md
- 跨市场做市：https://docs.limitless.exchange/developers/cross-market-market-making.md
- 负责任交易：https://docs.limitless.exchange/developers/responsible-agents.md
- 服务条款：https://docs.limitless.exchange/user-guide/terms-of-service.md
- 结算：https://docs.limitless.exchange/user-guide/market-resolution.md
- 新场所迁移：https://docs.limitless.exchange/developers/migrate-to-new-trading-venues.md
- API 实测（2026-11-11）：https://api.limitless.exchange/markets/active
- DefiRate（2026-05-05）：https://defirate.com/news/limitless-files-cftc-approval-after-record-1-66b-month/

**Predict.fun**
- 费率与限额：https://docs.predict.fun/the-basics/predict-fees-and-limits
- Maker 返佣：https://docs.predict.fun/knowledge-base/maker-rebates
- 积分：https://docs.predict.fun/the-basics/how-to-earn-points
- 收益：https://docs.predict.fun/the-basics/yields
- 结算：https://docs.predict.fun/knowledge-base/how-resolution-works-on-predict
- 开发者 WebSocket：https://dev.predict.fun/websocket
- 代币相关：https://www.rootdata.com/news/805005 ；https://www.bitrue.com/blog/predict-tokenomics-update ；https://www.rootdata.com/news/807037
- 地区限制（二手）：https://coinstats.app/prediction-markets/apps/predict-fun/

**Opinion**
- 费率：https://docs.opinion.trade/trade-on-opinion.trade/fees.md
- Maker 返佣：https://docs.opinion.trade/incentive-plans/maker-rebates.md
- 积分：https://docs.opinion.trade/incentive-plans/point-system-pts.md
- API 限速：https://docs.opinion.trade/developer-guide/opinion-open-api/rate-limiting.md
- 争议：https://docs.opinion.trade/trade-on-opinion.trade/dispute.md
- 结算：https://docs.opinion.trade/trade-on-opinion.trade/resolution.md
- 刷量质疑：https://defirate.com/news/opinion-hits-8b-in-monthly-prediction-market-volume-but-the-data-raises-questions/
- 现状（二手）：https://coinstats.app/prediction-markets/apps/opinion/
- Binance 研究：https://www.binance.com/research/projects/opinion

**Hyperliquid HIP-4**
- 官方文档：https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-4-outcome-markets
- Galaxy（2026-06-09）：https://www.galaxy.com/insights/research/hyperliquid-hip-4-prediction-markets-polymarket-kalshi-analysis
- Chainstack：https://chainstack.com/hyperliquid-hip4-vs-polymarket-2026/
- crypto.news：https://crypto.news/hyperliquid-hip-4-volume-triples-after-open-rollout/
- Outcome：https://iq.wiki/wiki/outcome
- The Block：https://www.theblock.co/news/ecosystems/2026-05-26-hyperliquid-validator-prediction-markets-402511 ；https://theblock.co/news/defi/2026-07-20-hyperliquid-hip-4-permissionless-deployment-408875
- HL info API `outcomeMeta`（2026-11-11 实测）：https://api.hyperliquid.xyz/info

**XO Market**
- 文档索引：https://docs.xo.market/llms.txt
- 费率：https://docs.xo.market/guides/fees
- Maker 返佣：https://docs.xo.market/product/rewards/maker-rebates
- 流动性奖励：https://docs.xo.market/product/rewards/liquidity-rewards
- 风险与资格：https://docs.xo.market/product/policies/risk-and-eligibility
- Blocmates：https://blocmates.com/articles/xo-market-transforming-predictions-into-conviction-backed-markets
- SBC News：https://sbcnews.co.uk/igaming/2026/05/05/xo-market-raises-6m/

**SX Bet**
- V3 迁移：https://docs.sx.bet/developers/migrate-to-v3
- 费率：https://docs.sx.bet/developers/fees.md
- Maker 奖励：https://docs.sx.bet/user-guides/rewards/maker-rewards.md

**Myriad**
- AMM：https://docs.myriad.markets/trading/amm
- 订单簿：https://docs.myriad.markets/trading/order-book
- Bitcoin.com：https://news.bitcoin.com/prediction-protocol-myriad-surpasses-100m-trading-volume-reports-10x-growth-in-3-months

**PancakeSwap Prediction**
- 产品页：https://docs.pancakeswap.finance/play/prediction.md
- FAQ：https://docs.pancakeswap.finance/play/prediction/prediction-faq.md
- 开源 bot：https://github.com/kallydev/pancakeswap-prediction-bot

**MetaDAO 与 futarchy**
- 交易提案：https://docs.metadao.fi/governance/markets
- TWAP：https://docs.metadao.fi/governance/twaps
- Bid Wall：https://docs.metadao.fi/how-launches-work/bid-wall
- Pine Analytics（2026-01-19）：https://pineanalytics.substack.com/p/the-bull-case-for-meta
- Galaxy（2025-03-17）：https://www.galaxy.com/insights/research/the-state-of-onchain-futarchy

**Seer、Omen、Olas**
- Seer 文档：https://seer-3.gitbook.io/seer-documentation
- Seer futarchy 页：https://seer-3.gitbook.io/seer-documentation/getting-started/navigate-our-site/futarchy-markets
- Olas：https://olas.network/blog/agent-explorer ；https://olas.network/blog/olas-q1-2026-roundup
- Gnosis PMAT：https://github.com/gnosis/prediction-market-agent-tooling

**Drift、Augur、Zeitgeist、Hedgehog**
- Drift：https://decrypt.co/363087/solana-drift-protocol-exploited-285-million ；https://chaoslabs.xyz/posts/drift-s-contagion-loop-from-operational-breach-to-market-drain
- Augur：https://thedefiant.io/news/defi/augur-reveals-augur-lituus-oracle-whitepaper ；https://pro.edgex.exchange/en-US/news/article/augur-rep-migration-deadline-moon-fork
- Zeitgeist：https://predictionmarketindex.pages.dev/platforms/zeitgeist/
- Hedgehog：https://madeonsol.com/tools/hedgehog-markets

**关停**
- Trepa / Fireplace：https://thedefiant.io/news/defi/two-prediction-markets-shut-down-hours-apart-as-kalshi-and-polymarket-take-93-of-volume ；https://cryptobriefing.com/fireplace-shuts-down-september-30-withdrawal-deadline/
- Forkast：https://win.gg/forkast-gg-to-shut-down/
- Sporttrade：https://www.yogonet.com/international/news/2026/05/19/121042-sporttrade-to-exit-us-online-sports-betting-markets-while-awaiting-cftc-decision

**美国受监管交易所**
- Novig / ProphetX：https://defirate.com/news/novig-receives-cftc-approval-as-prophetx-launches-sports-prediction-markets-days-after-designation/ ；https://sbcamericas.com/2026/06/17/novig-prediction-market-cftc-approval/ ；https://frontofficesports.com/?p=253510
- Pluto（PMEX）：https://defirate.com/news/ai-focused-prediction-market-exchange-pmex-files-for-cftc-approval/ ；https://www.ycombinator.com/companies/pluto

**注意力市场**
- Kaito × Polymarket：https://www.theblock.co/post/389210/polymarket-to-let-users-wager-on-brand-popularity-and-public-opinion-in-kaito-ai-tie-up ；https://defirate.com/news/polymarket-kaito-roll-out-attention-markets-for-mindshare-trading-what-it-means/
- Noise：https://www.theblock.co/post/385454/paradigm-leads-7-1-million-seed-round-for-attention-market-noise-ahead-of-base-mainnet-launch ；https://www.kucoin.com/news/flash/noise-launches-beta-version-for-on-chain-hotness-trading ；https://members.delphidigital.io/feed/noise-turning-attention-into-a-market

**联合曲线与体育类**
- Football.fun / Sport.fun：https://dappradar.com/blog/football-fun-scores-2m-fees-in-first-month-on-base ；https://games.gg/news/football-fun-reveals-fun-token/
- Melee：https://melee-1.gitbook.io/melee-docs/faq ；https://variant.fund/articles/investing-melee-markets-permissionless-prediction-markets-uncapped-upside/
- PNP：https://madeonsol.com/compare/drift-bet-vs-pnp-exchange
- 42.space：https://news.bitcoin.com/binance-wallet-integrates-platform-to-enable-onchain-trading-of-real-world-outcomes/ ；https://www.odaily.news/en/post/5210989
- Overtime Speed Markets：https://www.alchemy.com/dapps/speed-markets

**其他新场所**
- Trueo：https://www.theblock.co/news/defi/2026-09-22-trueo-ethereum-migration-415999 ；https://cointelegraph.com/news/decentralized-prediction-market-trueo-to-move-from-base-to-ethereum
- Rain：https://www.theblock.co/press-releases/402612/rain-commits-100-million-in-liquidity-ahead-of-v2-launch-and-world-cup-expansion-becoming-third-largest-prediction-market-globally-by-tvl
- Pascal：https://www.fortune.com/2026/07/16/exclusive-prediction-market-startup-pascal-9-million-heavyweights-kalshi-and-polymarket/
- OmenX：https://www.theblock.co/press-releases/401738/omenx-launches-mainnet-as-the-first-live-leveraged-prediction-market-platform ；https://www.bitrue.com/blog/what-is-omenx-prediction-market-innovation-2026
- TurboFlow：https://theblock.co/post/405706/turboflow-funding-crypto-pantera-capital ；https://cryptobriefing.com/turboflow-chainlink-prediction-markets/
- MagicMarkets（二手）：https://pm.wiki/uk/projects/magicmarkets
- Probable 收购：https://www.kucoin.com/blog/predict-fun-bnb-chain-prediction-market-guide-outlook
- Opinion 代币：https://www.pulse.bot/crypto/blogs/bnb-based-prediction-market-opinion-launches-token-5315722f-264c-499c-8847-f5d47e4f5563/
- Limitless CEO 访谈：https://www.theblock.co/news/markets/2026-06-17-limitless-ceo-no-prediction-market-platform-will-dominate-perpetual-futures-precedent-405086

**主流场所的链上入口**
- Kalshi on Solana：https://www.theblock.co/amp/post/380983/kalshi-tokenizes-thousands-of-its-prediction-markets-using-solana
- Jupiter × Polymarket：https://www.theblock.co/post/387945/jupiter-polymarket-solana

**博彩交易所（二手）**
- https://betfairsquare.pages.dev/compare/betfair-vs-smarkets
- https://oddspapi.io/blog/?p=2857
- Manifold（二手）：https://tech-insider.org/manifold-markets-review/
