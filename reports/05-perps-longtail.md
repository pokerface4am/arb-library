# 永续合约·长尾市场、预言机定价、盘前与清算

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-11 至 11-12（链上与 API 快照抓取于 2026-11-12 08:35–09:15 UTC，周四亚洲时段、美股盘前）。一句话结论：这个板块在 2026 年发生了大洗牌，Hyperliquid HIP-3 第三方部署方从 2025 年底的七八家缩到实际只剩 trade.xyz、EntropyIO、Paragon 三家（Felix、Ventuals、HyENA、dreamcash 全部下架，Kinetiq 基本全部下架），老一代"预言机定价 + LP 池"永续（Perennial、Polynomial、IntentX、Vela、Level、HMX、MUX、Squeeth、nftperp）大多已死或休眠，Drift 被盗后改名 Velocity 只剩空壳。对 1 千到 5 万美元、无美国身份的个人 bot，现在最实在的机会集中在三类：①同一标的在多个"股票/预 IPO 永续"场所之间的价差（HIP-3 不同部署方之间、HIP-3 与 Polymarket Perps / Aevo 之间、以及即将到来的 Anthropic 上市转换窗口），②HIP-3 长尾股票盘的做市（增长模式下 maker 费只有 0.003%，薄盘口冲击价差中位数 1.6%），③订单簿永续上的"接清算单"。纯粹的预言机延迟套利已经在 2023 年前后被两段式执行和低延迟拉取式预言机基本堵死。

---

## 1. 场所与产品清单

### 1.0 数据口径说明（先读）

- **Hyperliquid 数据**：用公共只读 info API（`POST https://api.hyperliquid.xyz/info`，`perpDexs`、`metaAndAssetCtxs`、`vaultDetails`、`fundingHistory`、`candleSnapshot`、`l2Book`）在 2026-11-12 08:35–09:10 UTC 实测。"24h 成交"是各市场 `dayNtlVlm` 之和；"OI"是 `openInterest × markPx` 之和（单边名义额）；"冲击价差"是 `(impactAskPx − impactBidPx) / markPx`，冲击名义额以 HL 合约规格为准（本次未逐项核对每个市场的冲击名义额）。这些只读接口是用 curl 直接请求的，没有登录、没有带任何个人信息。
- **DefiLlama 数据**：`api.llama.fi/overview/open-interest`、`/overview/fees`、`/protocols` 三个免费接口，2026-11-12 抓取。DefiLlama 的成交量接口（`/overview/derivatives`）现在需要付费，所以本文多数场所**没有 30 天成交量**，只能用 OI、TVL、30 天费用来衡量规模。
- **Polymarket Perps、Aevo**：各自的公共行情接口实测（`api.perpetuals.polymarket.com/v1/info/tickers|instruments|klines`，`api.aevo.xyz/markets|statistics`），2026-11-12 约 08:56–09:12 UTC。
- 标 **[二手]** 的来自媒体或聚合站，没在一手来源核对；标 **[推断]** 的是我的推理；标 **[训练数据]** 的是调研 agent 已有、这次没检索核实的内容，可能过时。
- "KYC 与地区限制"一栏写的是对"非美国身份个人"的可达性。几乎所有链上离岸场所都排除美国人；中国大陆是否被单列，本板块里只有 Polymarket Perps 的限制名单是一手核对过的（名单里没有中国大陆），其余**未核实**。

### 1.1 Hyperliquid 主站与当庄金库

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Hyperliquid 主站永续（验证者运营） | 加密永续 CLOB | Hyperliquid L1（HyperCore） | 活跃 | 179 个在挂市场；24h 成交 42.7 亿美元；OI 84.6 亿美元（API 求和，2026-11-12）。DefiLlama 记 OI 66.2 亿、30 天费用 8621 万美元（2026-11-12），两者口径不同。52/179 个市场 24h 成交不到 10 万美元，这些市场冲击价差中位数 0.34%，最大杠杆 3x | 14 天加权成交分 7 档：Tier 0 taker 0.045% / maker 0.015%，Tier 6（>70 亿）taker 0.024% / maker 0；maker 返佣 −0.001% 到 −0.003%，但要求 maker 成交占全站 0.5%/1.5%/3% 以上；质押 HYPE 最多打 6 折（>50 万 HYPE） | 链上订单簿；资金费每小时结算，利率项固定 0.00125%/h，单小时上限 0.5%；预言机是验证者发布的 CEX 现货加权中位数 **[训练数据]** | 公开 info / exchange API（REST + WS，EIP-712 签名）；公开 `clearinghouseState` 可查任意地址持仓 | 无 KYC；前端屏蔽美国 **[二手]** | HL API 实测；HL 文档 fees、funding 页；DefiLlama |
| HLP（Hyperliquidity Provider） | 协议当庄金库：做市 + 清算后备 + 收部分手续费 | HyperCore | 活跃，资金在流出 | TVL 1.497 亿美元（API，2026-11-12），一个月前（2026-10-12）1.813 亿；API 显示 `apr` 24.6%；近 7 天 PnL +217 万、近 30 天 +216 万；历史累计 PnL 1.408 亿；其中永续子账户 TVL 976 万。CoinGecko：TVL 峰值 6.039 亿（2025-09），2026-06 约 2.686 亿 | 无管理费、无业绩提成，盈亏全归存款人（CoinGecko） | 多个做市策略 + 清算接管（liquidator vault 是 HLP 的子策略）+ 在 Earn 里放贷 USDC | 存取款走 vault API；7 个子账户地址公开 | 存款锁定 4 天（从最后一次存入算起） | HL API `vaultDetails`；HL 文档 protocol-vaults 页；CoinGecko 2026-07-02 |
| Hyperliquid 用户金库（User Vaults） | 个人当领队、别人跟投 | HyperCore | 活跃 | — | 领队拿 10% 利润分成；创建需 100 USDC 初始存款 + 1 万 USDC gas 费 | 领队须始终持有 ≥5%；**金库只能交易验证者运营的永续，不能交易现货和 HIP-3** | 同上 | 同上 | HL 文档 for-vault-leaders 页（标为旧版文档） |
| Hyperliquid 盘前合约（Hyperps） | 未发币代币的盘前永续 | HyperCore | 机制仍在文档里；**2026-11-12 当前是否有在挂的盘前合约未核实**（API 的 meta 字段里没有 hyperp 标记） | 历史例子：MON-USD 2025-10 上线，3x，隐含 FDV 约 150 亿美元（The Block） | 同主站 | 无外部现货预言机：指数 = 过去一天每分钟标记价的 8 小时 EMA（衰减 exp(−i/480)）；资金费的溢价采样只取常规的 1%；标记价上限 = 3 × 8h EMA，若有 CEX 盘前合约则上限 = 1.5 × CEX 盘前合约加权中位价；Binance/OKX/Bybit 上线现货后不久转为普通永续 | 同主站 | 同主站 | HL 文档 hyperps 页；The Block 2025-10-08 |

### 1.2 Hyperliquid HIP-3 第三方部署的市场

HIP-3 规则（HL 文档，2026-11-12 读取）：部署方需质押 50 万 HYPE 并在部署后保持至少 183 天（PANews 称 HL 在 2026-05 宣布会逐步降低门槛，文档尚未更新）；每个部署方只能部署一个永续 DEX；前 3 个资产免拍卖，之后走荷兰式拍卖（PANews 称起拍价从 2026-01 的 1750 HYPE 降到 500 HYPE）；部署方可额外收 0–300% 的费用分成（增长模式下 0–100%）；"增长模式"把全部手续费、返佣、成交量计入降低至少 90%，全包 taker 费 0.0045%–0.009%，但加密资产、加密指数、黄金不能开增长模式；部署方负责喂价、设杠杆、必要时用 `haltTrading` 按当前标记价结算；验证者投票可罚没部署方质押（长时间宕机最多 100%）。

