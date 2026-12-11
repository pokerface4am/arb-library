# 利率、收益权、积分与盘前类衍生品

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-12（作者用公开接口自测的数据都在 2026-11-12 08:00 到 11:15 UTC 之间拉取，来源编号见第 5 节）。
> 一句话结论：这个板块的钱已经大幅缩水。Pendle V2 的 TVL 从 2025-09 的百亿美元以上跌到 10.1 亿，在挂市场的 AMM 流动性合计只有约 1.1 亿；Boros 的 OI 1.6 亿；固定利率借贷和利率互换的老协议（Element、Sense、Tempus、Voltz、Notional、IPOR 互换）基本都死了。对 1 千到 5 万美元、会写代码的个人，真正还能算出正期望的是三类：(1) **Boros 的相对价值**。同一份资金费在不同市场、不同抵押、价差市场和两条单所腿之间报价不一致（快照里 ETH 价差市场比两条单所腿合成的价差贵 1.2 个百分点年化），maker 免手续费还有 PENDLE 激励，但扣完费后的绝对收益很小；(2) **"有冷却期或赎回门槛的资产"的折价收敛**，比如 sUSDe 冷却期折价（607 天平均 −0.168%，最大 −1.27%）和 Liquity V2 BOLD 的赎回地板（2026-11-12 BOLD 0.9955，正好贴在 0.5% 赎回费下沿）。机制清楚、合约无许可，但已经有协议化的金库（Origin ARM）和专业 bot 在做，收益接近货币市场利率加一点溢价；(3) **清算、keeper 类**（PT 抵押品清算、crvUSD PegKeeper、循环仓位清算）。频率低，平时赚不到钱，靠极端事件。积分和盘前市场（Whales Market TVL 60 万、Polymarket FDV 盘日成交几百到几千美元）流动性太薄，只能当信息源和偶发机会。2026 年这个板块最大的教训来自"抵押品本身被打穿"：Resolv USR（2026-03-22 被无抵押铸造 8000 万）和 Kelp rsETH（2026-04-18 跨链适配器被盗 116,500 枚）。它们的价格风险都不在"市场价折价"上，而在预言机继续按旧汇率报价，以及 WETH 借贷池 100% 利用率导致的流动性冻结。

---

## 0. 读前必看：口径、假设与自测数据

- **利率口径**：Pendle 的 implied APY、Boros 的 implied APR、借贷利率一律是年化。持有期收益 = 年化 × 剩余天数 ÷ 365。例：年化 1.2%、剩 14.5 天，持有期只有 1.2% × 14.5/365 ≈ 0.048%。本板块里很多"看起来很大的年化价差"，换成持有期以后只有几个基点。
- **作者自测数据（第一手，2026-11-12）**：
  - DefiLlama `api.llama.fi/protocols` 全量快照（约 10:30 UTC），用来取各协议 TVL、分类和死亡日期（S1）。
  - Pendle 官方 API：Ethereum、Arbitrum、BSC、Base、HyperEVM、Plasma 六条链的在挂市场列表，以及 4 个市场的详细数据（时间戳 11:00 UTC）（S3）。
  - Boros Open API `GET /v1/markets` 全部 245 个市场，其中 36 个未到期（同步时间 11:08:45 UTC）（S8）。
  - DefiLlama coins 接口：stETH、eETH、ezETH、rsETH、WETH、USDe、BOLD、crvUSD、USR 的现价（10:52 到 11:11 UTC）（S28）。
- **[假设]**：评估"能不能做"按预先设定的口径：个人、无美国身份、资金 1 千到 5 万美元、会写代码。地区限制如实记录，不因此删场所。
- **[声明]**：标了"[训练数据]"的内容来自调研 agent 已有的知识，没有在 2026 年资料里核实。标了"二手"的数字来自搜索结果摘要或转述，没有打开一手原文。
- **和其他板块的分工**：Boros 的基础介绍和"锁定资金费 carry"见 `04` 第 2.5 节，Pendle 官方开源的 Boros + Gate CrossEx 四腿工具见 `09` 第 2.5 节，Hyperliquid 盘前合约（Hyperps）的机制和"盘前永续、积分 OTC、FDV 预测盘一致性"见 `05` 第 1.5 和 2.8 节。本文只补充新数据和本板块独有的角度，不重复。

---

## 1. 场所与产品清单

### 1.1 收益代币化（本金代币 PT 与收益代币 YT）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Pendle V2** | 收益代币化，PT/YT 交易，LP | 14 条链：Ethereum、Arbitrum、BSC、Base、HyperEVM、Plasma、Monad、X Layer、Sonic 等 | 活跃，体量大幅缩水 | TVL 10.1 亿美元（DefiLlama 2026-11-12）；Q3 末 11.6 亿，环比 +43%，V2 收入降到 200 万（Pendle Q3 报告，经 Crypto Briefing 转述）；峰值说法冲突：2025-09 的 131 亿或 134 亿，或 2025 年底 89 亿（二手）。**自测**：6 条链 73 个在挂市场的 AMM 流动性合计 1.12 亿美元，Ethereum 占大头（2026-11-12） | YT 收益（含积分）抽 5%；swap 费 = 费率档 ÷ 365 × 剩余天数，费率档由部署者设；LP 拿 swap 费的 20%，剩下的和全部 YT 费按 80% 回购 PENDLE、10% 金库、10% 运营分配；到期后赎回 PT 无协议费；到期不赎回的 PT 所生收益归金库 | SY 可无许可拆成 PT + YT、或合并回 SY；PT 在 AMM 上交易，YT 通过闪兑走同一个 PT 池；另有链下存单、链上成交的限价单 | REST API `api-v2.pendle.finance/core`：免费档每 IP 200 CU/分钟、20 万 CU/周；付费 10 美元/周起，每档加 500 CU/分钟；Hosted SDK 生成交易数据；合约开源 | 官方受限地区清单**未查到**；社区评论说前端有地理封锁，合约本身无许可 | S1 S3 S4 S5 S7 |
| **Spectra V2** | 收益代币化（PT/YT），无许可建池 | Flare、Sonic、Stellar、Ethereum、Base 等 | 活跃，小 | V2 TVL 1246 万；MetaVaults 583 万，另一组 MetaVaults 465 万（DefiLlama 2026-11-12）；MetaVaults 峰值 1424 万（2026-04-23，二手） | YT 收益抽 3%；swap 费 60% 给 veSPECTRA 投票者、20% 给 LP、20% 给 Curve DAO（文档；Curve 博客另有"50%"的说法，冲突）；示例池 swap 费 0.03% | 每对 IBT/PT 部署成一个 Curve 池（rate-adjusted stableswap 等） | 合约 + Curve 池可直接调用；未查到 REST API | 未查到 | S1 S13 S43 |
| **Exponent** | 收益代币化 + 链上利率订单簿 + 策略金库 + 风险分级 | Solana | 活跃 | Yield Exchange 4460 万、Strategy Vaults 1757 万、Risk Tranching 1349 万（DefiLlama 2026-11-12）；30 天 TVL −39.3%（二手） | 未查到 | v2（2026-05-29 上线）有链上利率订单簿；PT-JitoSOL 是热门市场；2026-04 种子轮 500 万美元，Multicoin 领投 | Solana 程序；API 未查到 | 未查到 | S1 S14 |
| **RateX** | 杠杆收益交易（YT 保证金） | Solana、BNB Chain | 萎缩 | 194 万（DefiLlama 2026-11-12）；2026-01 曾到 4200 万（二手） | 未查到 | 保证金式 YT 多空；杠杆上限说法冲突（10 倍和 137 倍） | 未查到 | 未查到 | S1 S15 |
| **Strata Markets** | sUSDe 分级：srUSDe 优先级、jrUSDe 劣后级 | Ethereum | 活跃 | 1521 万（DefiLlama 2026-11-12）；PT-srUSDe 被 Aave V3 Core 接受为抵押品 | 未查到 | 分级金库，再在 Pendle 上拆 PT | 合约 | 未查到 | S1 S30 |
| **Pendle Loop**（DefiLlama 名称） | 杠杆 PT 循环 | Ethereum、Monad、Base、Plasma、Arbitrum | 活跃 | 4197 万（DefiLlama 2026-11-12） | 未查到 | **未核实**是否 Pendle 官方产品 | 未查到 | 未查到 | S1 |
| **Napier** | 收益代币化 | Ethereum、Base、Sonic、Arbitrum、Robinhood Chain | 近乎停滞 | 7.5 万（DefiLlama 2026-11-12） | 未查到 | V2 用 Curve TwoCrypto 池 [训练数据] | 合约 | 未查到 | S1 |
| **Timeswap V2** | 无预言机的固定期限借贷/期权式利率 | HyperEVM、Base、Arbitrum、Polygon、Optimism | 极小 | 26 万；V1 4 万（DefiLlama 2026-11-12） | 未查到 | 常数乘积变体，无预言机 [训练数据] | 合约 | 未查到 | S1 |
| **Notional V3 / Notional Exponent** | 固定利率借贷 → 杠杆收益 | Arbitrum、Ethereum | 实质停止 | V3 TVL 617 美元，Exponent 约 0（DefiLlama 2026-11-12）；V2 已于 2024-08-22 标记死亡 | — | 2025-06 CEO 公开说"不再做固定利率借贷"，转做杠杆收益 | — | — | S1 S18 |
| **Hyperdrive（DELV，前 Element）** | 固定利率 AMM | Ethereum、Gnosis、Linea、Base | 公司已关闭 | 6 万（DefiLlama 2026-11-12） | — | DELV 2025-06 发布关闭说明 | — | — | S1 S20 |
| **Sense** | 收益代币化 | Ethereum | 已关闭 | 2 万残留 | — | 2023-12-01 前请用户撤资，理由"固定利率需求不足" | — | — | S1 S21 |
| **Tempus** | 固定利率 | Ethereum、Fantom | 已停止 | 约 0（DefiLlama 分类已改为 Services） | — | 停止时间与原因未核实（2022 年停 [训练数据]） | — | — | S1 |

