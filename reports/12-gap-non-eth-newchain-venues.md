# 非以太坊与新链衍生品场所盘点（Aptos、Solana 新所、TON、Tron、Sui、Monad、Morph 等）

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-12（API 快照 13:40–14:10 UTC，周四，美股盘前）。一句话结论：这一批 2026 年新起的场所大多是"Hyperliquid 式订单簿 + 赛季积分"的翻版，真正给现金的激励已经很少（Phoenix Flight Club 已在 8-23 结束，SunX 负费活动在 2026-01 后没有再出现，StandX 已在 10-15 宣布关停），对 1 千到 5 万美元的个人 bot，最有实测依据的机会是三类：①新所股票/RWA 永续的盘口价差远宽于 trade.xyz（Phoenix 个股价差 7.5–62 bp，trade.xyz 同标的冲击价差 0.6–8 bp），可以在新所挂单、到 HL 对冲；②新所小币资金费严重偏离（Phoenix 的 MON 7 天均值 −69% 年化、HL 同期 +10.7%），容量只有几万到几十万美元；③几家零费/返佣场所（Bullet 零交易费、BULK maker 0 费加返佣、Decibel 0.5 bp 现金返佣）降低了做市与对冲的成本门槛。积分类收益普遍不透明、反刷量规则在收紧，只能当附加项。

---

## 0. 口径说明（先读）

- **API 快照**：本文的实测数字来自各场所公开、免登录的只读接口，用 curl 直接请求，没有登录、没有注册、没有带任何个人信息：
  - Phoenix：`https://perp-api.phoenix.trade`（`/v1/view/exchange/markets`、`/v1/funding/overview`、`/v1/view/orderbook/{symbol}`、`/v1/market/{symbol}/mark-price`），2026-11-12 13:41–13:46 UTC。
  - BULK：`https://mainnet-api1.bulk.trade/api/v1/exchangeInfo`、`/stats`，13:40 与 13:50 UTC 两次。
  - TxFlow：`POST https://rpc.txflow.com/info`（`perpMeta`、`marketTicker`），约 14:05 UTC，只取了 16 个市场（逐个请求较慢，另一次批量请求被服务端 403 拒绝，未再尝试）。
  - Storm Trade：`https://api.storm.tg/api/markets`，13:55 UTC。
  - 对照组：Hyperliquid `POST https://api.hyperliquid.xyz/info`（主站与 `dex:"xyz"`）、Binance `fapi/v1/premiumIndex`、`fapi/v1/fundingInfo`、`fapi/v1/fundingRate`，每次都在场所快照前重新抓取。
- **价格偏离的噪声**：各场所与 HL/Binance 的快照之间有 10 秒到 2 分钟的时间差，当天 BTC 在下跌，所以 **±10 bp 以内的偏离基本是快照时差造成的噪声**，不能当成可交易价差。只有偏离持续出现、或同时伴随资金费方向相反时才有意义。
- **资金费单位**：本文统一写成"每小时百分比"（%/h），年化 = 每小时 × 8760。0.00125%/h ≈ 10.95% 年化，这是 Binance 式公式里"利率项"的底线，很多新所在溢价落在夹逼区间内时就停在这个值。
- **Phoenix 资金费字段的坑**：Phoenix `/v1/funding/overview` 返回的 `fundingRate` 字段带了一个与 tickSize 相关的缩放：字段值 = 真实每小时百分比 × tickSize ÷ 10。tickSize = 10 的市场（AAPL、HYPE、LIT、NVDA 等）字段正确；tickSize = 100 的市场（BTC、SOL、ETH、TLT）放大 100 倍；tickSize = 1 的 MON 缩小 100 倍。本文一律用 `fundingAmountPerUnit ÷ markPrice` 算真实每小时费率。另外，每单位资金费金额是取整后实付的（MON 价格 0.0168 美元，每单位金额以 0.000001 为步长，所以 MON 每小时费率只能取 0、−0.006%、−0.012% 这样的离散值）。写 bot 时要注意这两点 **[实测发现]**。
- **DefiLlama**：`api.llama.fi/overview/open-interest`、`/overview/fees`、`/protocols`、`/protocol/{slug}`、`/hacks`，2026-11-12 拉取。成交量接口需付费，所以多数场所只有 OI、TVL、30 天费用。
- 标 **[二手]** 的来自媒体、聚合站或推广页，没在一手来源核对；标 **[推断]** 的是我的推理；标 **[训练数据]** 的是调研 agent 已有、这次没核实的内容。
- **地区限制**：只有少数场所的限制名单是一手读到的（Decibel 活动页、SunX 第三方转述、Lighter 的 Robinhood 版二手报道），其余写"未查到"。

---

## 1. 场所与产品清单

### 1.1 Aptos

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Decibel** | 永续 + 现货 CLOB（59 个永续市场，含美股、韩股 SAMSUNG/SKHYNIX、SPY/QQQ、金银铜油气、SPCX） | Aptos（Aptos Labs 团队，文档仓库 aptos-labs/etna） | 活跃，2026-02-26 主网 | DefiLlama：OI 297 万（7 天 +7.9%）、TVL 2928 万（大头是 DLP 金库）、30 天费用 50.3 万美元、累计成交 90.6 亿（2026-11-12） | 30 天加权成交 7 档（现货按 4 倍计入）：Tier 0 taker 0.045% / maker 0.015%；Tier 3（≥2500 万）maker 0.004%；Tier 4（≥1 亿）起 maker 0；Tier 6（≥10 亿）taker 0.024%；免出入金费、免 gas | 链上订单簿；资金费 = 溢价 + clamp(利率 − 溢价, ±0.15%/天)，利率 0.03%/天，UI 每小时一次；协议金库 DLP 按预言机价 + 动态价差做市，同时是后备清算方；清算分两段：先发 IOC 追保单（目标恢复到 105% MM，滑点上限从 0.5% 起、每轮无成交再加 0.5%、轮间冷却 1 秒），权益 < 2/3 MM 时整户转给后备金库；ADL 兜底 | REST + WS + TS SDK + CLI + MCP；**所有 GET 都要 Geomi 的 Node API Key**（匿名请求 401），本次因此没有快照；支持 bulk orders（做市用）与 builder codes | 活动页写明"不对美国、加拿大安大略省及其他受限地区开放"；完整名单未读 | docs.decibel.trade（fees、funding-rates、liquidations、dlp-vault、campaigns/live、amps）；DefiLlama |
| Merkle Trade | 预言机定价永续 | Aptos | **已死**：DefiLlama TVL 0 | 0 | — | — | — | — | DefiLlama protocols |
| Thetis Perps、Mirage、AGDEX、TsunamiX | 永续 | Aptos | 基本已死，TVL 0–1.6 万 | — | — | — | — | — | DefiLlama protocols |

### 1.2 Solana 与 Solana 系新网络

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Phoenix Perp**（Ellipsis Labs） | 永续 CLOB，109 个市场：加密 55、美股/ETF 47、商品 4、外汇 3（USDJPY、GBPUSD、EURUSD），另有 ANTHROPIC 预 IPO | Solana | 活跃，2026-03 上线 | API 求和 OI 1605 万美元（2026-11-12 13:41 UTC）；DefiLlama OI 1635 万（7 天 −29.3%）、TVL 2271 万、30 天费用 24.0 万 | 基础 taker 0.035% / maker 0.005%；外汇为 1/10（taker 0.0035% / maker 0.0005%）；推荐码可打折；经 Flight（builder）下单另加 builder 费 | FIFO 订单簿 + **Spline 流动性**（做市方发布中价和最多 10 段曲线，引擎实时展开成盘口）；标记价 = 中位数（平滑基差后的预言机价，盘口买一/卖一/最新成交中位数，外部大所永续加权中位价）；资金费 F(8h) = m × [P + clamp(I − P, ±R)]，每小时结算 1/8，加密 I = 0.01%、R = 0.05%、m = 1；股票/商品 m = 0.5、R = 0.03%；外汇 I = 0；ANTHROPIC m = 0.125；每小时上限约 0.21%–0.25%；股票/商品休市时用"冲击定价"（按 1000 美元冲击价 + 1 小时 EMA 移动内部价，限制在最后外部价 ±1/最大杠杆内）；清算：市价清算 → 后备账户接管 → ADL | 公共 REST `perp-api.phoenix.trade` + WS；Rise SDK（TS、Rust）；链上程序可 CPI | 未查到地区名单 | docs.phoenix.trade（fees、funding-rate、mark-price、liquidations、spline-liquidity、impact-pricing、index-price、tailwind-rewards、flight-club）；API 实测；DefiLlama |
| **BULK** | 永续 CLOB，34 个市场（22 个在交易）：加密 + NVDA、TSLA、MU、SNDK、MSTR、CRCL、SKHYNIX、SOXL、US500、SPACEX、PAXG | 自有 BULK 网络（"在 Solana 验证者旁运行的执行层"），资金在 Solana | 活跃，2026-06 主网 | API：24h 成交 4316 万美元、OI 1346 万（2026-11-12 13:40 UTC）；DefiLlama OI 1428 万、TVL 747 万、30 天费用 46.9 万 | "增长模式"：所有市场 maker 0 bp；加密 taker 按 14 天成交 3.5 bp → 2.2 bp；TradFi 统一 taker 1.5 bp；**maker 返佣按该市场 14 天 maker 成交占比**：加密 ≥0.5% 返 0.2 bp、≥2.5% 返 1.0 bp、≥5% 返 1.5 bp；TradFi ≥5% 返 0.5 bp；无单独清算费；验证者分 12.5% 手续费 | CLOB；**taker 25 ms 减速带**（只有 ALO 单立即生效，上线后 90–120 天的临时措施）；确定性洗牌排序；预言机 = Pyth 推送；标记价 = 中位数（预言机 − 150 秒 EMA 溢价、去噪深度加权中价、30 秒 EMA），盘口陈旧时向预言机偏移；资金费每小时，溢价用扫固定名义额的深度加权价算；清算按组合优化逐步减仓，不是一次性市价全平 | 公共 REST `mainnet-api1.bulk.trade/api/v1` + WS；签名用 bulk-keychain（Node/Python/Rust）；可跑 follower 节点降低读延迟；**节点主要在欧洲**，官方建议与欧洲集群同机房 | 未查到 | docs.bulk.trade（fees、funding、Price-Indices、Liquidations、hf-market-making、taker-speed-bump、aura）；API 实测；DefiLlama |
| **Bullet**（原 Zeta Markets 团队） | 永续 + 现货 + 借贷，含 TradFi 永续 | Bullet（ZK rollup / Solana 网络扩展），结算在 Solana | 主网"门控"运行中（文档提到"已开放给门控主网用户的 Genesis Cup"） | DefiLlama OI 400 万（7 天 −3.2%）；30 天成交 5242 万（搜索摘要，日期不明，**[二手]**） | **maker 与 taker 都是 0%**；改收"OI 费"：资金费付方付 105%、收方收 95%（即资金费的 5%） | 订单簿；预言机 = Pyth Lazer（毫秒级）；积分计划"即将上线"，每周 100 万分 | REST/WS API；Delegate 账户可给 bot 用 | 未查到；主网门控 | docs.bullet.xyz（fees、points、oracle、campaigns）；DefiLlama；Blockworks |
| **N1 Exchange**（收购了 01 Exchange） | 永续 CLOB + RFQ；有 TCGX（集换式卡牌指数）"发现市场" | N1（自有 L1，入金在 Solana） | 活跃 | DefiLlama OI 81 万（7 天 −12.9%）、TVL 138 万 | 只按 maker 成交定档：T1 maker 0.01% / taker 0.035%，T3（>2500 万或占 2.5%）maker 0、taker 0.025%，T5 taker 0.02%；可申请"费率档位匹配"；提现 1 USDC | CLOB 与 RFQ 两种执行模式；TCGX 指数 = 160 张卡（万智牌、宝可梦、海贼王、Lorcana）的数据商报价加权；清算"由清算人从普通账户提交"，但**没有额外清算费**，接管价是对被清算方最不利的指数价边界 | `api-mainnet.n1.xyz`（REST/WS、OpenAPI、protobuf）；TS SDK；MCP | 未查到 | docs.n1.xyz（fees、points、tcg-index-oracle、liquidations、networks）；n1.xyz/blog/n1-01 |
| GUM Perps（Jupnet） | 全链交易账户里的永续 | Jupnet | 活跃但小 | DefiLlama OI 108 万 | 永续 maker 0.005% / taker 0.035%；现货 0.25%（Robinhood Chain 上 0.30%） | 未细查 | Trading API | 未查到 | docs.gum.ag/fees |
| Jupiter Perps、GMX Solana、Velocity（原 Drift）、FlashTrade、Adrena、Parcl、Bumpin、TurboFlow、Lavarage、TRUE DEX、Olive、Cardboard Trade | 池子型或老牌 | Solana | 已在 `04`、`05` 覆盖；FlashTrade 2026-07-21 被攻击 9.8 万（DefiLlama hacks），Adrena 标记已死 | TurboFlow TVL 667 万、Bumpin 400 万 | — | — | — | — | DefiLlama；`04`、`05` |

