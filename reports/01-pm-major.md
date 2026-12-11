# 预测市场·主流场所（Polymarket、Kalshi）及其内部与跨所套利

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-11（所有数字均标注数据日期，来源编号见第 5 节）。
> 一句话结论：两家头部预测市场在 2026 年都改成了“taker 按 p×(1−p) 曲线收费、maker 免费或拿返佣”的结构，还新增了 RFQ 串关和永续合约。所以对 1 千到 5 万美元的个人 bot 来说，赚钱的方向已经从“吃价差的纯 taker 套利”（基本被费率、taker 延迟和 TWAP 结算堵死）转向“挂单做市 + 领奖励/返佣 + 有选择地做 NegRisk 和逻辑相关的组合套利 + 给串关报价”。Kalshi 的大部分补贴只给美国用户，Kalshi 永续也只对美国开放。非美国个人的主战场是 Polymarket 国际站（预测市场、Combos、Perps）。

---

## 0. 读前必看：评估口径与关键假设

- 评估口径（调研设定）：个人、无美国身份、资金 1 千到 5 万美元、能写代码。场所不会因为准入受限就被删掉，只是如实记下准入条件。
- **[假设]** 我不知道读者的实际居住地。Polymarket 的限制名单里没有中国大陆（CN），新加坡（SG）、台湾（TW）、英国（GB）在 close-only 名单上（来源 S11，2026-11-11）。Kalshi 的限制名单包含中国、新加坡、台湾、英国、加拿大、印度（S33，2026-10-19）。所以“能不能同时在 Polymarket 和 Kalshi 开户”完全取决于居住地。下文凡是涉及 Kalshi 的机会，都默认“读者所在地不在 Kalshi 限制名单内”；如果在名单内，这类机会直接不可做。
- **[声明]** 用 VPN 绕开地理封锁违反两家平台的服务条款，可能导致资金冻结。本文不把它当成可行路径。
- 费率公式统一用纯文本：Polymarket 每份的 taker 费 = rate × p × (1 − p)；Kalshi 每张的 taker 费 = 0.07 × P × (1 − P)，向上取整。p=0.5 时，系数 0.07 对应每份 1.75 美分。

---

## 1. 场所与产品清单