**自测：Pendle 在挂市场按 AMM 流动性排序（2026-11-12 11:00 UTC，Pendle API，S3）**

| 市场（链） | 到期 | AMM 流动性 | 隐含 APY | API 返回的 feeRate | LP 综合 APY | 标签 |
|---|---|---|---|---|---|---|
| siUSD（ETH） | 2027-01-07 | 1794 万 | 9.65% | 0.274% | 8.41% | stables, points |
| reUSD（ETH） | 2026-12-10 | 1272 万 | 11.19% | 0.332% | 9.07% | rwa, pt-looping |
| sUSDx（ETH） | 2026-12-03 | 641 万 | 16.85% | 0.472% | 16.18% | points, rwa |
| sUSDfr（ETH） | 2027-01-28 | 637 万 | 25.12% | 0.687% | 21.90% | rwa |
| USD3（ETH） | 2026-12-17 | 622 万 | 15.14% | 0.435% | 13.06% | rwa |
| sUSDD（ETH） | 2026-11-26 | 516 万 | 5.45% | 0.158% | 6.09% | yt-leverage |
| sUSDe（ETH） | 2026-11-26 | 505 万 | 5.31% | 0.144% | 5.24% | ethena, points |
| reUSDe（ETH） | 2026-12-10 | 476 万 | 18.13% | 0.503% | 16.94% | rwa |
| sUSDai（Arbitrum） | 2027-02-25 | 449 万 | 9.03% | 0.272% | 9.14% | rwa, points |
| strUSD（ETH） | 2026-11-26 | 448 万 | 11.98% | 0.352% | 10.54% | points |
| wstETH（ETH） | 2027-12-30 | 429 万 | 2.32% | 0.050% | 2.47% | eth, lido |
| apyUSD（ETH） | 2027-02-11 | 345 万 | 14.42% | 0.401% | 15.66% | points, rwa |
| sUSDS（ETH） | 2026-11-26 | 329 万 | 5.74% | 0.175% | 4.62% | skymoney |
| kHYPE（HyperEVM） | 2027-03-25 | 233 万 | 1.81% | 0.053% | 2.22% | points, hype |
| sUSDe（Plasma） | 2027-01-28 | 104 万 | 4.52% | 0.129% | 5.10% | ethena |
| srUSDe（ETH） | 2027-02-25 | 99 万 | 5.09% | 0.149% | 4.95% | ethena, pt-looping |

四个市场的详细数据（同一时间戳）：

| 市场 | 24h 成交 | 市场总 TVL | 底层 APY | 隐含 APY | 隐含 − 底层 | PT 相对面值折价 |
|---|---|---|---|---|---|---|
| sUSDe 2026-11-26 | 50.2 万 | 2387 万 | 5.05% | 5.31% | +0.26 个百分点 | 0.19% |
| siUSD 2027-01-07 | 137.6 万 | 3012 万 | 6.48% | 9.65% | +3.17 个百分点（积分溢价） | 1.39% |
| sUSDS 2026-11-26 | 3.97 万 | 6653 万 | 3.80% | 5.74% | +1.94 个百分点 | 0.21% |
| wstETH 2027-12-30 | 0.31 万 | 470 万 | 2.36% | 2.32% | −0.04 个百分点 | 2.55% |

读法：隐含 APY 明显高于底层 APY 时，YT 买家是在为"积分或未来空投"付钱（siUSD 每年多付 3.17 个百分点），PT 买家拿到的固定收益高于持有底层。`feeRate` 字段与隐含 APY 高度相关（约为隐含的 2.7% 到 3%），**含义未核实**，按文档推测是按年化计的费率档，实际成本 = feeRate × 剩余年数。

### 1.2 资金费率互换与利率互换

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Pendle Boros** | 资金费率互换（Yield Unit，YU） | Arbitrum | 活跃 | **自测**：36 个未到期市场，名义 OI 合计 1.616 亿美元，24h 成交 3940 万（Open API，2026-11-12 11:08 UTC）；DefiLlama TVL 723 万；累计 245 个市场 | taker 费 = 名义 × 费率 × 剩余年数，标准市场 0.05%、价差市场 0.10%、原油市场 0.40%；**maker 0**；结算费双边收，年化 0.10%（价差 0.20%，原油 0.75%）；首次进入某市场约 1 美元；清算另收费 | 链上订单簿，按 implied APR 报价；Long YU = 付固定、收浮动资金费；Short YU = 收固定、付浮动；每 8 小时结算（`paymentPeriod` 28800 秒）；标的覆盖 Hyperliquid、Binance、Bybit、OKX、Gate、KuCoin、Lighter 的 BTC/ETH/HYPE 资金费，HL 上 xyz:BRENTOIL，以及 HL 对 Gate 的价差市场；每个市场有硬 OI 上限（BTC 抵押 666 BTC，USDT 抵押 4000 万美元） | Open API `api-boros.pendle.finance/apis` + TypeScript SDK `@pendle/boros-sdk-public`，支持批量下单撤单、订单簿、agent key 代签 | 官方地区清单未查到；Pendle 的 CrossEx 工具自述"受限地区不可用"（`09`） | S8 S9 S10 S11 S12 |
| **Rho X** | 加密原生利率衍生品：资金费互换、ETH 质押利率（CESR）、资金费期货（2025-12） | Ethereum 主网存取，混合式交易所 | 活跃，偏机构 | Rho X 59 万 + LP Vault 50 万（DefiLlama 2026-11-12）；旧 Rho Protocol（Arbitrum）已标记弃用 | 未查到 | 订单簿；资金费期货按 Rho Funding Index 盯市和到期结算；2026-03 接入 BitGo 的 Go Network 场外结算 | 未查到公开 API 文档 | 未查到 | S1 S19 |
| **PARE** | 利率衍生品 | Robinhood Chain、Ethereum | 新，极小 | 8 万（DefiLlama 2026-11-12） | 未查到 | 未查到 | 未查到 | 未查到 | S1 |
| **IPOR Derivatives** | 利率互换 AMM | Arbitrum、Ethereum、Base | 基本停滞，团队重心转到 IPOR Fusion 金库（7278 万） | 47 万（DefiLlama 2026-11-12） | 未查到 | 以 IPOR 指数为浮动腿 | 合约 | 未查到 | S1 |
| **Treehouse（tETH、TESR）** | ETH 利率基准（DOR）+ 协议化的"借 ETH 再质押"套利 | Ethereum、Avalanche、Mantle | 活跃 | 5546 万（DefiLlama 2026-11-12） | 未查到 | tETH 在借 ETH 成本低于质押收益时循环，赚"市场效率收益"（MEY）；TESR 由面板报价取中位数；Euler 有按 TESR 30 天共识定价的市场；TESR 远期 2025-09 经 FalconX 上线（机构） | 合约 | 未查到 | S1 S37 |
| **Voltz** | 利率互换 AMM | Ethereum、Arbitrum、Avalanche | 已关闭 | 22 万残留（DefiLlama） | — | 两次资不抵债后关闭，团队转做 Reya（永续 L2） | 只能直接调合约提款 | — | S1 S22 |

### 1.3 固定利率借贷

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Morpho Midnight** | 固定利率、固定期限借贷 | Base（2026-07-21 上线）、Ethereum（2026-09-08，USDC 借款、WBTC/cbBTC 抵押） | 活跃 | 1.667 亿（DefiLlama 2026-11-12）；Morpho 金库里约 50 亿美元暂不能进入 Midnight，需 DAO 动作（二手） | 未查到 | 合约不存利率，按 unit price 记录成交，价格隐含固定利率；清算激励上限 maxLif = 1/(1 − cursor × (1 − LLTV)) | Morpho SDK 有 Midnight 模块 | 未查到 | S1 S16 |
| **Term Finance** | 拍卖式固定期限回购 | Ethereum、Arbitrum、Plasma、Avalanche、Base | 活跃，小 | Lend 335 万、Vaults 168 万、Parity 25 万（DefiLlama 2026-11-12） | 未查到 | 双边密封拍卖撮合借贷双方，三方回购模型 | 合约 | 未查到 | S1 S17 |
| **TermMax（Term Structure Labs）** | 固定利率借贷市场 | 10 条 EVM 链 | 活跃，小 | 68 万（DefiLlama 2026-11-12）；2026-08 获 YZi Labs 战略投资 | 未查到 | 接受代币化美股作抵押；机构版 TermPrime 在 Canton 上，只对 KYB 对手方 | 合约 | 机构版要 KYB | S1 S17 |

### 1.4 合成美元与收益型稳定币（折价套利、赎回套利的标的）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Ethena USDe / sUSDe** | 合成美元（现货多 + 永续空），sUSDe 为生息份额 | Ethereum 为主，多链 | 活跃但收缩 | TVL 48.95 亿（DefiLlama 2026-11-12）；USDtb 4.17 亿；2026-03-12 USDe 供应 59 亿、质押 35.1 亿；USDe 现价 0.99937（2026-11-12） | 白名单用户用 USDC 铸赎零费（二手，日期未注明） | sUSDe 赎回要经冷却期：原为固定 7 天；2026-03-13 提出改为 1 到 7 天动态（按储备流动性），Origin 文档写"通常 1 天、每批 1 到 5 天"；治理可设到最长 90 天 | 合约；sUSDe 冷却函数公开 | **铸赎只限通过 KYC/KYB 的白名单做市商**；质押与解质押只对"许可地区"开放；非 Mint User 无权向 Ethena 赎回 | S1 S23 S24 S25 S28 |
| **Falcon Finance（USDf、sUSDf）** | 合成美元 | Ethereum | 活跃 | 16.6 亿（DefiLlama 2026-11-12） | 未查到 | 铸赎需 KYC、sUSDf 有冷却期 [训练数据] | 合约 | 铸赎需 KYC [训练数据] | S1 |
| **Resolv USR / RLP** | Delta 中性稳定币 + 劣后层 | Ethereum | 实质死亡 | 615 万（DefiLlama 2026-11-12）；USR 现价 0.0347 美元（2026-11-12） | — | 2026-03-22 铸币合约被利用：约 20 万 USDC 铸出约 8000 万无抵押 USR，攻击者提走约 2500 万；Curve 主池 17 分钟内跌到 0.025 | — | — | S1 S27 S28 |
| **Usual USD0** | RWA 稳定币 | Ethereum | 活跃 | 7988 万（DefiLlama 2026-11-12） | 未查到 | USD0++ 2025-01 因赎回地板调整脱锚 [训练数据] | 合约 | 未查到 | S1 |
| **Sky（DAI/USDS、sUSDS）** | CDP + 储蓄利率 | Ethereum | 活跃 | Sky Lending 39.8 亿（DefiLlama 2026-11-12）；sUSDS 底层 3.80%（Pendle API 2026-11-12） | PSM 费未查 | PSM 1:1 兑换 | 合约 | 无 KYC | S1 S3 |