### 1.3 Sui

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Aftermath Perps | 永续 CLOB | Sui | 活跃但很小；**2026-04-29 被攻击约 114 万美元**（DefiLlama 记为提现逻辑缺陷；媒体称与可设负值的 builder code 费有关） | DefiLlama OI 107 万（7 天 +15%） | 未查到正式费率表；有与 DeepBook 共享的"反毒性流"费，毒性费归 maker **[二手]** | CLOB | 未细查 | 未查到 | DefiLlama hacks；startupfortune（2026-07-27）；Blockworks Research |
| DipCoin Perps | 永续 | Sui | 活跃 | DefiLlama OI 57 万、TVL 185 万、30 天费用 1.99 万（11-12）；30 天成交 9618 万（11-06，**[二手]**） | 未查到；推荐返 25% | 预言机 = Pyth；有策略金库 | 有 Perp API（2026-03 升级） | 未查到 | DefiLlama；DipCoin 社区公告 |
| Bluefin Pro | 永续 CLOB | Sui | 萎缩 | OI 66 万、TVL 124 万、30 天费用 1.25 万 | 已在 `04` | — | API | 未查到 | DefiLlama；`04` |
| DeepBook Margin | 现货杠杆（不是永续） | Sui | 活跃，有 DeepBook 积分 | 未查到 | — | 链上可组合保证金 | 合约 | — | blog.sui.io |
| Sudo Perps、ZO Perps、WaterX、Astros Perp、Typus Perp、Parchment | 小永续 | Sui | Sudo TVL 69 万、ZO 30 天费用 685 美元；**Typus Perp 2025-10-15 因预言机配置错误被攻击 344 万** | — | — | Sudo、Typus 用 Pyth | — | — | DefiLlama |

### 1.4 TON

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Storm Trade** | 预言机定价永续（vAMM 记账 + 金库对手方），321 个市场：加密 221、股票 67、外汇 14、商品 8；结算币有 USDT、TON、NOT、tgUSD、jUSDT | TON（钱包里叫 GRAM） | 活跃；V3 推出"Quick Wallet"智能账户与免签名挂单 | API 求和 OI 约 107 万美元（混合计价，11-12 13:55 UTC），且多数市场只有多头；DefiLlama OI 54 万、TVL 389 万、30 天费用 4.6 万 | 开平仓各收：USDT 对 0.06%–0.12%，TON/NOT 对 0.12%–0.2%，外汇 0.06%，黄金 0.08%；另有执行费（BTC/USDT 市场配置 0.02%）；开仓约 0.25 TON 网络费、退回约 0.17 | 指数价 = Stork + Pyth 聚合；V2.5 起"市场价 = 指数价"，成交按 CEX 聚合深度报价：BTC/ETH 0 点差，RWA 固定 0.015%；资金费每小时，按多空失衡的函数算；清算为全仓位清算，清算费率 0.75%（BTC/USDT 配置）；市场配置 `maxOracleDelay` = 600 秒 | 公共 REST `api.storm.tg/api`；JS/Go SDK；V3 下单 `api.storm.tg/v3-node-0`；builder 费 | 未查到 | docs.storm.tg（fees、price_feeds、liquidation、storm_v3、api）；API 实测；DefiLlama |
| Tradoor | NDMM（非确定性做市）永续 | TON | 萎缩，正转向多链；DefiLlama 另有"Tradoor Perps Aggregator"与"Tradoor Outcome"两个界面产品（tradoor0.xyz） | Tradoor TON TVL 14 万；聚合器 30 天费用 329 美元 | 未查到 | 预言机 = Pyth | 未查到 | 未查到 | DefiLlama；iq.wiki；cryptonewsnavigator |
| TON Hedge、Ton4You、Coffin.Meme、Syde、Electra | 期权或小永续 | TON | 基本已死（TVL 0–2.5 万，Syde 标记已死） | — | — | — | — | — | DefiLlama |

### 1.5 Tron

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **SunX**（原 SunPerp，HTX/TRON/SUN 背景） | 永续订单簿，约 286–303 个市场，含股票、ETF、金银油、外汇、港 A 股概念（CXMT、ZHIPU） | Tron（另可从 Ethereum、BSC、Arbitrum、Solana 入金） | 活跃 | DefiLlama OI 779 万（7 天 +25%）；arb.sh 快照：24h 成交 4.89 亿、OI 770 万，**成交/OI = 63 倍，被标为"疑似刷量"**；BTC ±0.5% 深度 360 万（**[二手]**，2026-11-12） | 文档：开平仓 maker 0.02% / taker 0.04%（"仅作示例，实际按等级"）；**taker 有约 100 ms 减速带**，maker 与撤单无延迟 | 订单簿；资金费 4h/8h；USDT 全仓 | 公共 API `api.sunx.io/sapi/v1/public/...`（PerpsAtlas 引用） | 无需注册（连钱包）；PerpsAtlas 转述的限制地区：**中国大陆、台湾、香港、美国、新加坡**及受制裁者 | sunx.gitbook.io（trading-fees、activity 系列）；arb.sh；PerpsAtlas；news.bitcoin.com |
| AlphaX | 永续 | BSC、Ethereum、Arbitrum、Tron | 小 | TVL 336 万 | — | — | — | — | DefiLlama |

### 1.6 Monad

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Perpl** | 永续 CLOB | Monad | 活跃 | DefiLlama OI 64 万（7 天 −40.6%）、TVL 295 万、7 天费用 4.16 万、30 天费用 17.6 万 | 14 天成交 7 档：Tier 1 maker 0.45 bp / taker 3.45 bp；Tier 4（≥1 亿）maker 0；Tier 5（≥2.5 亿）maker −0.01 bp；VIP 2（≥10 亿）maker −0.5 bp；返佣链下计算、约两周一付 | 现货指数 = Chainlink Data Streams，**只在偏离 >0.1% 或接近最大有效期前 10 秒才写链**；标记价链下算、紧贴指数；清算由协议引擎在订单簿上平仓，剩余保证金 80% 退用户、10% 保险基金、10% 协议；BTC MM 4%、最大 15 倍 | REST + WS + Python/TS SDK；builder codes | 未查到 | docs.perpl.xyz（fees、points、mpoints、price-indices、liquidation）；DefiLlama |
| LeverUp | "无 LP"永续，最高 1001 倍 | Monad | 活跃 | DefiLlama TVL 199 万、30 天费用 2.43 万 | 1–100 倍：开平仓各 0.03%；500/750/1001 倍：**亏损平仓 0 费**，盈利平仓收 min(盈利 × 85%, 名义额 × 0.07%) | 预言机 = Pyth；亏损达保证金 85%（部分 80%）即清算 | 合约 | 未查到 | docs.leverup.xyz（fees/overview、zero-fee-perpetuals、liquidation） |
| Monday Trade Perps、Drake Exchange、OBSDN、Pingu、Narwhal | 小永续 | Monad | Monday 30 天费用 0；Drake 30 天费用 4455 美元；OBSDN、Pingu 已死 | Monday TVL 58 万、Drake 18 万 | — | Monday 用 Stork；Drake 用 Pyth + Chainlink、CLOB + AMM 混合 | — | — | DefiLlama |