> “规模”一列的口径不统一：notional（按 1 美元面值计）、现金和 OI 混在一起，已逐条注明。同一指标来源冲突时，两个数都写。

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| **Polymarket 国际站（Predictions）** | 二元/多结果预测市场 | Polygon；抵押品 pUSD（2026-04-28 起取代 USDC.e） | 活跃。2026-11-23 起新市场分批迁到 Protocol V2 | OI ≈ 6.31 亿美元，TVL ≈ 3.13 亿美元，近 30 天费用 ≈ 1.147 亿美元，近 24 小时费用 ≈ 348 万美元（DefiLlama API，2026-11-11）。国际站单周成交 9.641 亿美元（2026-09-21~27，DeFi Rate）；2026-08 下旬某周 12 亿美元（Galaxy） | taker：rate × p × (1−p)，rate 按类目取值：Crypto 0.07，Sports 0.05（2026-07-10 起由 0.03 上调），Economics/Culture/Weather/Other 0.05，Politics/Finance/Tech/Mentions 0.04，Geopolitics 0，Combos 0.05。maker 0 费，并按市场拿 taker 费的 15–25% 作返佣 | 链下撮合、链上结算的 CLOB。split/merge 用 CTF；多结果事件用 NegRisk（可 convert）。结算：UMA MOOV2（一般事件）或 Chainlink TWAP（加密涨跌） | CLOB REST/WS、Gamma、Data API v2、PolyBolt 价格 WS，官方 TS/Python SDK；合约可直接调用 split/merge/convert/redeem | 历史上靠钱包即可交易，未核实 2026 年是否对国际站强制 KYC。OFAC 地区完全封锁；US、GB、FR、DE、IT、SG、TW、TH、AU、BR 等 36 个地区及加拿大 4 省为 close-only；名单里没有 CN | S1 S2 S3 S8 S10 S11 S41 S42 |
| **Polymarket US**（QCEX，CFTC DCM） | 受监管预测市场 | 中心化，美元 | 活跃（2025-12 上线，2026-05 取消 waitlist） | 2026-10 成交 147.7 亿美元（DeFi Rate notional），另有来源称“近 100 亿美元月度新高”（冲突）；2026-10 超过 7400 万笔，月活约 47.8 万；2026-03 仅 2.559 亿美元 | 2026-07-01 起与国际站同一套类目系数（0.04/0.05/0.07，Geopolitics 0），maker 0 费；月 taker 量超过 25 万美元可领周返佣。另有来源称 maker 返 1.25%（2026-04，冲突、未核实） | 中心化订单簿；Combos 于 2026-08 beta | 有（polymarket.us/developers，Ed25519 签名），细节未核实 | 仅限美国人，需 KYC；对本文假设的“无美国身份”不可用 | S40 S45 S46 S38 |
| **Polymarket Combos**（串关） | 多腿组合头寸，RFQ 报价 | Polygon，Protocol V2 组合头寸（ERC-1155） | 国际站 2026-06 起提供；US 站 2026-08 beta（最多 10 腿） | US beta 期 740 万美元、16,173 笔（2026-08）；部分周超过 US 站活动的 50%（Cryptobriefing，2026-10） | 请求方（taker）按 0.05 系数付费；Combos 的 maker 返佣为 0% | RFQ 流程：用户请求 → 做市商 400ms 内报价 → 用户 10 秒内接受 → 可选 Last Look（1 秒）。某条腿 50/50 结算时，该腿按 0.5 计入乘积 | Combos RFQ API/WS，有 OpenAPI 与 AsyncAPI；任何 Polymarket 账户都可做 quoter。Last Look 需约 2,500 美元 Combo 名义量并与官方建立沟通 | 同国际站 geoblock | S6 S7 S40 S47 |
| **Polymarket Perps** | 永续合约（加密、股票、指数、商品、外汇） | 混合式：链下撮合，Polygon 托管与结算，定期提交 state root | 2026-08-01 早期访问，2026-09-03 公开；88–89 个市场 | OI ≈ 1.119 亿美元（DefiLlama，2026-11-11）；10 月成交约 18.6 亿美元，10/31 OI 1.077 亿美元，5/6 以来累计 183.8 亿美元（CoinPerps） | 30 天量低于 100 万美元时 taker 4bps、maker 1.25bps；量达 10 亿美元及以上时 taker 2bps、maker −0.5bps（返佣）。builder 可加收最多 10bps | 订单簿；资金费每小时结算，上限 ±4%/小时；全年 24/7 交易，标的休市时切换 index 的 feed 组；有保险基金和 ADL | Perps REST/WS，有 OpenAPI | 美国用户被导向 Polymarket US（US 站无 perps）；其余地区按 geoblock | S13 S14 S15 S16 S42 S43 S44 S64 |
| **Kalshi**（事件合约） | 受监管预测市场（CFTC DCM+DCO） | 中心化，美元（可加密入金） | 活跃 | 2026-10 成交 981.5 亿美元，占 DeFi Rate 统计的 8 家场所的 81.3%（notional）；其中 10 月成交的 67.6% 来自橄榄球季串关（blockchain.news） | taker：0.07 × C × P × (1−P)，向上取整，50 美分时每张 1.75 美分。maker：0.0175 系数，只对费率表列出 maker multiplier 的系列收（大量体育系列为 1）；部分系列费率为 0；2026-07-07 版 | 中心化 CLOB + RFQ；按合约规则结算（加密用 CF Benchmarks 60 秒均价） | REST/WS/FIX，分 Read/Write 令牌桶；Basic 档 Write 100 tokens/s（约 10 单/s） | 必须 KYC。国际用户可用，但 55 个国家受限（含 CN、SG、TW、GB、CA、IN、FR、IT、AU 等）。国际用户只能用借记卡、电汇（最低 1,000 美元）或加密货币入金；**非美国用户不能领 LIP 奖励** | S27 S28 S31 S32 S33 S38 S39 |
| **Kalshi Combos（MVE 串关）** | RFQ 多腿组合 | 中心化 | 活跃 | 串关成交从 2026-05 的 47.7 亿美元涨到 2026-07 的 137.8 亿美元；2026-04 约占 Kalshi 总量 22%（二手来源） | 2026-08-20 起向 maker 收费（具体费率未查到）；Sportico 统计 2026-01~04 的串关 hold 费前约 10%、含费约 15%（二手） | RFQ 向所有 maker 广播；串关属 HVM：确认窗口 3 秒、执行计时 1 秒 | RFQ REST/FIX/WS | 同 Kalshi | S29 S47 S48 |
| **Kalshi Perps** | 永续（以加密为主，后来扩展） | 中心化，CFTC 监管保证金账户 | BTCPERP 于 2026-05-29 获批、2026-06-03 上线；截至 2026-10-19 共 28 个市场 | 上线前两周成交 55 亿美元（Bloomberg 转引） | 0 档 taker 12bps、maker 5bps；最高档 taker 2.6bps、maker 0.6bps（按 30 天 perps+预测合计量分档） | 订单簿；资金费每 8 小时调整（官方公告） | 单独的 Perps API 令牌桶 | **只对通过身份验证并开立保证金账户的美国会员开放** | S27 S33 S37 |
| **UMA Optimistic Oracle（MOOV2）** | 结算基础设施 | Polygon（UMA DVM 在以太坊） | 活跃；2025-08 起只有白名单地址能提案 | 白名单提案者占 96% 的提案，准确率 99.7%（UMA，2025 年数据） | 提案保证金一般 750 pUSD；挑战期 2 小时 | 乐观提案 → 挑战 → 第二轮 → DVM 投票。有争议时总共约 4–6 天 | UMA Oracle Portal；Polymarket 的 `/v2/resolutions` 提供预计结算时间 | 任何人都能发起争议；提案需白名单或委托白名单地址 | S10 S17 S51 |
| **Polymarket Protocol V2 / v2 Oracle** | 新头寸系统与新预言机 | Polygon | 2026-11-23 第一阶段（部分加密 5m/15m 与天气），11-24 第二阶段，12-01 第三阶段（体育） | — | 同上 | ExchangeV3、PositionManager、Router、NegRiskModule；文档提到 “Polymarket v2 oracle 的 liveness 窗口” | 需要新的签名域 “3” 和新的授权目标 | 同国际站 | S9 S17 |
| **Robinhood 预测市场 / Rothera** | 券商入口 + 自有交易所（前身 MIAXdx/LedgerX，与 Susquehanna 合资） | 中心化 | 活跃；Rothera 自 2026-05 下旬开始承接部分市场，同时仍路由到 Kalshi 和 ForecastEx | Q2 2026 Rothera 处理 35 亿张合约、营收 1700 万美元；Robinhood 预测市场 Q2 营收 1.56 亿美元（二手，未核实） | 未查到最新官方费率 | 券商下单，交易所撮合 | 无公开第三方交易 API（未查到） | 仅美国 | S52 |
| **Coinbase 预测市场** | 券商入口（路由到 Kalshi） | 中心化 | 2026-01-28 覆盖美国 50 州 | 未查到单独成交量 | Kalshi 费率加上 Coinbase 的加价（未核实） | 路由到 Kalshi 订单簿 | 无独立 API，可直接用 Kalshi API | 仅美国 | S53 |
| **Crypto.com OG / CDNA** | 自有 DCM+DCO，另开独立 App OG | 中心化 | 活跃；同时给 FanDuel、DraftKings、Underdog 供应合约 | 2026-10 Crypto.com/Nadex 成交 21.9 亿美元（DeFi Rate） | 未查到 | 自营交易所 | 未查到公开 API | 以美国为主；海外可得性不明 | S38 S54 |
| **Interactive Brokers ForecastEx** | DCM（ForecastTrader） | 中心化 | 活跃 | 2026-10 成交 1440 万美元（DeFi Rate） | 1 美分费用直接计入价格（YES+NO=1.01）；ForecastEx 从抵押品利息里扣 50bps，其余利息付给持仓者 | 订单簿 | 通过 IBKR API（未核实是否开放给事件合约） | 多个来源称仅限 IBKR LLC 美国客户 | S38 S55 |
| **PredictIt**（Aristotle） | 政治预测市场（CFTC 无异议函） | 中心化 | 活跃；2025–2026 年放宽限额 | 未查到 2026 年成交量 | 盈利部分收 10%；提现费 5% 或“2026-09-23 起免费”（来源冲突） | 订单簿 | 无官方交易 API（未核实） | 美国为主；单合约持仓上限 3,500 美元 | S56 |
| **DraftKings Predictions / DKeX（原 Railbird）** | 券商入口 + 自有 DCM | 中心化 | 2025-12 上线，覆盖 38 州（其中 17 州有体育）；DKeX 2026-05-22 起提交合约 | 未查到 | 未查到 | 路由到 CME、Crypto.com 和 DKeX | 未查到 | 仅美国 | S57 |
| **FanDuel Predicts（与 CME 合资）/ CME 事件合约** | 券商入口 + CME 交易所 | 中心化 | 2025-12 上线，2026-01 覆盖 50 州（体育仅 18 州） | CME 事件合约 Q2 2026 日均成交超过 400 万张，交易账户 14 万（二手） | 未查到官方表 | CME 撮合，FCM 清算 | 通过 FCM | 仅美国 | S57 S58 |
| 名单外新发现：**Novig、Underdog Exchange、ProphetX、Gemini Titan** | 美国受监管体育/事件交易所 | 中心化 | 活跃 | 2026-10：Novig 32.7 亿、Underdog 19.8 亿、ProphetX 3.063 亿、Gemini 4210 万美元（DeFi Rate） | 未查到 | 交易所或券商 | 未查到 | 仅美国 | S38 |

**已死或已退役（记一笔）：**
- Polymarket CLOB v1 与 USDC.e 抵押：2026-04-28 硬切换到 CLOB v2 + pUSD，旧订单不迁移，v1 签名订单失效（S3）。
- Polymarket CLOB v1 Neg Risk Adapter（0xd91E…5296）：2026-07 弃用，旧适配器的 redeem 保留到 2026-07-17（S3）。
- Polymarket Data API v1：2026-11-02 退役，accounting snapshot 无替代（S3）。
- Polymarket RTDS 参考价格流：2026-09-15 起变成 legacy，由 PolyBolt 取代（S3）。
- Polymarket 早期 FPMM（AMM）做市：多年前已被 CLOB 取代（背景知识，未在本轮重新核实日期）。
- Kalshi LIP：帮助中心写的结束日期是 2027-01-01，此前 CFTC 文件写 2026-09-01（冲突，见第 4 节）；无论哪个日期，都对非美国用户无效。

---

## 2. 套利与类做市机会