### 1.5 质押与再质押代币（LST、LRT）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Lido stETH / wstETH** | LST | Ethereum 等 | 活跃 | 199.6 亿（DefiLlama 2026-11-12）；**自测** stETH/WETH = 1.0002（2026-11-12，无折价） | 协议抽 10% 质押收益 [训练数据] | 提款队列先进先出；官方说等待取决于队列、验证者退出速度和缓冲 ETH，常见 1 到 5 天；建模正常 2.3 天、高压 6.3 天（二手）；以太坊退出队列 2026-10-05 为 767,349 ETH，约 13 天 8 小时，2026 年最长（二手）；1 月和 7 月一度清零 | 合约 | 无 KYC | S1 S28 S36 |
| **ether.fi eETH / weETH** | LST（据称已把再质押从 weETH 剥离，二手） | Ethereum、Base、Arbitrum 等 | 活跃 | 38.96 亿（DefiLlama 2026-11-12）；eETH/WETH = 1.0005 | 未查到 | 有赎回队列 [训练数据] | 合约 | 无 KYC | S1 S28 |
| **Kelp rsETH** | LRT | Ethereum + 多条 L2（LayerZero） | 活跃，刚经历重大事故 | 7.55 亿（DefiLlama 2026-11-12）；rsETH/WETH 价格比 1.0838（需要对照协议汇率才能判断折价，**未核实**） | 未查到 | 2026-04-18 17:35 UTC，Unichain 到 Ethereum 的 LayerZero 路由（1-of-1 DVN）被伪造消息，适配器放出 116,500 rsETH（约 2.92 亿）；据报 2026-05-26 恢复全额背书（二手） | 合约 | 无 KYC | S1 S28 S29 |
| **Renzo ezETH** | LRT | Ethereum、Linea、Arbitrum 等 | 活跃，体量大降 | 9186 万（DefiLlama 2026-11-12）；ezETH/WETH 价格比 1.0895（折价未核实） | 未查到 | 2024-04 空投期间脱锚，跨链最深约 −50%（二手） | 合约 | 无 KYC | S1 S28 S42 |
| **Origin ARM（stETH、eETH、sUSDe）** | 协议化的"折价买入再赎回"金库 | Ethereum | 活跃 | stETH 与 eETH ARM 累计处理"超过 30 亿美元"（文档，未注日期）；TVL 未查到 | 未查到 | 在二级市场以折价收 LST 或 sUSDe，走官方赎回；闲置资金存 Aave；已接 KyberSwap、OpenOcean、Fly、Velora 聚合器 | 合约，`allocate()` 无许可 | 未查到 | S24 |

### 1.6 借贷市场与循环杠杆

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Morpho Blue** | 隔离借贷市场 | Ethereum、Base、Robinhood Chain、Arc、Arbitrum 等 | 活跃 | 108.2 亿（DefiLlama 2026-11-12） | 清算无协议费 | 清算激励 LIF = min(1.15, 1/(0.3 × LLTV + 0.7))：LLTV 77% → 7.41%，86% → 4.38%，91.5% → 2.62%，94.5% → 1.68%，96.5% → 1.06%（作者按官方公式计算）；借款人可自选 pre-liquidation 参数 | 合约 + 官方 SDK | 无 KYC | S1 S31 |
| **Euler V2** | 模块化借贷 + EulerSwap | Monad、Ethereum、Base、Avalanche、Unichain 等 | 活跃 | 2.50 亿（DefiLlama 2026-11-12） | 未查到 | 反向荷兰拍卖：健康度跌破 1 越多，清算折扣越大，封顶为每个金库自设的最大折扣（例子里设 15%） | 合约 | 无 KYC | S1 S32 |
| **Aave V3（PT 抵押品）** | 借贷；接受 Pendle PT 作 E-Mode 抵押 | 多链 | 活跃 | 2026-06 一个 srUSDe 到期的 PT 在 Aave V3 Core 上有约 4680 万抵押，对应 Pendle AMM 流动性只有约 846 万（LlamaRisk） | 清算协议费 10% | PT 用"线性折价"预言机定价，锚 USDT/USD；例：PT-srUSDe-22OCT2026 初始折现率 5.31%，上限 10.22%；稳定币 E-Mode LTV 88.42%、清算线 90.42%、清算奖励 5.68%；USDe E-Mode 91.06% / 93.06% / 2.68% | 合约 | 无 KYC | S30 |

### 1.7 CDP 稳定币（赎回套利标的）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Liquity V2（BOLD）** | 用户自定利率的 CDP | Ethereum | 活跃 | 8121 万（DefiLlama 2026-11-12）；**BOLD 现价 0.99552**（2026-11-12 10:52 UTC） | 赎回费 = min(0.5% + baseRate, 100%)；baseRate 随赎回量上升，半衰期 6 小时；费用留在被赎回的 Trove 里 | 任何地址都能赎回：按"利率最低的 Trove 先被赎回"，跨 WETH、wstETH、rETH 三个分支按"分支债务减稳定池"的比例分配 | 合约 | 无 KYC | S1 S28 S33 |
| **Liquity V1（LUSD）** | CDP | Ethereum | 活跃 | 1.43 亿（DefiLlama 2026-11-12） | 赎回费有底 0.5% [训练数据] | 同上（V1 版） | 合约 | 无 KYC | S1 |
| **Felix（feUSD）** | Liquity V2 分叉 | HyperEVM | 活跃 | Felix CDP 1896 万、Vaults 3080 万（DefiLlama 2026-11-12）；feUSD 市值 1204 万（DefiLlama，日期未注明） | 未查到 | 有区块级铸赎上限；审计指出偏差带过宽会让赎回价变差 | 合约 | 无 KYC | S1 S34 |
| **Nerite、Quill、HLiquity 等分叉** | Liquity 分叉 | Arbitrum、Scroll、Hedera | 极小 | 5 万、9 万、15 万（DefiLlama 2026-11-12） | 未查到 | 同 Liquity | 合约 | 无 KYC | S1 |
| **crvUSD** | Curve 的 CDP（LLAMMA 软清算） | Ethereum | 活跃 | 9757 万；LlamaLend 9182 万 + V2 3559 万（DefiLlama 2026-11-12）；**crvUSD 现价 0.99766** | 未查到 | PegKeeper：crvUSD 高于锚时铸币单边加池子，低于锚时撤出；`update()` 的调用者拿利润的 20%（frxUSD 池提案改为 50%），两次调用间隔至少 15 分钟 | 合约，`update()` 无许可 | 无 KYC | S1 S28 S35 |
| **Yield Basis** | 无常损失对冲的杠杆 LP（Curve 系） | Ethereum | 活跃 | 8773 万（DefiLlama 2026-11-12） | 未查到 | 需要外部套利者维持杠杆 [训练数据] | 合约 | 未查到 | S1 |

### 1.8 积分与盘前

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Whales Market** | 盘前代币、分配额度、积分 OTC；另做预测市场聚合（Polymarket、Kalshi） | Ethereum、Solana、Base、Arbitrum、BSC 等 | 活跃但很小 | TVL 60 万（DefiLlama 2026-11-12）；累计成交 1.45 亿或 3.3 亿以上（冲突，无日期）；WHALES 代币 2026-06-25 创历史低点，2026-10 协议收入约 4.98 美元（二手） | 买方成交额的 2.5%（结算成功后扣）；撤单按可退抵押的 0.5%；卖方违约撤单时双方各扣 2.5% | 双方抵押：TGE 上市后进入 4 小时结算期，卖方逾期则抵押归买方；盘前取消则退抵押 | 合约；前端 | 文档列出的受限地区：肯尼亚、加纳、孟加拉、越南、老挝、柬埔寨、阿尔及利亚、摩洛哥、科威特、尼日利亚、玻利维亚、埃及；未提 KYC | S1 S38 |
| **Pendle YT（积分类市场）** | 用 YT 交易"底层收益 + 积分" | 同 Pendle | 活跃 | 在挂市场里大多数稳定币池带 points 标签（S3）；siUSD 隐含比底层高 3.17 个百分点 | 积分也抽 5% | 积分随 YT 持有量计，到期后归零 | 同 Pendle | 同 Pendle | S3 S4 |
| **Hyperliquid Hyperps（盘前永续）** | 未发币代币的盘前永续 | HyperCore | 机制仍在，**当前在挂合约未核实** | 历史：MON 2025-10 隐含 FDV 约 150 亿、XPL 超过 45 亿；LIT 也上过（二手） | 同主站 | 详见 `05` 1.1 | 同主站 | 同主站 | S41，`05` |
| **Polymarket FDV 盘** | "上线次日 FDV 是否高于 X"的二元阶梯 | Polygon | 活跃，单盘很薄 | LAPTOP：2026-09-08 上 14 档（1000 万到 10 亿），累计成交 71.4 万（2026-09-09）或 458 万（2026-09-10，全系列）冲突；Felix 盘 24h 733 美元、OpenSea 盘 9.7 千、Printr 盘 0（聚合站快照，日期不全） | 见 `01` | 结算口径：上线次日美东 16:00，FDV = 总供应 × 价格 | CLOB API | 美国封锁（见 `01`） | S40 |
| **Rumpel Labs** | 积分代币化（pTokens） | Ethereum、HyperEVM | 实质停止 | 4 万（DefiLlama 2026-11-12） | — | 团队 2026-03-02 加入 0x | — | — | S1 S39 |
| **Pichi Finance** | 积分市场 | 未查到 | **未查到任何 2026 年资料**，DefiLlama 无收录 | — | — | — | — | — | S1 |
| **CEX 盘前、Aevo Pre-Launch** | 盘前现货或永续 | 中心化 / Aevo | 见 `05`：Aevo 2026-11-12 无在挂盘前市场 | — | — | — | — | CEX 需 KYC | `05` |