### 1.7 Morph、RISE、TxFlow、GateLayer 等"自建交易链"

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **PopDEX** | 永续 CLOB，含加密、RWA、指数、股票 | Morph（DefiLlama 记 Morph Tachyon；新闻稿称"高性能 L1、约 100 ms 出块"） | 2026-10-19 公测（取消邀请码） | DefiLlama OI 9093 万（7 天 −2.8%）、30 天费用 118 万；Popdex Bridge TVL 7741 万；官方称闭测累计成交 45 亿、LP 池约 7000 万 | 未查到费率表 | CLOB + LP 池；**MegaPop**：交易产生彩票号，每周用比特币区块哈希开奖，奖池 = 40% 净手续费 + 官方首期 15 万 USDT（累计 30 万张票后再加 10 万），公测前 6 周 2 倍进度 | 未查到公开 API 文档 | 未查到 | The Block 赞助稿（2026-10-19）；DefiLlama；CoinLaunch |
| **TxFlow** | 永续 + 预测市场（Outcome），HL 式 API（`/info`、`/exchange`、EIP-712） | 自有 TxFlow L1（chain id 869） | 活跃，250 个市场（242 个在交易，含大量美股、韩股、预 IPO：OPENAI、ANTHROPIC、ZHIPU、MINIMAX） | API：BTC 一个市场 OI 3084 万、24h 成交 7041 万（11-12 约 14:05 UTC）；DefiLlama OI 3945 万（7 天 −7.3%）、30 天费用 158 万；Bridge TVL 4689 万 | 14 天成交 7 档：VIP 0 maker 0.015% / taker 0.045%；VIP 4（≥5 亿）maker 0；推荐打 95 折 | 预言机 = **治理交易上链**（授权喂价者，属于中心化喂价）；资金费每小时，BTC 上下限 ±0.03%/h、多数山寨 ±0.2%/h | 公共 `POST rpc.txflow.com/info`（部分类型如 `metaAndAssetCtxs` 不开放，要逐个市场查 `marketTicker`）；可跑全节点 | 未查到 | docs.txflow.com（fees、points、oracle、api）；API 实测；DefiLlama |
| **RISEx** | 永续 CLOB | RISE Chain | 活跃；**2026-08-03 被攻击 67.3 万美元**（DefiLlama：访问控制不当） | DefiLlama OI 3859 万（7 天 −12.9%）、TVL 2152 万；30 天成交约 27.9 亿（**[二手]**） | 未查到费率表 | 预言机 = Stork | 未细查 | 未查到 | docs.risechain.com（points）；DefiLlama hacks |
| Gate Perp | 永续，469 个交易对、BTC/ETH 最高 125 倍 | GateLayer（OP Stack L2，GT 作 gas） | 活跃，2025-09-29 上线 | DefiLlama OI 689 万（7 天 +17.5%）；无 TVL 数据 | 未查到 | 未细查 | 未查到 | 未查到 | Gate 公告；The Block 新闻稿 |
| SoDEX（SoSoValue） | 永续订单簿 | ValueChain | 活跃 | DefiLlama OI 1.526 亿；30 天费用 25.2 万，但近 7 天费用只有 3859 美元、24h 为 0 | 未查到 | — | — | 未查到 | DefiLlama |
| Katana Perps | 永续 | Katana | 活跃，2026-07 上线 | OI 49 万、TVL 260 万、30 天费用 33.6 万（费用/OI 比异常高） | 未查到 | — | — | 未查到 | DefiLlama |
| Sai | 永续 | Nibiru | 小 | OI 12 万、30 天费用 4.3 万 | 未查到 | — | — | 未查到 | DefiLlama |
| **StandX** | 永续，DUSD 收益型保证金 | BNB、Solana | **已宣布关停**（2026-10-15，见第 3 节） | DefiLlama OI 65 万（7 天 −65%）；TVL 从 2026-01 峰值约 1.07 亿降到 10 月底约 1280 万 | — | — | — | — | KuCoin 转 Odaily（2026-10-15）；DefiLlama |

### 1.8 链下或多 EVM 链的"高 OI 低 TVL"场所

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Vest Markets** | 永续，数百个美股、指数（CME 期货定价）、加密、商品、外汇市场，最高 100 倍 | 链下撮合，存款合约在 zkSync、Base、OP、Ethereum、Polygon、Arbitrum、BSC | 活跃 | DefiLlama OI 8393 万（7 天 −7%）、**TVL 17.9 万**、30 天费用 3.26 万 | **maker 永远 0**；taker：指数与商品 0.25 bp、外汇 0.15 bp、其他 1 bp；API 同价 | 资金费每小时：加密年利率 10.95%、归一化 24h；CME 期货利率 0、归一化 48h/120h；其他 5%、120h；**单只股票周五 20:00 至周日 20:00 ET 锁定，周末持仓不能调整或平仓**；"Vest Capital"是自营交易公司模式：付一次性费用拿评估账户或即时实盘账户（500–25,000 美元），利润分成 80–95%，**资助账户不能用 API** | API（主账户） | 未查到 | docs.vestmarkets.com（about、markets、funding-mechanism、vest-capital）；DefiLlama |
| Hibachi | 永续（含 6 个外汇对），主打隐私 + zk | Arbitrum、Base | 活跃 | DefiLlama OI 137 万 | **maker 永远 0**；taker 0.045% → 0.020%（14 天成交） | 预言机 = Stork + Pyth；有 FLP 等金库 | API | 未查到 | docs.hibachi.xyz（fees、points、hibachi-open） |
| JetBit | 预言机定价、单一 USDT 池对手方，最高 2000 倍 | BSC | 新，2026-09 上线 | OI 84 万、30 天费用 3.2 万 | 未查到 | 无订单簿、无做市商 | 合约 | 未查到 | DefiLlama |
| Hypernova | 链上自营交易公司（建在 HL 上） | Arbitrum / HL | 活跃 | OI 599 万、30 天费用 129 万 | — | 与 Vest Capital 类似的资助账户模式 **[推断]** | — | — | DefiLlama |
| Uxuy Perps V2 | AI 交易界面，加密 + 股票 + 商品 | 链下 | 活跃 | OI 218 万、30 天费用 48.9 万 | — | — | — | — | DefiLlama |

### 1.9 Robinhood Chain

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Lighter Robinhood Perps | 加密永续（Robinhood Wallet 内置的永续入口） | Robinhood Chain（2026-07-01 主网） | 活跃 | DefiLlama OI 1.919 亿、TVL 1.133 亿、30 天费用 226 万 | 上线后 3 个月零手续费（**[二手]**，即约到 2026-10-01，之后费率未查到）；通过 Robinhood Wallet 交易积分 2 倍；Lighter 拿出价值 1100 万美元的 LIT 给 Robinhood 社区 | Lighter 订单簿；USDG 保证金 | Bitquery 有链上数据 API | **不对美国、英国、加拿大、瑞士、阿联酋、新加坡等开放**（**[二手]**） | The Block（2026-07-01）；Bankless；DefiLlama |
| Arcus（dYdX 团队 + Robinhood Crypto） | 股票代币现货（0 费）+ 永续（加密、股票、商品、指数，最高 50 倍）+ pTokens（把托管永续账户代币化成 ERC-20） | Robinhood Chain | 活跃，永续按批次放开；**DefiLlama hacks 记录 2026-11-10 "Arcus Perps" 被攻击 223 万美元（提现逻辑缺陷），本次没搜到任何媒体报道，未核实** | DefiLlama OI 9936 万（7 天 −11.8%）、TVL 6189 万、30 天费用 189 万 | 永续分档 maker/taker，maker 返佣按周期付（**[二手]**）；积分每周三 250,000 分，计划至迟 2027 上半年结束 | — | — | 不对美国、加拿大、英国开放（**[二手]**） | DefiLlama；Cointelegraph；coincodecap |
| Meridian Perps、EL Perps、VS Trade、PerpsFunds、Mog、HedgeHood、Kyte | 小永续或期权 | Robinhood Chain | Meridian OI 43 万、TVL 217 万；其余 TVL 接近 0 | — | — | Meridian 同时做预测市场 | — | — | DefiLlama |

### 1.10 比特币系与其他非 EVM 链

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| LN Markets | 比特币永续期货（闪电网络出入金）+ BTC/合成美元兑换 | Lightning / 链上 BTC / Liquid L-USDT | 活跃（文档在线） | 未查到 | 未查到 | 中心化撮合 **[训练数据]** | 有 API Key 功能；官方 Python 客户端 2026-04-03 被归档 | 未查到 | docs.lnmarkets.com；GitHub ln-markets/api-python |
| AnyHedge（General Protocols） | BCH 对冲/杠杆合约（BCH Bull 前端，最高 5 倍） | Bitcoin Cash | 活跃但小 | DefiLlama TVL 185 万 | 未查到 | 合约创建时双方全额注资，到期或触发时按 Oracles.Cash 价格结算，无对手方违约风险 | JS 库 `@generalprotocols/anyhedge` | 未查到 | anyhedge.com；DefiLlama |
| Hermetica USDh / hBTC | 比特币上的合成美元（基差收益） | Stacks | 活跃 | USDh TVL 303 万、hBTC 339 万 | — | 收益来自做空 BTC 永续的资金费 **[训练数据]** | 合约 | 未查到 | DefiLlama |
| Strike Finance Perpetuals | 永续 + 期权 + 远期 | Cardano（+ Ethereum） | 活跃 | DefiLlama OI 123 万、TVL 356 万、30 天费用 6.9 万；V2 于 2026-03-20 上线，到 06-15 累计成交约 11.3 亿、收入约 116 万；LP 金库约 98.5 万（Cardano 治理提案页，**[二手]**） | 未查到；DefiLlama 称 100% 手续费给 STRIKE 持有人 | LP 金库对手方 | 合约 | 未查到 | DefiLlama；cardanocube 治理页 |
| Velar Perps | 永续 | Stacks、BOB、Mezo | **2026-02-19 在 Mezo 被攻击 40.1 万（可预测的预言机更新）**，TVL 1.4 万 | — | — | — | — | — | DefiLlama hacks |
| Injective Perps、Levana、Mars Perps、Sei 系（Filament、Citrex、Tea-REX） | Cosmos/Sei 系 | 各自 | Injective OI 131 万；Mars Perps 2025-12-14 被"资金费操纵"损失 96 万后停；Sei 系多已死 | — | — | — | — | — | DefiLlama；`08` |
| Normal（Stellar）、Somnex（Somnia）、Artura（Botanix）、Ruscet（Fuel） | 新链小永续 | 各自 | TVL 接近 0 或已死 | — | — | — | — | — | DefiLlama |