| 名称（DEX 代号） | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| trade.xyz（`xyz`） | 美股、亚洲股、指数、商品、外汇、ETF、预 IPO 永续 | HyperCore（HIP-3），USDC 保证金 | 活跃，HIP-3 绝对龙头 | 122 个在挂市场；24h 成交 51.6 亿美元（**超过 HL 主站的 42.7 亿**）；OI 45.2 亿（API，2026-11-12）。DefiLlama：OI 45.1 亿（7 天 +4.6%），30 天费用 973 万（30 天环比 +70.9%）。PANews：2026-06-16 时占 HIP-3 OI 的 97.6%、6 月成交的 96.65%。117/122 个市场开了增长模式。13 个市场 24h 成交不到 10 万美元，冲击价差中位数 1.64% | 标准模式约为主站 2 倍：Tier 0 taker 0.090% / maker 0.030%，一半归 HL、一半归 trade.xyz；增长模式 Tier 0 taker 0.0090% / maker 0.0030%；有 maker 返佣（按档位），**没有做市商计划**；HIP-4 结果合约不给 maker 返佣 | CLOB；外部市场开盘时预言机 = 外部公允价（指数现货时段用现货，其他时段用贴现到现货的期货）；休市（周末、假日）时预言机 = 从最后外部价开始的 30 分钟时间常数内部 EMA，恢复后回归外部价；标记价 = 中位数（预言机，预言机 + 150 秒 EMA 的盘口偏离，买一/卖一/最新成交三者中位数），Relayer 更新每次最多 ±50 bps；"发现区间"= 参考价 ±1/最大杠杆（SP500 ±2%、XYZ100 ±3.5%、金银 ±4%、原油 ±5%、天然气 ±10%、个股多为 ±5% 或 ±10%），每个方向可重置 1–5 次；清算价在发现区间外时不会被清算；ADL 排序 =（标记价 / 开仓价）×（名义仓位 / 账户权益）；每个市场有 OI 上限；后备清算只适用于全仓资产；拆股时先结算再按新基准重开 | HL 公共 API（`dex:"xyz"`）；HIP-4 有团队维护的本地行情源 | 条款禁止美国人、在美国境内及其他受限地区访问 | HL API；docs.trade.xyz llms-full.txt；PANews；DefiLlama |
| EntropyIO（`io`） | 预 IPO 估值永续（Anthropic）、美股、少量代币 | HIP-3，USDC | 活跃，增长快 | 15 个在挂市场；24h 成交 1.10 亿美元；OI 2.365 亿（API，2026-11-12），其中 io:ANTH 一个就占 OI 2.017 亿、24h 成交 4706 万。DefiLlama：OI 2.354 亿（7 天 +67%），30 天费用 22.4 万 | 全部市场增长模式、deployerFeeScale 1.0 | io:ANTH 每 1 美元报价 = 10 亿美元隐含估值；标记价 = 自家盘口中值的 5 分钟 EMA，限制在 300–4200 之间；预言机约 3 秒更新一次，内部权重上限 0.95（Buildix）；若到 2028-08-18 仍未 IPO，按 30 天标记价 TWAP 结算；io:OAI（OpenAI）因无人交易已下架 | HL 公共 API（`dex:"io"`）；perpDexs 显示 io:ANTH 的 OI 上限 2.75 亿、资金费乘数 0.125 | 未核实 | HL API；Buildix 2026-10；CryptoBriefing；DefiLlama |
| Paragon（`para`） | 美债收益率（10Y、2Y）、美股、科技股、"ANSEM" 等 | HIP-3，USDC | 活跃但小 | 33 个在挂市场；24h 成交 810 万美元；OI 1590 万（API，2026-11-12）。DefiLlama：OI 1597 万，30 天费用 6.1 万 | deployerFeeScale 0.5 或 1.0；多数市场增长模式；费用 50% 归 Paragon、50% 归 HL（DefiLlama） | CLOB；部署方自己是 oracleUpdater；para:10Y、para:2Y 设了资金费上限 0.005；盘口很薄：UNITREE 冲击价差 0.68%、10Y 0.97%、CIFR 1.44%、ANSEM 2.27% | HL 公共 API（`dex:"para"`） | 未核实 | HL API；DefiLlama；OAK Research |
| Markets by Kinetiq（`km`、`mkts`） | 指数、股票、港股、日经、外汇、BTC 隐含波动率（BVIV） | HIP-3，`km` 用 USDH、`mkts` 用 USDC | **基本关停**：`km` 23 个市场全部下架；`mkts` 24 个里 23 个下架（2026-10 底，GitHub PR #178 的评审意见），只剩 mkts:BVIV | mkts:BVIV OI 18.7 万美元、24h 成交 1.48 万（API，2026-11-12）；DefiLlama OI 19 万 | — | BVIV 有资金费利率项 0.00110881 与 clamp 0.0003；过去 14 天每小时资金费均值约 0，但在 −0.41% 到 +0.34%/h 之间剧烈摆动 | HL 公共 API | 未核实 | HL API；GitHub keitaj/hyperliquid-bot PR #178（2026-11-08） |
| Felix Exchange（`flx`） | 股票、商品、指数 | HIP-3，USDH | **已关停**：2026-06-19 起关闭，06-20 全部下架；借贷和现货股票业务不受影响 | 累计约 30 亿美元成交（主要是原油、黄金、白银） | — | 关停原因（联合创始人 Charlie）："继续部署 HIP-3 已不再是可行的竞争优势"；trade.xyz 推出同类 USDC 计价市场后份额被抢 | 链上仍注册，16 个资产全部 `isDelisted` | — | PANews 2026-06；KuCoin 快讯；HL API |
| Ventuals（`vntl`） | 预 IPO 估值永续（OpenAI、Anthropic、SpaceX）、行业指数、农产品 | HIP-3，USDH | **已关停**：2026-06-19 前全部结算停盘；团队并入另一个 HL 开发团队；积分与推荐计划终止、不发币；vHYPE 1:1 赎回 | 募集超过 50 万 HYPE，成交超过 6.5 亿美元 | — | 估值报价（与 io:ANTH 同类）；SpaceX 上市时盘口中位价差 38.5–51.6 bps、±50 bps 深度只有 3100 美元（Arrakis） | 15 个资产全部下架 | — | PANews；CryptoBriefing；Arrakis |
| HyENA（`hyna`） | 加密 + 金银 | HIP-3，USDe | **已关停**，25 个市场全部下架 | — | — | — | 全部下架 | — | GitHub PR #178；HL API |
| dreamcash（`cash`） | 美股、指数、商品 | HIP-3，USDT0 | **已关停**，17 个市场全部下架 | PANews：截至 2026-06 占 HIP-3 累计成交约 6% | — | — | 全部下架 | — | PANews；HL API |
| ABCDEx（`abcd`） | 指数 | HIP-3 | 注册但无在挂市场（唯一资产 USA500 已下架） | — | — | — | — | — | HL API |

### 1.3 其他"股票 / RWA / 预 IPO 永续"场所（与 HIP-3 构成跨场所的另一条腿）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Polymarket Perps | 加密、美股、指数、商品、预 IPO 永续 | 链下撮合，Polygon 结算并定期提交状态根，抵押品 pUSD | 活跃，2026-09-03 上线（Decrypt；也有来源说 8 月） | 90 个市场，OI 合计 1.142 亿美元（API，2026-11-12）；DefiLlama OI 1.142 亿（7 天 +5%）；SP500 过去 14 天日均名义成交约 394 万 | 按 30 天成交分 7 档：$0 档 taker 0.0400% / maker 0.0125%；只有 ≥10 亿美元档 maker 为 −0.005%；清算成交另收每个合约的清算费（SP500 为 0.5%）；**没有流动性奖励计划** | CLOB；资金费每 5 秒采样溢价、按小时结算，上限 ±4%/h；指数由外部预言机聚合（未公开供应商）；维持保证金 = 0.5 / 最大杠杆；清算由系统发 reduce-only IOC 单到盘口，权益低于 2/3 维持保证金时由保险基金账户接管；24/7 交易 | REST `https://api.perpetuals.polymarket.com`（tickers、book、klines、funding 等公开）；TS / Python SDK；私有接口用代理地址 + secret 签名 | 禁止在美国、加拿大、古巴、伊朗、朝鲜、叙利亚、克里米亚、顿涅茨克、卢甘斯克下单；Builder 需自行核验用户位置 | docs.polymarket.com/perps；API 实测；DefiLlama |
| Aevo | 加密 + 股票 + ETF + 外汇 + 商品 + 预 IPO + 算力（H100）永续 | Aevo L2（OP Stack 系，**[训练数据]**），链下订单簿 | 活跃但萎缩 | 102 个在挂永续：加密 55、股票 32、商品 5、ETF 4、外汇 3、预 IPO 2（ANTHROPIC、OPENAI）、算力 1（API，2026-11-12）；DefiLlama：永续 OI 1009 万、TVL 1482 万；24h 成交 184 万（2026-10-23，DefiLlama 经搜索结果，**[二手]**） | **未查到**当前费率表 | 订单簿；多数 RWA 市场单笔最大名义 10 万美元、价格带 5%；**API 里没有任何 pre_launch（盘前）市场**；ANTHROPIC-PERP 标记 1382.57、OI 4.54 张 | 公共 REST（`api.aevo.xyz`）+ WS | **未核实**（历史上限制美国 **[训练数据]**） | Aevo API 实测；DefiLlama |
| Ostium | 股票、指数、外汇、商品、加密永续 | Arbitrum One | 活跃但已大幅缩水 | DefiLlama：OI 970 万（7 天 +10%）、TVL 230 万、30 天费用 4.0 万（2026-11-12）；官方称累计成交 450 亿+、OI 峰值 3 亿+ | 开仓费：传统资产示例 4 bps（不收平仓费）；加密 maker 3 bps / taker 10 bps、指数 taker 5 bps、外汇 taker 3 bps（旧文档，与 DefiLlama 说的"股指外汇 4 bps、商品 8–20 bps"冲突）；预言机费每次读价 0.10 美元（全平成功退还）；隔夜展期费按区块复利；OLP 实时拿 30% 开仓费（旧资料称 50%） | **无订单簿**：按标的盘口买卖价成交 + 动态价格冲击模型（净方向成交超过阈值后报价变宽、随时间衰减）；RWA 跟随原市场交易时段，休市只能挂限价/止损；RWA 用 Stork 运营的预言机、加密用 Chainlink 低延迟预言机 | Builder API（`builder.prod.bedrock.ostium.io`）：读接口免认证，限速 100 次/10 秒，下单 30 次/10 秒；TS SDK；Builder Code 可收 0–50 bps | **未查到** | docs.ostium.com llms-full.txt；旧 gitbook 费率页；DefiLlama |
| Veranta（原 Avantis，2026 年改名） | 加密 + 股票 + 外汇 + 指数 + 金属 + 商品永续 | Base | 活跃 | DefiLlama：OI 8061 万（7 天 +30.8%）、TVL 1140 万、30 天费用 62 万（2026-11-12） | **未查到** | 预言机定价（DefiLlama 列 Pyth、Chainlink）+ LP 池对手方 **[训练数据：Avantis 模式]** | 合约 | **未查到** | DefiLlama protocol 接口（previousNames: Avantis） |
| Gains Network（gTrade） | 加密 + 外汇 + 股票 + 商品永续 | Arbitrum、Base、Polygon、ApeChain、MegaETH（报道还提 Solana） | 活跃但萎缩 | DefiLlama：OI 298 万、TVL 661 万、30 天费用 19.8 万（30 天环比 −74.7%）（2026-11-12） | v10 把借贷费改成资金费（2025-08） | 预言机定价 + gToken 金库对手方；changelog 2026-07-07 有"交易时段"条目 | 合约 + 官方 SDK **[训练数据]** | **未查到** | Hackernoon；Cryptorank；docs.gains.trade changelog；DefiLlama |
| Lighter（含 Robinhood Chain 版） | 加密 + 股票永续，零费零售账户 **[训练数据]** | zkLighter；Robinhood Chain | 活跃，大 | DefiLlama：Lighter Perps OI 4.968 亿、30 天费用 413 万；Lighter Robinhood Perps OI 1.959 亿、TVL 1.134 亿、30 天费用 226 万；LLP TVL 1.004 亿（2026-11-12） | **未查到**（本次未读官方费率页） | 订单簿；LLP 是做市 + 清算对手方，2025-10 宕机后拆成按资产类别隔离的策略桶 | API **[训练数据]** | LLP 自 2026-01 起只对 LIT 质押者开放存款 **[二手]** | DefiLlama；tradingstrategy.ai；KuCoin 快讯 |
| Variational（Omni） | 加密 + RWA 永续，450+ 市场 | Arbitrum | 活跃，大 | DefiLlama OI 8.121 亿（2026-11-12） | 零交易费，出入金 0.10 USDC；BlockEden 估计内含 4–6 bps 点差 | **RFQ**：OLP 是唯一对手方；亏损单有概率退款（0.5%–5%，来源冲突）；OLP 目前只用团队资金 | **未查到**公开做市接口（RFQ 对手方是 OLP 自己） | **未查到** | alearesearch；Datawallet 2026-09；BlockEden 2026-05 |
| QFEX | 24/7 美股、商品、外汇永续 | 链下 | 活跃 | DefiLlama OI 2.027 亿（2026-11-12）；2026-03 种子轮 950 万美元 | **未查到** | 订单簿 **[二手]** | **未查到** | KYC 说法冲突：多篇评测说强制 KYC，一篇说 1000 美元以下免 KYC | Fintech Global；MEXC 评测；Blocmates；DefiLlama |
| Ondo Perps | 股票永续 | 链下 | 活跃 | DefiLlama OI 8237 万（7 天 −24.5%） | 未查到 | 未细查 | 未查到 | 未查到 | DefiLlama |
| CEX 预 IPO 永续（Binance、OKX、Coinbase International、Kraken、Crypto.com、Aster 等） | 预 IPO 与美股永续 | 中心化 | 活跃 | SpaceX 预 IPO 期间（2026-05-07 至 06-11）总成交 32.3 亿美元：Binance 54.7%、trade.xyz 22.5%、OKX 21.8%（Arrakis）；DefiLlama 称有 18 个场所报 Anthropic 永续，平均隐含估值约 1.96 万亿 **[二手]** | 各家不同 | Kraken：合成、平滑、带夹逼的指数，标记价限定在指数 ±0.25% 内，最高 5x；Coinbase International 2026-06-22 上线 ANTHROPIC-PERP、OPENAI-PERP；Binance 2026-06-01 上线三只股票永续时资金费上下限 ±2%，07-15 收窄到 ±0.5%、结算从 8 小时改 4 小时（ChainCatcher 转述公告） | CEX API | 需要 KYC；Coinbase International 不对美国人开放 | Arrakis；Kraken 支持页；babypips；ChainCatcher 2026-07-24 |