> 每条依次写：机制、证据与数字、资金与基础设施、竞争、风险、补贴、来源。

### 2.1 Polymarket 流动性奖励 + maker 返佣做市（长尾、低竞争市场）〔id: pm-lp-rewards-1〕

**机制**
- 腿一：在设了 `rewards_config` 的市场里，围绕“按尺寸截断后的中间价”，在 `max_spread`（单位美分）内同时挂 YES 买单和 NO 买单（等价于在 YES 上同时挂买和卖）。
- 腿二：被动成交后，用 merge（YES+NO 换回 1 pUSD）或反向挂单平掉库存。
- 收入有三块：(a) 价差；(b) 流动性奖励，评分 S = ((v − s)/v)² × b，每分钟随机采样一次，每天最多 1,440 次采样，双边深度取 min；中间价在 [0.10, 0.90] 之外时只有双边挂单才计分；(c) maker 返佣，等于同一市场 taker 费池的 15–25%，按 fee-equivalent 加权分配。
- 价差为什么会出现：长尾市场没有专业做市商，盘口宽、深度薄，官方用奖励补贴报价。

**证据与数字**
- 用公开 API 部分扫描 `GET /rewards/markets/multi`（2026-11-11，扫了 14,500 个市场后因 SSL 中断）：2,536 个市场 `rate_per_day > 0`，日奖励合计约 27,931 美元。分布：2,170 个市场低于 10 美元/天，268 个在 10–50 美元，71 个在 50–200 美元，23 个在 200–1000 美元，4 个不低于 1000 美元（S36，作者自测；奖励期有效性未逐条核对，是部分样本的下界）。**结论：大多数市场的奖励很薄，钱集中在少数热门市场。**
- 阶段性大额奖励：March Madness 加了 200 万美元以上（2026-03，订单需在盘口停留至少 3.5 秒）；加密 TWAP 过渡期在 2026-08 加了 100 万美元（已结束）（S3 S4）。
- 15 分钟加密市场 2026-02-02~08 一周：全部 maker 合计净赚 728,501 美元（费前），taker 净亏同额；有钱包 maker 占比 100%、横跨 2,000 多个市场（Telonex，S22）。这说明“当 maker”在结构上占优。
- 开源实现 warproxxx/poly-maker（2026-11-11 时 1,527 星）按“预期奖励 + 返佣 − 波动与价差风险”给政治市场排序；作者明确警告“在 Polymarket 做市竞争激烈，可能亏钱”（S59 S63）。

**资金与基础设施**
- 1 千美元即可起步，因为每个市场有 `rewards_min_size`（例如 100 份）。5 万美元可以铺 20–50 个长尾市场。
- 需要：WS 订阅订单簿与用户成交、批量下单和撤单、HeartBeats API（2026-01 新增，断线自动撤单）、post-only（2026-01 新增）。Standard 档限速是下单 40 tokens/s、撤单 80 tokens/s；30 天量 10 万美元以上的 Silver 档是 200/400（S12）。
- 需要一台低延迟 VPS，但不必做 HFT。

**竞争**
- 热门市场（大选、NBA、加密）被专业做市商占满，分到的奖励被稀释。
- 长尾市场竞争低，但单个市场奖励只有几美元到几十美元一天，要靠铺量。

**风险**
- 新闻跳变时被单边吃：逆向选择是最大亏损来源。
- 临近结算时库存押在单一结果上。
- 奖励参数随时可改；中间价越过 0.10 或 0.90 后单边挂单不计分。
- 体育市场开赛后有 taker 延迟，最小挂单时长等于这个延迟（S4）。
- Protocol V2 迁移期（2026-11-23 起）奖励计分可能出问题，官方把“奖励计分正确”列为推进下一阶段的条件（S9）。

**补贴**：有，即流动性奖励 + maker 返佣（Geopolitics 类为 0 费，所以也没有返佣）。

**来源**：S3 S4 S2 S12 S22 S36 S59 S63

---

### 2.2 NegRisk 多结果市场再平衡（YES 合计不等于 1、NO 篮子、convert）〔id: pm-negrisk-2〕

**机制**
- 互斥且穷尽的多结果事件里，所有 YES 价格之和应等于 1。
  - 合计小于 1 时，买入全部 YES，持有到结算，保底拿回 1。
  - 合计大于 1 时，先 split 再卖出 YES；或者买 NO 后用 NegRisk 的 convert 把 1 份 NO 换成其余每个结果各 1 份 YES。
- 为什么会出现：每个结果是独立订单簿，流动性分散；新闻冲击时各腿重新定价不同步；还有长尾低概率结果的定价缺口。

**证据与数字**
- Saguillo 等（AFT 2025 / arXiv 2508.03474），样本是 2024-04-01 至 2025-04-01 期间结算的市场：
  - 共 1,578 个 NegRisk 市场，662 个至少出现过一次机会。
  - 多结果类已实现利润：买 YES 1,109.2 万美元，卖 YES 61.2 万美元，**买 NO 1,730.7 万美元**，卖 NO 0.4 万美元，合计约 2,902 万美元。全部类型合计 3,958.8 万美元。
  - 利润最高的地址 200.96 万美元（4,049 笔）；前 10 名每个都在 38 万美元以上（S23）。
- 作者自述的局限：价格用成交均价估算，会低估实际利润；没扣机会成本；只统计严格依赖的情形。

**费后门槛（2026 费率下自算）**
- 以 taker 身份买完整篮子，总费用 = rate × Σ p_i × (1 − p_i) = rate × (Σp_i − Σp_i²)。
- 例：Politics 类 rate=0.04，篮子合计 0.96，其中一腿 0.5、其余是小概率，Σp² 约 0.27，费用约 0.04 × 0.69 ≈ 2.8 美分。所以合计大约要低于 0.97 才回本（还没算资金占用）。
- 用 maker 挂单分腿建仓可以把费用降到 0，代价是腿风险。

**资金与基础设施**
- 篮子需要的资金等于腿数 × 份数 × 价格，并锁到结算。1–5 万美元可以同时做几十个小事件。
- 需要：全市场扫描 Gamma/CLOB，事件内多腿同时下单（批量接口最多每批 15 单，未在本轮复核），调用 NegRiskAdapter 或 Protocol V2 的 Router/NegRiskModule 做 convert。

**竞争**
- 大事件（美国大选、NBA 冠军等）上很激烈：头部地址动辄几千笔交易，有明显的 bot 特征（S23）。
- 中小事件和临时冒出的新结果（augmented neg risk）上竞争较低。

**风险**
- 腿风险：只成交一部分时，留下裸方向头寸。
- augmented NegRisk 里 “Other” 的定义会随占位结果被命名而变化，官方明确建议不要交易 Other 和未命名的占位结果（S8）。
- 50/50 结算、UMA 争议延迟 4–6 天（S10）。
- 资金锁定的机会成本：例如 2 美分 / 96 美分、锁 30 天，约每月 2.1%，单利年化约 25%，但会被资金周转率限制。
- 费率还在变：Sports 系数 2026-07-10 从 0.03 升到 0.05（S3）。

**补贴**：taker 返佣阶梯（30 天加权量 2,000 美元以上返 3%，1,000 万美元以上返 50%），只给付了费的 taker 成交（S5）；用 maker 腿还能拿 maker 返佣。

**来源**：S23 S8 S10 S5 S1 S3

---

### 2.3 Polymarket Combos RFQ 报价做市〔id: pm-combos-rfq-3〕