---

## 2. 套利与类做市机会

### 2.1 新所股票/RWA 永续挂单做市，到 trade.xyz 对冲（"宽价差场所做市 + 窄价差场所对冲"）

- **机制**：同一只美股在 Phoenix、BULK、TxFlow、Decibel、Bullet、SunX、Storm 上都有永续，但这些新所的做市商少，盘口远宽于 Hyperliquid 上的 trade.xyz。bot 在新所买一卖一内侧双边挂单（maker），一侧成交后立刻到 trade.xyz 用 taker 对冲，赚两边价差减费用；持仓期间两边资金费基本互相抵消。
- **证据与数字**（2026-11-12 13:45 UTC 前后，美股盘前）：
  - Phoenix 盘口买一卖一价差：NVDA 7.5 bp、TSLA 8.3 bp、AAPL 8.4 bp、AMD 8.9 bp、SNDK 13.0 bp、MU 12.9 bp、META 14.1 bp、GOOGL 16.4 bp、SKHY 20.6 bp、AMZN 24.1 bp、TSM 26.5 bp、ORCL 32.3 bp、COIN 39.8 bp、ARM 62.1 bp；指数和 ETF 较窄（QQQ 1.5 bp、SPY 4.8 bp、SPCX 0.7 bp）。
  - 同时刻 trade.xyz 冲击价差（impactPxs）：NVDA 0.6 bp、TSLA 2.0、META 1.5、GOOGL 1.6、MU 1.4、SNDK 2.0、AMZN 2.5、SKHX 1.3、COIN 4.9、ORCL 5.2、TSM 7.1、ARM 8.1 bp。
  - Phoenix ±0.5% 内深度：大票 25 万到 100 万美元，但 ARM 只有 1.18 万、COIN 15.5 万。
  - 中价对比（trade.xyz 为基准）：GOOGL −0.3 bp、META +1.4、AMD −0.4、MU +0.5、SKHY 0.0、TSM −15.2、ARM −11.2 bp。多数在快照噪声内，说明价格本身对齐，**机会在价差（点差）而不在价格偏离**。
  - BULK 的股票永续：MU 24h 成交 202 万、SNDK 195 万、CRCL 214 万、MSTR 269 万、NVDA 290 万美元，OI 都在 8 万到 52 万之间。
- **费用**：Phoenix maker 0.005%（0.5 bp），BULK maker 0（且可拿 TradFi 返佣 0.5 bp，需该市场 14 天 maker 成交占 5% 以上），Bullet 0 交易费，Decibel maker 1.5 bp（Tier 0），TxFlow maker 1.5 bp。trade.xyz 增长模式 Tier 0 taker 约 0.009%（0.9 bp）（见 `05`）。粗算：在 Phoenix 以 TSM 价差 26.5 bp 的内侧（例如距中价 8 bp）挂单，成交后到 trade.xyz 吃 3.5 bp 半价差 + 0.9 bp 费用，单笔毛利约 8 − 0.5 − 3.5 − 0.9 ≈ 3 bp **[推断]**；被逆向选择时会更低。
- **资金与基础设施**：每个标的几千美元保证金即可起步，两边各一份；需要 Phoenix 的 REST/WS（或 Spline 曲线报价，减少每档单独挂单的交易数），trade.xyz 的 HL API；美股开盘时段要盯 Phoenix 外部预言机，休市时段（周五 20:00 ET 至周日 20:00 ET）改用内部冲击定价。东京到 Solana 主网 RPC 与 HL API 的延迟本次没测。
- **竞争**：Phoenix 有官方或合作做市商在铺 Spline 曲线（盘口出现很多每档 0.15 BTC 的整齐挂单，像曲线展开的结果 **[推断]**）；大票价差窄说明已有人做，冷门票（TSM、ORCL、COIN、ARM、SKHY、AMZN）价差宽，竞争较少。
- **风险**：①腿风险：新所成交后 trade.xyz 价格先动；②两边标记价构造不同（Phoenix 用三项中位数，trade.xyz 有发现区间和 ±50 bp 单次更新限制），极端行情下一边先被清算；③休市时两边内部定价规则不同（见 2.5）；④Phoenix 股票永续 m = 0.5、R = 0.03% 的资金费参数与 trade.xyz 不同，长期持仓会有小额资金费差；⑤Solana 拥堵导致撤单失败。
- **补贴**：BULK TradFi maker 返佣 0.5 bp（≥5% 份额）；Decibel maker 返佣 0.5 bp（需批量单、maker 占比 ≥80%，每月封顶 2.5 万美元）；Phoenix 目前没有做市补贴，只有 Tailwind（对付资金费一方返 10%–15%）。
- **来源**：Phoenix API 实测；HL API 实测（`dex:"xyz"` impactPxs）；docs.phoenix.trade/fees、spline-liquidity；docs.bulk.trade/fees；docs.decibel.trade/rewards/campaigns/live。

### 2.2 新所小币资金费严重偏离：在新所收资金费，到 HL/Binance 反向对冲

- **机制**：新所上的小币和新币（MON、LIT 等）用户结构单一，空头集中、借不到对手，资金费会长期偏到一边；而 HL、Binance 的同币资金费接近底线。在资金费为负的新所做多（收资金费），在 HL 做空同等名义（HL 资金费为正时空头也收），两边都收钱。
- **证据与数字**（7 天均值，2026-11-05 14:00 至 11-12 13:00 UTC，Phoenix 用 `fundingAmountPerUnit ÷ markPrice` 计算）：
  - **MON**：Phoenix −0.00792%/h（**−69.4% 年化**，空头付多头）；HL +0.00122%/h（+10.7%）；Binance +0.00036%/h（+3.1%）。Phoenix 做多 + HL 做空的组合理论年化约 80%。同时 Phoenix MON 中价比 HL 低 48.4 bp、比 Binance 低 35.5 bp（快照），说明折价和负资金费同时存在。Phoenix MON OI 只有 9.16 万美元，±0.5% 深度 15.5 万。
  - **LIT**：Phoenix −0.00335%/h（−29.3% 年化）；HL −0.00028%/h（−2.4%）；Binance +0.00079%/h（+6.9%）。Phoenix LIT OI 9.8 万。
  - BULK 快照：MON −0.00151%/h、LIT −0.00206%/h、SOL −0.00082%/h，同时 HL 是 +0.00125%/h。BULK LIT OI 53.5 万、MON 22.7 万。
  - XPL、MORPHO 在 Phoenix 的 7 天均值也为负（−0.009%/h、−0.0038%/h），但 HL 的对应值本次没取。
  - 正方向的例子：Phoenix BNB 7 天均值 0.00152%/h，最高到 0.498%/h（单小时），HL 0.00098%/h；TLT 最高 0.72%/h、最低 −0.26%/h，波动很大。
- **资金与基础设施**：容量按"OI 的 10%–20% 不至于把资金费打回去"粗估，MON 每边几千到 1–2 万美元，LIT 1–5 万 **[推断]**；两边各放保证金，低杠杆（3–5 倍）；需要每小时拉资金费历史、自动调仓。
- **竞争**：很小，因为容量小、新所对接成本高；但同一群资金费套利 bot 一旦接入就会迅速把偏离吃掉。
- **风险**：①资金费符号随时翻转（Phoenix MON 过去 168 个小时里，每单位实付金额 101 次为 −0.000001、57 次为 −0.000002、2 次为 −0.000003、8 次为 0，没有一次为正，但只有一周样本）；②新币本身波动大，两边标记价构造不同，低杠杆也可能单边被清算；③Phoenix 对 MON、LIT、XPL、MORPHO 的最大杠杆只有 5–10 倍，OI 上限小；④提现要走 Solana，HL 要走 Arbitrum 桥，再平衡慢。
- **补贴**：Phoenix Tailwind 只返"付出的资金费"的 10%–15%，收资金费的一方拿不到；但对冲腿如果在 Phoenix 付资金费，可以拿回一部分（例如 BTC、ETH、SOL、HYPE 等 17 个合格市场）。
- **来源**：Phoenix `/v1/funding/overview` 实测；HL `fundingHistory`；Binance `fundingRate`；BULK `/stats` 实测；docs.phoenix.trade/tailwind-rewards。

### 2.3 新所"资金费停在底线"的主流币：在新所做空，到 HL/Binance 做多

- **机制**：Phoenix、BULK、TxFlow、Decibel、Bullet 都用 Binance 式公式（溢价 + clamp(利率 − 溢价)），利率项 0.01%/8h。溢价不大时资金费就停在 0.00125%/h（10.95% 年化），多头付空头；HL 的利率项相同，但 HL 主流币常有负溢价，实际资金费更低。所以在新所做空、在 HL 做多，能收两者之差。
- **证据与数字**（7 天均值，年化）：
  - Phoenix 减 HL：BTC +0.9%、ETH +3.9%、**SOL +9.6%**、ZEC 0、HYPE +1.8%、NEAR +2.8%、BNB +4.7%。
  - Phoenix 减 Binance：BTC +3.3%、ETH +6.3%、SOL +5.8%、BNB +8.2%。
  - Phoenix BTC 7 天资金费最大 0.1262、最小 0.1238（字段值，即真实 0.00124%–0.00126%/h），几乎是常数。
  - BULK 快照：除 SOL、LIT、MON、NVDA（0.0126%/h）外，所有市场都是 0.00125%/h。
  - TxFlow 快照：BTC、SOL、HYPE、BNB 都是 0.00125%/h，ETH 0.00015%/h；同时 HL BTC −0.00064%/h、SOL −0.00081%/h。