### 1.9 自测：Boros 未到期市场快照（2026-11-12 11:08 UTC，Open API，S8）

按名义 OI 排序（USDT 抵押市场的 OI 字段已是美元；BTC、ETH 抵押市场 = 字段 × 标的价格）：

| 市场 | 抵押 | 名义 OI | 24h 成交 | mid implied APR | 买一 / 卖一 | API 返回的 floatingApr |
|---|---|---|---|---|---|---|
| HL ETH − Gate ETHUSDT 价差，11-27 | ETH | 3167 万 | 1277 万 | 4.01% | 3.94% / 4.08% | 2.38% |
| HL BTC − Gate BTCUSDT 价差，11-27 | BTC | 2932 万 | 462 万 | 2.36% | 2.35% / 2.38% | 0.30% |
| Hyperliquid ETH，11-27 | ETH | 1772 万 | 523 万 | 7.36% | 7.35% / 7.37% | 10.95% |
| Gate BTCUSDT，11-27 | BTC | 1252 万 | 152 万 | 7.01% | 6.95% / 7.08% | 6.79% |
| Gate ETHUSDT，11-27 | ETH | 1037 万 | 281 万 | 4.67% | 4.63% / 4.70% | 6.24% |
| Hyperliquid ETH，12-25 | ETH | 958 万 | 32 万 | 7.97% | 7.97% / 8.31% | 10.95% |
| Hyperliquid BTC，11-27 | BTC | 897 万 | 585 万 | 9.06% | 9.02% / 9.09% | 7.53% |
| HL ETH − Gate 价差，12-25 | ETH | 750 万 | 161 万 | 3.17% | 3.17% / 3.18% | 2.38% |
| HL BTC − Gate 价差，12-25 | BTC | 499 万 | 62 万 | 2.80% | 2.79% / 2.82% | 0.30% |
| Hyperliquid BTC，12-25 | USDT | 453 万 | 4 万 | 8.17% | 7.94% / 8.39% | 7.53% |
| Hyperliquid BTC，11-27 | USDT | 436 万 | 54 万 | 8.61% | 8.36% / 8.85% | 7.53% |
| OKX ETHUSDT，11-27 | ETH | 265 万 | 29 万 | 4.01% | 4.01% / 4.02% | 3.65% |
| Binance BTCUSDT，11-27 | BTC | 246 万 | 20 万 | 6.28% | 6.20% / 6.35% | 4.80% |
| Hyperliquid HYPE，11-27 | USDT | 188 万 | ≈0 | 8.47% | 8.40% / 8.55% | 10.95% |
| Bybit HYPEUSDT，11-27 | USDT | 101 万 | 21 万 | 3.35% | 3.30% / 3.41% | 10.95%（**可疑**，与 HL 完全相同） |
| Lighter BTC，11-27 | BTC | 15 万 | 4 万 | 9.57% | 9.42% / 9.72% | 10.51% |
| HL xyz:BRENTOIL，11-18 | USDT | 58 万 | 6 万 | −10.62% | −12.07% / −9.17% | −94.65% |

快照里能直接看出：Hyperliquid 的 BTC 资金费 implied（9.06%）高于 Binance（6.28%）、OKX（6.62%）、Gate（7.01%）、KuCoin（7.05%），和 `04` 的 90 天实测结论一致；HYPE 在 HL（8.47%）和 Bybit（3.35%）之间差 5 个百分点；`floatingApr` 字段的口径未核实（Bybit HYPE 和 HL HYPE 都是 10.95%，像是默认值或基线），下文计算只用 bid/ask。

---

## 2. 套利与类做市机会

### 2.1 Boros 内部的相对价值：价差市场、单所腿、不同抵押之间的报价不一致〔id: boros-rv-1〕

**机制**：
- 同一份浮动资金费在 Boros 上会被多次挂牌：同一标的不同到期日、同一标的不同抵押币（BTC 抵押和 USDT 抵押）、以及"价差市场"（HL 资金费减 Gate 资金费）和两条单所腿（HL 单腿、Gate 单腿）。如果"价差市场 implied"和"HL 单腿 implied 减 Gate 单腿 implied"不相等，就能组三条腿锁定差额：卖价差市场的 YU（收固定、付 HL−Gate 浮动）+ 买 HL 单腿 YU（付固定、收 HL 浮动）+ 卖 Gate 单腿 YU（收固定、付 Gate 浮动）。三条腿的浮动部分互相抵消，只剩固定利率之差。
- 为什么会有价差：Boros 是订单簿，不同市场的做市商不同；价差市场 2026-10-15 才上线，参与者少；不同抵押币的市场之间不能直接互相抵消保证金。

**证据与数字（作者自测，2026-11-12 11:08 UTC，S8）**：
- ETH 11-27 到期：价差市场买一 3.94%；HL 单腿卖一 7.37%，Gate 单腿买一 4.63%，合成价差的买入成本 = 7.37 − 4.63 = 2.74%。卖价差市场、买合成价差，锁定 3.94 − 2.74 = **1.20 个百分点年化**。到期还有 14.54 天（0.0398 年）：毛收益 = 1.20% × 0.0398 ≈ 名义的 0.048%。成本：taker 费 0.10% × 0.0398 + 2 × 0.05% × 0.0398 ≈ 0.008%；结算费 0.20% × 0.0398 + 2 × 0.10% × 0.0398 ≈ 0.016%。**净约 0.024% 名义，约合名义 0.6% 年化。**
- 同组 12-25 到期：价差市场卖一 3.18%，合成价差卖出 = HL 买一 7.97 − Gate 卖一 4.61 = 3.36%，只差 0.18 个百分点，扣费后为负。
- BTC 11-27：价差市场买一 2.35%，合成买入 = 9.09 − 6.95 = 2.14%，差 0.21 个百分点，扣费后接近零。
- 同标的不同抵押：HL BTC 11-27 的 BTC 抵押市场买一 9.02%，USDT 抵押市场卖一 8.85%，差 0.17 个百分点，毛收益 0.007% 名义，**低于费用**。
- 结论：内部不一致确实存在，但多数只有零点几个百分点年化，换成持有期就是几个基点。只有新上线、参与者少的价差市场偶尔出现 1 个百分点以上。

**资金与基础设施**：
- 1 千美元可起步。Boros 的保证金按"利率波动"算，不按名义算，所以名义可以远大于本金。API 里 `kIM` 0.645、`kMM` 0.222、`marginFloor` 6%，但**具体保证金公式未核实**，所以资金回报率（ROE）算不出来。
- 需要：读 Open API 的订单簿（`GET /v1/markets/order-book`），用 SDK 批量下单（`bulkPlaceOrders`），agent key 代签；监控三条腿同时成交。

**竞争**：未知，但从买卖价差看不激烈：价差市场一天成交 1277 万，单所腿的价差只有 1 到 2 个基点（HL ETH 7.35/7.37），说明有专业做市商在单所腿上；价差市场与单所腿之间的一致性看来没人严格维护。

**风险**：
- 浮动腿定义不一致：价差市场的浮动是否严格等于"HL 资金费减 Gate 资金费"、结算时点是否相同，**未核实**（API 的 floatingApr 2.38% ≠ 10.95% − 6.24%）。如果不相等，这就不是套利。
- 三腿腿风险：只成交一两条腿时暴露在 implied APR 波动下。
- 保证金与清算：implied APR 剧烈变动会触发单腿保证金不足；不同抵押币市场不能互相抵消。
- 合约风险（Arbitrum，ChainSecurity 有审计）；Pendle 后端是撮合与 API 的单点。
- 硬 OI 上限会限制容量（ETH 抵押 2 到 3 万 ETH，BTC 抵押 666 BTC）。

**补贴**：maker 单零手续费；maker 激励分两条轨道：按小时快照"挂在 mid ± 区间内、跨整点不撤"的 YU 数量分 PENDLE，以及按周（周一 00:00 UTC）按成交为 maker 的名义量分 PENDLE。预算和区间未公开，可用 `GET /v1/incentives/maker-incentives/campaigns/{marketId}` 查（S10）。如果三条腿里有一两条用 maker 挂单成交，费用能省一半，还能拿激励。

**来源**：S8 S9 S10 S11；`04` 2.5。

### 2.2 Boros 锁定跨所资金费价差（加永续对冲）〔id: boros-xvenue-2〕

**机制**：在资金费高的场所卖 YU（收固定），在资金费低的场所买 YU（付固定），再用两边的永续把浮动部分抵消：卖 HL 的 YU 要付 HL 浮动，就在 HL 开空永续收资金费；买 Bybit 的 YU 能收 Bybit 浮动，就在 Bybit 开多永续付资金费。两个永续一空一多，Delta 中性。最后剩下"HL 固定 − Bybit 固定"的锁定差。这就是 `09` 2.5 里 Pendle 开源工具（Boros + Gate CrossEx）的做法，这里用 2026-11-12 快照重新算一遍。