**机制**
- 当串关报价方：根据各腿 CLOB 中间价和相关性模型算出组合公允价，加上利润后在 400ms 内报出可成交价。
- 被选中后，有两种办法控风险：在各腿 CLOB 上部分对冲；或者在大量互不相关的组合上靠分散化持有。
- 为什么有利润：散户串关的需求方愿意付出明显高于公允价的溢价（体育博彩里的 parlay 抽水逻辑）；同场相关性的定价又很难，懂定价的报价方少。

**证据与数字**
- Kalshi 串关 hold：2026-01~04 费前约 10%，含费约 15%（Sportico 数据，经搜索结果转引，二手，S48）。
- Kalshi 10 月成交的 67.6% 是橄榄球季串关（S39）。
- Polymarket US 串关在部分周超过活动量的 50%（S40）。
- 国际站 Combos 2026-06 上线，没查到独立成交量数据。

**资金与基础设施**
- 报价需要占用 pUSD：用抵押品买 NO 来满足用户买 YES。有些组合头寸之间无法直接 merge，资金会被锁住，可以用 Collateral Return 接口释放（S6）。
- 1–5 万美元可以做小额报价；需要 400ms 内响应的 RFQ WS 客户端，以及按腿实时取价。
- Last Look 门槛约 2,500 美元 Combo 名义量，并需与官方建立联系（S6）。

**竞争**
- Kalshi 侧是 SIG 这类机构；Polymarket 国际站 Combos 较新，报价方数量未查到。**[假设]** 竞争暂时比 Kalshi 低。

**风险**
- 相关性定价错误，尤其是同场串关。
- 请求方逆向选择：职业玩家专挑你报错的组合。
- 没有 Last Look 时报价就是硬承诺；被拒率过高会受影响（文档说会跟踪接受率）。
- 50/50 腿让 YES 的赔付打折（S7）。
- Combos 的 maker 返佣为 0%。

**补贴**：无（Combos 的 maker 返佣 0%）；请求方按 0.05 系数付 taker 费。

**来源**：S6 S7 S1 S39 S40 S48

---

### 2.4 Polymarket Perps 流动性奖励做市 + 跨所资金费率/基差对冲〔id: pm-perps-lp-4〕

**机制**
- 腿一：在 Polymarket Perps 的冷门市场上，在中间价 5–20bps 内双边挂单，拿每日奖励池和价差。
- 腿二：在 Hyperliquid、Binance 等外部永续上对冲净库存。
- 也可以做资金费差：Polymarket 资金费每小时结算，溢价按 1,000 名义量冲击价采样，非加密市场 scale 只有 0.5，与外部场所的 8 小时资金费节奏不同，容易出现差额。
- 股票、商品类 perps 在标的休市时照常交易，index 切到 overnight/weekend 的 feed 组，周末溢价和开盘跳空会留下价差。

**证据与数字（S14，2026-11-11）**
- 奖励池每天 **75,000 美元，平均分给所有活跃市场**；按 88–89 个市场算，每个市场约 840 美元/天（自算）。新上市市场首日额外 1,000 美元。
- 资格：账户需占过去 7 天该市场 maker 成交量的 1% 以上（maker share 上限按 25% 计）。
- 评分：raw_score = maker_score^0.35 × active_liquidity_score^0.65 × uptime。只统计中间价 20bps 内的挂单，权重 5bps 内 1.0、5–10bps 0.25、10–20bps 0.10；每档上限 10 万美元；双边取调和平均。
- 规模：10 月成交约 18.6 亿美元，OI 约 1.08–1.12 亿美元，成交在下降、OI 在上升（S42 S43）。冷门市场的 7 天 maker 量很小，1% 门槛对个人可以达到（推断）。
- 费率：maker 1.25bps，taker 4bps；部分 beta 账户暂时按最高档（S13）。

**资金与基础设施**
- 5 千到 5 万美元。杠杆最高 20x（加密、SP500、原油、黄金、白银），其他 RWA 10x。维持保证金率 = 0.5 / 最大杠杆，例如 20x 市场为 2.5%（S16）。
- 提现时必须留下“名义仓位的 10%”或已有占用中的较大者（S16）。
- 需要外部对冲场所账户。是否可用取决于居住地，未核实。

**竞争**：新场所，专业做市商正在进入；奖励平均分给各市场，冷门市场竞争较低（推断，没查到参与者数据）。

**风险**
- 清算：cross 模式下整个账户被处理；保险基金接管后可能 ADL（S16）。
- Polymarket 本身是链下撮合的对手方/托管风险。
- 周末和 Disrupted 时段 index 失真。
- 对冲场所的资金费与价格基差。
- 自成交防护会把同一实体的挂单直接撤掉；同实体之间的成交不计 maker share（S14 S16）。

**补贴**：有，每天 75,000 美元奖励池；10 亿美元以上量级才有 maker 返佣（−0.5bps）。

**来源**：S13 S14 S15 S16 S42 S43 S44

---

### 2.5 短周期加密涨跌市场（5m/15m/1h/4h）的 maker 做市〔id: pm-updown-maker-5〕

**机制**
- 用 Chainlink 或 Binance 实时价格加剩余时间的波动率模型，给 “Up/Down” 算公允概率，双边挂单。
- 收入：价差 + 加密类 20% 的 maker 返佣（加密类 taker 系数 0.07，是费率最高、费池最大的一类）。
- 可选：用永续对冲 delta。

**证据与数字**
- 15 分钟市场一周（2026-02-02~08）：maker 合计 +72.85 万美元（费前），只有 36.8% 的钱包盈利（S22）。
- Blockworks 称 5m 和 15m 市场约占 Polymarket 总量 16%、日费用约 40 万美元、占平台日费约 40%（经搜索转引，原文 404，未核实）。
- 结算规则：2026-08-07 起改用 Chainlink TWAP。5 分钟市场的窗口 2026-08-14 起从 30 秒改为 60 秒；15 分钟和 4 小时市场为 60 秒。“价格基准”和最终价都来自同一条 TWAP 流（S3 S10）。
- 加密 taker 延迟：2026-02 前约 500ms，后来 250ms，2026-08-17 改为 50ms，2026-09-04 起 150ms（S3 S20）。延迟让 maker 有时间撤掉过时报价，所以对 maker 有利。官方文档说加密和金融市场的短延迟不设最小挂单时长（S4）。

**资金与基础设施**
- 1–5 万美元。需要低延迟（离撮合引擎近的机房、具体区域未查到）、PolyBolt WS（需要 CLOB API 凭证）、高频撤改单能力。限速档位见 2.1。

**竞争**：非常激烈，是 bot 最密集的市场。一篇文章称 5 分钟市场 taker 量的 86% 带 bot 特征（二手、未核实，S26）。

**风险**
- 被更快的 taker 逆向选择。
- TWAP 与现货的基差，Chainlink 或 Pyth 的 feed 切换（PolyBolt 在 2026-10-02 起默认 Chainlink）。
- 5 分钟窗口太短，库存几乎无法对冲。

**补贴**：maker 返佣 20%；2026-08 有过 100 万美元 TWAP 过渡奖励（已结束）。

**来源**：S3 S4 S10 S20 S22 S26

---

### 2.6 组合/逻辑相关市场套利（阈值阶梯、日期阶梯、比赛衍生盘）〔id: pm-combinatorial-6〕