- **资金与基础设施**：两边 maker 下单时往返成本约 Phoenix 0.5 bp × 2 + HL 1.5 bp × 2 = 4 bp，SOL 9.6% 年化 ≈ 每天 2.6 bp，约 1.5 天回本 **[推断]**；用 taker 则往返约 16 bp，要 6 天以上。Phoenix SOL OI 351 万、±0.5% 深度 385 万，容量足够 5 万美元。
- **竞争**：中等；这是标准的跨所资金费套利，Hummingbot 等现成框架只要加连接器就能做。
- **风险**：收益只有个位数年化，HL 资金费一旦转正（HL 7 天 BTC 均值 +10.1%、ZEC +10.9%）收益就归零；新所的对手方与合约风险（Aftermath、RISEx 今年都被攻击过）可能一次吃掉多年收益。
- **补贴**：无直接补贴；在 Decibel、TxFlow、RISEx 等有积分的场所做这条腿可以顺带累积积分（见 2.8）。
- **来源**：同 2.2；BULK `/stats`；TxFlow `marketTicker` 实测；docs.decibel.trade/funding-rates；docs.bulk.trade/funding。

### 2.4 Storm Trade（TON）的长期正资金费：在 Storm 做空收费，到 CEX/HL 做多对冲

- **机制**：Storm 是"预言机价 + 金库对手方"，用户以多头为主（快照里很多市场空头 OI 为 0），资金费按多空失衡的函数计算，几乎所有市场都为正。在 Storm 做空、在 HL 或 Binance 做多，收 Storm 的资金费。
- **证据与数字**（2026-11-12 13:55 UTC 快照，市场配置字段 ÷ 1e9）：
  - BTC/USDT：多头 OI 16.9 万、空头 10.9 万，资金费 +0.0021%/h（约 18% 年化）；同期 HL BTC −0.00064%/h、Binance +0.00096%/h。
  - TON/USDT +0.0031%/h、HYPE/USDT +0.0032%/h、XAU/USDT +0.0053%/h（约 46% 年化，空头 OI 只有 279 美元）、UKOIL +0.0052%/h、XLM +0.0053%/h。
  - 只是一次快照，没有历史序列，**持续性未核实**。
- **资金与基础设施**：Storm 开平仓各 0.10%（BTC/USDT 配置）+ 执行费 0.02% + 每次约 0.08 TON 净网络费；往返约 0.24%。按 BTC 18% + HL 侧 −0.00064%/h 的空头也收钱算，合计约 0.0027%/h，约 90 小时（不到 4 天）回本 **[推断]**。单市场容量估计 1–5 万美元（再大就会把失衡拉平、资金费下降）**[推断]**。需要 TON 钱包、Storm JS/Go SDK、V3 交易密钥。
- **竞争**：很小；TON 生态对接成本高，DefiLlama 记 Storm 30 天手续费只有 4.6 万。
- **风险**：①资金费函数（`fundingSettings` 里的高低分段参数）在空头进入后会快速下降；②Storm 成交价 = 指数价 + 固定或动态点差，`maxOracleDelay` 配置为 600 秒，预言机延迟时可能被拒单或按旧价成交；③全仓位清算，清算费 0.75%；④USDT 在 TON 上的出入金与桥接；⑤金库是对手方，极端情况下有偿付风险。
- **补贴**：有推荐、Learn & Earn、NFT 持有人等计划，没有对做空方的补贴。
- **来源**：api.storm.tg/api/markets 实测；docs.storm.tg（fees、price_feeds、liquidation）；DefiLlama。

### 2.5 美股休市时段各场所内部定价不一致：周末价差与周日开盘回归

- **机制**：美股永续在周末没有外部价格，各场所各自用内部规则移动价格，结果在周末可能分化，周日 20:00 ET 外部报价恢复时一起回归。在价格偏高的场所做空、偏低的场所做多，等回归。
- **各场所规则**（一手文档）：
  - Phoenix：股票外部定价 24/5（周日 20:00 ET 至周五 20:00 ET）；休市时用"冲击定价"：每次按买卖 **1000 美元**的平均成交价算冲击，目标价 = 上一价 + 冲击，内部价以 1 小时 EMA 向目标移动，限制在最后外部价 ±1/最大杠杆内（20 倍为 ±5%）；标记价第三项在休市时用 9000 个 slot 的 EMA。
  - trade.xyz：休市时用从最后外部价开始、时间常数 30 分钟的内部 EMA，另有发现区间（见 `05`）。
  - Vest：单只股票周五 20:00 至周日 20:00 ET **锁定，持仓不能调整或平仓**，所以 Vest 不能当这条套利的一条腿。
  - SunX 有专门的"股票交易时间与假日安排"风险公告，规则未细读。
- **证据**：本次没有在周末抓快照，**没有实测价差数字**。Phoenix 冲击名义额只有 1000 美元，意味着少量挂单就能影响内部价，周末偏离可能比 trade.xyz 更大 **[推断]**。
- **资金与基础设施**：两边各几千美元；周五收盘前和周日开盘后各一个调仓窗口；要读 Phoenix `/v1/market/{symbol}/next-market-calendar-transition` 判断时段。
- **竞争**：未知。
- **风险**：周末出现真实新闻（财报、监管）时，两边都按内部规则跳动，回归前就可能触发清算；Phoenix 价格被限制在 ±5% 内，周一外部价跳空超过 5% 时会一次性跳到新价。注意：**通过挂单故意推动 Phoenix 内部价来获利属于操纵预言机，已排除**；这里只讨论被动利用两个场所规则差异的价差回归。
- **补贴**：无。
- **来源**：docs.phoenix.trade/real-world-assets（impact-pricing、mark-price-and-bounds、index-price）；docs.vestmarkets.com/trading/markets；`05` 的 trade.xyz 规则。

### 2.6 零费/返佣场所的做市返佣与份额返佣

- **机制**：几个新所给 maker 0 费甚至负费，并按"占全市场 maker 成交份额"发返佣。在冷门市场，个人很容易达到份额门槛，再用 HL 对冲库存，赚价差 + 返佣。
- **各场所条款**（一手文档）：
  - **BULK**：所有市场 maker 0 bp；加密市场按"该市场 14 天 maker 成交份额"返 0.2 / 1.0 / 1.5 bp（门槛 0.5% / 2.5% / 5%）；TradFi ≥5% 返 0.5 bp；返佣从各市场的返佣池付，单笔实得返佣不超过"池余额 + 该笔 taker 费"；同一主账户下子账户之间的自成交不计入。另有"BULK Alpha 计划"（每 30 天拿 taker 费收入的 7.5% 按 OI 份额 40%、价差与深度 30%、在线时间 20%、成交 10% 评分），**尚未上线**。taker 有 25 ms 减速带，对 maker 有利，但只维持上线后 90–120 天。
  - **Decibel**：maker 返佣 0.5 bp（现金，不是积分），条件是该周期 maker 占比 ≥80% 且只计"批量单"成交，现货 maker 成交按 2 倍计；每月总额封顶 2.5 万美元，超额按比例分；Tier 0 maker 费 1.5 bp，所以低档位净成本仍是 1.0 bp，要到 Tier 4（30 天加权成交 ≥1 亿）maker 费才降到 0。
  - **Perpl**：Tier 5（14 天 ≥2.5 亿）maker −0.01 bp，VIP 2（≥10 亿）−0.5 bp，个人达不到。
  - **Bullet**：maker 与 taker 都是 0，只收资金费的 5%；做市成本最低，但主网门控。
  - **Vest、Hibachi**：maker 永远 0，无返佣。
  - **N1**：只按 maker 成交定档，T3（>2500 万或占 2.5%）maker 0。
- **证据与数字**：BULK 冷门股票市场 24h 成交在 46 万（SOXL）到 290 万（NVDA）之间，14 天 maker 成交 5% 的门槛估计只要几十万到一两百万美元的 maker 成交 **[推断]**；BULK 30 天总费用 46.9 万美元，返佣池规模未公开。
- **资金与基础设施**：每个市场几千美元；BULK 节点在欧洲，东京到欧洲往返约 200 ms 以上 **[训练数据，未实测]**，官方建议同机房；要能用 ALO 单和批量撤单。
- **竞争**：BULK 官方说"无私有通道、无 VIP 延迟档"，但专业做市商会占据大市场份额；冷门市场竞争小。
- **风险**：返佣池耗尽时返佣打折；份额门槛按 14 天滚动，被别人挤下门槛就没有返佣；减速带取消后逆向选择变强。
- **补贴**：如上；BULK 的 Challenger Series（每周拿 12.5% 净收入发给交易者）明确**排除做市商**。
- **来源**：docs.bulk.trade（fees、hf-market-making、taker-speed-bump、aura）；docs.decibel.trade/rewards/campaigns/live；docs.perpl.xyz/exchange/fees；docs.bullet.xyz/exchange/trading/fees；docs.vestmarkets.com/trading/markets；docs.n1.xyz/trading/orders/fees。

### 2.7 现金激励的跨场所对冲交易（只计不同场所之间的真实对手盘）