### 1.4 预言机定价 + LP 池型永续（"当庄型金库"）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Jupiter Perps / JLP | 加密永续 + LP 池（JLP 由 SOL、ETH、wBTC、稳定币组成） | Solana | 活跃 | DefiLlama：TVL（JLP）6.30 亿、OI 4449 万、30 天费用 832 万（2026-11-12）。**[推断]** 按 75% 归 JLP 算，费用年化约 832 万 × 0.75 × 12 ÷ 6.30 亿 ≈ 11.9%，不含资产价格变动和交易者盈亏 | 开平仓基础费 0.06%；线性价格冲击费；超过约 1 分钟净成交阈值另收附加冲击费；借贷费按跳跃利率曲线；JLP 申购赎回基础费 0.20%；JLP 拿 75% 的费用 | 主预言机 Chaos Labs 的 Edge，Chainlink 和 Pyth 校验与兜底（Edge 过期或偏离阈值时用 Chainlink/Pyth 中较新的那个；两家以上失效则不更新）；"请求–履约"两段式或 Jupiter keeper 联署的单笔交易；**keeper 由 Jupiter 自己运行（两个并行）**；官方 JLP Delta Neutral 金库已停止 | Perps API 仍是"开发中"；社区有 Anchor IDL 解析仓库 | 无 KYC **[训练数据]** | docs.jup.ag 技术参考页、delta-neutral 页；developers.jup.ag；DefiLlama |
| GMX v2（EVM：Arbitrum、Avalanche、MegaETH、Botanix） | 加密永续 + GM / GLV 池 | 多链 | 活跃 | DefiLlama：TVL 1.954 亿、OI 5360 万、30 天费用 133 万（2026-11-12）。**[推断]** 按 63% 归 LP，年化费用收益约 133 万 × 0.63 × 12 ÷ 1.954 亿 ≈ 5.1%；第三方博客称 2026-04 时 GM:BTC / ETH 30 天均值 28% / 33%，差距很大，**未核实** | 2026-02 的一篇文章称 30 天内 LP 拿 63%、GMX 质押者拿 27% | 两段式执行：用户下单请求 → keeper 带签名价格执行；Chainlink Data Streams（2023-10 起首发合作方）；**keeper 全部是许可制**：合约里有 ORDER_KEEPER、LIQUIDATION_KEEPER、ADL_KEEPER、FROZEN_ORDER_KEEPER 等角色；有资金费（大边付小边）和价格冲击（平衡池子的单获得正冲击） | 合约开源（gmx-synthetics），可直接调用下单，但执行由许可 keeper 完成 | 无 KYC **[训练数据]** | GitHub gmx-synthetics Role.sol；gmx-docs known-issues；GMX substack；DefiLlama；tokenomics.com |
| GMX Solana | 同上（Solana 移植版，GMTrade） | Solana | 活跃 | DefiLlama：OI 1.677 亿、TVL 2287 万、30 天费用 339 万（2026-11-12）。OI 是 TVL 的 7 倍、月费用是 TVL 的 15%，**数据可疑**（可能是适配器口径问题），未核实 | — | gmsol 程序里有 ORDER_KEEPER、PRICE_KEEPER 等角色 | docs.rs gmsol | 未核实 | DefiLlama；docs.rs |
| Lighter LLP | 订单簿永续的当庄池 | zkLighter | 活跃 | TVL 1.004 亿（DefiLlama 2026-11-12）；tradingstrategy.ai 称 4 个金库合计 1.01 亿、近 30 天 APY 26.5%（**截止日期不明**） | — | 做市 + 清算对手方，承担 ADL 风险；按资产类别分桶 | — | 只对 LIT 质押者开放 **[二手]** | tradingstrategy.ai；DefiLlama |
| Ostium OLP | Ostium 的对手方金库 | Arbitrum | 活跃但小 | 随 Ostium TVL 230 万（DefiLlama）；APY 历史快照 28.69%（Blockworks）、20.95%（Launchy），均**无日期** | 30% 开仓费 | 交易者对手方，清算后剩余保证金归金库 | 合约 | 未查到 | 见上 |
| Gains gToken 金库 | gTrade 对手方 | 多链 | 萎缩 | 随 Gains TVL 661 万 | — | — | 合约 | — | DefiLlama；tradingstrategy.ai |
| MUX Perps | 聚合 + 自有池 | Arbitrum、Avalanche、BSC、Optimism | 休眠 | DefiLlama：TVL 870 万、OI 16 万、30 天费用 1.0 万 | — | — | — | — | DefiLlama |
| KiloEx、BMX、Pika V4、SYMMIO、Velar 等 | 小型预言机永续 | Base、BSC、opBNB、Optimism 等 | 小 / 休眠 | KiloEx TVL 129 万、OI 49 万；SYMMIO TVL 139 万、OI 15 万；Pika V4 TVL 9 万（DefiLlama 2026-11-12） | — | — | — | — | DefiLlama |

### 1.5 盘前、积分、FDV 盘

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Hyperliquid Hyperps | 未发币盘前永续 | HyperCore | 见 1.1 | 见 1.1 | 同主站 | 指数 = 自身标记价的 8h EMA | HL API | 同主站 | HL 文档 |
| Aevo Pre-Launch | 未发币盘前永续 | Aevo | **2026-11-12 API 里没有任何盘前市场**；Aevo 已转向 RWA / 预 IPO | — | — | — | — | — | Aevo API 实测 |
| Whales Market | 积分与代币 OTC、盘前交割 | Solana、Base、Arbitrum、Ethereum 等 | 很小 | DefiLlama：TVL 60 万、30 天费用≈0（2026-11-12）；累计成交说法 1.45 亿 / 3 亿+ 冲突、**无日期** | 成交后收 2.5%（二手） | 卖方抵押保证金，到期不交付则买方拿走抵押品 | 合约 | 无 KYC | CoinGecko 学院；Datawallet；DefiLlama |
| Polymarket "FDV one day after launch" 系列 | 二元预测盘（按 FDV 阶梯） | Polygon | 活跃 | 例：Base（10 亿到 80 亿多个档位）、Cap（5 亿档约 8% YES）、Predict.fun（15 亿档约 16% YES），**快照日期不明** | 跟 Polymarket 费率 | FDV = 总供应 × 价格，在"上线次日美东 16:00"取值；截止日前未发币则判 NO | Polymarket API | 见 01 号报告 | Frenzy Capital 镜像页 |
| CEX 盘前（Binance Pre-Market、Bybit / OKX 盘前永续） | 盘前现货或永续 | 中心化 | 活跃 **[训练数据]** | 未查 | — | HL Hyperps 的标记价上限直接引用"CEX 盘前合约加权中位价" | CEX API | 需 KYC | HL 文档 hyperps 页 |
| 预 IPO 永续（xyz、io、Polymarket Perps、Aevo、CEX） | 未上市公司的永续 | 多 | 活跃 | trade.xyz 规格表：ANT（Anthropic）在挂，初始价 125 美元、发现区间 ±50%、10x、全仓、预期上市 2026-11-20、宽限期至 2027-01-19；OURA 在挂；JIO、SHEIN、UNITREE、CXMT、SKHY、SPCX、QNT、CBRS 已转换为普通股票永续 | 预 IPO 资金费乘数 0.005（SPCX、QNT、CBRS 用 0.5） | 上市后转为普通永续；延迟超过宽限期可能触发替代结算（默认用上线至结算日的 TWAP） | — | — | docs.trade.xyz 规格表 |