**机制**
- 腿一和腿二来自逻辑上有包含或互斥关系的不同市场，例如：
  - “BTC 年底前 ≥ 15 万” 的价格 ≤ “≥ 12 万”；
  - “6 月前发生” ≤ “12 月前发生”；
  - 同一场 NBA 的胜负盘、让分盘、大小分之间的约束；
  - 大选中“某党赢总统”与“权力分配组合”之间的约束。
- 价格违反单调性或包含关系时，可以构造无风险组合。
- 为什么会出现：市场分属不同订单簿、关注度不同；直播比赛的最后几分钟更新不同步。

**证据与数字**
- Cheng、Yang、Zou（arXiv 2605.00864，2026-04）：从 173 场 NBA 比赛、7,500 多万个订单簿快照中，找到组合型机会 290 段，大多集中在比赛最后几分钟，**中位收益 101bps**；但 76.9% 的机会受深度限制，平均可成交只有 **14.8 份**；单市场机会仅 7 段，中位持续 3.6 秒。作者结论是“套利只能在散户量级做”（S24）。
- Saguillo 等：2024 大选的 13 对依赖市场中，有 5 对出现过实际提取，合计约 9.5 万美元（S23）。对比 NegRisk 再平衡的 2,900 万美元，**组合型套利容量小两个数量级**。

**资金与基础设施**：资金不是瓶颈，深度才是；1 千美元就够。真正难的是依赖关系识别：用规则或 LLM 把市场映射成逻辑关系，并逐条核对规则文本。

**竞争**：中低。门槛在建模和规则解读，而不是速度。

**风险**
- 两个市场的结算规则、时间点、数据源不一致（看似包含，实则不包含）。
- UMA 的 clarification 改变解读。
- 深度太薄，滑点吃掉利润。

**补贴**：做 maker 腿时有返佣。

**来源**：S23 S24

---

### 2.7 Polymarket ↔ Kalshi 跨所套利（含结算分歧）〔id: xvenue-pm-kalshi-7〕

**机制**
- 同一事件，在一边买 YES、另一边买 NO，两边成本合计低于 1 即可。
- 变体是“错位行权价的中间盘”。例如 BTC 1 小时盘，Polymarket 的 “price to beat” 是 S_p，Kalshi 的行权价是 S_k：
  - 若 S_p > S_k，买 Poly Down + Kalshi Yes；
  - 结算价落在 S_k 与 S_p 之间时两边都赢，其余情况赢一边。
  - 这是开源项目 CarlosIbCu/polymarket-kalshi-btc-arbitrage-bot 的逻辑，其 README 没有计入手续费，也没有讨论结算源差异（S62）。
- 为什么会出现：两边的资金池、做市商、用户群互相隔离，出入金通道慢（要数小时到数天），合约映射也不简单。

**证据与数字**
- 费后门槛（自算）：两边都以 taker 成交、价格在 50 美分附近时，Kalshi 每张 1.75 美分，Polymarket 每份 1.0–1.75 美分（按类目），**每 1 美元配对合计约 2.75–3.5 美分**。价差必须大于这个数，再加上资金占用成本。
- 实测价差：只有从业者和厂商的说法。有人称 2024 年常见 5–10% 的价差，但边际在收窄；NYT 报道中的例子约 3%（只看到摘要）。没有查到学术级的系统统计（S50 等，见第 4 节）。
- **结算分歧实例**：一个“美联储主席确认”的市场，Kalshi 问“参议院是否确认”，结算 YES；Polymarket 问“现任是否已离任”，结算 NO。两边价差一度超过 80 个百分点（Speculamarkets，2026，S49）。另有记录：Kalshi 在 2025 年的奥斯卡收视率市场上付错了一边（DeFi Rate，S50）。

**资金与基础设施**
- 资金要分在两边。Kalshi 国际用户可以用加密货币入金和出金（S32），Polymarket 用 pUSD。
- 需要：两边的 API、事件映射库（可参考 pmxt，2,208 星；dr-manhattan 等，S59）、实时比价、两边同时下单。

**竞争**：扫描工具和 bot 很多（pmxt、CloddsBot 等开源项目，以及大量付费 scanner）；机械价差被快速压缩。

**风险**
- **结算规则不一致是第一大风险**，可能两边都输。
- 腿风险。
- 结算时间不同步造成资金占用。
- Kalshi 的取整和舍入费（S30）。
- **地区准入：Kalshi 限制名单含 CN、SG、TW、GB、CA 等 55 国（S33）。**

**补贴**：Kalshi LIP 只给美国用户；Polymarket 侧有 taker 返佣阶梯或 maker 返佣。

**来源**：S1 S27 S30 S32 S33 S49 S50 S59 S62

---

### 2.8 预测市场 vs 期权：BTC 阈值二元的定价楔子〔id: pm-vs-options-8〕

**机制**
- 腿一：Polymarket 上的 BTC 价格阈值市场（“某日 BTC 高于 X”）。
- 腿二：用 Binance 或 Deribit 期权构造的数字期权或价差（call spread），或者对 Polymarket 头寸做 delta 对冲。
- 为什么会出现：两边场所割裂、参与者不同（预测市场散户偏好买低概率彩票），信息传递慢。

**证据与数字**
- Portnaya（arXiv 2606.19517，2026-06-17）：
  - 2023-09 的主 BTC 合约，214 个小时样本，平均价差 **5.6 个百分点**（t=6.46）；3 个合约合并后 287 个样本，平均 **6.3 个百分点**；改用 Deribit 作对照时，合并价差约 **11 个百分点**。
  - AR(1) 半衰期约 4 小时，会均值回归。
  - 低概率、长期限的合约楔子最大。
  - delta 对冲的套利代理组合在保守成本假设下仍盈利，但统计精度一般（S25）。
- CryptoDaily 称 2026 年 Q1–Q2 观察到 Polymarket 阈值价与 Deribit call spread 隐含的二元价偏离，偏离持续数小时（编辑观察，非统计，S26）。

**资金与基础设施**：5 千到 5 万美元。需要期权账户（Deribit 或 Binance 期权的地区准入未核实），以及波动率曲面和偏斜建模。

**竞争**：中等，专门做波动率的团队不多（推断）。

**风险**
- 模型风险：偏斜、跳跃风险。
- 结算源和时点不同（Chainlink、Deribit 指数、Binance 的 UTC 时点各不一样）。
- 长期限导致资金占用。
- 低概率区的价差可能长期不收敛，一直持有到到期。

**补贴**：无。

**来源**：S25 S26

---

### 2.9 结算期价格行为：已知结果后的“终局收割”与 UMA 争议〔id: pm-endgame-uma-9〕

**机制**
- 事件结果已经公开、但 UMA 提案加 2 小时挑战期还没走完时，赢的一方 token 往往还在 0.97–0.995 交易。买入后等 redeem，赚剩下的几美分。
- 反向机会：有人提交了错误提案，或者有争议时价格会剧烈波动。读懂规则的一方可以低价买入正确的一边，但这需要人工判断规则。

**证据与数字**
- 挑战期 2 小时；无争议约 2 小时结算，有争议总共 4–6 天；提案保证金一般 750 美元（S10）。
- `/v2/resolutions` 提供 `expected_settlement_time` 字段，可以据此安排资金周转（S17）。
- 10x Research 把 “Endgame sweep” 列入其 10 种策略之一，自称 8 笔交易、胜率 87.5%、平均每笔 7.5%；无公开数据，未核实（S66）。
- 没有查到对终局收割收益的系统统计。

**资金与基础设施**：资金周转快，1 千到 5 万美元都可以做。需要监控事件结果的数据源和提案状态。