- **机制**：用两个不同场所做方向相反的仓位（delta 中性），在发现金奖励的场所正常成交，奖励减去两边成本后为正就做。注意：**同一场所内自己和自己成交（对敲）属于刷量，已排除**；这里只讨论在两个场所分别与第三方成交、承担真实成交成本的对冲。
- **在跑的现金或准现金计划**：
  - **Perpl mPoints**：100 万美元 MON 奖池（6 个档位全部解锁），每周 5 万 mPoints，1 mPoint = 1 美元，自 2026-07-08 起、延长到 19 周（推算约在 2026-11-18 前后结束 **[推断]**），结束后一周内发 MON。对比 Perpl 7 天费用 4.16 万美元，奖励约为手续费的 1.2 倍；计分只看"有机交易"，刷量会被降低倍数。
  - **Decibel Builder Rebate**：每半月 2.5 万美元，按新用户成交 25 分、归因成交 50 分、活跃交易者 25 分分配，上限为"该 builder 带来的 Decibel 净手续费的 4 倍"和奖池的 75%；面向做前端或 bot 服务的开发者，不是个人交易者。
  - **PopDEX MegaPop**：彩票型奖池（40% 净手续费 + 官方注入 15 万），期望值按"奖池 ÷ 全部手续费"约 40%+ 返还 **[推断]**，但奖金分布极度偏斜。
  - **Phoenix Tailwind**：对付出的资金费返 10%（总敞口 ≥100 万美元为 15%），只适用于 17 个合格市场，不封顶。
  - **SunX SOLAR POINTS**：每 100 美元成交 8 SLP，1000 SLP = 1 美元，即 0.08 bp；每天个人上限 800 SLP（0.8 美元），全站每月 1000 美元，对 bot 没有意义。
- **历史参照**：Phoenix Flight Club 首日（2026-07-28）成交 6710 万美元，是之前 7 天日均的 16.6 倍，当天奖池 1.5 万美元，即约 2.2 bp/成交额（奖励按成交、持仓、推荐三项分，实际比例更低）；而 Phoenix maker 费 0.5 bp、taker 3.5 bp，所以只有 maker 腿有机会为正 **[推断]**。
- **资金与基础设施**：每边 5000–2 万美元；两个场所的 API；按奖池剩余周数和竞争者规模每周重算回报。
- **竞争**：激烈；激励一开就有大量刷单账户涌入，Phoenix 首日签名账户从 440 涨到 2058。
- **风险**：①反女巫和反刷量规则不透明，可能事后取消资格；②积分或代币的价值在发放时才知道；③两腿的交易成本和资金费可能大于奖励。
- **补贴**：即上述计划本身。
- **来源**：docs.perpl.xyz/exchange/mpoints；docs.decibel.trade/rewards/campaigns/live；The Block 赞助稿（PopDEX）；docs.phoenix.trade/tailwind-rewards、flight-club；solanacompass.com（Flight Club 首日数据）；sunx.gitbook.io（SOLAR POINTS）。

### 2.8 积分赛季的对冲参与（价值不确定）

- **机制**：同 2.7，但奖励是没有公开兑换率的积分，最终价值取决于代币发行。
- **在跑的赛季**（一手文档）：
  - Decibel Amps Season 1（主网起）：按交易活跃度、杠杆（中等杠杆分最高）、持仓时长（快进快出降权）、冷门市场加成、连续交易、DLP 存款分配；公式不公开，有设备与网络图反女巫。
  - TxFlow Season 1（2026-10-12 至不晚于 2027 Q1）：每周 125 万交易者积分，按成交、OI、持续性、手续费、TVL、推荐综合评分。
  - RISEx Season 1 Ignite（2026-07-20 至不晚于 2027 Q2）：每周 20 万分；**计分项里包含"总成本：手续费、滑点和负的成交后收益"**，也就是亏钱的流量更受奖励，盈利的 bot 反而拿得少。
  - N1 Season 1：共 19.87 亿分（26 周 × 7500 万 + 两周追溯），规则"仍在定稿"。
  - Hibachi：每周 100 万分；2026-10-05 当周 BTCUSD 或 EURUSD 周成交 10 万 / 50 万 / 100 万美元可拿 1.05 / 1.25 / 1.5 倍乘数。
  - Arcus：每周 25 万分，至迟 2027 上半年结束 **[二手]**。
  - BULK：AURA 积分 + Challenger Series 周联赛（2026-10-10 起 8 周，常规赛 12-05 结束，然后季后赛）；每周 100 万 AURA。
  - Bullet：每周 100 万分，"即将上线"。
  - Perpl Points Season 1（2026-06-10 起）：每周 5 万分（与 mPoints 分开）。
- **证据**：没有任何一家公布积分兑换率；Hibachi Open（2026-10-07 至 18）全站合格成交 4.357 亿美元，只达到 3 亿档，现金奖池 6000 美元，平均 0.14 bp/成交额，说明这类竞赛的现金部分几乎可以忽略。
- **资金与基础设施**：同 2.3（把 2.3 的资金费腿放在有积分的场所）。
- **竞争**：极其激烈。
- **风险**：StandX 是反例：TVL 峰值 2 亿美元、23.7 万用户，最终取消代币、改为一次性 DUSD 空投（见第 3 节）。
- **补贴**：积分本身。
- **来源**：docs.decibel.trade/rewards/amps；docs.txflow.com/points/how-points-work；docs.risechain.com/docs/risex/rewards/points；docs.n1.xyz/trading/points；docs.hibachi.xyz（hibachi-points、hibachi-open）；docs.bulk.trade/bulk-exchange/aura；docs.bullet.xyz/exchange/programs/points；docs.perpl.xyz/exchange/points。

### 2.9 接清算单（被动挂单承接追保 IOC）

- **机制**：这批场所的清算基本都由协议自己执行，没有对外开放、带奖励的 keeper 角色；但多数是"先把清算单打到订单簿上"，所以在清算密集价位附近挂单的人能以折价接到。
- **各场所规则**：
  - Decibel：追保单是 IOC，目标把账户恢复到 105% MM，滑点上限从 0.5% 开始、每轮没成交再放宽 0.5%、轮间冷却 1 秒；接不住时整户转给后备金库（DLP）。所以在标记价外 0.3%–0.5% 处挂单可以接到第一轮 **[推断]**。
  - Phoenix：先市价清算（可部分、受单市场清算量上限约束，例如 SKHY 的 `maxLiquidationSizeBaseLots` 是 OI 上限的 10%），不够再转后备账户，最后 ADL。
  - BULK：先撤该账户全部挂单，再按"每美元执行成本能释放多少保证金"逐步减仓 5%–25%，在订单簿上成交。
  - Perpl：协议引擎在订单簿上平仓，剩余保证金 80% 退用户。
  - N1：清算由"清算人从普通账户提交"，但没有额外清算费；整户接管价是对被清算方最不利的指数价边界，差额归后备账户。外部清算人能否得到收益未查到。
  - TxFlow：风险引擎在每个区块尾部处理清算和资金费。
  - Storm：全仓位清算，清算费率 0.75%，归属未查到。
- **证据**：没有查到任何一家的清算成交统计。
- **资金与基础设施**：几千美元挂单 + 对冲腿；需要从公开账户状态（Decibel、BULK、N1 都有不签名可查的账户接口）估算清算价分布。
- **竞争**：协议金库（DLP、后备账户）本身就在接，个人只能抢第一轮。
- **风险**：接到的是逆势单，行情继续单边时损失大于折价。
- **补贴**：无。
- **来源**：docs.decibel.trade/for-traders/liquidations；docs.phoenix.trade/phoenix/margin-and-risk/liquidations；docs.bulk.trade/bulk-exchange/Liquidations；docs.perpl.xyz/exchange/liquidation；docs.n1.xyz/trading/margining/liquidations；Phoenix markets API。

### 2.10 协议金库（被动"当庄"）

- **机制**：把 USDC 存进场所的协议做市/后备清算金库，拿做市收益和清算收益。不是 bot 策略，但是这些场所里对小资金最直接的"做市"参与方式。
- **各场所条款**：Decibel DLP（锁定 72 小时，0 费，2026-06-03 取消按积分档位的存款上限，份额可按 90% 作保证金；存款计入 Amps）；Storm SLP（USDT 金库对手方，第三方称年化 8%–25%，**[二手]**）；Hibachi FLP；TxFlow 协议金库；Perpl PLP（"即将计入积分"）；Strike Finance LP 金库（约 98.5 万）。
- **证据**：各金库的历史收益本次都没查到一手数据。
- **风险**：金库是交易者的对手方，单边大行情时亏损；新所合约风险。
- **来源**：docs.decibel.trade/for-traders/dlp-vault；docs.storm.tg/storm-token/liquidity；docs.hibachi.xyz/vaults；docs.txflow.com/trade/vaults。

### 2.11 新所主流币与 HL/Binance 之间的直接价差套利（基本不成立）

- **机制**：同一币种在两个场所的价格差超过两边 taker 费时吃两边。
- **证据**：BTC、ETH 在 Phoenix、BULK、TxFlow 与 HL、Binance 之间的偏离都在 ±12 bp 内，且大部分是快照时差；Phoenix BTC 盘口价差 0.1 bp、ETH 0.5 bp、±0.5% 深度 470 万和 325 万。BULK 第二次快照（时差约 2 分钟）中 HYPE +27 bp、ZEC +31 bp 的偏离，第一次快照里是 −14 bp 和 −33 bp，方向相反，说明是噪声。
- **成本**：两边 taker 往返约 3.5 + 4.5 = 8 bp 以上（单程）；BULK 有 25 ms、SunX 有 100 ms taker 减速带，对吃单方不利。
- **结论**：主流币纯价差套利不值得做；只有小币（如 MON 在 Phoenix 折价 48 bp 且资金费同向）才值得结合 2.2 一起做。
- **来源**：各 API 实测；docs.bulk.trade/architecture/taker-speed-bump；sunx.gitbook.io/sunx/trade/trading-fees。

### 2.12 冷门标的做市：N1 的 TCGX 卡牌指数、AnyHedge 的 BCH 对冲合约