**证据与数字（作者自测，S8）**：
- HYPE 11-27：卖 HL HYPE YU 买一 8.40%，买 Bybit HYPE YU 卖一 3.41%，锁定 **4.99 个百分点年化**。14.54 天毛收益 ≈ 名义的 0.199%。Boros 费用（两腿 taker + 结算）≈ 0.012%。两个永续开平四次：全用 taker 约 0.2%（**[假设]** HL taker 4.5bp、Bybit taker 5.5bp），这时净收益约等于零；全用 maker 约 0.07%（**[假设]** HL maker 1.5bp、Bybit maker 2bp），净约 0.12% 名义，约合名义 3% 年化。永续两边各押 1/3 保证金（3 倍）时，资金回报约 4.5% 年化。
- 但容量很小：Bybit HYPE 11-27 的 OI 只有 101 万、24h 成交 21 万；HL HYPE 11-27 的 24h 成交约为 0；12-25 到期的 Bybit HYPE 市场 OI 为 0。
- BTC：HL 9.02% 对 Binance 6.35%，锁 2.67 个百分点；对 OKX 6.75%，锁 2.27 个百分点。14.5 天毛收益约 0.1% 名义，永续手续费基本把它吃完，只有滚到更长到期日、或用 maker 成交才有剩余。
- 结构性原因：`04` 实测 90 天里 Hyperliquid 的资金费在 15 个币中有 14 个系统性高于 Binance、Bybit；Boros 的报价把这个差价化了。

**资金与基础设施**：1 千到 5 万美元都可以。需要 Boros（Arbitrum）、HL 永续账户、一个 CEX 永续账户（Bybit、Binance、OKX、Gate、KuCoin 都要 KYC）；需要处理 Boros 8 小时结算与 HL 每小时结算的时间错配。

**竞争**：中等。Pendle 官方开源了工具（`09`），说明有人在做；但快照里的 4 到 5 个百分点 HYPE 价差说明没被压平，可能是容量太小、大玩家不屑。

**风险**：永续两边的价格基差（平仓时 HL 和 Bybit 的 HYPE 价格可能不同）；CEX 托管与 KYC；资金费异常（HL 的资金费上限和 Bybit 不同）；Boros 保证金；Boros 浮动腿的预言机如果读错资金费会导致对冲失效；Arbitrum 合约风险。

**补贴**：同 2.1 的 maker 激励；Pendle 对部分市场有激励（`04`）。

**来源**：S8 S9 S12；`04` 2.5、`09` 2.5。

### 2.3 sUSDe 冷却期折价收敛（"当赎回队列的提供者"）〔id: susde-cooldown-3〕

**机制**：sUSDe 赎回成 USDe 要经过冷却期。急着走的人在 Curve 等 DEX 上折价卖 sUSDe；套利者折价买入，发起冷却，到期按公允价值拿回 USDe，再卖成 USDC。两条腿：DEX 买 sUSDe，合约赎回。价差的来源是"等待的时间价值 + 尾部风险补偿"。

**证据与数字**：
- LlamaRisk（2026-03-16 发布）统计 607 个日度观测：sUSDe 相对公允价值的平均偏差 −0.168%，最大折价 −1.270%，最大溢价 +0.079%；558 天（91.9%）处于折价。他们把持续折价归因于 7 天冷却期，并预测改成 1 天冷却后结构性折价会缩小约 6/7（这是预测，不是实测）（S23）。
- 7 天冷却下，平均 0.168% 的折价折成年化约 0.168% × 365 ÷ 7 ≈ 8.8%（毛，**[假设]**能连续以平均折价成交、没有空档）。冷却期改为动态后（Origin 文档写"通常 1 天、每批 1 到 5 天"），单次折价会变小，年化不一定变。但 Origin 明确把"Aave 上 USDe 的出借利率"当作最低门槛来报价（S24），说明这笔交易的均衡收益 ≈ 货币市场利率加一点风险溢价，不是白拿的钱。参考：2026-06-13 Aave V3 Core 的 USDe 借款利率 2.97%（出借利率更低）（S30）。
- 极端事件：2025-10-11 是单日最大流出日（17.05 亿美元）（S23）。2025-10-10 USDe 在 Binance 内部最低到 0.65，但 Curve、Uniswap 维持在 0.99 附近，Aave 的 USDe 预言机没动，sUSDe 相关清算"几乎可以忽略"（S26）。这类折价只出现在单个 CEX 内部，链上套利者够不着。

**资金与基础设施**：1 千美元可起步；需要：监控 Curve 等池子的 sUSDe 价格对 `convertToAssets` 汇率；调用 `cooldownShares` / `unstake`；USDe 卖成 USDC 的路由。更好的做法是"挂单"而不是"吃单"：在 1inch、CoW、UniswapX 这类限价单协议上挂"以折价买 sUSDe"的单，等急于卖出的人来吃（**[推断]**，这几个协议对个人开放，但成交量未查到）。

**竞争**：已经协议化。Origin 的 sUSDe ARM 就是专做这件事的金库，接入了 KyberSwap、OpenOcean、Fly、Velora 聚合器，聚合器会优先把卖单路由给报价最好的一方；stETH 和 eETH 版 ARM 累计处理超过 30 亿美元（S24）。个人 bot 要跟它们比报价。

**风险**：
- 冷却期内的 Ethena 风险：USDe 脱锚、储备出问题（参照 Resolv 2026-03 的铸币漏洞），冷却期越长暴露越久；治理可以把冷却期设到最长 90 天（S23）。
- 准入：Ethena 条款写质押与解质押只对"许可地区"开放，合约层面有限制地址的角色 [训练数据]，被列入的地址无法赎回。
- USDe 卖回 USDC 的滑点。

**补贴**：无。

**来源**：S23 S24 S25 S26 S30。

### 2.4 Liquity V2 BOLD 及其分叉的赎回套利〔id: bold-redeem-4〕

**机制**：BOLD 跌破 1 美元时，任何地址都可以把 BOLD 按 1 美元面值赎回成 WETH、wstETH、rETH（扣赎回费）。两条腿：DEX 上低价买 BOLD，合约赎回拿抵押品，再卖成稳定币。赎回从利率最低的 Trove 开始，按三个分支"债务减稳定池"的比例分配。

**证据与数字**：
- 赎回费 = min(0.5% + baseRate, 100%)，baseRate 随赎回量上升，半衰期 6 小时（S33）。所以赎回的盈亏线是 BOLD < 1 − 0.5% − baseRate − gas − 卖出抵押品的滑点。
- **作者自测**：2026-11-12 10:52 UTC BOLD 价格 0.99552（DefiLlama coins，S28）。按 0.5% 最低赎回费，赎回的毛收益 = 1 − 0.005 − 0.99552 = **−0.05%**，刚好贴在盈亏线下方。这说明价格被赎回套利压在地板附近，bot 是在场的。
- 官方文档预期赎回"主要由专业 bot 发起"（S33）。

**资金与基础设施**：几千美元起，需要：读三个分支的 baseRate 与 Trove 排序（链上）、DEX 报价、闪电贷（可选，用闪电贷把买、赎、卖放进一笔交易里，消除腿风险）。

**竞争**：中到高。BOLD 正好贴着地板，说明有人在盯；分叉（Felix feUSD 市值约 1200 万、Nerite、Quill 等）的 bot 覆盖可能更差，但容量也更小。

**风险**：baseRate 被别人的大额赎回推高后，你的同一笔交易可能变亏；赎回拿到的是 wstETH、rETH 的混合，卖出有滑点；Felix 有区块级铸赎上限和预言机偏差带（审计提示偏差带过宽会让赎回价变差，S34）；合约风险。

**补贴**：无；赎回费留在被赎回的 Trove 里，不给赎回者。

**来源**：S28 S33 S34。

### 2.5 Pendle 限价单与 LP 的类做市〔id: pendle-maker-5〕

**机制**：
- Pendle 的成交路由会同时用 AMM 和限价单簿。个人可以按 implied APY 挂 PT 或 YT 的限价单（签名后提交到 Pendle 后端，由 taker 在链上成交），当 AMM 被大单推开、或底层收益率突然变化时，挂在"更合理利率"上的单会先被吃掉，相当于给 AMM 做外部报价。
- LP：把 SY 和 PT 一起放进池子，拿 swap 费的 20%、PENDLE 激励和底层收益。临近到期时 PT 价格向面值收敛，无常损失接近零。

**证据与数字**：
- 2026-11-12 LP 综合 APY：siUSD 8.41%、reUSD 9.07%、sUSDx 16.18%、sUSDfr 21.90%、sUSD3 26.52%（这些高收益来自高风险的 RWA、积分型稳定币）；sUSDe 5.24%、wstETH 2.47%（S3）。
- 成交活跃度差异很大：siUSD 24h 成交 137.6 万、sUSDe 50.2 万、sUSDS 3.97 万、wstETH 3.1 千（S3）。
- **限价单的手续费和 maker 激励未查到**（文档的限价单概览页 404，搜索摘要只给了创建流程，S6）。

**资金与基础设施**：1 千美元起；需要：Pendle API（免费档 200 CU/分钟够用），Hosted SDK 或直接调合约；算 PT 与底层 APY 的关系。

**竞争**：未知；AMM 本身就是主要流动性，限价单簿的深度没有公开统计。

**风险**：底层资产本身的风险（高 implied APY 的池子多是新的 RWA 或积分型稳定币，2025-11 的 Stream xUSD、2026-03 的 Resolv USR 都是先在 Pendle 上有池子再崩的）；YT 到期归零；积分兑换比例不确定；限价单被"信息更好的一方"吃掉（例如积分倍数调整公告后）。

**补贴**：PENDLE 激励已经很少：sUSDe 池每天约 9.8 个 PENDLE（约 15 美元）、siUSD 池每天约 64 个（S3）。

**来源**：S3 S4 S5 S6。

### 2.6 PT 抵押品与循环仓位的清算〔id: pt-liq-6〕

**机制**：Aave、Morpho、Euler 上大量循环仓位用 PT（PT-sUSDe、PT-srUSDe 等）或 LST 作抵押借稳定币或 ETH。清算者替他们还债，以折扣拿走抵押品。PT 抵押品的特别之处：清算后要把 PT 经 Pendle 路由换成 SY 再换成底层，或者持有到期按 1:1 赎回。通用清算 bot 不一定支持这条路由，这是个人开发者可能有优势的细分。