### 1.6 冷门品类

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| mkts:BVIV（Kinetiq） | BTC 隐含波动率指数永续 | HIP-3 | 部署方已基本关停，BVIV 仍在挂 | OI 18.7 万美元、24h 成交 1.48 万；冲击价差 2.1%；5x（API，2026-11-12） | — | 资金费利率项 0.0011；14 天均值约 0 但单小时 ±0.4% | HL API | 未核实 | HL API |
| Volmex | 波动率指数 / 波动率永续 | Arbitrum、Ethereum、Polygon | 近乎停止 | DefiLlama TVL 13 万、费用≈0 | — | — | — | — | DefiLlama |
| Opyn Squeeth | ETH² 幂永续 | Ethereum | **2024-11-04 16:00 UTC 关闭**，所有仓位无冲击平仓，可在 opyn.co 领回 | DefiLlama TVL 51 万（残留待领） | — | — | — | — | Opyn Medium 公告 |
| nftperp | NFT 地板价永续 | Arbitrum **[训练数据]** | DefiLlama TVL = 0，**疑似停止**，未找到公告 | — | — | — | — | — | DefiLlama |
| Bounce.Tech | 杠杆代币（ERC-20，背后是 HL 永续仓位，动态再平衡） | HyperEVM | 活跃但很小 | DefiLlama：TVL 35 万（7 天 −42.7%）、OI 42 万、30 天费用 3.4 万 | 未查到 | 再平衡阈值、NAV 计算方式**未查到** | 合约 | 未查到 | Blockworks；DefiLlama |
| H100-PERP（Aevo） | GPU 算力租赁价格永续 | Aevo | 在挂 | 标记 3.4868、指数 3.5946（标记比指数低 3.0%），3x，价格带 15%（API 2026-11-12） | — | — | Aevo API | 未核实 | Aevo API |
| Hypercall | HL 上的期权 | HyperCore | 活跃 | DefiLlama OI 153 万（7 天 +43%） | — | 归 06 号期权板块 | — | — | DefiLlama |

### 1.7 预言机与基础设施

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Chainlink Data Streams | 低延迟拉取式预言机 | 多链 | 活跃 | GMX 2023-10 起首发合作方 | 付费，需认证的 WebSocket | 链下签名报告，执行时带入链上验证；更新频率说法 300 ms（RedStone 对比文）到约 400 ms（其他供应商页），都是竞品或厂商资料 | 需申请 | — | GMX substack；RedStone 2026-03-30；Glassnode 延迟监控页 |
| Pyth Lazer / Pyth Pro | 低延迟价格流 | 多链 | 活跃 | Pyth Pro 30 天费用 104 万美元（DefiLlama 2026-11-12） | 付费 | 1 ms、50 ms、200 ms 三档流；Coinbase International 2025 年接入 | 需申请 | — | Pyth 博客；The Block；DefiLlama |
| Edge（Chaos Labs） | 预言机 | Solana 等 | 活跃 | Jupiter Perps 主预言机 | — | 见 Jupiter 一行 | — | — | docs.jup.ag |
| Stork | RWA 预言机 | 多链 | 活跃 | Ostium RWA 定价 | — | — | — | — | Ostium 资料（Datawallet 转述） |
| HIP-3 部署方自建预言机 | 部署方喂价 | HyperCore | 活跃 | 每个 DEX 通过 `setOracle` 子部署者喂价；Paragon 的部署者自己就是 oracleUpdater | — | 同一只股票在不同部署方的预言机价格可以不同（例：2026-11-12 09:00 UTC para:UNITREE 预言机 104.58 vs xyz:UNITREE 103.93，差 0.63%） | HL API `perpDexs` | — | HL API |

### 1.8 已死、关停或休眠（汇总，详见第 3 节）

| 名称 | 死因 / 状态 | 时间 | 来源 |
|---|---|---|---|
| Drift Protocol | 2026-04-01 被盗约 2.80–2.954 亿美元（Mandiant 认定朝鲜相关黑客，管理员密钥被盗 + Solana durable nonce）；Tether 支持重启；据 ThreatCluster 改名 Velocity DEX 重启（2026-07-02）。DefiLlama：Drift Trade TVL 64 万、OI 0；Velocity OI 20 万 | 2026-04 | drift.trade 更新；The Defiant；Rekt；DefiLlama |
| Perennial V1 / V2 | DefiLlama 标为死亡 | 2026-06-30 | DefiLlama |
| Polynomial Trade | DefiLlama 标为死亡 | 2026-02-13 | DefiLlama |
| IntentX | DefiLlama 标为死亡 | 2026-01-08 | DefiLlama |
| Vela Exchange | DefiLlama 标为死亡 | 2025-01-01 | DefiLlama |
| Level Perps | TVL = 0 | — | DefiLlama |
| HMX | TVL 1 万美元 | — | DefiLlama |
| Synthetix V3（Base、Arbitrum） | TVL = 0；Synthetix V4（Ethereum）TVL 87 万、OI 34 万、30 天费用 0.4 万；Kwenta 在 DefiLlama 只剩"永续聚合器"空条目 | — | DefiLlama |
| Opyn Squeeth | 主动关闭 | 2024-11-04 | Opyn Medium |
| Felix、Ventuals、HyENA、dreamcash、Kinetiq（HIP-3） | 主动关停 | 2026-06 至 2026-10 | 见 1.2 |
| Aevo Pre-Launch | 当前无在挂盘前市场 | 2026-11-12 快照 | Aevo API |
| Jupiter JLP Delta Neutral 官方金库 | 停止支持、资金已自动退回 | 日期未写 | docs.jup.ag |
| Zeta、FlashTrade、Parcl V3、Adrena、Tigris、LogX、Vertex Perps、MYX | TVL 接近 0 | — | DefiLlama |

---

## 2. 套利与类做市机会

下面按"对 1 千到 5 万美元、无美国身份、能写代码的个人"的吸引力从高到低排。评分见汇总页面 https://pokerface4am.github.io/arb-library/ ，正文只写事实和推理。

### 2.1 HIP-3 同标的跨部署方价差，以及 HIP-3 与 Polymarket Perps / Aevo 之间的价差

**机制**
- 同一只股票（如 NVDA、SKHX、UNITREE）同时在 trade.xyz、EntropyIO、Paragon 上有永续，三家各自喂价、各自有盘口。两条腿都在 HyperCore 上、都是 USDC 保证金，下单走同一个 API，链上确认在同一套撮合引擎里，腿风险比跨链、跨所小得多。
- 价差来源：①部署方的预言机构造不同（数据源、汇率换算、休市时的内部 EMA）；②薄盘口被单边大单推开；③资金费乘数不同（xyz 普通股 0.5，io:ANTH 0.125，pre-IPO 0.005），导致标记价相对预言机的溢价收敛速度不同。
- 延伸：与链下的 Polymarket Perps、Aevo 做同一个标的，两条腿不在一个系统，但都是 USDC 类保证金、都没有 KYC。

**证据与数字**（全部为本次 API 实测）
- io:NVDA 对 xyz:NVDA，2026-10-29 至 11-12 共 337 个小时收盘价：价差均值 +0.031%，标准差 0.090%，最小 −0.362%，最大 +1.032%；|价差| > 0.1% 的有 52 小时，> 0.2% 的 9 小时，> 0.5% 的 1 小时。周末均值 +0.055%、标准差 0.110%，工作日均值 +0.021%、标准差 0.079%。日均名义成交：xyz 2.736 亿美元，io 550 万美元。
- para:UNITREE 对 xyz:UNITREE：均值 +0.267%，标准差 0.310%，最小 −0.502%，最大 +1.248%；> 0.5% 的有 78/337 小时。但要注意，09:00 UTC 快照里两家预言机本身就差 0.63%（para 104.58 vs xyz 103.93），所以这个价差有一部分是"预言机不同"造成的、**不一定会回到 0**。两边的资金费都是负的（多头收钱）：para 14 天均值 −0.0278%/h（日 −0.667%），xyz −0.0212%/h（日 −0.510%）。做"多 para、空 xyz"一天净收资金费约 0.157%，但要先付进场时 para 的溢价。
- io:SKHX 对 xyz:SKHX：io 上线时间短，只重叠 34 小时，均值 −0.018%，标准差 0.115%。
- Polymarket Perps SP500 对 xyz:SP500：330 小时，均值 +0.013%，标准差 0.051%；周末（93 小时）标准差只有 0.020%、最大 0.057%；工作日最大 0.284%，出现在亚洲时段（11-04 04:00、11-09 01:00 UTC）。说明大指数已经被人拉得很紧。
- 2026-11-12 09:00 UTC 单点快照，相对 xyz 中间价：多数美股在 Polymarket Perps 上 −0.1% 到 +0.3%、在 Aevo 上 0 到 +0.5%（NBIS：PM +0.68%、Aevo +0.51%；SNDK：PM +0.32%、Aevo +0.49%）。商品差得更多（黄金 PM −0.51%、白银 −1.15%、WTI −0.55%），但这很可能是**各家参考的期货合约月份不同**，属于基差 / 展期风险，不是无风险价差。
- 成本：xyz 与 io 的增长模式 taker 费约 0.009%，开平两腿四次 taker 合计约 0.036%；io:NVDA 冲击价差 0.058%（单腿半价差约 0.03%）。粗算全 taker 往返总成本约 0.1%–0.12% **[推断]**，所以只有偏离均值超过 0.12%–0.15% 的时刻值得做；薄的一腿挂 maker 能明显降成本。

**资金与基础设施**
- 1 千到 5 万美元够用，容量主要被薄的一边卡住：io:NVDA 日成交约 550 万，para:UNITREE 约 120 万。
- 需要：HL WebSocket 订阅多个 DEX 的盘口和 `activeAssetCtx`；每个 HIP-3 DEX 是独立的保证金账户，要在各 DEX 间划转 USDC；最好跑在离 HL API 节点近的机房。Polymarket Perps 与 Aevo 需要另开账户，资金分散。
- 小时级收盘价会低估小时内的尖峰，真要做应该先用 tick 级或 1 分钟级数据回测 **[推断]**。

**竞争**：大指数（SP500）已经很紧，说明有专业做市商在跨所对齐；薄标的（para、io 的个股）竞争看起来不激烈（价差能长时间停在 0.3%–1%），但这也可能意味着容量太小、没人愿意做。没有找到公开的同类 bot 盈利数据。

**风险**
- 预言机不同导致的"永久价差"（para:UNITREE 的例子）；部署方随时可以 `haltTrading` 按标记价结算（2026 年已有 6 家部署方关停）；发现区间与 OI 上限会让一条腿突然无法加仓；周末内部 EMA 定价时两家各走各的；隔离保证金市场爆仓不会互相抵扣；ADL 会优先砍掉"盈利且高杠杆"的那条腿，留下另一条裸露。
- 跨到 Polymarket Perps 时还有 pUSD 与 USDC 的兑换、链下撮合的对手方风险、各家清算费（PM 的 SP500 清算费 0.5%）。