- **N1 TCGX**：永续标的是 160 张卡牌的数据商报价指数（不是成交价），没有可对冲的第二条腿，只能纯做市、靠价差和资金费吃饭；指数更新依赖数据商刷新频率，"新发布的指数可能包含很久没变的卡价"。
- **AnyHedge**：BCH Bull 前端的多头需要有人做"对冲方"（拿稳定美元价值的一方），合约双方全额注资，到期按 Oracles.Cash 价格结算；对冲方可以在 CEX 做空 BCH 永续再对冲回去，赚合约里的溢价 **[推断]**。规模只有 185 万 TVL。
- **风险**：TCGX 无对冲、指数口径不透明；AnyHedge 的报价与对冲方定价机制本次未读到。
- **来源**：docs.n1.xyz/trading/markets/discovery-markets/tcg-index-oracle；anyhedge.com；DefiLlama。

### 2.13 不属于套利，已排除

- **故意被清算领 Decibel 清算返还**：Decibel 对被清算账户返 50% 保证金（每户每周期最多 500 美元，2026-11 起全站每月封顶 2.5 万）。用对冲仓位故意在 Decibel 爆仓来领返还，是对活动规则的刻意套取，平台有反女巫与"惩罚破坏交易体验的行为"条款，**不列为机会**。
- **Decibel "First Trade on Us"**：每个钱包一次的 2 分钟 BTC 赠送仓位（盈利归你、亏损平台承担），按 BTC 年化波动 50% 估，2 分钟标准差约 0.031%，1100 美元仓位的期望收益约 0.13 美元，且要锁定存款 1–7 天；多钱包批量领取属于女巫行为，**已排除**。
- **利用合约漏洞**：Aftermath Perps（2026-04-29，约 114 万，负 builder 费/提现逻辑）、RISEx（2026-08-03，67.3 万，访问控制）、Typus Perp（2025-10-15，344 万，预言机配置错误）、Velar Perps（2026-02-19，40.1 万，可预测的预言机更新）、Arcus Perps（DefiLlama 记 2026-11-10，223 万，未核实），**不属于套利，已排除**。
- **资金费操纵**：Mars Perps（Neutron，2025-12-14，96 万）被 DefiLlama 归类为"市场操纵 / 资金费套利"，实质是操纵，**不属于套利，已排除**。
- **在 Phoenix 休市时段用小额挂单推动内部冲击定价**：属于操纵预言机，**已排除**。
- **同场所对敲刷积分或刷 SunX 负费**：对敲刷量，**已排除**。

---

## 3. 已失效的机会

| 机会 | 失效时间 | 原因 | 来源 |
|---|---|---|---|
| Phoenix Flight Club（28 天 42 万 USDC、每天 1.5 万） | 2026-08-23 结束 | 活动到期；之后 Phoenix OI 7 天 −29%（DefiLlama 11-12） | docs.phoenix.trade/incentive-programs/flight-club；solanacompass.com |
| SunX "Trade to Earn" 负费（maker 返 110%、taker 返 107%，每人每小时上限 500 USDT，奖池 135 万 USDT） | 第一期 2025-11-21 至 12-06；第三期 2026-01-06 至 01-13（奖池 31.5 万，每人每小时 400 美元） | 活动到期，2026 年 2 月后没搜到新的负费活动；现在只有 SOLAR POINTS（0.08 bp）和各类小比赛 | news.bitcoin.com；techbullion；KuCoin 快讯；sunx.gitbook.io |
| SunX "Sail Together" 爆仓补贴 | 2025-12-31 截止 | 到期 | sunx.gitbook.io |
| StandX（DUSD 积分、做市商在线时间计划） | 2026-10-15 宣布关停 | 取消代币发行，改为一次性 DUSD 空投，领取期 2026-11-01 至 12-31；TVL 从峰值约 2 亿降到 1280 万（本文另一处写峰值约 1.07 亿，两处不一致，存疑） | KuCoin 转 Odaily；DefiLlama |
| Decibel Season 0（预存款） | 2026-02-24 结束 | 主网上线后转 Season 1 | cryptoreferral 评测（**[二手]**）；docs.decibel.trade/rewards/amps |
| Decibel DLP 按积分档位的存款上限 | 2026-06-03 取消 | 现在任何人可无上限存 | docs.decibel.trade/for-traders/dlp-vault |
| Lighter Robinhood 版零手续费 | 约 2026-10-01（上线后 3 个月，**[推断]**） | 推广期结束；当前费率未查到 | Bankless；The Block |
| DipCoin Season 1 Horizon | 2026-02-04 至 03-20 | 到期 | Decrypt 新闻稿 |
| Hibachi Open | 2026-10-18 结束 | 到期；总成交 4.357 亿只拿到 6000 美元现金池 | docs.hibachi.xyz/hibachi-rewards/hibachi-open |
| Perpl mPoints | 约 2026-11-18 前后（**[推断]**：07-08 起 19 周） | 即将到期 | docs.perpl.xyz/exchange/mpoints |
| BULK 的 Genesis 零 maker 费窗口 | 第三方称 2026-06 至 07，或到 10-05（冲突） | 已被"增长模式"取代（maker 仍为 0） | builtonbulk 等推广页（**[二手]**）；docs.bulk.trade/fees |
| BULK taker 减速带（对 maker 的保护） | 上线后 90–120 天内取消（约 2026-09 至 10，**[推断]**；文档仍写着） | 官方说是临时措施，之后改为"保护型订单" | docs.bulk.trade/architecture/taker-speed-bump |
| Merkle Trade、Thetis、Mirage、AGDEX、TsunamiX（Aptos） | 2025–2026 | TVL 归零 | DefiLlama |
| Zeta Markets → Bullet；01（Solana 老版）→ 被 N1 收购 | 2025–2026 | 品牌合并 | DefiLlama；n1.xyz/blog/n1-01 |
| Sei 系永续（Filament、Citrex、Tea-REX）、Kava 系（Kinetix、KPerp、KMex）、Spin（Near） | 2024–2026 | 已死 | DefiLlama |

---

## 4. 未能核实的内容

1. **Decibel 实时数据**：所有 GET 接口都要 Geomi 的 Node API Key（匿名 401），本次没有注册，所以 Decibel 的资金费、标记价、盘口、OI 都没快照；Decibel 的预言机来源在文档里没找到。
2. **SunX、Vest、PopDEX、RISEx、Hibachi、Aftermath、DipCoin、Gate Perp、GUM、Arcus、Lighter Robinhood 版、Bullet、N1** 的 API 快照都没做，资金费差和标记价偏离只有 Phoenix、BULK、TxFlow、Storm 四家有实测。
3. **资金费历史**：只有 Phoenix 有 7 天序列（对照 HL、Binance）；BULK、TxFlow、Storm 只有单次快照。Storm 资金费长期为正的说法基于一次快照。
4. **Phoenix 经 Imperial 聚合器的成交是否计入 Flight Club**：只有一篇 Solana Compass 摘要提到，官方条款页没有这条；活动已结束。
5. **Vest 的 OI 8393 万对 TVL 17.9 万**：Vest 有"资助账户 / 评估账户"的自营交易公司模式，30 天手续费只有 3.26 万美元，OI 很可能包含评估阶段的模拟账户或公司自有资金账户，而 TVL 只统计链上存款合约 **[推断]**。没有证据判定是刷量，也没有证据排除。
6. **SunX 成交/OI = 63 倍**：arb.sh 标为"疑似刷量"，DefiLlama 没有 SunX 成交与费用数据，无法交叉核对。
7. **其他 OI 与 TVL 不匹配**：PopDEX OI 9093 万对 Bridge TVL 7741 万、TxFlow 3945 万对 4689 万、RISEx 3859 万对 2152 万，比例正常；Gate Perp、Hibachi、SoDEX、N1 的 DefiLlama TVL 为 0 或缺失，无法判断。SoDEX 30 天费用 25.2 万但近 7 天只有 3859 美元，近期可能已停摆。Katana Perps 30 天费用 33.6 万对 OI 49 万，费用/OI 异常高。
8. **Arcus Perps 2026-11-10 被攻击 223 万美元**：只在 DefiLlama hacks 接口里看到，没搜到报道，未核实。
9. **地区限制**：Phoenix、BULK、Bullet、N1、Perpl、TxFlow、PopDEX、RISEx、Storm、Vest、Hibachi 的限制名单都没读到原文；SunX 名单（含中国大陆、港台、美国、新加坡）来自 PerpsAtlas 转述；Decibel 只读到活动页的"美国、安大略省"。
10. **东京延迟**：没有实测东京到各场所的延迟；只知道 BULK 节点主要在欧洲（官方文档），HL API 服务器在东京的说法没有在本次核实（09 号报告 1.5 节有相关测量）。
11. **Storm 资金费的方向与分配**：多空资金费字段相同、多空 OI 不等，差额是否由金库承担是推断。
12. **BULK 返佣池余额、各市场 maker 份额分布**：无公开数据。
13. **Perpl mPoints 的确切结束日**：文档只写"延长 3 周、共 19 周"，结束日是推算。
14. **LN Markets、AnyHedge、Hermetica 的当前费率**：未查到。
15. **X 和 Discord 里的公告**（很多活动只在那里发布）：本次没有登录，未覆盖。

---

## 5. 来源列表