**证据与数字（循环仓位什么时候会被清算）**：
- **价格型预言机的触发**：Aave 对 LST、LRT 用"汇率"而不是市场价，对 PT 用线性折价。所以 DEX 上的折价本身不会触发清算。2026-04-18 Kelp 事件里，攻击者在 E-Mode 下最高 93% LTV 借出资金，但 95% 清算线从未被触发，清算引擎没有启动（Glassnode，S29）。
- **PT 预言机的折现率上调**：PT-srUSDe-22OCT2026 初始折现率 5.31%，上限 10.22%。作者近似计算：剩 130 天时折现率从 5.31% 跳到 10.22%，PT 预言机价格下跌约（10.22% − 5.31%）× 130/365 ≈ 1.75%。按最高 LTV 88.42% 开满的循环，初始健康度 = 90.42/88.42 ≈ 1.023，跌 1.75% 后约 1.005，贴近清算线（S30）。
- **负利差慢慢侵蚀**：健康度 HF 随时间按 exp((抵押收益 − 借款利率) × t) 变化。作者计算：HF 1.03、借款利率比质押收益高 5 个百分点，约 216 天被清算；高 7.5 个百分点，约 144 天。2026-04 事件中 L2 上 WETH 在 100% 利用率时的借款利率是 8.5% 到 10.5%（Aave 事故报告），wstETH 底层收益约 2.4%（S3），负利差 6 到 8 个百分点。Aave 报告写 Base 和 Arbitrum 上的循环仓位健康度在 1.03 左右（S29）。
- **真正的风险是流动性冻结**：2026-04-18 17:00 到 19:00 UTC，Aave 上 WETH 可用流动性从 6.89 亿掉到 150 万，利用率 1.4 小时内到 100%；Aave V3 Ethereum 可用流动性 29 小时内从 97.7 亿降到 57.5 亿（−41.1%）；100% 利用率时清算者可能只能拿到 aWETH 而不是 WETH（S29）。
- **清算奖励**：Aave PT E-Mode 2.68% 到 5.68%；Morpho LLTV 86% 时 4.38%，94.5% 时 1.68%（作者按公式计算，S31）；Euler 按健康度缺口线性增加，封顶为金库设定（例子 15%）（S32）。
- 集中度：2026-06 一个 srUSDe PT 在 Aave 有约 4680 万抵押，对应 Pendle AMM 只有约 846 万流动性；新的 10 月池子只有 36 万，PT 99% 在 AMM 里（S30）。清算大额 PT 时 AMM 吃不下，只能持有到期。

**资金与基础设施**：清算可以用闪电贷，个人本金要求不高；需要：订阅这几家借贷协议的仓位、PT 预言机参数（risk oracle 更新）、Pendle 路由；持有到期的方案需要自有资金接住 PT。

**竞争**：主流 ETH、稳定币清算是 MEV 搜索者的地盘，极激烈（见 `08`/`09`）；PT 细分的竞争程度未查到。

**风险**：清算机会极少（预言机设计就是为了不清算）；一旦发生往往伴随极端事件（底层脱锚、借贷池冻结），这时卖出 PT 的滑点和 Pendle 池子流动性都最差；坏账社会化时清算者也可能拿到 aToken。

**补贴**：无官方清算补贴，清算奖励就是收入。

**来源**：S3 S29 S30 S31 S32。

### 2.7 crvUSD PegKeeper 的 keeper 调用〔id: pegkeeper-7〕

**机制**：crvUSD 偏离锚时，PegKeeper 合约会单边存入或撤出 crvUSD 来拉回价格，但需要外部调用 `update()` 才执行。调用者拿这次操作利润的 20%（frxUSD 池提案改为 50%，理由是小池子需要更高分成），两次调用至少隔 15 分钟（S35）。这是官方设计的 keeper 收入。

**证据与数字**：2026-11-12 crvUSD 价格 0.99766（S28），说明有轻度偏离；单次调用能拿多少钱、调用频率和谁在调用，**未查到**。

**资金与基础设施**：几乎不需要本金，只要 gas；需要模拟 `update()` 的收益（`estimate_caller_profit` 类函数 [训练数据]）、比较 gas。

**竞争**：未知；这类公开 keeper 函数一般会被 MEV bot 覆盖。

**风险**：调用者分成以 LP 代币计价，利润小于 gas 时亏；PegKeeperRegulator 可能禁止操作。

**补贴**：调用者分成就是补贴。

**来源**：S28 S35。

### 2.8 LST / LRT 二级折价与赎回队列〔id: lst-queue-8〕

**机制**：stETH、eETH、rsETH、ezETH 在 DEX 上折价时买入，走官方提款队列按汇率赎回。收益 = 折价 − 等待期的机会成本。

**证据与数字**：
- 2026-11-12 现价：stETH/WETH = 1.0002、eETH/WETH = 1.0005，**无折价**（S28）。
- 等待期：Lido 常见 1 到 5 天（官方），建模正常 2.3 天、高压 6.3 天；以太坊退出队列 2026-10-05 为 76.7 万 ETH，约 13 天 8 小时，是 2026 年最长（二手）（S36）。
- 2026-04-18 Kelp 事件里，Glassnode 说 stETH、weETH、ezETH、pufETH 对 ETH 都没有实质性脱锚（S29）。也就是说，即使在 2026 年最大的 LRT 事故里，主流 LST 也没有给出可赚的折价。
- 历史上的大折价：ezETH 2024-04 跨链最深约 −50%，rsETH 2024 年中约 −5% 持续数周（二手，S42）。
- tETH（Treehouse）把"借 ETH 再质押"的利差协议化，第一年有效收益 3.43%，365 天中 339 天为正（自报，S37），说明 ETH 循环利差已被压到很薄。

**资金与基础设施**：赎回需要本金锁定数天到两周。

**竞争**：高。Origin 的 stETH、eETH ARM 专做这件事（累计超 30 亿），还有 Lido 自己的缓冲 ETH 和各 LRT 的即时赎回通道（S24）。

**风险**：等待期内的罚没（slashing）或合约事件；LRT 的赎回要经 EigenLayer 额外延迟；跨链版本（L2 上的 rsETH）在事故中背书只剩 26.46%（Aave 报告的 L2 重定价假设，S29）。

**补贴**：无。

**来源**：S24 S28 S29 S36 S37 S42。

### 2.9 固定收益之间、固定与浮动之间的息差〔id: pt-carry-9〕

**机制**：
- PT 正利差循环：买 PT（锁定隐含 APY）作抵押，借入成本更低的稳定币再买 PT。2026-06-13 快照：PT-srUSDe 隐含 5.47%，Aave V3 Core 借 USDC 3.98%、USDT 3.55%、USDe 2.97%，LlamaRisk 判断是正利差（S30）。
- 跨协议固定利率：同一底层在 Pendle、Spectra、Exponent、RateX 上的 PT 隐含利率不同；Morpho Midnight、Term、TermMax 提供固定期限借款。理论上可以"固定借、固定贷"锁定利差。
- 浮动对固定：sUSDS 11-26 到期的 PT 隐含 5.74%，底层只有 3.80%（S3），持有 PT 到期比持有 sUSDS 多赚 1.94 个百分点年化，剩 14 天，持有期多赚约 0.074%。

**证据与数字**：跨协议同底层的利差没有找到任何统计；Morpho Midnight 的当前固定利率未查到。

**资金与基础设施**：1 千到 5 万美元；需要多协议数据接入。

**竞争**：PT 循环有专门的金库和"Pendle Loop"一类产品（4197 万，S1）。

**风险**：严格说这不是套利，是 carry：借款利率是浮动的，可能在事件中飙升（2026-04 WETH 到 8.5% 到 10.5%）；PT 预言机折现率上调（2.6 节计算）；到期前退出要卖回 AMM，大额 PT 退出时 AMM 流动性不足（6 月到期的 PT 有 4680 万在 Aave，AMM 只有 846 万，S30）。

**补贴**：部分池子有 PENDLE 激励，但很少（2.5）。

**来源**：S1 S3 S16 S17 S30。

### 2.10 积分与盘前的多市场一致性（Pendle YT、Whales、Hyperps、Polymarket FDV）〔id: points-xmkt-10〕

**机制**：一个还没发币的项目可能同时有四种价格：①Pendle YT 的"积分溢价"（隐含 APY 减底层 APY）；②Whales Market 的每积分 OTC 价格；③Hyperliquid 盘前永续或 CEX 盘前合约推出的 FDV；④Polymarket "上线次日 FDV 高于 X"的阶梯概率。四者在逻辑上必须大致一致。`05` 2.8 已讨论 ②③④，本文补充 ①：YT 的价格 × 积分倍数 = 每积分隐含成本，可以和 Whales 的每积分价格对比。

**证据与数字**：
- siUSD 的 YT 买家每年多付 3.17 个百分点为 infiniFi 积分买单（S3）；sUSDe 只有 0.26 个百分点。
- Whales Market：TVL 60 万，2026-10 协议收入约 4.98 美元（二手，S38），基本没量。
- Polymarket FDV 盘：除少数热门项目（LAPTOP 系列累计 71 万到 458 万），多数单盘 24h 成交在几百到几千美元（S40）。
- 没有找到任何系统性研究或实测收益。

**资金与基础设施**：小资金可做，主要靠人工判断积分兑换比例和总供应。

**竞争**：未知；市场太薄，大玩家不来。

**风险**：积分兑换比例和总供应在 TGE 前不公开；YT 到期即归零；Whales 卖方违约只赔抵押；Whales 买方手续费 2.5% 很贵；Polymarket 的 FDV 口径（总供应 × 次日美东 16:00 价格）和盘前永续的转换时点不同。

**补贴**：无。

**来源**：S3 S38 S40 S41；`05` 2.8。

### 2.11 Whales Market 盘前 OTC 做市加对冲〔id: whales-mm-11〕

**机制**：在 Whales 上挂卖单（卖方抵押）卖出某个盘前代币的分配额度，同时在 Hyperliquid Hyperps 或 CEX 盘前永续上做多同等数量对冲价格，TGE 后交付代币、平掉永续。赚 OTC 价格与盘前永续之间的差。

**证据与数字**：无实测；Whales 的买方手续费 2.5% + 4 小时结算窗（S38）。

**资金与基础设施**：需要能真正拿到代币交付（否则违约赔抵押）；对冲腿需要 HL 或 CEX。