**补贴**：HL 没有做市商计划；trade.xyz 文档没写积分，但 Felix 创始人把 trade.xyz 的优势归因于"预期空投带来的品牌和流动性飞轮"——这是市场预期，不是官方承诺。

**来源**：HL API 实测；HL 文档 HIP-3、fees 页；docs.trade.xyz；docs.polymarket.com/perps；Polymarket Perps API；Aevo API；PANews。

### 2.2 预 IPO 永续的跨场所定价与"上市转换"窗口（当前焦点：Anthropic）

**机制**
- 同一家未上市公司在多个场所有永续，报价单位还不一样：trade.xyz 按"预期每股价格"（xyz:ANT），EntropyIO 和 Polymarket Perps 按"每 1 美元 = 10 亿美元估值"（io:ANTH、PM ANT），CEX 各有各的合成指数。上市前没有外部现货，价格全靠各自盘口和自定义指数，所以场所之间能拉开很大价差；上市后所有合约都要挂钩同一个纳斯达克股价，价差理论上会收敛。
- 可做的两种：①上市前跨场所价差（按股本换算后的估值差）；②上市转换窗口里，预 IPO 合约相对真实开盘价的系统性偏差（这是方向性判断，不是套利）。

**证据与数字**
- 2026-11-12 09:00 UTC 快照：io:ANTH 中间价 1817.35（隐含 1.817 万亿），PM ANT 1817.1（两者相差 −0.01%），xyz:ANT 104.28 美元 / 股。io / xyz 的比值约 17.43，等于说两家对"完全稀释股本约 174 亿股"的理解一致 **[推断]**。Aevo ANTHROPIC-PERP 标记 1382.57，如果单位同样是"十亿美元估值"，那就比 io 低 23.9%；但 Aevo 这份合约 OI 只有 4.54 张（约 6300 美元），单笔名义上限 10 万美元，指数和标记价几乎一样，说明它很可能是用自家（或某个私募轮）参考价，**单位和指数方法都没核实**，不能当成套利信号。
- 规模：xyz:ANT OI 1.052 亿、24h 成交 4970 万；io:ANTH OI 2.017 亿、24h 成交 4706 万；PM ANT OI 约 32 万美元（176.75 张 × 1817）。
- 上市时间：Anthropic 2026-10-26 公开递交 S-1，纳斯达克代码 ANT，价格区间和股数空白；trade.xyz 规格写预期上市 2026-11-20、宽限期到 2027-01-19；FutureSearch 预测定价在 11-20 到 11-24；有一项 D.C. 巡回法院全院复审请愿可能导致延迟（以上为二手）。
- 历史转换（Arrakis，SpaceX 2026-06-12）：上线早期 trade.xyz/OKX 与 Binance/Aster 的标记价最多相差约 10%；上市当天早上四个按股报价的场所已收敛到 1.2% 以内（175.2–177.2 美元）；按估值报价的场所在 1.95–2.18 万亿（按 130.8 亿股换算）。纳斯达克开盘 150 美元，开盘后 30 分钟 VWAP 160.97 美元；所有场所都高估：相对开盘价 Ventuals +15.3%、trade.xyz +18.2%，相对 30 分钟 VWAP +7.5% 到 +10.1%。开盘后 30 分钟内各场所与股票在 160–163 美元附近汇合，六个场所合计成交约 17.1 亿美元（Binance 12.1 亿，trade.xyz 2.014 亿）。
- 价差与深度（SpaceX 上市前两天）：中位价差 OKX 0.60 bps、Binance 0.60、trade.xyz 3.0、Aster 4.8、Lighter 60.8、Ventuals 51.6；±50 bps 深度 OKX 128 万、trade.xyz 15 万、Binance 10 万、Lighter 7.8 万、Ventuals 3100 美元。
- 其他转换：Cerebras 偏差 −18.5%，Quantinuum +36.8%（Arrakis）；Blockworks 称 CBRS 最后一小时 VWAP 比开盘价高 1.2%，最后一分钟高 2.8%。arXiv 2609.05433（Gupta & Polson，2026-06-22）认为 SpaceX 预 IPO 永续的共识价比承销定价更准地预测了二级市场成交价，并把"上市前溢价"解释为市场分割造成的结构性溢价。

**资金与基础设施**：两边按股本换算对冲需要知道最终股数（S-1 修订版出来前未知）；xyz:ANT 最高 10x、全仓，io:ANTH 的最大杠杆 API 显示 15x（2026-11-12），而二手资料写 3x 或 6x，**冲突**；需要实时盯 S-1/A、定价公告和各场所的转换公告。

**竞争**：SpaceX 时 CEX 占了 76.5% 的流量，专业做市商在 OKX、Binance 上的价差不到 1 bp，说明主流场所之间已被高度对齐；机会主要在薄场所（Ventuals 当时 50 bps 价差）和单位换算不透明的场所。

**风险**
- 结算规则不同：xyz 是"转为普通永续"；io 是"可能参照公开股票，取决于合约文件"、未上市则按 30 天 TWAP 结算；Aevo 规则未查到。两边转换方式不同时，"收敛"并不保证。
- 上市延迟、价格区间公布后估值跳变、发现区间 ±50%、转换当天波动极大（SpaceX 实现波动率 60%，Cerebras 282%）、OI 上限、部署方关停（Ventuals 在 SpaceX 后两周就关了）。
- 押"转换时高估"是方向性交易：Cerebras 是低估 18.5%，方向并不稳定。

**补贴**：无。

**来源**：HL API；Polymarket Perps API；Aevo API；docs.trade.xyz 预 IPO 规格表；Buildix；Arrakis SPCX 文；Blockworks 0xResearch；arXiv 2609.05433；letsdatascience、FutureSearch（二手）。

### 2.3 HIP-3 长尾股票盘的做市

**机制**：trade.xyz 有一批成交很小的股票和亚洲市场永续，盘口冲击价差很宽，但交易时段内有外部预言机（真实股价）做锚。bot 围绕预言机价双边挂单，赚点差；增长模式下 maker 费只有 0.003%（标准模式 0.03%），几乎不吃掉利润。库存可以用同一 DEX 上相关性高的大市场（XYZ100、SP500、SMH）或别的场所同名合约对冲。

**证据与数字**（2026-11-12 API）
- xyz 122 个市场里，24h 成交不到 10 万美元的有 13 个，冲击价差中位数 1.64%；不到 100 万美元的 48 个，中位数 0.48%。
- 具体例子（冲击价差 / 24h 成交）：CAMBRICON 9.58% / 7.08 万；ICE 4.53% / 3.93 万；BIRD 4.24% / 8.29 万；UMC 3.95% / 10.5 万；CVX 3.73% / 15.9 万；RELIANCE 2.56% / 2754 美元；NCLD 2.41% / 15.8 万；HO（取暖油）2.02% / 5.99 万；JIO 1.76% / 3.74 万。
- Paragon 更薄：UNITREE 0.68%（但 24h 成交 395 万）、10Y 0.97%、CIFR 1.44%、ANSEM 2.27%。
- 对比：HL 主站 52 个 24h 成交不到 10 万的加密小币冲击价差中位数只有 0.34%，因为 HLP 本身就在这些市场做市，个人很难与之竞争 **[推断]**；HIP-3 市场 HLP 不做（HLP 是 HL 主站的协议金库，HIP-3 由部署方自理）**[推断，未找到明确文档]**。

**资金与基础设施**：每个市场几千美元库存即可；需要外部股价源（交易时段内 xyz 的预言机就是外部公允价，可直接用 `oraclePx`）、休市时段停止或加宽报价的逻辑、事件日历（财报、拆股——拆股时 xyz 会先结算再按新基准重开，挂单会被取消）。

**竞争**：很薄的盘口本身说明专业做市商没兴趣。缺点也在这里：成交量太小，粗算一个市场一天只能赚几十到一两百美元 **[推断]**，要铺很多市场才有意义。

**风险**：逆向选择（知道消息的人先吃你）；休市时预言机变成内部 EMA、没有外部锚；跳空（财报、监管消息）；隔离保证金市场单个爆仓；部署方关停或调参；ADL；增长模式的费用乘数可在 30 天冷却后被改。

**补贴**：只有 maker 返佣档位（量太小拿不到）；无做市计划。

**来源**：HL API；docs.trade.xyz；HL 文档 fees 页。

### 2.4 订单簿永续上"接清算单"（清算流做市）

**机制**：HL 的清算先把整个仓位以市价单打到盘口，只有权益跌到维持保证金的 2/3 以下且盘口没接住，才由 HLP 的清算金库接管；HL 文档原话说这种设计"让所有用户竞争清算流"。Polymarket Perps 也是系统发 reduce-only IOC 单到盘口。所以在薄盘口里、大仓位清算价附近预先挂单，可以以折价接到被迫卖出的仓位，再在盘口恢复后平掉或对冲。HL 的 `clearinghouseState` 可以查任意地址持仓，因此大仓位的清算价可以算出来。

**证据与数字**
- HL 规则：10 万 USDC 以上的仓位每次只把 20% 打到盘口，之后有 30 秒冷却；不收清算罚金（HL 文档）。xyz：清算价在发现区间外时不会被清算，后备清算只对全仓资产。
- 2025-10-10 全市场 24h 清算约 190 亿美元，HL 处理超过 100 亿；CoinGecko 估计 HLP 那个周末因此赚了约 4150 万美元（约 10% 回报）；2026-01-31 一笔 ETH 杠杆多单被清算让 HLP 赚约 1500 万（5.8%）。两次合计约占 HLP 历史总利润的 41%（CoinGecko 2026-07-02）。这说明清算流里确实有很厚的利润，但大头被 HLP 拿走。
- 风险方面的数字：一篇观点文称 2025-03 到 2026-03 之间清算机制操纵从永续 DEX 金库里拿走超过 2500 万美元（**未核实**）。

**资金与基础设施**：需要实时监控大户持仓与清算价、盘口深度；资金越多越能接大单，5 万美元在主流币上作用有限，在 HIP-3 薄盘口或 HL 长尾币上更可能接到折价成交 **[推断]**。

**竞争**：HLP、专业做市商、其他清算狙击 bot。

**风险**：接飞刀（清算往往发生在趋势最猛的时候）；被别人故意制造的清算陷阱（JELLY、POPCAT 那类操纵事件里，接盘方亏损）；ADL。

**补贴**：无。