**竞争**：高。这是最容易想到的策略，大户会把价格推到 0.99 以上。

**风险**
- “Too early” 或错误提案导致翻盘；规则文本和直觉不一致。
- clarification 的影响。
- DVM 投票的集中度：有报道称 60% 以上的活跃 UMA 投票者与 Polymarket 账户有关（二手，S51）。
- 50/50 结算。

**补贴**：提案人奖励需要白名单。MOOV2 自 2025-08 起只允许白名单地址提案，其他人只能“委托白名单地址代为提交”（S51）。

**来源**：S10 S17 S51 S66

---

### 2.10 单市场 YES+NO 不等于 1（split/merge）〔id: pm-single-yesno-10〕

**机制**
- YES 卖价 + NO 卖价 < 1 时，两边都买，然后 merge 换回 1。
- YES 买价 + NO 买价 > 1 时，先 split，再分别卖出。

**证据与数字**
- 2024-04 至 2025-04：买入方向合计 589.9 万美元，卖出方向 468.2 万美元；有一笔极端案例，YES 和 NO 都在 2 美分以下买入，单笔赚 58,983 美元（S23）。
- 2026 年 NBA 数据：单市场可执行机会只有 7 段，中位持续 3.6 秒（S24）。
- 撮合引擎本身会把互补订单撮合在一起（mint/merge 撮合），结构性机会已经很少（S23 对机制的描述）。

**资金与基础设施**：资金很少即可；但需要极低延迟。

**竞争**：极高，属于毫秒级抢单。

**风险**：腿风险；fee 吞掉微小价差。

**补贴**：taker 返佣阶梯。

**来源**：S23 S24

---

### 2.11 Kalshi Combos RFQ 报价〔id: kalshi-combos-11〕

**机制**：同 2.3，不同的是 Kalshi 的 RFQ 会**广播给所有 maker**，报价包含 yes_bid/no_bid，被接受后 maker 需在确认窗口内确认（串关属 HVM，3 秒），确认后 1 秒执行（S29）。

**证据与数字**：hold 费前约 10%、含费约 15%（2026-01~04，二手）；串关成交 2026-07 达到 137.8 亿美元（S47 S48）。

**资金与基础设施**：需要 Kalshi 账户、RFQ WS 和 FIX；Write 令牌桶限速（S28）。

**竞争**：很高（大型机构）；2026-08-20 起 maker 也要付费，大做市商另有返佣或激励，**小做市商受影响更大**（S47）。

**风险**：同 2.3；确认失败或 post-only 冲突会触发报价处罚与限速（S29）。

**补贴**：小做市商基本没有；DLP 计划需要签协议（S48 引用的 CFTC 文件）。

**来源**：S28 S29 S47 S48

---

### 2.12 Kalshi LIP 流动性激励〔id: kalshi-lip-12〕

**机制**：在激励市场内按 Reference Price ± 折扣因子挂单。每秒随机采样一次；每边挂单需在 100 到 20,000 张之间；每个市场每天 1–1,000 美元（S31）。

**证据与数字**：公开 API 显示 2026-11-11 有 **5,546 个活跃的 liquidity 激励**。period_reward 合计约 529,200 美元，**[假设]** 字段单位是 centi-cent（万分之一美元）；按此推算，单个条目约 50–180 美元/期（S35，作者自测）。

**准入**：**非美国用户无资格领取**；超过 IRS 申报门槛需要验证 SSN（S31）。所以对本文假设的读者来说，这条基本不可做。

**来源**：S31 S35

---

### 2.13 其他列入备查的机会（吸引力低或个人难以触及）

- **Polymarket US ↔ Kalshi、Robinhood、Coinbase**（美国体系内的跨所套利）：都需要美国 KYC，对本文设定的读者不可用。Polymarket US 2026-10 的成交已超过国际站（S41），美国体系内的价差信息可以用来给国际站定价，但不能直接交易。
- **PredictIt ↔ 其他场所**：盈利收 10%，提现费 5% 或已免（来源冲突），单合约上限 3,500 美元，仅限美国。历史上著名的“NO 合计大于 N−1”套利被费用吃掉大半（S56）。
- **ForecastEx**：YES+NO 固定为 1.01，持仓有利息（ForecastEx 留 50bps）。仅限美国（S55）。
- **Polymarket Protocol V2 迁移窗口**（2026-11-23 至 12-01 分阶段）：同类市场新旧两套头寸并存，流动性被分割，奖励计分在切换期可能出问题，可能出现短暂价差。属于一次性、高集成风险的窗口（S9）。
- **taker 返佣阶梯**：对高频 taker 型套利来说，30 天加权量 wV = 成交额 × (1 − 买入价) × 类目权重（Crypto 2.3，Sports 1.0），到 1,000 万美元可返 50%（S5）。这能把 taker 费从“阻断”降到“可承受”，但要求很大成交量。
- **Builder 费与 Referral**：通过自建前端路由订单，可抽 builder 费；推荐返佣（Pine 文中直推 30%、间推 10%，S18）。这属于业务收入，不是套利。

---

### 2.14 不属于套利，已排除

- **短时拉抬交易所现货以影响单点快照结算**：有报道称“5 秒 Binance 价格波动带来 820 万美元收益”（S61）。这属于价格或预言机操纵，不是套利，已排除。2026-08-07 改用 TWAP 正是为了堵这个口子。
- **UMA 治理投票大户左右结算结果**：属于操纵结算，不是套利，已排除。
- **内幕交易**（在政治、军事、公司事件公布前利用非公开信息下单）：违法或违反条款，已排除。
- **自成交、对敲刷量**（刷 taker 返佣阶梯、刷奖励、刷代币积分）：平台明文排除同实体成交（Perps 规则 S14 S16），属于对敲，已排除。
- **绕过地理封锁**：违反条款，不作为路径。

---

## 3. 已失效的机会

1. **15 分钟加密市场 0 费延迟套利**：2026-01-05 起这类市场开始收 taker 费（当时峰值约 1.56 美分/份），费用超过典型套利边际。媒体当时报道有 bot “313 美元一个月变 41.4 万美元”（自称，未核实）（S3 S19）。2026-03-06 费用扩展到所有加密时间框架（S3）。
2. **500ms taker 延迟窗口的纯延迟套利**：约 2026-02-18 被悄悄移除，相关策略“当天失效”（从业者自述，S20 S21）。之后延迟改为 250ms，2026-08-17 改为 50ms，2026-09-04 改为 150ms（S3）。
3. **单点快照结算的末秒狙击与操纵窗口**：2026-08-07 起改为 Chainlink TWAP 结算（S3 S61）。
4. **Kalshi 串关 maker 免费**：2026-08-20 起向 maker 收费（S47）。
5. **Polymarket 体育高返佣**：2026-07-10 起 Sports taker 系数从 0.03 升到 0.05，maker 返佣从 25% 降到 15%（S3）。
6. **阶段性奖励**：March Madness 的 200 万美元以上（2026-03）、加密 TWAP 过渡期 100 万美元（2026-08，已结束）（S3 S4）；Polymarket US 50% taker 返佣促销已于 2026-04-30 结束（S45 相关搜索）。
7. **UMA 开放提案赚奖励**：2025-08 起 MOOV2 只允许白名单地址提案（S51）。
8. **旧协议**：CLOB v1 签名订单和 USDC.e 抵押（2026-04-28 失效）、v1 Neg Risk Adapter（2026-07-17 停止 redeem）、Data API v1（2026-11-02 退役）。旧代码必须重写（S3）。
9. **2024 年那种常见 5–10% 的跨所价差**：从业者普遍反映已被自动化压缩，机械价差费后多为 0 或负（S50 及相关搜索，二手）。
10. **非美国用户领 Kalshi LIP**：从未开放（S31）。