**竞争**：未知。

**风险**：交付失败（你自己没有分配额度就只能在 TGE 后的 4 小时内从市场买入交付，价格可能飙升）；盘前永续的指数是自己标记价的 EMA，可被单边资金推高（`05`）；Whales 受限地区名单。

**补贴**：Whales 有推荐和质押折扣（文档提到，细节未查到）。

**来源**：S38；`05`。

### 2.12 同一底层在不同收益代币化协议之间的隐含利率差〔id: cross-pt-12〕

**机制**：同一个底层（例如 sUSDe、JitoSOL、ONyc）在 Pendle、Spectra、Exponent、RateX 上都有 PT。如果到期日相近而隐含利率不同，可以买低价 PT、卖高价 PT（需要能借到或能铸造高价那一边）。实际上更可行的是"单边"：在隐含利率高的那家买 PT 持有到期。

**证据与数字**：未查到任何跨协议价差统计；Spectra V2 只有 1246 万 TVL，Exponent 4460 万，RateX 194 万，大部分底层不重叠（S1）。

**资金与基础设施**：多链（EVM + Solana）。

**竞争**：未知。

**风险**：到期日不同；SY 包装不同（同名底层的赎回路径可能不同）；小协议的合约风险。

**补贴**：Spectra 有 veSPECTRA 投票激励。

**来源**：S1 S13 S14 S15。

### 2.13 不属于套利，已排除

- **利用铸币或跨链消息漏洞**（Resolv USR 2026-03 无抵押铸币、Kelp rsETH 2026-04 伪造 LayerZero 消息）：不属于套利，已排除。这是漏洞利用，本文只记录它对市场的影响。
- **在薄永续上推动资金费，影响 Boros 的浮动结算**（Boros 的浮动腿读取 Lighter、KuCoin 等场所的资金费；在这些场所用大单推动溢价以影响自己的 Boros 仓位）：不属于套利，已排除。这是操纵预言机。
- **把 Hyperps 的标记价 EMA 推高、再在盘前相关市场获利**：不属于套利，已排除。理由同上。
- **为积分或 maker 激励对敲刷量**（Boros maker 激励、Pendle、永续积分）：不属于套利，已排除。这是对敲刷量。
- **项目方或内部人在 Whales、Polymarket FDV 盘上利用未公开的代币分配、上线时间交易**：不属于套利，已排除。这是内幕交易。

---

## 3. 已失效的机会

- **固定利率借贷协议的"利率套利"**：Element（DELV，2025-06 关闭）、Sense（2023-12 关闭，理由"固定利率需求不足"）、Tempus（TVL 约 0）、Yield Protocol（2023-12 关闭）、Notional（V2 2024-08 死亡，V3 TVL 617 美元，2025-06 宣布不再做固定利率）、Voltz（两次资不抵债后关闭）。共同死因：用户对固定利率的需求小于对杠杆和积分的需求，协议手续费撑不起流动性（S18 S20 S21 S22）。
- **IPOR 利率互换**：TVL 47 万，团队转做 Fusion 金库（S1）。
- **Pendle 2024 到 2025 年的高 YT 积分溢价**：TVL 从 2025-09 的百亿美元以上跌到 10.1 亿；2026-11 主流 sUSDe 市场的积分溢价只有 0.26 个百分点（S1 S3 S7）。
- **ETH 循环利差（借 ETH 质押）**：tETH 第一年有效收益 3.43%（S37）；Pendle wstETH 底层 2.36%（2026-11-12，S3）；2026-04 WETH 池冻结时负利差 6 到 8 个百分点。
- **sUSDe 7 天冷却期带来的结构性折价**：2026-03 提出改为动态冷却（通常 1 天），LlamaRisk 预测结构性折价缩小约 6/7，Origin 等金库已在做（S23 S24）。
- **主流 LST 的赎回折价**：stETH、eETH 2026-11-12 对 WETH 溢价 0.02% 到 0.05%；2026-04 的 Kelp 事故里也没有实质性脱锚（S28 S29）。
- **Resolv USR、Stream xUSD、Elixir deUSD**：USR 2026-03-22 被铸币攻击，现价 0.035 美元；Stream Finance 2025-11-04 标记死亡（披露亏损 9300 万）；Elixir 只剩 10 万（S1 S27 S28）。"买脱锚稳定币等赎回"在这些案例里都是归零。
- **Cork Protocol（脱锚互换）**：DefiLlama TVL 约 0；2025-05 被攻击 [训练数据]（S1）。
- **积分代币化平台**：Rumpel 团队 2026-03 并入 0x，TVL 4 万；Pichi 没有任何 2026 年资料（S1 S39）。
- **Aevo Pre-Launch 盘前**：2026-11-12 无在挂市场（`05`）。
- **USDe 在单个 CEX 上的闪崩**（2025-10-10 Binance 0.65）：只在 Binance 内部，链上价格未动，约 90 分钟，链上套利者够不着；之后 Binance 改了预言机来源（二手，S26）。

---

## 4. 未能核实的内容

- Pendle 和 Boros 的官方受限地区清单（只找到社区评论和 `09` 里工具自述"受限地区不可用"）。
- Pendle 限价单的手续费、maker 激励（文档页 404）。
- Pendle API 返回的 `feeRate` 字段的确切含义（推测是年化费率档）。
- Boros 保证金公式（API 有 `kIM`、`kMM`、`marginFloor`，但公式未核实），所以 2.1、2.2 的资金回报率算不出来。
- Boros 价差市场的浮动腿是否严格等于两所资金费之差、结算时点是否一致；API 的 `floatingApr` 口径（Bybit HYPE 与 HL HYPE 都显示 10.95%）。
- Boros maker 激励的预算、区间和当前在激励的市场。
- sUSDe 当前链上的冷却时长（`cooldownDuration` 实际值），以及动态冷却实施后的折价统计。
- Origin ARM 的 TVL、实际年化和报价。
- ezETH、rsETH 当前是否有相对协议汇率的折价（只拿到对 WETH 的价格比 1.0895、1.0838，没取协议汇率）。
- Morpho Midnight、Term、TermMax 的当前固定利率，以及它们和 Pendle PT 之间的利差。
- Exponent、RateX、Spectra 的费率和 API。
- "Pendle Loop"是否 Pendle 官方产品；"Pendle V3"的说法（BlockEden 2026-04 文章，未打开）。
- Hyperliquid 当前是否有在挂的 Hyperps；Binance、Bybit、OKX 盘前产品对中国大陆用户的可用性。
- Whales Market 的累计成交（1.45 亿与 3.3 亿冲突）、质押折扣与推荐返佣细节。
- Polymarket FDV 盘的成交统计口径（LAPTOP 系列 71 万与 458 万冲突）。
- Liquity V2 的历史赎回量和赎回者集中度；Felix、Nerite、Quill 的赎回 bot 竞争情况。
- crvUSD PegKeeper 调用的实际收益与调用者分布。
- Kelp rsETH 被盗数量：116,500（多数来源）与 152,577（LlamaRisk 口径）冲突；"5-26 恢复全额背书"只见于二手报道。
- 2025-07 前后 stETH 循环因 WETH 借款利率飙升而亏损、退出队列 9 天的事件：Blockworks 原文 403，未打开。
- X、Discord 上需要登录才能看的内容一律没覆盖。

**对抗审查记录**（作者站在反方攻击本文结论）：
- 攻击"Boros 内部价差是套利"：如果价差市场的浮动腿不等于两条单所腿之差，这三腿组合就不是锁定收益。**没撑住**，已在 2.1 风险里写明并降级为"待核实"；评分只给中等。
- 攻击"年化价差很大"：把每个年化数字换成持有期并扣掉双边结算费后，多数只剩几个基点。**已修**：2.1、2.2 都给了持有期净额。
- 攻击"BOLD 0.9955 说明有利可图"：按 0.5% 最低赎回费算毛收益是 −0.05%，说明 bot 已经把价格压在地板上，个人并没有现成的利润。**已改写**成"竞争证据"。
- 攻击"sUSDe 折价是免费的钱"：Origin 用 Aave USDe 利率当报价门槛，均衡收益约等于货币市场利率加风险溢价，并且冷却期内承担 Ethena 尾部风险。**已在 2.3 写明**。
- 攻击"循环仓位容易被清算，所以清算机会多"：2026 年最大的 LRT 事故里，Aave 的清算引擎根本没启动，因为预言机按汇率报价。**撑住**：2.6 改为"清算主要来自 PT 折现率上调和长期负利差，频率低"。
- 攻击数据可靠性：Boros 和 Pendle 的数字都是单一时点快照；DefiLlama 的 TVL 口径在不同端点之间有差异（Pendle 父级 10.18 亿包含 Boros，V2 单独 10.11 亿）。**未完全解决**：结论只用于说明"存在"和"量级"，不用于推断频率。

---

## 5. 来源列表