**不属于套利，已排除**：故意推价触发别人清算、或在自己大仓位后面挂假买墙然后撤单（POPCAT 2025-11 事件模式），属于操纵，不写方法。

**来源**：HL 文档 liquidations 页；CoinGecko HLP 分析；docs.polymarket.com/perps；docs.trade.xyz。

### 2.5 当庄金库（HLP、JLP、GM、LLP、OLP）作为"被动做市"仓位，以及对冲版本

**机制**：存钱进协议金库，相当于把钱交给协议去当所有交易者的对手方（或做市），收手续费、清算收益，承担交易者盈利和尾部风险。对冲版本是存 JLP / GM 这类含币种敞口的池子，再在 HL 或 CEX 做空对应币种，只留费用收益。

**证据与数字**
- HLP：TVL 1.497 亿（2026-11-12），一个月内从 1.813 亿流出约 3160 万；API `apr` 24.6%；最近 30 天 PnL +216 万（按平均 TVL 约 1.65 亿粗算月化 1.3%、年化约 16% **[推断]**），而且这 216 万几乎全部来自最后一周（+217 万），前三周基本持平——收益非常不均匀。历史最大单日收益 2025-10-10 约 4150 万；POPCAT 事件（2025-11-12）实现坏账约 490 万；JELLY 事件（2025-03-26）峰值浮亏 1200–1350 万，最后反而盈利约 70 万。锁定期 4 天。
- JLP：TVL 6.30 亿，30 天费用 832 万，按 75% 归 JLP 估费用年化约 11.9% **[推断]**；不含 SOL/ETH/BTC 价格变动和交易者盈亏。官方的 Delta Neutral 金库（Neutral Trade 运营，在 Binance 做空对冲，1% 管理费 + 25% 业绩费）已经停掉。
- GMX v2 EVM：TVL 1.954 亿，30 天费用 133 万，按 63% 估 LP 费用年化约 5.1% **[推断]**；第三方博客的 28%–33% 说法差距很大。GMX known-issues 文档还写了：GM 池超过 `pnlToPoolFactorForTraders` 上限时会触发 ADL，GLV 存款人可能从随后的 ADL 中获利。
- Lighter LLP：TVL 1.004 亿，近 30 天 APY 26.5%（截止日不明）；只对 LIT 质押者开放。
- Ostium OLP：历史快照 20.95%–28.69%，无日期；当前池子只有 230 万。

**资金与基础设施**：门槛最低，几十美元起；对冲版本需要能在 HL 或 CEX 开空，并定期按池子成分再平衡。

**竞争**：不是竞争型策略，收益随资金流入被摊薄。

**风险**：交易者集体盈利时金库亏钱；被操纵（JELLY、POPCAT）；智能合约与预言机风险；对冲腿的资金费为负时侵蚀收益；JLP 的市场价可能偏离虚拟价；锁定期和赎回排队。

**补贴**：HLP 没有积分；Lighter LLP 要求质押 LIT（等于强制持币）。

**来源**：HL API；HL 文档；CoinGecko；docs.jup.ag；DefiLlama；tokenomics.com；tradingstrategy.ai；gmx-docs known-issues。

### 2.6 链上股票永续与 CEX 股票永续、现货之间的基差（SK 海力士案例）

**机制**：同一只股票在 Binance、OKX、HL（xyz）三处都有永续，资金费规则和指数算法各不相同；周末和韩国 / 美国休市时，各家内部定价各走各的，价差拉开；再加上现货（通过券商买韩国正股或港股杠杆 ETF）当对冲。

**证据与数字**（ChainCatcher 2026-07-24 转述 X 用户 GodpanSen 的复盘，仓位和盈亏**无法从公开数据核实**）
- 周末 Binance 合约比 HL 高约 30 美元（SK 海力士股价约 900 多美元，约 3%）；极端时合约比韩国正股溢价 40 美元以上；长期价格排序 Binance > OKX > HL。
- 一笔"空 Binance、多 HL"约 1000 万美元仓位，平均价差约 25 美元；作者称 6 月起一个多月合计进账 60 万美元以上，其中韩元汇率损失约 6 万。
- 可核实的部分：Binance 2026-06-01 上线三只股票永续时资金费上下限 ±2%，07-15 收窄到 ±0.5%、结算周期从 8 小时改为 4 小时。
- 本次快照里 xyz:SKHX 与 io:SKHX、Aevo SKHX、PM SKHYNIX 之间只差 0.09%–0.29%（2026-11-12，工作日亚洲时段），说明 7 月那种 3% 级别的价差现在至少在工作日已经不见了。

**资金与基础设施**：需要 CEX 账户（KYC）、券商账户（买韩股 / 港股）、跨币种资金调度；作者称套利只用了两三成资金，本金门槛高。

**竞争**：案例公开后跟进者变多，规则也被交易所修改。

**风险**：资金费翻转；交易所改规则（Binance 已经改过一次）；杠杆 ETF 每日再平衡损耗；汇率敞口；后两种做法已包含方向判断。

**补贴**：无。

**来源**：ChainCatcher 2026-07-24；HL / PM / Aevo API 快照。

### 2.7 周末与休市时段的做市，以及开盘回归

**机制**：trade.xyz 在外部市场休市时仍然 24/7 交易，预言机切换到内部 EMA，价格只能在发现区间内移动；周末它成了主要的价格发现场所。做市商在周末提供流动性收点差，到外部市场（CME、纳斯达克）开盘时，价格会被拉回外部价格，此前站错方向的库存可以在开盘瞬间用外部市场对冲。

**证据与数字**（Arrakis，2026 年 2–3 月伊朗局势期间的原油周末）
- 周末成交从 W1（02-27 至 03-01）2530 万美元涨到 W3（03-13 至 03-15）5.5 亿美元。
- 发现区间限制：xyz:CL 20x、理论 ±5%；W2 CME 跳空 +20.7%，xyz:CL 被卡在约 +5.4%（价格平了 40 小时），只捕捉到约 26% 的真实波动；W3 起 trade.xyz 上线"Discovery Bounds V2"，区间不再固定为 1/杠杆。
- 开盘回归：CME 重新开盘后 10 分钟平均绝对偏离，xyz:CL 0.60%（W1）/ 0.76%（W2）/ 1.74%（W3，部分是合约换月造成），flx:OIL 1.29% / 1.84% / 1.98%；"盯着 CLJ6 tick 数据的自动化 bot 在 CME 开盘几秒内就抹平了基差"。
- 深度：xyz:CL 工作日中位价差 4.1 bps、±10 bps 深度 36.8 万；W2 周末 ±5 bps 只有 1.3 万–1.5 万美元，薄的时候 km:USOIL 和 flx:OIL 的 ±5 bps 几乎为 0。
- Binance Research（CoinDesk 2026-04-11 转述）：黄金类永续周末走势与周一开盘跳空方向一致的比例 89%，相关性约 0.80，"捕获比例"中位数 57%；周末成交约为工作日的 38%。
- 风险事件：一名巨鲸在纳斯达克休市的周日用约 1000 万美元空单把 XYZ100 打下约 4%（一小时内被买回），引发周末清算争议（The Defiant，二手，正文未能加载）。

**资金与基础设施**：需要能在外部市场重新开盘时对冲（CME 期货账户或其他 24/7 场所），否则就只是在周末承担方向风险；需要识别合约换月、节假日日历。

**竞争**：大市场（CL、XYZ100、SP500）周末已有资金雄厚的做市商；Felix、Kinetiq 这类薄场所已经关停，跨场所的周末价差机会随之消失。

**风险**：跳空超过区间时库存被锁死（W2 卡住 40 小时）；区间算法已改为动态；周末巨鲸砸盘；清算价落在区间外时暂不清算，开盘一次性跳过去可能直接穿仓。

**补贴**：无。

**来源**：Arrakis HIP-3 原油文（元数据日期 2026-03-12 / 2026-11-11 冲突）；docs.trade.xyz；CoinDesk 2026-04-11；The Defiant。

### 2.8 盘前合约、积分 OTC、FDV 预测盘之间的一致性

**机制**：一个未发币项目同时存在三种价格：①盘前永续（HL Hyperps、CEX 盘前）给出 FDV 点估计；②积分 OTC（Whales Market）给出每积分价格，乘以兑换比例也能推出 FDV；③Polymarket "上线次日 FDV 高于 X" 阶梯给出 FDV 的分布。三者在逻辑上必须大致一致：如果盘前永续隐含 FDV 远高于某档 K，那么"FDV > K"的 YES 价格就不该很低。

**证据与数字**：没找到系统性研究。只有零散数据：MON 盘前隐含 FDV 约 150 亿（The Block 2025-10）；Polymarket Cap 5 亿档约 8% YES、Predict.fun 15 亿档约 16% YES（日期不明）。HL Hyperps 的标记价上限 = 1.5 × CEX 盘前合约加权中位价，说明 HL 主动把自己的盘前价锚到 CEX。

**资金与基础设施**：小资金可做；需要解析 Polymarket 的结算规则、项目总供应、积分兑换比例。

**竞争**：未知。

**风险**：FDV 定义差异（总供应 vs 流通、数据源、取值时刻是"次日美东 16:00"，而盘前永续是在 CEX 上现货后"不久"才转换）；积分兑换比例不确定；Whales Market 卖方违约只赔抵押品；盘前永续本身的指数就是自己标记价的 EMA，可被单边资金推高。

**补贴**：无。

**来源**：HL 文档 hyperps 页；The Block；Frenzy Capital 镜像页；CoinGecko 学院。

### 2.9 新币上线首日的跨所价差

**机制**：同一个代币在不同交易所上线的时间不同，充提通道开放时间也不同；先上线的场所价格先跑，后上线的场所开盘瞬间常常偏离。盘前永续转普通永续时也会有一次跳变。

**证据与数字**：IOSG 统计 2026 年至 5 月中旬的 207 条上币记录（92 个代币）：Coinbase 是最主要的首发平台（67% 的代币在被追踪交易所里首发于 Coinbase），Bybit 和 Binance 永续首发比例也高、常在同一周上线，韩国交易所一般在最后（ChainCatcher 转述）。另有研究称价格在上币公告到上线之间就已经涨完，上线后风险调整收益平淡甚至为负；成交量则在首周明显放大。没有找到首日跨所价差大小的系统数据。

**资金与基础设施**：需要多个 CEX 账户（KYC）、预先在各所备好两种币、能做空的场所。