---

## 4. 未能核实的内容

- Polymarket 国际站 2026-10 的完整月成交量：只查到周度数据和 Polymarket US 的月度数据。
- Polymarket US 2026-10 成交是 147.7 亿还是“近 100 亿”美元（两个来源冲突）。
- Polymarket 国际站 2026 年是否强制 KYC。
- Polymarket 体育开赛后的 `secondsDelay` 具体数值。
- Protocol V2 “v2 oracle” 的具体机制：是否仍用 UMA，liveness 时长多少。
- 1 小时加密涨跌市场是否也改用 TWAP：官方 changelog 只提到 5m、15m、4h。
- Kalshi 2026-08-20 起串关 maker 的具体费率；费率表中 “KXMVE Combos … 12” 这一行的 multiplier 含义（PDF 解析出来像“maker 1、taker 2”，未确认）。
- Kalshi LIP 结束日期冲突：帮助中心写 2027-01-01，CFTC 文件写 2026-09-01。另有德语报道称成交量激励可能在 2026-10-13 提前结束，原文 403，未读到。
- Kalshi `period_reward` 字段的单位（本文假设为 centi-cent）。
- Kalshi Perps 当前成交量与 OI：只有 6 月上线初期数据和 10-19 的市场数量。
- 国际用户能否使用 Kalshi API 和 RFQ。
- Robinhood/Rothera、Coinbase、DraftKings、FanDuel、Crypto.com 的最新费率表与第三方 API。
- Blockworks 关于“5m/15m 市场占日费约 40%（约 40 万美元/天）”的原文（404）。
- 头部套利地址的真实收益：例如 0x8dxd 自称约 162 万美元（Telegram 营销帖），未链上复核。
- Polymarket 与 Kalshi 跨所价差的系统性统计（没找到学术来源）。
- Deribit、Binance 期权与 Hyperliquid 在读者所在地的可用性。
- FC26 论文 “Are Decentralized Prediction Markets Efficient? Evidence from Bitcoin Options” 的正文：PDF 无法解析。

### 4.1 对抗式自审记录（攻击过的角度）

- **“马上要开始做市”这个前提**：Polymarket 的奖励池已经很薄（部分扫描中 2,170 个市场每天不到 10 美元）。已据此把 2.1 改写为“铺量长尾 + 返佣”，并提示单个市场收益很低。这一点撑住了，结论已修正。
- **“套利 = 无风险”**：逐条写了结算分歧（例如美联储主席市场两边结算相反）、50/50 结算、资金锁定成本。撑住了。
- **费率是否算对**：用官方公式自算了 NegRisk 篮子和跨所的费后门槛。Polymarket 文档里写的“1.56%/1.80%”是按每 1 美元面值计的口径，本文统一换成了美分/份。已修正口径。
- **数据冲突**：Polymarket US 10 月成交、Kalshi LIP 截止日期、PredictIt 提现费、Polymarket US maker 返佣都两个数并列，没有挑一个。
- **地区准入**：没有假设读者所在地；凡涉及 Kalshi 的条目都标了准入条件。如果你在中国大陆，2.7、2.11、2.12 全部不可做。这是结论敏感性最大的变量。
- **开源 bot 的安全性**：2026 年出现了大量盗取私钥的假 Polymarket bot 仓库和 npm 包（OSV MAL-2026-4209 等，S60）。凡是要求 `.env` 私钥的第三方代码，都必须先审计再跑。这是一个之前漏掉、已补上的风险。
- **样本外**：Saguillo 的 4,000 万美元出自 2024 大选年，零费率、USDC.e 时期。2026 年费率、TWAP、taker 延迟都已改变，**不能外推**。已在 2.2 和第 3 节注明。

---

## 5. 来源列表

（访问日期均为 2026-11-11，另有注明的除外）