- S1 DefiLlama 全量协议快照（作者 2026-11-12 约 10:30 UTC 拉取，经 r.jina.ai）：https://api.llama.fi/protocols ；单协议 TVL：https://api.llama.fi/tvl/pendle 、https://api.llama.fi/tvl/boros 、https://api.llama.fi/tvl/spectra-v2 、https://api.llama.fi/tvl/napier 、https://api.llama.fi/tvl/notional-v3 、https://api.llama.fi/tvl/ipor-derivatives
- S2 DefiLlama Yield 分类页（2026-11-12）：https://defillama.com/protocols/yield
- S3 Pendle API（作者 2026-11-12 11:00 UTC 拉取）：在挂市场 https://api-v2.pendle.finance/core/v1/1/markets/active （以及 42161、56、8453、999、9745）；市场详情 https://api-v2.pendle.finance/core/v2/1/markets/0x47ad2cd1dd15739a7a035b9d3b7828d916fef77e/data （sUSDe）、…/0xd44f2630260ff3805d7cb317d4f6740b0044c408/data （siUSD）、…/0x9c560ebaf78e596cbcc27411d633a74d628dd7dc/data （sUSDS）、…/0x34280882267ffa6383b363e278b027be083bbe3b/data （wstETH）
- S4 Pendle 费用文档：https://docs.pendle.finance/pendle-v2/ProtocolMechanics/Mechanisms/Fees ；sPENDLE：https://docs.pendle.finance/pendle-v2/ProtocolMechanics/Mechanisms/sPENDLE
- S5 Pendle API 概览（限速与付费档）：https://docs.pendle.finance/pendle-v2-dev/Backend/ApiOverview
- S6 Pendle 限价单（搜索摘要）：https://docs.pendle.finance/Developers/LimitOrder/CreateALimitOrder ；https://docs.pendle.finance/pendle-v2/Developers/LimitOrder/Overview （作者访问时 404）
- S7 Pendle Q3 2026 TVL（Crypto Briefing）：https://cryptobriefing.com/pendle-q3-tvl-rises-43-percent-rwa/
- S8 Boros Open API 市场列表（作者 2026-11-12 11:08 UTC 拉取，三页共 245 个市场）：https://api-boros.pendle.finance/apis/v1/markets
- S9 Boros 费用文档：https://docs.pendle.finance/boros-docs/boros-systems/fees
- S10 Boros maker 激励：https://docs.pendle.finance/boros-dev/Mechanics/Incentives
- S11 Boros SDK：https://docs.pendle.finance/boros-dev/Backend/sdk
- S12 Pendle arbitrage-with-crossex：https://github.com/pendle-finance/arbitrage-with-crossex （见 `09`）；Boros 价差市场：https://cryptobriefing.com/boros-launches-funding-rate-spread-markets/ （见 `04`）
- S13 Spectra 费用：https://docs.spectra.finance/tokenomics/fees ；Spectra AMM：https://dev.spectra.finance/technical-reference/spectras-automated-market-makers/rate-adjusted-stableswap-pools ；Curve 博客：https://news.curve.finance/spectra-finance-a-curve-ecosystem-success-story/
- S14 Exponent：The Block 2026-04-30 https://www.theblock.co/post/399630/solana-yield-exchange-exponent-funding-multicoin-capital ；v2：https://www.valuethemarkets.com/cryptocurrency/news/exponent-finance-launches-major-v2-upgrade-with-automation-and-enhanced-features
- S15 RateX：https://www.nftgators.com/ratexs-solana-based-leveraged-yield-dex-hits-record-42m-tvl/
- S16 Morpho Midnight：The Block 2026-07-21 https://www.theblock.co/post/409062/morpho-midnight-fixed-rate-lending-protocol-base-onchain-credit-markets ；Ethereum 扩展 https://thedefiant.io/news/defi/morpho-expands-fixed-rate-midnight-markets-to-ethereum ；文档 https://docs.morpho.org/learn/concepts/midnight/
- S17 Term Finance：https://blockworks.co/news/term-finance-fixed-term-lending-protocol ；TermMax（Chainwire 2026-08-27）：https://chainwire.org/2026/08/27/yzi-labs-backs-termmax-to-advance-on-chain-bond-market-infrastructure/
- S18 Notional Exponent：https://blog.notional.finance/introducing-notional-exponent
- S19 Rho X：https://www.rho.trading/blog/rhox-is-launched ；资金费期货：https://www.marketsmedia.com/rho-funding-index-and-rho-funding-futures-launch
- S20 DELV 关闭：https://yespress.io/delv
- S21 Sense 关闭：https://medium.com/sensefinance/sunsetting-sense-and-releasing-it-into-the-ether-cd8c8e1731ad ；Yield Protocol：https://blockworks.co/news/yield-protocol-defi-project-shutter-fixed-rate-platform
- S22 Voltz / Reya：https://blog.reya.network/https-blog-reya-network-voltz-token-allocation-guide
- S23 LlamaRisk：sUSDe 动态冷却（2026-03-16）：https://governance.aave.com/t/llamarisk-insights-ethena-susde-dynamic-cooldown/24305 ；提案报道：https://thedefiant.io/news/defi/ethena-proposes-replacing-7-day-susde-unstaking-period-with-dynamic-cooldown ；Ethena 质押函数：https://docs.ethena.fi/solution-design/staking-usde/staking-key-functions
- S24 Origin sUSDe ARM：https://docs.originprotocol.com/automated-redemption-manager-arm/susde-arm
- S25 Ethena USDe 条款与铸赎：https://docs.ethena.fi/resources/usde-terms-and-conditions ；https://docs.ethena.fi/resources/usde-mint-user-agreement
- S26 USDe 2025-10-10 Binance 脱锚：21Shares https://www.21shares.com//research/why-did-ethenas-stablecoin-remain-stable-onchain-but-depegged-on-binance ；Galaxy https://www.galaxy.com/insights/research/cryptos-flash-crash-liquidation-binance-adl-auto-deleveraging
- S27 Resolv USR：The Block 2026-03-22 https://www.theblock.co/post/394582 ；Cointelegraph https://cointelegraph.com/news/resolv-says-no-assets-lost-as-defi-partners-respond-to-usr-depeg
- S28 DefiLlama coins 现价（作者 2026-11-12 10:52 到 11:11 UTC 拉取）：https://coins.llama.fi/prices/current/ethereum:0xae7ab96520de3a18e5e111b5eaab095312d7fe84,ethereum:0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2,ethereum:0x35fa164735182de50811e8e2e824cfb9b6118ac2,ethereum:0xbf5495efe5db9ce00f80364c8b423567e58d2110,ethereum:0xa1290d69c65a6fe4df752f95823fae25cb99e5a7,ethereum:0x4c9edd5852cd905f086c759e8383e09bff1e68b3,ethereum:0x6440f144b7e50d6a8439336510312d2f54beb01d,ethereum:0xf939e0a03fb07f59a73314e73794be0e57ac1b4e,ethereum:0x66a1e37c9b0eaddca17d3662d6c05f4decf3e110
- S29 Kelp rsETH 事故：Aave 事故报告（2026-04-20）https://governance.aave.com/t/rseth-incident-report-april-20-2026/24580 ；Glassnode https://research.glassnode.com/anatomy-of-a-liquidity-freeze/ ；The Block https://www.theblock.co/post/400315/aave-liquidates-kelp-dao-attackers-remaining-rseth-positions
- S30 Aave PT 上架：LlamaRisk PT-srUSDe-22OCT2026（2026-06-16）https://governance.aave.com/t/direct-to-aip-onboard-strata-srusde-22oct2026-pt-tokens-to-v3-core-instance/25113/3 ；PT-sUSDe 5 月到期（搜索摘要）https://governance.aave.com/t/direct-to-aip-onboard-usde-susde-may-expiry-pt-tokens-on-aave-v3-core-instance/23882/3 ；Plasma 6 月到期（搜索摘要）https://governance.aave.com/t/direct-to-aip-onboard-usde-susde-june-expiry-pt-tokens-on-aave-v3-plasma-instance/24304/3
- S31 Morpho 清算：https://docs.morpho.org/learn/concepts/liquidation.md ；pre-liquidation：https://github.com/morpho-org/pre-liquidation
- S32 Euler 清算：https://docs.euler.finance/concepts/risk/liquidations ；Dutch Liquidation Analysis：https://docs.euler.finance/Dutch_Liquidation_Analysis.pdf
- S33 Liquity V2 赎回：https://docs.liquity.org/v2-faq/redemptions-and-delegation
- S34 Felix：https://www.dextools.io/tutorials/what-is-felix-hyperliquid-feusd-lending-guide-2026 ；https://defillama.com/stablecoin/felix-feusd ；Three Sigma 审计：https://threesigma.xyz/case-studies/lending/felix-protocol
- S35 crvUSD PegKeeper：https://docs.curve.finance/crvUSD/pegkeepers/PegKeeperV2 ；frxUSD 提案：https://gov.curve.finance/t/add-frxusd-crvusd-to-pegkeepers-with-3m-debt-ceiling/10738
- S36 Lido 提款：https://lido.fi/how-lido-works/withdrawals ；退出队列（2026-10）：https://cryptobriefing.com/ethereum-exit-queue-eases-metamask-exits/ ；队列建模：https://cryptoslate.com/lidos-new-reserve-power-could-reshape-steth-withdrawal-waits-when-the-buffer-is-tight/ ；Arkham 2026-07：https://info.arkm.com/research/ethereum-validator-exit-queue-clears-to-zero-signaling-strong-staking-conviction
- S37 Treehouse：https://www.treehouse.finance/blog/teth-turns-one ；https://docs.treehouse.finance/protocol/overview/key-terms ；Blockmedia（2026-10）：https://www.blockmedia.co.kr/archives/1156820
- S38 Whales Market 文档：费用 https://docs.whales.market/pre-market/platform-fees.md ；结算 https://docs.whales.market/pre-market/settlement-rules.md ；受限地区 https://docs.whales.market/additional-document/regulatory-and-compliance-constraints.md ；概览 https://docs.whales.market/ ；成交量说法 https://www.datawallet.com/crypto/what-is-whales-market
- S39 Rumpel 并入 0x（2026-03-02）：https://0x.org/post/rumpel-joins-0x
- S40 Polymarket FDV 盘：https://tech-insider.org/hunter-biden-laptop-fdv-1b-polymarket-odds/ ；https://www.frenzycap.com/predictions/event/polymarket/felix-fdv-above-one-day-after-launch ；https://www.frenzycap.com/predictions/event/polymarket/opensea-fdv-above-one-day-after-launch
- S41 Hyperliquid Hyperps：The Block（MON，2025-10-08）https://www.theblock.co/post/373750/hyperliquid-lists-hyperps-monad-token ；XPL https://www.theblock.co/post/367929/plasmas-xpl-token-trades-above-4-5-billion-fully-diluted-valuation-in-pre-markets ；LIT https://cryptobriefing.com/lit-token-pre-market-airdrop
- S42 Renzo ezETH 2024 脱锚：https://blockworks.co/news/renzo-liquid-staked-eth
- S43 Spectra Yearn 策展报告：https://curation.yearn.fi/report/spectra-finance/