**竞争**：非常激烈，CEX 做市商和量化团队都在做。

**风险**：充提不开放、链拥堵、借币做空不可得、上线瞬间的极端波动、盘前合约转换规则。

**补贴**：无。

**来源**：ChainCatcher（IOSG 报告转述）；Blockworks 上币研究报道。

### 2.10 预言机定价池（GMX、Jupiter）上的"平衡单"与 HL 对冲

**机制**：GMX v2 的资金费由多空大的一边付给小的一边，且把池子往平衡方向推的单获得正价格冲击；Jupiter 只收借贷费。可以在 GMX 上开"被付资金费"的那一边、在 HL 反向对冲，赚两边资金费之差加正价格冲击。

**证据与数字**：GMX known-issues 文档写明正负价格冲击费率不同、跨市场可以降低价格冲击；没有找到这个策略的公开实测收益。DefiLlama 显示 GMX EVM OI 只有 5360 万，空间不大。

**资金与基础设施**：每笔需付执行费（gas）；两段式执行有几秒延迟。

**竞争**：未知。

**风险**：执行由许可 keeper 完成，成交价格是执行时的预言机价；资金费随时翻转；ADL；GMX 的正价格冲击有上限 **[训练数据]**。

**补贴**：GMX 历史上有过返佣与激励计划，当前情况**未核实**。

**来源**：gmx-docs known-issues；GitHub gmx-synthetics；DefiLlama。

### 2.11 冷门：BVIV 波动率永续、杠杆代币、算力永续

- **mkts:BVIV**：Kinetiq 的 DEX 已基本关停但 BVIV 还挂着，OI 18.7 万；资金费 14 天均值约 0 但单小时在 −0.41% 到 +0.34% 之间摆动，冲击价差 2.1%。可以想象"在资金费极端时反向开仓 + 用期权对冲波动率"，但部署方随时可能结算下架，深度太浅。**[推断] 不值得做。**
- **Bounce.Tech 杠杆代币**：TVL 35 万、OI 42 万；NAV 计算与再平衡阈值未查到，无法评估折溢价套利。
- **Aevo H100-PERP**：标记比指数低 3.0%，3x、价格带 15%，深度和对冲工具都不清楚。

### 2.12 无许可的清算 / keeper 奖励

- **Synthetix V3/V4**：SIP-304 规定清算人拿可配置奖励，仓位价值不够时拿走全部抵押品；SIP-356 加了按 gas 计的 keeper 奖励；官方开源 keeper。但 V3 TVL 已为 0、V4 OI 只有 34 万，奖励总量可以忽略。
- **Velocity（原 Drift）**：Drift 的 keeper-bots-v2 与 keep-rs 清算 bot 开源，清算人需自备抵押；但 Velocity OI 只有 20 万。
- **GMX、Jupiter、Ostium、Polymarket Perps、HL**：清算由许可 keeper 或系统完成，外部 bot 没有入口（HL 与 PM 只能走 2.4 节的"接清算单"）。

---

## 3. 已失效的机会

| 机会 | 何时失效 | 原因 | 来源 |
|---|---|---|---|
| GMX v1 预言机抢跑（看到预言机更新前就按旧价开仓） | 2022 年起逐步堵上，2023-10 v2 上 Chainlink Data Streams 后基本关闭 | 早期据称约 10% 的协议利润被抢跑吃掉；先用两笔交易 + 5 秒"减速带"，再换成执行时取签名价的拉取式低延迟预言机 | Binance Square 转载的 Adrian Chow 文；GMX substack；Cointelegraph 2023-04 |
| Synthetix 早期预言机抢跑 | 2020 年前后 | 用"费用追索"（fee reclamation）机制和动态手续费堵上 **[训练数据，本次未核实]**；2019 年 sKRW 预言机出错被 bot 大额获利一事属于利用预言机错误，**不属于套利，已排除** | 训练数据 |
| gTrade 由第三方 NFT bot 触发限价单 / 清算拿奖励 | 2023 年前后 | 改为预言机节点自己触发 **[训练数据，本次未核实]** | 训练数据 |
| HIP-3 多部署方之间的价差（xyz vs flx vs km vs vntl vs hyna vs cash） | 2026-06-19 至 2026-10 底 | Felix、Ventuals 6 月关停，HyENA、dreamcash 下架，Kinetiq 10 月底关停；Felix 创始人称"继续部署 HIP-3 已不再是可行的竞争优势"；Blockworks 分析师估计除 trade.xyz 外多数部署方质押年化回报接近或低于 1%，trade.xyz 约 74% | PANews；GitHub PR #178；HL API |
| xyz:CL 周末"卡在 ±5% 区间、开盘吃回归" | 2026-03 中（W3） | trade.xyz 上线 Discovery Bounds V2，区间改为与杠杆无关的动态区间 | Arrakis |
| Kinetiq km:USOIL 无区间导致的周末过冲（W1 峰值 +18%，约为真实波动 2.5 倍） | 2026-10 底 | Kinetiq 关停 | Arrakis；PR #178 |
| SK 海力士 Binance / HL 3% 级周末价差 + Binance 资金费上限 | 2026-07-15 起减弱 | Binance 把资金费上下限从 ±2% 改为 ±0.5%、结算从 8 小时改 4 小时；2026-11-12 快照里各场所只差 0.1%–0.3% | ChainCatcher；本次 API 快照 |
| Drift 的 filler / JIT / 清算 keeper | 2026-04-01 | 被盗 2.8–2.954 亿美元，重启为 Velocity 后几乎没有流量 | drift.trade；Rekt；DefiLlama |
| Perennial keeper、Polynomial、IntentX、Vela、Level、HMX | 2025-01 至 2026-06 | 协议死亡或 TVL 归零（DefiLlama 标记死亡日期见 1.8） | DefiLlama |
| Squeeth 的资金费 / 幂永续相关策略（Crab 等） | 2024-11-04 | Opyn 主动关闭 Squeeth | Opyn Medium |
| Aevo 盘前合约与 HL / CEX 盘前之间的价差 | 2026-11-12 快照时已无盘前市场 | Aevo 转向 RWA / 预 IPO | Aevo API |
| 官方 JLP 对冲金库 | 已停止 | Jupiter 停止支持，资金退回 | docs.jup.ag |
| 用 HL 用户金库给 HIP-3 做市并收 10% 分成 | 从来不可行 | 用户金库只能交易验证者运营的永续，不能交易 HIP-3 和现货 | HL 文档（旧版） |
| Ostium / Gains 休市时的"旧价成交" | 设计上不存在 | RWA 跟随原市场交易时段，休市只能挂单，开盘按真实价执行 | Ostium 资料；Gains changelog |

**不属于套利，已排除**（只记事件，不写方法）：
- HL JELLYJELLY 挤压（2025-03-26）、POPCAT 买墙撤单（2025-11-12，HLP 坏账约 490 万）、"Fartcoin 相关事件"（2026-04）：都是通过操纵价格或制造清算从 HLP 获利，属于市场操纵。
- Drift 被盗（2026-04-01）、Level Finance 推荐奖励漏洞（2023）**[训练数据]**、Mango Markets（2022）**[训练数据]**：利用合约漏洞或操纵预言机。
- Aevo 2024 年交易量暴涨后被指刷量（CoinDesk 2024-03-15）；Ribbon 旧金库 2025-12 被盗 270 万：属于刷量或漏洞，不是套利。

---

## 4. 未能核实的内容

1. **HL 当前是否有在挂的 Hyperps 盘前合约**：API meta 没有标记字段，2026 年也没找到新的 Hyperps 上线公告。
2. **Aevo ANTHROPIC-PERP 的报价单位与指数方法**：1382.57 与 io / PM 的 1817 差 24%，可能是单位不同或参考价不同，没找到 Aevo 文档。
3. **io:ANTH 的最大杠杆和资金费乘数**：API 显示 15x、资金费乘数 0.125；二手资料写 3x / 6x、乘数 0.00125，互相冲突。
4. **Anthropic 的最终定价日、股数和各场所的转换细则**（尤其 io 和 Aevo）。
5. **trade.xyz 是否有积分 / 空投计划**：文档没写，只有市场预期。
6. **HIP-3 50 万 HYPE 门槛是否已下调**：文档仍写 50 万，PANews 说 2026-05 宣布会逐步降低。
7. **每个 HL 市场的冲击名义额**：本文的"冲击价差"是用 API 的 `impactPxs` 算的，没逐项核对对应的名义额，所以跨市场比较只能看量级。
8. **DefiLlama 的成交量数据**：衍生品成交量接口要付费，本文多数场所没有 30 天成交。HL 主站 OI 我用 API 求和得 84.6 亿，DefiLlama 是 66.2 亿，口径差异原因未查明。
9. **GMX Solana 的 OI（1.677 亿）相对 TVL（2287 万）高得离谱**，可能是适配器问题。
10. **Lighter、Veranta、QFEX、Ondo Perps、Aevo 的费率表与地区限制**，以及 Lighter 零售零费是否还在。
11. **Ostium 的当前费率**：新旧文档与 DefiLlama 三套数字冲突。
12. **HLP 是否也在 HIP-3 市场做市**：没找到明确文档，本文按"不做"推断。
13. **GodpanSen 的 SK 海力士套利盈亏**：作者自报，无法核实。
14. **nftperp 的关停时间和原因**：只看到 DefiLlama TVL 为 0。
15. **Whales Market 的违约率和当前成交量**。
16. **Synthetix 早期抢跑、gTrade NFT bot 奖励的具体关闭时间**：出自训练数据，没检索核实。
17. **X / Discord 上需要登录才能看的内容**（部署方公告、做市商分享）都没覆盖。
18. **The Defiant 关于 XYZ100 周末砸盘的报道正文**没加载出来，只有标题和副标题。

### 自我攻击记录（对抗审查）