- S1 Polymarket Fees：https://docs.polymarket.com/trading/fees
- S2 Polymarket Maker Rebates Program：https://docs.polymarket.com/developers/market-makers/maker-rebates-program
- S3 Polymarket Predictions Changelog：https://docs.polymarket.com/changelog.md
- S4 Polymarket Liquidity Rewards：https://docs.polymarket.com/programs/liquidity-rewards.md
- S5 Polymarket Taker Rebate Program（2026-05-28 上线）：https://docs.polymarket.com/programs/taker-rebates.md
- S6 Polymarket Combos：https://docs.polymarket.com/trading/combos/overview.md ；https://docs.polymarket.com/trading/combos/market-makers.md
- S7 Polymarket Combinatorial Positions：https://docs.polymarket.com/trading/positions/combinatorial.md
- S8 Polymarket Negative Risk：https://docs.polymarket.com/concepts/negative-risk.md
- S9 Polymarket Protocol V2 Migration：https://docs.polymarket.com/migrate/polymarket-v2/overview.md
- S10 Polymarket Resolution：https://docs.polymarket.com/concepts/resolution.md
- S11 Polymarket Geographic Restrictions：https://docs.polymarket.com/api-reference/geoblock.md
- S12 Polymarket CLOB Trading Rate Limits：https://docs.polymarket.com/api-reference/trading-rate-limits.md ；Market Making：https://docs.polymarket.com/trading/market-making.md
- S13 Polymarket Perps Fees：https://docs.polymarket.com/perps/learn-about-trading/fees.md
- S14 Polymarket Perps Liquidity Rewards：https://docs.polymarket.com/perps/liquidity-rewards.md
- S15 Polymarket Perps Funding：https://docs.polymarket.com/perps/learn-about-trading/funding.md
- S16 Polymarket Perps FAQ / Architecture / Liquidation / Market Sessions：https://docs.polymarket.com/perps/faq.md ；https://docs.polymarket.com/perps/learn-about-trading/architecture.md ；https://docs.polymarket.com/perps/learn-about-trading/liquidation-mechanics.md ；https://docs.polymarket.com/perps/learn-about-trading/market-sessions.md
- S17 Polymarket Analytics（resolutions 字段）：https://docs.polymarket.com/market-data/public-analytics.md
- S18 Pine Analytics, Polymarket Fee Rollout（2026-03-25）：https://pineanalytics.substack.com/p/polymarket-fee-rollout
- S19 Finance Magnates（2026-01-07）：https://www.financemagnates.com/cryptocurrency/polymarket-introduces-dynamic-fees-to-curb-latency-arbitrage-in-short-term-crypto-markets/
- S20 Protos, 500ms 延迟移除：https://protos.com/polymarket-ends-trading-loophole-for-bitcoin-quants/
- S21 Dev.to, February 2026 bot numbers：https://dev.to/lkto1m/february-2026-changed-polymarket-forever-heres-what-happened-to-my-bots-numbers-2fi5
- S22 Telonex, Top crypto traders 15m（2026-02-02~08）：https://telonex.io/research/top-crypto-traders-polymarket-15m
- S23 Saguillo, Ghafouri, Kiffer, Suarez-Tangil, “Unravelling the Probabilistic Forest”（arXiv 2508.03474，AFT 2025）：https://arxiv.org/abs/2508.03474 ；HTML：https://arxiv.org/html/2508.03474v1 ；Flashbots 论坛：https://collective.flashbots.net/t/arbitrage-in-prediction-markets-strategies-impact-and-open-questions/5198
- S24 Cheng, Yang, Zou, “Arbitrage Analysis in Polymarket NBA Markets”（arXiv 2605.00864，2026-04-22）：https://arxiv.org/abs/2605.00864
- S25 Portnaya, “Do Prediction Markets Match Option Prices?”（arXiv 2606.19517，2026-06-17）：https://arxiv.org/abs/2606.19517
- S26 CryptoDaily（2026-07）：https://cryptodaily.co.uk/2026/07/prediction-markets-vs-options-pricing-gaps
- S27 Kalshi Fee Schedule（2026-07-07）：https://kalshi.com/docs/kalshi-fee-schedule.pdf
- S28 Kalshi Rate Limits and Tiers：https://docs.kalshi.com/getting_started/rate_limits.md
- S29 Kalshi RFQ：https://docs.kalshi.com/getting_started/rfqs.md
- S30 Kalshi Fee Rounding：https://docs.kalshi.com/getting_started/fee_rounding.md
- S31 Kalshi Liquidity Incentive Program：https://help.kalshi.com/en/articles/13823851
- S32 Kalshi International Access：https://help.kalshi.com/en/articles/14026044-international-access-eligibility
- S33 CoinPerps, Kalshi Restricted Countries（2026-10-19）：https://www.coinperps.com/learn/kalshi-restricted-countries-prediction-market-perps
- S34 Kalshi Crypto Markets：https://help.kalshi.com/markets/popular-markets/crypto-markets
- S35 Kalshi 公开 API incentive_programs（作者 2026-11-11 查询）：https://api.elections.kalshi.com/trade-api/v2/incentive_programs?status=active
- S36 Polymarket 公开 API rewards markets（作者 2026-11-11 部分扫描）：https://clob.polymarket.com/rewards/markets/multi
- S37 Kalshi Perps：https://news.kalshi.com/p/kalshi-launches-perpetual-futures-america ；Fortune（2026-05-29）：https://fortune.com/2026/05/29/kalshi-perpetual-futures-us-traders-cftc-regulator-approval/ ；Quartz：https://qz.com/kalshi-perpetual-futures-billion-trading-volume-060926
- S38 DeFi Rate, October 2026 volume：https://defirate.com/news/prediction-market-volume-reaches-120-7-billion-october/
- S39 blockchain.news, October 2026 records：https://blockchain.news/news/prediction-markets-record-october-2026
- S40 Cryptobriefing, Polymarket US October（2026-10-26）：https://cryptobriefing.com/polymarket-us-record-74-million-trades-october/
- S41 Galaxy Research（2026-08-28）：https://www.galaxy.com/insights/research/polymarket-us-volume-growth-vs-polymarket-offshore-kalshi-prediction-markets-2026
- S42 DefiLlama API（2026-11-11）：https://api.llama.fi/tvl/polymarket ；https://api.llama.fi/summary/open-interest/polymarket ；https://api.llama.fi/summary/open-interest/polymarket-perps ；https://api.llama.fi/summary/fees/polymarket
- S43 CoinPerps, Polymarket Perpetuals Statistics：https://www.coinperps.com/learn/polymarket-perpetuals-statistics
- S44 CoinMarketCap, Polymarket Perps：https://coinmarketcap.com/exchanges/polymarket-perps/
- S45 River Markets, Polymarket US fees：https://www.rivermarkets.com/insights/polymarket-us-fees.html
- S46 DeFi Rate, Polymarket US March：https://defirate.com/news/polymarket-us-posts-256m-march-launches-politics-built-to-scale/
- S47 CasinoBeats（2026-08-18）：https://casinobeats.com/2026/08/18/polymarket-launching-parlays-in-us-as-kalshi-looks-to-cash-in-on-combos/
- S48 Kalshi 串关数据（二手汇总，含 Sportico hold 数据）：https://predicted.beehiiv.com/p/how-big-is-kalshi-s-combo-parlay-market-really ；CFTC 规则文件示例：https://www.cftc.gov/filings/orgrules/rules09142625915.pdf
- S49 Speculamarkets, “When confirmation isn't departure”：https://speculamarkets.substack.com/p/when-confirmation-isnt-departure
- S50 DeFi Rate, How contracts settle：https://defirate.com/prediction-markets/how-contracts-settle/
- S51 UMA Managed Proposers：https://blog.uma.xyz/articles/managed-proposers ；The Block（2025-08-12）：https://www.theblock.co/post/366507/polymarket-uma-oracle-update
- S52 Robinhood/Rothera：https://cryptobriefing.com/rothera-powers-robinhood-prediction-market/ ；https://robinhood.com/us/en/newsroom/robinhood-prediction-markets-joint-venture
- S53 Coinbase via Kalshi（2026-01-28）：https://www.theblock.co/news/markets/2026-01-28-coinbase-prediction-markets-go-live-in-all-50-us-states-via-kalshi-387416
- S54 Crypto.com OG：https://yellow.com/news/cryptocom-spins-prediction-markets-into-standalone-og-platform-ahead-of-super-bowl ；https://decrypt.co/356895
- S55 ForecastEx：https://defirate.com/prediction-markets/fees/ ；https://www.cftc.gov/filings/orgrules/rules09082624298.pdf
- S56 PredictIt：https://defirate.com/?p=7975 ；https://oversight.house.gov/wp-content/uploads/2026/09/Predict.It-Letter-9.29.26.pdf
- S57 FanDuel Predicts / DraftKings：https://defirate.com/news/fanduel-predicts-launches-in-five-states-in-partnership-with-cme-group/ ；https://www.financemagnates.com/fintech/draftkings-moves-deeper-into-prediction-markets-with-dkex-cftc-filings/
- S58 CME 事件合约 Q2（二手）：https://cdcgaming.com/brief/cme-ceo-calls-sports-prediction-markets-gambling-expects-supreme-court-case/
- S59 GitHub 仓库搜索（2026-11-11）：https://github.com/pmxt-dev/pmxt ；https://github.com/warproxxx/poly-maker ；https://github.com/alsk1992/CloddsBot ；https://github.com/guzus/dr-manhattan ；https://github.com/Polymarket/poly-market-maker
- S60 恶意 bot 警示：https://osv.dev/vulnerability/MAL-2026-4209 ；https://dev.to/abrownfox001/why-almost-every-polymarket-trading-bot-on-github-is-malicious-28o7
- S61 TWAP 改动与操纵事件报道：https://crypto.news/polymarket-five-second-exploit-manipulation-twap-fix/ ；https://cryptoslate.com/polymarket-reforms-bitcoin-contracts-and-binance-trading-spikes-immediately-drop/
- S62 CarlosIbCu/polymarket-kalshi-btc-arbitrage-bot：https://github.com/CarlosIbCu/polymarket-kalshi-btc-arbitrage-bot
- S63 warproxxx/poly-maker README：https://github.com/warproxxx/poly-maker
- S64 Polymarket Perps 公开上线：https://thedefiant.io/news/defi/polymarket-opens-perps-trading-to-the-public-with-20x-leverage
- S65 pUSD 迁移（DIA）：https://www.diadata.org/map/global-stablecoins/stablecoin/pusd-polymarket/
- S66 10x Research（2026-04-24）：https://signal.10xresearch.com/p/the-fourth-arbitrage-how-traders-are-quietly-compounding-in-prediction-markets