**官方文档（一手）**
- Decibel：https://docs.decibel.trade/llms.txt ；fees https://docs.decibel.trade/for-traders/fees.md ；funding https://docs.decibel.trade/for-traders/funding-rates.md ；liquidations https://docs.decibel.trade/for-traders/liquidations.md ；DLP https://docs.decibel.trade/for-traders/dlp-vault.md ；live campaigns https://docs.decibel.trade/rewards/campaigns/live.md ；Amps https://docs.decibel.trade/rewards/amps.md ；market data https://docs.decibel.trade/quickstart/market-data.md
- Phoenix：https://docs.phoenix.trade/llms.txt ；fees https://docs.phoenix.trade/phoenix/matching-engine/fees.md ；funding https://docs.phoenix.trade/phoenix/margin-and-risk/funding-rate.md ；mark price https://docs.phoenix.trade/phoenix/margin-and-risk/mark-price.md ；liquidations https://docs.phoenix.trade/phoenix/margin-and-risk/liquidations.md ；spline https://docs.phoenix.trade/phoenix/matching-engine/spline-liquidity.md ；impact pricing https://docs.phoenix.trade/phoenix/real-world-assets/impact-pricing.md ；index price https://docs.phoenix.trade/phoenix/real-world-assets/index-price.md ；Flight Club https://docs.phoenix.trade/incentive-programs/flight-club.md ；Tailwind https://docs.phoenix.trade/incentive-programs/tailwind-rewards.md ；API https://docs.phoenix.trade/api/index.md
- BULK：https://docs.bulk.trade/llms.txt ；fees https://docs.bulk.trade/bulk-exchange/fees.md ；funding https://docs.bulk.trade/bulk-exchange/funding.md ；price indices https://docs.bulk.trade/bulk-exchange/Price-Indices.md ；liquidations https://docs.bulk.trade/bulk-exchange/Liquidations.md ；HF MM https://docs.bulk.trade/bulk-exchange/hf-market-making.md ；speed bump https://docs.bulk.trade/architecture/taker-speed-bump.md ；Challenger Series https://docs.bulk.trade/bulk-exchange/aura.md ；API https://docs.bulk.trade/api-reference/introduction.md
- Bullet：https://docs.bullet.xyz/llms.txt ；fees https://docs.bullet.xyz/exchange/trading/fees.md ；points https://docs.bullet.xyz/exchange/programs/points.md ；oracle https://docs.bullet.xyz/about-bullet/architecture/oracle.md
- N1：https://docs.n1.xyz/llms.txt ；fees https://docs.n1.xyz/trading/orders/fees.md ；points https://docs.n1.xyz/trading/points.md ；TCGX https://docs.n1.xyz/trading/markets/discovery-markets/tcg-index-oracle.md ；liquidations https://docs.n1.xyz/trading/margining/liquidations.md ；networks https://docs.n1.xyz/developers/getting-started/networks.md ；收购 01 https://www.n1.xyz/blog/n1-01
- TxFlow：https://docs.txflow.com/llms.txt ；fees https://docs.txflow.com/trade/fees.md ；points https://docs.txflow.com/points/how-points-work.md ；oracle https://docs.txflow.com/txcore/oracle.md ；API https://docs.txflow.com/api.md
- Perpl：https://docs.perpl.xyz/llms.txt ；fees https://docs.perpl.xyz/exchange/fees.md ；points https://docs.perpl.xyz/exchange/points.md ；mPoints https://docs.perpl.xyz/exchange/mpoints.md ；price indices https://docs.perpl.xyz/exchange/price-indices.md ；liquidation https://docs.perpl.xyz/exchange/liquidation.md
- LeverUp：https://docs.leverup.xyz/fees/overview ；https://docs.leverup.xyz/fees/zero-fee-perpetuals ；https://docs.leverup.xyz/trading/liquidation
- Storm Trade：https://docs.storm.tg/llms.txt ；fees https://docs.storm.tg/costs-and-practice/fees.md ；price feeds https://docs.storm.tg/how-the-protocol-works/price_feeds.md ；liquidation https://docs.storm.tg/managing-a-position/liquidation.md ；V3 https://docs.storm.tg/getting-started/storm_v3.md ；API https://docs.storm.tg/developers/api_v2.md
- SunX：https://sunx.gitbook.io/sunx/llms.txt ；fees https://sunx.gitbook.io/sunx/trade/trading-fees.md ；SOLAR POINTS https://sunx.gitbook.io/sunx/activity/sunx-major-announcement-or-solar-points-slp-reward-system-officially-launched.md ；Sail Together https://sunx.gitbook.io/sunx/activity/usd100-million-sail-together-initiative-rules.md
- Vest：https://docs.vestmarkets.com/llms.txt ；markets https://docs.vestmarkets.com/trading/markets.md ；funding https://docs.vestmarkets.com/trading/funding-mechanism.md ；Vest Capital https://docs.vestmarkets.com/vest-capital/overview.md
- Hibachi：https://docs.hibachi.xyz/hibachi-docs/trading/fees.md ；https://docs.hibachi.xyz/hibachi-rewards/hibachi-points.md ；https://docs.hibachi.xyz/hibachi-rewards/hibachi-open.md
- RISEx：https://docs.risechain.com/docs/risex/rewards/points
- GUM：https://docs.gum.ag/fees.md
- LN Markets：https://docs.lnmarkets.com/ ；AnyHedge：https://anyhedge.com/

**API（2026-11-12 实测）**
- Phoenix：https://perp-api.phoenix.trade/v1/view/exchange/markets ；/v1/funding/overview ；/v1/view/orderbook/{symbol} ；/v1/market/{symbol}/mark-price
- BULK：https://mainnet-api1.bulk.trade/api/v1/exchangeInfo ；/stats
- TxFlow：POST https://rpc.txflow.com/info（perpMeta、marketTicker）
- Storm：https://api.storm.tg/api/markets
- Hyperliquid：POST https://api.hyperliquid.xyz/info（metaAndAssetCtxs、dex:"xyz"、fundingHistory）
- Binance：https://fapi.binance.com/fapi/v1/premiumIndex ；/fundingInfo ；/fundingRate
- DefiLlama：https://api.llama.fi/overview/open-interest ；https://api.llama.fi/overview/fees ；https://api.llama.fi/protocols ；https://api.llama.fi/protocol/{slug} ；https://api.llama.fi/hacks

**媒体与第三方（二手）**
- Decibel 上线：https://thedefiant.io/decibel-perpetuals-exchange-launches-on-aptos ；https://aptosnetwork.com/currents/the-road-to-mainnet-decibel-and-the-future-of-perpetuals-on-aptos
- Phoenix Flight Club：https://solanacompass.com/news/phoenix-trade-launches-flight-club-with-420000-usdc-in-rewards-after-crossing-1-billion-in-unincentivized-perpetuals-volume ；https://solanacompass.com/news/phoenixtrade-crosses-10m-open-interest-for-the-first-time-as-flight-club-drives-166x-volume-surge
- SunX：https://news.bitcoin.com/sunx-trade-to-earn-debuts-and-hits-410m-in-trading-volume-as-negative-fee-incentive-ignites-perp-dex-market ；https://www.kucoin.com/news/flash/sunx-trade-to-earn-campaign-hits-410m-in-trading-volume-with-negative-fee-incentive ；https://arb.sh/exchanges/sunx ；https://perpsatlas.com/perp-dex/sunx/
- PopDEX：https://www.theblock.co/sponsored/2026-10-19-popdex-opens-to-all-traders-with-a-growing-onchain-prize-pool-with-no-fixed-cap-421039
- StandX 关停：https://www.kucoin.com/news/flash/standx-shuts-down-after-serving-237-000-users-perp-dex-enters-elimination-phase
- Robinhood Chain 与 Lighter：https://www.theblock.co/post/406918/robinhood-chain-goes-live-mainnet-alongside-24-7-tokenized-stocks-lighter-perps-planned-crypto-agentic-trading ；https://www.bankless.com/read/lighters-master-plan-nl
- Arcus：https://cointelegraph.com/news/arcus-tokenized-perp-positions-robinhood-chain ；https://coincodecap.com/arcus-review-24-7-stock-token-perps-dex-from-the-dydx-team
- Aftermath 攻击：https://startupfortune.com/aftermath-finances-sui-exploit-shows-how-fast-a-small-accounting-bug-can-become-a-real-defi-run/
- Bullet：https://blockworks.co/news/solana-l2-cex-perps-competition ；https://docs.bullet.xyz/campaigns
- Gate Perp：https://www.gate.com/announcements/article/47421
- DipCoin：https://www.theblock.co/post/386140/dipcoin-launches-vaults-bringing-on-chain-strategy-trading-to-perpetual-markets ；https://www.dlnews.com/external/dipcoin-launches-season-1-horizon-points-referral-system-an-incentive-framework-for-perpetual-trading/
- Strike Finance：https://www.cardanocube.com/governance/gov_actions/gov_action1suskjc6c4nw58c6wtmv77xe79gwj47wp4gvh9cqhhxujwxmam3cqqkz5nwj
- Tradoor：https://iq.wiki/wiki/tradoor ；https://www.cryptonewsnavigator.com/academy/article/tradoor-crypto-ndmm-pricing-ton

---

## 附：对抗审查记录

- **"新所股票价差宽 = 有钱赚"是否成立？** 只撑住一半。价差是盘前时段的快照，开盘后可能收窄；冷门票深度很薄（ARM ±0.5% 只有 1.18 万），宽价差也可能正好反映了逆向选择风险。已在 2.1 写明是单次快照、毛利是推断。
- **MON/LIT 负资金费会不会是字段缩放错误造成的假象？** 已排除：发现 Phoenix `fundingRate` 字段按 tickSize ÷ 10 缩放后，全部改用"每单位实付金额 ÷ 标记价"重算；MON 的实付金额 168 小时里没有一次为正，LIT 的 tickSize = 10 字段本身正确，且 BULK 上两者同向为负，交叉印证。MON 的幅度受取整影响，误差约 ±0.003%/h。
- **价格偏离数字可不可信？** 没撑住：BULK 两次快照里 HYPE、ZEC 的偏离方向相反，证明 ±30 bp 内多为时差噪声。已在 0 节和 2.11 把它降级为噪声，不作为机会。
- **"资金费底线"套利会不会被 HL 资金费转正抵消？** 会。7 天数据里 ZEC 的差为 0、BTC 只有 0.9%，所以 2.3 只给低分。
- **积分和现金激励是否被高估？** 用 Hibachi Open（0.14 bp）和 SunX SLP（0.08 bp）做了反例，用 StandX 关停做了积分归零的反例。
- **安全性**：今年 Aftermath、RISEx、Arcus（未核实）、FlashTrade 都被攻击过，已在每条机会的风险里提示对手方与合约风险，并把漏洞类事件单列排除。