- **"同标的跨部署方价差能赚钱"**：攻击点是小时收盘价会低估或高估真实可成交价差。结论：撑住一半——数字只证明价差存在、而且大多不大，不证明扣成本后能赚；正文已注明需要 tick 级回测、全 taker 成本约 0.1%–0.12%，并把 para:UNITREE 的价差拆出"预言机不同"这一部分。
- **"Aevo Anthropic 便宜 24%"**：攻击点是单位不一致。结论：没撑住，已改成"未核实，不能当信号"。
- **"预 IPO 转换时会收敛"**：攻击点是各场所的结算规则不同。结论：部分撑住——SpaceX 的历史显示开盘后 30 分钟内收敛，但 io 的规则写的是"可能"参照公开股价，已在风险里写明。
- **"HIP-3 长尾做市点差大所以赚钱"**：攻击点是点差大往往因为没人交易、逆向选择重。结论：已补上"量太小、一天几十到一两百美元量级"的粗算和逆向选择风险。
- **"HLP 年化 24.6%"**：攻击点是 API 的 `apr` 口径未知、30 天 PnL 几乎全来自最后一周。结论：已改成同时给出 API 数和按 30 天 PnL 粗算的约 16%，并写明收益不均匀、资金在流出。
- **数据时点**：所有 API 数据只是一个工作日亚洲时段的快照，周末和美股开盘时的结构可能完全不同；正文对 SP500 和 NVDA 给了 14 天分时段统计，其他标的只有单点。

---

## 5. 来源列表

一手（官方文档、API、合约）：
- Hyperliquid info API（`perpDexs`、`metaAndAssetCtxs`、`vaultDetails`、`fundingHistory`、`candleSnapshot`、`l2Book`、`spotMeta`），2026-11-12 实测：https://api.hyperliquid.xyz/info
- HL 文档 HIP-3：https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-3-builder-deployed-perpetuals
- HL 文档 费率：https://hyperliquid.gitbook.io/hyperliquid-docs/trading/fees
- HL 文档 资金费：https://hyperliquid.gitbook.io/hyperliquid-docs/trading/funding
- HL 文档 清算：https://hyperliquid.gitbook.io/hyperliquid-docs/trading/liquidations
- HL 文档 Hyperps：https://hyperliquid.gitbook.io/hyperliquid-docs/trading/hyperps
- HL 文档 协议金库：https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/vaults/protocol-vaults
- HL 文档 金库领队：https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/vaults/for-vault-leaders
- trade.xyz 文档全文：https://docs.trade.xyz/llms-full.txt
- trade.xyz 发现区间页：https://docs.trade.xyz/xyz-perps-specification/overview/discovery-bounds
- Polymarket Perps FAQ：https://docs.polymarket.com/perps/faq.md
- Polymarket Perps 行情接口文档：https://docs.polymarket.com/perps/market-data.md
- Polymarket Perps API（tickers、instruments、klines），2026-11-12 实测：https://api.perpetuals.polymarket.com/v1/info/tickers
- Aevo API（markets、statistics），2026-11-12 实测：https://api.aevo.xyz/markets?instrument_type=PERPETUAL
- Ostium 文档全文：https://docs.ostium.com/llms-full.txt
- Ostium 旧版费率页：https://ostium-labs.gitbook.io/ostium-docs/fee-breakdown
- Jupiter Perps 技术参考：https://docs.jup.ag/user-docs/trade/perps/technical-reference.md
- Jupiter JLP Delta Neutral：https://docs.jup.ag/user-docs/earn/jlp/delta-neutral.md
- Jupiter 开发者文档：https://developers.jup.ag/docs/perps
- GMX Role.sol：https://raw.githubusercontent.com/gmx-io/gmx-synthetics/main/contracts/role/Role.sol
- GMX known issues：https://gmx-docs.pages.dev/docs/api/contracts/known-issues
- GMX V2 + Chainlink Data Streams：https://gmxio.substack.com/p/gmx-v2-is-now-live-with-chainlink
- Synthetix SIP-304：https://sips.synthetix.io/sips/sip-304
- Synthetix SIP-356：https://sips.synthetix.io/sips/sip-356
- Drift 清算 bot 文档：https://docs.drift.trade/developers/trading-automation/liquidator-bots
- Drift 恢复计划：https://www.drift.trade/updates/recovery-plan-for-affected-users
- Opyn Squeeth 关闭公告：https://medium.com/opyn/squeeth-has-shutdown-a8a3c2869eaa
- Pyth Lazer 介绍：https://www.pyth.network/blog/introducing-pyth-lazer-launching-defi-into-real-time
- Kraken 预 IPO 永续 FAQ：https://support.kraken.com/articles/pre-ipo-perpetual-futures-faq
- GitHub keitaj/hyperliquid-bot PR #178（2026-11-08）：https://github.com/keitaj/hyperliquid-bot/pull/178
- DefiLlama 免费接口（2026-11-12）：https://api.llama.fi/overview/open-interest 、https://api.llama.fi/overview/fees 、https://api.llama.fi/protocols 、https://api.llama.fi/protocol/avantis

研究与数据分析：
- Arrakis，HIP-3 原油市场：https://arrakis.finance/blog/hip3-oil-markets
- Arrakis，SPCX 预 IPO：https://arrakis.finance/blog/spcx-pre-ipo
- arXiv 2609.05433，Perpetual Futures for Stocks: The SpaceX Pre-IPO Market：https://arxiv.org/abs/2609.05433
- CoinGecko，HLP 金库分析（2026-07-02）：https://www.coingecko.com/learn/hyperliquid-hlp-vault-analysis
- Blockworks 0xResearch，SpaceX 在纳斯达克之前交易：https://blockworks.com/newsletter/0xresearch/issue/post_63a2104e-91d1-40fe-af00-545966f52225
- Buildix，io:ANTH 订单流：https://www.buildix.trade/blog/anthropic-pre-ipo-perp-hyperliquid-io-anth-orderflow-2026
- CoinDesk 2026-04-11，周末永续预测周一开盘 89%：https://www.coindesk.com/markets/2026/04/11/crypto-perpetuals-predict-the-direction-of-wall-street-s-monday-open-with-89-accuracy-data-shows
- ChainCatcher 2026-07-24，SK 海力士跨市场套利：https://www.chaincatcher.com/article/2278011
- RedStone 预言机对比（2026-03-30）：https://blog.redstone.finance/2026/03/30/blockchain-oracles-comparison-chainlink-vs-pyth-vs-redstone-2026/

媒体与二手：
- PANews，HIP-3 分水岭：https://panews.io/articles/019ecf58-5c89-7115-b50c-3ba9359c11cd
- KuCoin 快讯，Felix 关停：https://www.kucoin.com/news/flash/felix-first-hip-3-platform-on-hyperliquid-announces-shutdown
- CryptoBriefing，Ventuals 关停：https://cryptobriefing.com/ventuals-shutdown-hip3-markets/
- CryptoBriefing，EntropyIO 上线：https://cryptobriefing.com/entropyio-pre-ipo-perps-hyperliquid/
- The Block，MON 盘前：https://www.theblock.co/post/373750/hyperliquid-lists-hyperps-monad-token
- The Defiant，trade.xyz 周末清算：https://thedefiant.io/news/defi/tradexyz-faces-backlash-after-whale-triggers-weekend-liquidations
- Decrypt，Polymarket 永续上线：https://decrypt.co/377483/polymarket-crypto-perpetual-futures
- letsdatascience，Anthropic S-1：https://letsdatascience.com/news/anthropic-files-s-1-for-nasdaq-ipo-under-ticker-ant-d013b0b0
- FutureSearch，Anthropic 定价日预测：https://futuresearch.ai/app/p/a/anthropic-ipo-pricing-date
- babypips，Coinbase 预 IPO 永续：https://www.babypips.com/news/headline-coinbase-pre-ipo-perpetual-futures-anthropic-openai-june-2026
- The Defiant，Drift 恢复框架：https://thedefiant.io/drift-sets-out-token-based-recovery-framework-for-usd295m-april-exploit
- ThreatCluster，Drift 改名 Velocity：https://threatcluster.io/cluster/drift-protocol-rebrands-to-velocity-dex-after-280m-exploit-l-a25adc88
- tradingstrategy.ai，Lighter 金库：https://tradingstrategy.ai/vaults/curators/lighter
- KuCoin 快讯，Lighter LLP 调整：https://www.kucoin.com/news/flash/lighter-adjusts-llp-infrastructure-to-enhance-liquidity-for-new-markets
- tokenomics.com，GMX 费用分配：https://tokenomics.com/articles/gmx-tokenomics-how-gmx-stakers-earn-30-of-protocol-fees
- earnifyhub，GM 池指南：https://earnifyhub.com/blog/crypto/gmx-v2-gm-pools-liquidity-guide-2026
- Hackernoon，gTrade v10：https://hackernoon.com/how-gtrade-v10-is-redefining-on-chain-derivatives-for-professional-traders
- Datawallet，Ostium：https://www.datawallet.com/crypto/ostium-protocol-explained
- Blockworks，Ostium：https://blockworks.co/news/ostium-dex-points-rwa-arbitrum
- alearesearch，Variational：https://alearesearch.substack.com/p/variational
- BlockEden，Variational：https://blockeden.xyz/blog/2026/05/03/variational-tradfi-on-chain-perp-platform-450-markets-cross-margin/
- Datawallet，Variational：https://www.datawallet.com/crypto/variational-explained
- Fintech Global，QFEX 种子轮：https://fintech.global/2026/03/05/qfex-launches-with-9-5m-seed-round-to-disrupt-global-trading/
- Blocmates，QFEX：https://www.blocmates.com/articles/where-to-trade-uranium-aapl-ai-stocks-with-up-to-50x-leverage
- CoinGecko 学院，盘前市场 / Whales Market：https://www.coingecko.com/learn/pre-markets-crypto-whales-market
- Frenzy Capital，Polymarket FDV 盘镜像：https://www.frenzycap.com/predictions/event/polymarket/base-fdv-above-one-day-after-launch
- Cointelegraph 2023-04，GMX 投票采用低延迟预言机：https://cointelegraph.com/news/decentralized-exchange-gmx-votes-to-use-chainlink-low-latency-oracles
- Binance Square（Adrian Chow，GMX 抢跑史）：https://www.binance.com/en/square/post/3959288105481
- Blockworks，再平衡杠杆（Bounce）：https://blockworks.com/rebalancing-leverage-from-rekt-to-reallocation/
- OAK Research，Paragon 10Y：https://oakresearch.io/en/hyperliquid/hip-3/markets/para:10Y
- DEV Community，永续 DEX 清算操纵（观点文）：https://dev.to/ohmygod/the-liquidation-game-how-whale-traders-are-weaponizing-perp-dex-mechanics-to-extract-millions-aob
