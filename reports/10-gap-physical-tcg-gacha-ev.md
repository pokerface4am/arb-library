# 实物卡牌 gacha、回购与收藏品衍生品的 EV 和价差套利

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 调研日期：2026-11-12。DefiLlama 数据于 2026-11-12 通过 `api.llama.fi` 读取，Collector Crypt 机器数据于同日通过其公开 API `/api/machines` 读取。
>
> 一句话结论：这个板块月流水约 2–3 亿美元，但它本质上是平台当庄的抽卡，不是撮合市场。头部平台用三道闸把"玩家侧正 EV"堵住了：回购价低于标价，EV 设上限（Collector Crypt 的池子 EV 超过上限时直接拒售），赔率跟着库存动态调整。所以照"开包后全部卖回"的打法，在 Collector Crypt 全部 173 台机器上都是负 EV，2026-11-12 的现金回报区间是 0.89–0.987。剩下能由 bot 做、可能赚钱的机会集中在边角：一是买入二级市场上标价低于回购价、仍在 72 小时窗口内的刚抽出的卡，转手卖给 Collector Crypt 回购；二是把便宜卡质押进 Top.Market 的 Earn 卡池，给平台当库存提供方；三是 Top.Market 的有限库存池（Finite）和全站奖池（Jackpot）的尾段 EV；四是 Phygitals 在 Jupiter 上的 100% 回购包；五是 Beezie 爪机库存漂移带来的窗口。这五条都只有平台文档或第三方工具作证据，没有任何公开的实盘收益数据，必须小额实测。卡价永续（PokePerps，现已改名 TradeX）在 2026-11-12 实测后端宕机、前端显示 0 个市场，基差交易无从谈起。

---

## 阅读说明

- **[推断]** 是我根据来源推出来、没有直接证据的结论；**[声明]** 是本次没能重新核对原文、凭检索摘要写的内容；**[假设]** 是为计算设定的前提。
- "现金 EV"（cash EV）指开包后把所有卡都按平台回购价卖回，拿回的 USDC 与包价之比。卡面 EV 指平台自报的卡值（insured value 或 FMV）与包价之比。两者的差就是回购折价。
- "净抽水"用 1 − 返还率 估算。DefiLlama 的口径各家不同，有的 fees 是扣回购后的净额，有的是毛额，逐家写在 1.8 节。
- DefiLlama 网页会 403，所有数字取自 `api.llama.fi/summary/fees/<slug>`（费用）和 `api.llama.fi/summary/dexs/<slug>`（成交量）。

---

## 1. 场所与产品清单

DefiLlama 的 Physical TCG 分类在 2026-11-12 共有 23 个协议（S2），名单是：Collector Crypt、Jupiter Gacha、Courtyard、Gacha TCG、Phygitals、Beezie、Top.Market、Gemint、PumpBox、CARDZ.GAME、DYLI、Ready Cards、Raflux、Rankz、YourGrails、Monster、Emporium、Collex、Chapool、NextRare、Shiny、Pull.fun、Grail.xyz。下面全部列出，外加名单之外的店面、卡价衍生品、卡牌抵押借贷和链下参照。

### 1.1 头部 gacha（有即时回购）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Collector Crypt（CC，含 Jupiter、Solflare、Magic Eden、Slabz 等集成店面） | 实物卡 gacha 加 marketplace、eBay 代拍、vault | Solana 为主，另有 Base、Robinhood Chain | 运行中，板块最大 | DefiLlama：30 日毛包销 2.024 亿美元，30 日净费用 1,473 万美元（扣回购后），7 日净费用 164 万美元，累计净费用 1.236 亿美元（2026-11-12）。Blockworks：30 日毛收入 2.02 亿美元，累计 14.77 亿美元，平均毛利率 6.09%，CARDS 市值 1.75 亿美元（2026-11-12 页面）。7 月 DAU 871（Messari，2026-08-20） | 包价 25 到 5,000 美元；回购 85%、90%、93% 的 insured value（公开机器），非公开机器另有 94% 和 100%；marketplace 卖方 2%；eBay 代拍 1% 成功费；入库免费；出库运费美国首卡 5.99 美元（超过 500 美元的卡 10.99 美元），加拿大 20.99、欧洲 29.99、其他地区 34.99 美元，每多一张加 3 美元 | 每包 1 张卡。VRF 先抽档（common、uncommon、rare、epic 四档，赔率固定，常见是 80/15/4/1 或 75/20/4/1），再在档内抽卡。池子 EV 由后台任务开关卡片来调，EV 超过上限时机器拒售（OFF_BALANCE）。回购窗口 72 小时。turbo 模式会把 common 自动卖回 | 公开 REST API：`/api/machines`（赔率、库存、EV，无需 key）、`/api/getNfts`（全池卡和 insured value）、`/api/generatePack`、`/api/openPack`、`/api/buyback`、`/api/buyback/available`（任意 NFT 的可回购金额和到期时间）。链上回购程序 `CcBuyM7sDhedBGLZxivBvgZVdqzrQAG66KYHgnTTEpLF`。marketplace API 无需凭证 | ToS 适用巴拿马法律，禁止用机器人访问"网站"（但官方发布了 API）；未找到国家禁区列表；地址被拉黑返回 403；KYC 只作为第三方组件提及 | S3、S6、S7、S8、S9、S10、S11、S21、S22 |
| Jupiter Gacha | CC 和 Phygitals 的聚合店面 | Solana | 2026-07-13 上线，运行中 | 7 月贡献 CC 合作方流水 2,620 万美元；首周日均 166 万美元，7 月下旬降到 52.5 万美元（Messari）。上线首日 22 小时 330 万美元（Solana Compass） | 开包不收平台费；CC 卡在 marketplace 卖出收 2%；Phygitals 包的回购"目前为 FMV 的 100%" | CC 包 3 天回购窗口，Phygitals 包 7 天；赛季排行榜和战令；Offerbook 可用卡做抵押借 USDC | 无独立开包 API，走 Jupiter 前端；CC 包底层走 CC API | Phygitals 包按 Phygitals 的地区政策屏蔽（页面会提示"该地区不可购买"）；CC 包不受影响 | S13、S14、S15、S16、S17、S22、S47 |
| Courtyard | gacha（官方叫 Vending Machine）加 marketplace 加 vault | Polygon | 运行中 | DefiLlama：30 日成交 7,484 万美元（含 marketplace），30 日费用 209 万美元（2026-11-12）；10 月底到 11 月日成交 130 万到 220 万美元。7 月毛 gacha 8,530 万美元，DAU 6,556（Messari） | 回购是 FMV 的 90% 再扣 6%，实际约 84.6%（Messari）；marketplace 宣称 0% 费；任何 NFT 成交（包括 OpenSea 等二级市场）都收一笔 Courtyard Fee（百分比未公开）；出库在高峰期每张收 2 美元处理费，美国另收销售税 | FMV 由自有算法给出，输入是该卡近期成交、类别趋势、跨评级公司比价；回购窗口 7 天；有带保底回购的促销包（Protected Pull） | ToS 明令禁止机器人、脚本、爬虫；未见公开 API | 出库需 Persona KYC；个人卡入库仅限美国，且 2026-11-12 页面显示"暂停中"；不能把卡赎回到其他 Brink's 网点；有制裁国条款 | S4、S22、S27、S28、S29、S30 |
| Gacha TCG（gacha.game） | gacha 加 marketplace | Abstract | 运行中 | DefiLlama：30 日毛包销 199 万美元，回购 153.5 万美元，净收入 45.6 万美元；累计毛额 1,791 万、回购 1,429 万、净收入 362 万美元（2026-11-12） | 回购 85% 到 95% FMV，按包而定；卖卡不收费；包价 0.5 到 2,500 美元 | FMV 取 eBay、alt.xyz、PriceCharting 近期成交的中位数，每天更新；分布和 EV 在包页实时显示；回购窗口 48 小时；卡一旦挂到 marketplace，回购报价自动失效；新账户有"保底包"，所抽卡价值不低于包价 | 未见公开 API；链上有 Purchased 和 Buyback 事件（DefiLlama 据此统计） | 国际发货（含英国、欧盟、阿联酋、新加坡、香港等）；有香港和美国两个 vault；支付风控会锁账户 20 到 50 分钟 | S4、S5、S31、S32 |
| Phygitals | gacha、marketplace、直播拆包、爪机 | Solana | 运行中 | DefiLlama：30 日包销 2,321 万美元，30 日净费用 **−41,912 美元**（回购支出大于包销收入），7 日 −23,836 美元；8 月到 11 月逐月净抽水在 −0.6% 到 +0.8% 之间（2026-11-12） | 默认回购 85% FMV，部分包更高；Jupiter 上的 Phygitals 包"目前 100%"；marketplace 费 1.96%（Messari） | 官方称每个包的定价都保证卡片总 FMV 不低于售价；FMV 来自"业内标准的评级卡定价商"，在抽卡时点锁定；回购窗口：普通卡 30 分钟、封装产品 3 天、库存卡 7 天（官网），Jupiter 上 7 天；用 commit-reveal 证明公平 | 未见公开开包 API；卡是 Metaplex Core NFT，可以在 Tensor、Magic Eden 交易 | KYC 随时可能触发（大额、提现、发货、可疑活动）；整平台对 OFAC、欧盟、英国、联合国制裁地区关闭；另有 IP 地域屏蔽，具体名单未公布 | S4、S14、S18、S19、S20、S22 |
| Beezie | 爪机（Claw）加 marketplace | Base、Solana、Flow | 运行中 | DefiLlama：30 日成交 606 万美元，30 日费用 26.3 万美元（只计 Beezie 自己的抽成），累计成交 1.055 亿美元。7 月毛额 1,290 万美元，回购返还 92.9%（Messari） | SWAP（回购）价约为卡值的 90%，再扣 6% 费（第三方监控工具按此计算）；marketplace 收 6% | 每台爪机按库存出卡，文档写"赔率以满库存为准"；SWAP 窗口 15 分钟；定价参考 eBay、PriceCharting 等 | 未见公开 API；Base 上有 BidRouter 合约，Solana 上有 BuybackExecuted 事件 | 未查到 | S4、S22、S33、S34 |
| Top.Market | gacha、marketplace、Earn 卡池质押、Finite 有限池、全站奖池、抽奖 | Base | 2026-09-08 起有数据，运行中 | DefiLlama：30 日成交 785 万美元，30 日费用 43.4 万美元（约 5.5%）；Earn 的 TVL 690 万美元，质押卡 32,092 张，30 日年化收益区间 1.2% 到 3,697.4%（2026-11-12 页面） | 包页标示 EV 105% 到 110%；回购价逐卡报价；每包抽 1% 进全站奖池；推荐返佣是被推荐人消费的 0.1% | 卡池由平台挂卡、用户质押卡、抽中后卖回的卡三部分组成；Chainlink VRF 抽卡；赔率每天 00:00 UTC 刷新；Finite 池不放回，抽卡记录公开 | 开包规则和赔率写在 Base 主网合约里，源码在 BaseScan 已验证 | **明确不向中国大陆用户提供服务**；禁止用 VPN 规避；可能要求出示所在地证明 | S4、S35、S36 |
| Monster（mnstr.xyz） | gacha | MegaETH（2026-04-27 迁入） | **2026-10-31 起 DefiLlama 成交为 0**，原因未查到 | 累计成交 5,408 万美元；7 月 1,450 万美元，回购返还 97.9%，净利率 2.1%（Messari） | 卖回最高 95% FMV（The Spike）；另一说是 85%（Bankless）；包价分 50、100、150、250、500、1,250 USDm 六档 | 卖回支出可以让单日费用为负 | 未查到 | 未查到 | S4、S22、S45 |

### 1.2 中小 gacha 与已停摆场所

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Gemint | gacha 加对战 | DefiLlama 标为 BSC | 运行中，但 **11 月成交暴跌**：10-28 日成交 25.4 万美元，11-04 以后每天不到 1.5 万美元 | 30 日成交 508 万美元；DefiLlama 的费用是按成交额 6% **估算**的，不是实测 | 有回购，比例未查到 | 包加实时对战 | 未查到 | 未查到 | S4、S46 |
| DYLI | 包、自动售货机式回购、marketplace、3PL 仓储 | Abstract、Base | 运行中 | 30 日成交 32.5 万美元，费用 12.0 万美元（2026-11-12） | 二级市场 5%，P2P 交易 2.5% | 自动售货机回购，Stripe 信用卡购买可在链上对账 | **有公开 API**：Read（包赔率、库存、抽卡历史、RNG 校验）、Commerce、3PL，需要 API key | 未查到 | S4、S39 |
| CARDZ.GAME | gacha | Sui | 运行中 | 30 日成交 71.5 万美元，净费用 17.6 万美元（净抽水约 24.6%） | 回购付**积分**（"Points buyback"），不付现金 | 可验证随机数；有 jackpot 活动 | 未查到 | 未查到 | S4、S40 |
| PumpBox | 盲盒（多为数字艺术和收藏品，不全是卡牌） | Base、Robinhood Chain | 运行中 | 30 日成交 4.1 万美元，费用 24.9 万美元（费用是成交的 6 倍，DefiLlama 数据异常） | 盲盒 1.99 到 99.99 美元 | 可卖回 | 有托管结算合约 | 未查到 | S4、S53 |
| Raflux | gacha（Solana 上叫 Super Gacha，Base 上叫 FluxBox） | Solana、Base | 运行中 | 30 日成交 27.0 万美元，净费用 2.5 万美元（约 9.3%） | 包价 10、25、50、100 USDC；兑卡时平台留 10% | 卡可以发货，也可以卖回换 USDC | 未查到 | 未查到 | S4 |
| Shiny | gacha 加包对战 | Base、Abstract、Solana | 运行中，量小 | 30 日成交 16.9 万美元，净费用 **−6,952 美元** | 有推荐返佣 | 卖回 | 未查到 | 未查到 | S4 |
| Ready Cards | gacha | Solana | 小、间歇 | 30 日成交 6.2 万美元，净费用 3.4 万美元（净抽水约 55%） | 部分收入回购 READY 代币 | VRF | 未查到 | 未查到 | S4 |
| Pull.fun | gacha 加 Repool 寄售 | 链下（DefiLlama 标 Off Chain） | **10 月起萎缩**：6 月成交 755 万美元，10 月 13.3 万，11 月头 12 天不到 1 万美元 | 30 日成交 6.0 万美元，净费用 −1.8 万美元 | 包价 50、100、250、1,000 美元 | Repool：把 epic 和 legendary 卡寄回原包，每小时按抽中概率分收益；被别人抽走时按卡值 85% 结算；官网宣称寄售 legendary 年化 50% 以上 | 未查到 | 未查到 | S4、S37 |
| YourGrails | gacha、对战、Regatta 竞速 | Avalanche | 小 | 30 日成交 1.1 万美元 | 对战和竞速收 5% | 即时回购 | 未查到 | 未查到 | S4 |
| Rankz | 箱子式 gacha 加社区奖池（Pot） | Robinhood Chain（USDG） | **2026-10-18 后无成交** | 累计成交 22.2 万美元 | 箱子 25 美元起 | 每开一箱，按固定 bps 提一份进 Pot；每花 1 美元得若干奖券，Pot 可能在任意一次开箱时整池爆出；卖回走国库签名的订单簿 | VendingMachine 和 PotVault 合约（DefiLlama 依此统计） | 未查到 | S4、S38 |
| NextRare | 移动端 gacha | MegaETH | **2026-09-27 后无成交** | 累计成交 16.4 万美元 | — | 卖回退款 | — | — | S4 |
| Emporium | gacha | Solana | **2025-12-05 后无费用记录**，视为死亡 | 累计费用 21.5 万美元 | — | — | — | — | S4 |
| Collex | 卡牌代币化、质押、杠杆 | Aptos | **2026-03-12 后无费用记录** | TVL 1.95 万美元，累计费用 23.7 万美元 | — | — | — | — | S2、S4 |
| Chapool | NFT 质押加潮玩交易（不算典型 TCG gacha） | opBNB | **2026-05-28 后无成交**，视为死亡 | 累计成交 2,653 万美元，费用 135 万美元 | 二级市场 5% | 分档 NFT 质押奖励 | — | — | S2、S4 |
| Grail.xyz | 代币化体育收藏品 marketplace | 未查到 | 未查到 | DefiLlama 无费用数据 | — | — | — | — | S2 |
| StonkBrokers Card Wall | 卡牌 gacha，平台回购（DefiLlama 归在 Luck Games 类） | 未查到 | 未查到 | 无数据 | — | — | — | — | S2 |

### 1.3 用 CC API 的集成店面（名单之外）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Rarible Gacha Station、Solflare Packs、Magic Eden、Slabz、Gacha Sports、Comicbook、Rosentica、Fletcher（Robinhood Chain 上的 CC 流动性层）等 | CC 机器的分销店面 | Solana 和 EVM | 多数运行中 | 2026-06 共有 21 个合作方标签，贡献 118 万美元；Solflare 6 月约 52 万美元；Magic Eden 在 2025-10 月收入峰值约 47.7 万美元后回落（4Pillars 2026-07-10）。合作方流水 5 月 240 万美元，7 月 4,060 万美元（Messari，含 Jupiter） | 获得 `can_adopt` 权限的店面可以在 CC 机器上加每包费用，上限为包价的 10%，而且费用直接从 EV 里扣，所以玩家在店面开包拿到的 EV 比直接在 CC 开包少这笔费用 | 共用 CC 卡池 | CC API | 各店面自定 | S7、S22、S24 |

### 1.4 卡价衍生品与指数

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| TradeX（原 PokePerps，pokeperps.fun 已跳转到 tradex.cards） | 宝可梦单卡价格永续 | Solana | **基本不可用**：2026-11-12 14:14 UTC 后端 API 返回 Cloudflare 525；前端显示"可交易市场 0"和"最高杠杆 0x"；原 GitHub 仓库 404 | Product Hunt 记载 2026-02-16 上线；成交量和持仓量未查到；DexScreener 上它的 $CARD 代币没有交易对（2026-11-12） | 开仓和平仓各 5 bps；清算费 0.5% 给清算人、0.5% 进保险基金；资金费每 8 小时一次，上限 ±0.05% | 价格来自 TCGPlayer，由 Ed25519 签名的预言机推上链，最长 15 秒有效；最高杠杆 20 倍（前端和 SKILL.md），早期 README 写的是 50 倍，两者冲突 | 程序 `TRDXCHHWWZdQXxkGFJxek1KU2hn19687xztNBy99Ca1`；REST 地址 backend.tradex.cards；提供给 AI agent 用的 SKILL.md | 未查到 | S41、S42、S52 |
| PokeLiquid（POKE） | 宝可梦卡永续 | Solana | 只上了 devnet，DefiLlama 标为 Derivatives，TVL 2.64 美元 | 代币市值约 17.4 万美元（Bitget 页面，日期不明） | — | — | — | — | S2、S43 |
| Pokeperp（POKE，以 PSA 10 现代卡前 25 名指数为标的的永续代币） | 指数永续代币 | Solana | Solflare 页面显示"流动性太低，无价格" | — | — | — | — | — | S43 |
| Grade10 指数（MemeStrategy 子公司，股票代码 2440.HK） | 指数：PTCG100、PTCG500、OPCG100 | 链下 | 2026-08-11 发布 | 成分股按成交量加权，每季度再平衡，新卡要等 90 天才能纳入 | — | **没有任何衍生品或代币化产品挂钩**（The Standard 报道） | — | — | S44 |

另外，关于 "Charizard 指数类产品"，我搜到的只有上面这几个，没有找到专门以喷火龙为标的的指数或永续。

### 1.5 卡牌抵押借贷（相关场所）

| 名称 | 类型 | 链 | 状态 | 规模与日期 | 费率 | 机制 | API 或合约 | KYC 与地区限制 | 来源 |
|---|---|---|---|---|---|---|---|---|---|
| Jupiter Offerbook（Collectibles 市场） | 点对点 NFT 抵押借贷，包括 CC 和 Phygitals 的卡 | Solana | Beta | 未查到 | NFT 抵押不收 0.1% 的转账费 | 一张卡对应一个报价；借款人发出借款意向，贷款人点 Lend 放款；违约时贷款人直接拿到卡，而不是 USDC | Jupiter 前端 | 未查到 | S17 |
| Magpie Capital | 无许可抵押借贷，代币化收藏品"即将支持" | Solana | 小 | TVL 157 美元 | — | — | — | — | S2 |
| Altr Lend | 奢侈收藏品抵押借贷 | Polygon | 未查到 | 无 TVL 数据 | — | — | — | — | S2 |

### 1.6 定价数据源与链下参照

- **CC 的 insured value**：由 CC 自己定，Jupiter 文档称其为"参考值，不是保险，也不是市价"。4Pillars（2026-07-10）写明 CC 的定价预言机**每天抓取 eBay**；CC 进货成本约为市价的 85%，高价卡为 90% 到 93%（S24）。Blockworks 用"insured value 的 85%"作为 CC 的近似采购成本（S21）。insured value 会不定期更新，偶尔会和显示值不同步，回购按**抽卡时点**的 insured value 计算（S13）。
- **Phygitals 的 FMV**：在抽卡时点按"业内标准评级卡定价商"的数据确定，具体是哪家没有写（S18）。
- **Courtyard 的 FMV**：自有算法，输入是该卡近期成交、大盘和类别趋势、跨评级比价（比如 PSA 10 和 CGC 10 的价差）（S27）。
- **Gacha TCG 的 FMV**：eBay、alt.xyz、PriceCharting 近期成交的中位数，每天更新（S31）。
- **Beezie**：参考 eBay、PriceCharting 等（S33）。
- **TradeX**：用 TCGPlayer 的数据（S41）。
- **GameStop Power Packs**（链下参照）：回购价是 Card Ladder 价值的 90% 再扣 6%，约 84.6%（4Pillars 2026-07-10，S24）。

### 1.7 逐场所核心参数

| 场所 | 包价档位 | 公布的赔率或 EV | 回购比例与窗口 | 卡值谁定、用什么数据、多久更新 |
|---|---|---|---|---|
| CC（2026-11-12 实时 API） | 公开机器有 25、50、75、100、250、500、1,000、2,500、5,000 美元；共 173 台，其中公开 34 台 | 赔率按档固定，例如 pokemon_50 是 80/15/4/1，档位区间 common 30–60、uncommon 60–110、rare 110–250、epic 250–5,001 美元。API 的 `ev` 字段给出当前池子的卡面 EV：公开机器 EV 与包价之比在 0.996 到 1.106 之间，中位数 1.050；例如 pokemon_25 是 1.106，pokemon_50 是 1.098，pokemon_1000 是 1.021，pokemon_2500 是 1.004 | 公开机器：25、50、75 美元档 85%；100、250 美元档和体育、手表 250 美元档 90%；500 美元及以上档和部分 50、100 美元的 Lorcana、Riftbound、Dragon Ball 机器 93%。非公开机器：eopoke 系列 94%，EI 系列 100%（但它们的卡面 EV 只有包价的 0.89 到 0.94）。窗口 72 小时，eligibility 按 NFT 算（见 2.2 节）；单次回购上限 28 万 USDC | CC 定价，预言机每天抓 eBay（4Pillars）；EV 由后台任务"周期性"重算；库存数据最多延迟 20 秒 |
| Jupiter 上的 CC 包 | 同上，Silver 到 Immortal 系列 | 同上 | 85% 到 93%，3 天 | 同上 |
| Jupiter 上的 Phygitals 包 | Sport Practice 5 美元、Pokemon Trainer 10 美元、Riftbound Calm 25 美元、Riftbound Chaos 100 美元、One Piece Throne 2,500 美元等 | 不写百分比，在 What's Inside 列出当前卡池 | "目前 100%"，7 天 | Phygitals 的 FMV |
| Phygitals 官网 | 多档，以页面为准 | 每档有固定的稀有度分布；官方承诺包内卡片 FMV 合计不低于包价 | 默认 85%，部分包更高；普通卡 30 分钟、封装产品 3 天、库存卡 7 天 | 定价商未具名，抽卡时点锁定 |
| Courtyard | 7 月平均包价 77.22 美元（Messari） | 有指南称不公布赔率；新推出的硬币和手表包公开了赔率 | FMV 的 90% 再扣 6%，约 84.6%；7 天 | 自有算法 |
| Gacha TCG | 0.5 到 2,500 美元 | 包页显示分布和 EV，实时更新 | 85% 到 95%，按包；48 小时 | eBay、alt.xyz、PriceCharting 成交中位数，每天更新 |
| Beezie | 第三方工具显示 TCG Gold 档 250 美元 | 点 View Odds 查看，"以满库存为准" | 约 90% 再扣 6%；15 分钟 | eBay、PriceCharting 等 |
| Top.Market | 未查到单包价格 | 包页标 EV 105% 到 110%，赔率每天 00:00 UTC 刷新 | 逐卡报价，比例未公开；Finite 池按"抽出时的价值 × 该池回购率"报价，回购率各池自定 | 平台定 FMV；Earn 质押卡可以选择按"预言机价"结算 |
| Monster | 50 到 1,250 USDm | 未查到 | 最高 95% FMV（另有 85% 的说法） | 未查到 |

### 1.8 抽水率核对

计算方法：净抽水 = 1 − 返还率 = 平台净留存 ÷ 毛包销。各家 DefiLlama 口径不同，逐家注明。

| 场所 | 区间 | 毛额 | 平台净留存 | 净抽水 | 口径与冲突 |
|---|---|---|---|---|---|
| CC | 30 日（截至 2026-11-12） | 2.024 亿美元 | 1,473 万美元 | **7.3%** | 净额里还包括 marketplace 版税和 LP 手续费，所以纯抽卡的抽水略低于 7.3% |
| CC | 逐月（DefiLlama） | 6 月 1.746 亿、7 月 1.566 亿、8 月 1.321 亿、9 月 1.350 亿、10 月 2.168 亿、11 月 1–12 日 0.516 亿美元 | — | 6 月 9.2%、7 月 7.3%、8 月 8.1%、9 月 9.3%、10 月 8.7%、11 月上旬 5.9% | 5 月的成交序列不完整，不用 |
| CC | 其他来源 | — | — | 4Pillars：上线以来 6.7%（截至 06-13），季度 11.2%、5.7%、5.9%、5.8%；2026-06 是 4.2%，常态在 4% 到 7%。Blockworks 平均毛利率 6.09%。Bitquery（2025-12-07 至 2026-07-13）约 5.8%，玩家拿回 94.2% | DefiLlama 比 4Pillars 高 1 到 3 个百分点 [推断] 原因是 DefiLlama 把法币通道收入算进了费用，却可能没算进成交量 |
| CC 单机理论值 | 2026-11-12 API | — | — | 公开机器全部卖回时的抽水：1.3%（ewatch_500）到 7.4%（riftbound_250），中位数 5.4% | 现金 EV = 卡面 EV × 回购率 ÷ 包价 |
| Gacha TCG | 30 日 | 199.1 万美元 | 45.6 万美元 | **22.9%** | 回购和毛额都来自链上事件；累计是 20.2% |
| Phygitals | 30 日 | 2,321 万美元 | −4.19 万美元 | **−0.18%** | 8 月 −0.5%、9 月 +0.8%、10 月 0.0%、11 月上旬 −0.6%。累计 20% 的数字不可用：费用序列从 2025-03 开始，成交序列从 2026-05 才开始 |
| Courtyard | 2026-07 | 8,530 万美元 | — | **24.4%**（Messari），已实现回购返还 75.6% | DefiLlama 的费用 ÷ 成交只有 2.8%，因为成交里含 marketplace，费用口径也不清楚，**两者冲突**，以 Messari 为准 |
| Beezie | 2026-07 | 1,290 万美元 | — | 约 **7.1%**（返还 92.9%，Messari） | DefiLlama 只统计 Beezie 自己的 6% 抽成，30 日为 4.3% |
| Monster | 2026-07 | 1,450 万美元 | 30.4 万美元 | **2.1%** | DefiLlama 逐月：7 月 2.0%、8 月 2.9%、9 月 2.5%、10 月 1.2% |
| Top.Market | 30 日 | 785 万美元 | 43.4 万美元 | 5.5% | 这个费用里还含 1% 的奖池计提和付给质押者的部分，平台自己真正留下的更少 |
| Gemint | 30 日 | 508 万美元 | — | 不可用 | DefiLlama 按固定 6% 估算 |
| CARDZ.GAME | 30 日 | 71.5 万美元 | 17.6 万美元 | 24.6% | 回购付积分，现金返还率可能更低 [推断] |
| Raflux | 30 日 | 27.0 万美元 | 2.5 万美元 | 9.3% | — |
| Shiny | 30 日 | 16.9 万美元 | −0.7 万美元 | −4.1% | 样本小 |
| Pull.fun | 30 日 | 6.0 万美元 | −1.8 万美元 | −30% | 平台萎缩期，回购集中兑付 [推断] |
| YourGrails | 30 日 | 1.09 万美元 | 0.26 万美元 | 23.7% | — |
| Ready Cards | 30 日 | 6.2 万美元 | 3.4 万美元 | 54.6% | — |
| Rankz | 30 日 | 1.54 万美元 | 0.34 万美元 | 22% | — |
| DYLI、PumpBox | 30 日 | — | — | 不可用 | 费用里含服务费或订阅费，PumpBox 费用是成交的 6 倍，数据异常 |

结论：头部"高返还"平台（CC、Beezie、Monster、Phygitals）的净抽水在 0% 到 7% 之间；Courtyard 和 Gacha TCG 在 20% 以上；中小平台差异很大。负抽水（Phygitals、Shiny、Pull.fun）是这个板块里少有的"玩家整体拿回的比投入还多"的信号，但持续性和成因都无法核实。

---

## 2. 套利与类做市机会

### 2.0 总体判断

先把问题拆到基本事实：

1. **平台是唯一的庄家和做市商**，回购价就是它对每张刚抽出的卡报出的买价。玩家的现金回报 = Σ 各档概率 × 回购率 × 卡值 ÷ 包价。
2. 平台用三道闸把这个比值压在 1 以下：回购率低于 100%；EV 设上限（CC 在 EV 超过上限时拒售）；赔率或卡池动态调整（CC 的 Dynamic EV 开关卡片，Fixed EV 每包重解赔率）。
3. 推论：**稳定的正 EV 只可能来自平台控制不到的缝隙**。一是别人的定价错误，比如二级市场有人挂价低于回购价；二是平台有意让利，比如促销、100% 回购、奖池；三是库存没有被重新平衡的结构，比如不放回的有限池；四是平台付钱请你提供流动性，比如卡池质押收益。

分项判断：

- **有没有正 EV 窗口**：CC 在制度层面没有。赔率按档固定，池子的 EV 由后台任务控制在一个区间里，超上限就返回 OFF_BALANCE 拒售；common 不足时强制 turbo。2026-11-12 全部 173 台机器"全卖回"的现金 EV 都小于 1，最高是 ewatch_500 的 0.987。CC 公开每台机器的分档库存（最多延迟 20 秒）和全池卡单（`/api/getNfts`），但因为有 EV 上限，"顶卡留下后 EV 冲高"的窗口会被拒售挡掉。有可能出现窗口的结构是：Beezie 爪机（"赔率以满库存为准"，已有第三方插件专门报警 +EV 窗口）、Top.Market Finite（不放回、抽卡记录公开）、Top.Market 全站奖池和 Rankz 的 Pot（滚存型）。
- **回购价与二级市场价**：4Pillars 统计 CC 上 97% 的卡在几秒内就被卖回，只有 2.9% 被赎回实物（截至 2026-06-13）；Bitquery 统计 68% 的钱包把抽到的卡全部卖回。二级市场极薄：CC 的 P2P 在 6 月只有 160 万美元、177 笔，日活约 100 人；Messari 统计 CC marketplace 成交只占 gacha 流水的 1.40%。所以抽到卡后的主流选择是回购。"对任意卡给即时报价"的有两处：CC 在 2026-04-30 上线了"终身回购请求"（不限时，提交后 CC 给报价），4Pillars 称每月回购约 100 万美元，但报价比例没有公开；CC 回购 API 的资格按 NFT 判定，在 72 小时窗口内，谁持有这张卡都能卖回（与 Jupiter 文档冲突，见 2.2 节）。由此可以形成"二级市场低价买入刚抽出的卡、卖给回购"的闭环。
- **跨平台价差**：同一张 PSA 证书卡在物理上只能存放在一个 vault，所以不存在"同一张卡同时在两个平台"。可做的是同卡同评级在不同平台之间的价差，但搬运要经过赎回加重新入库：CC 赎回到美国 2 到 3 周、国际约 5 周，Phygitals 1 到 4 周，Gacha TCG 的香港 vault 13 到 17 天；Courtyard 的个人入库仅限美国，而且当前暂停。周期按周计，还有运费、税费和 KYC。没有找到任何公开的跨平台价差研究。
- **卡价永续与代币化现货的基差**：PokePerps（现 TradeX）在 2026-11-12 后端宕机、前端显示 0 个市场；PokeLiquid 只在 devnet；Grade10 指数没有衍生品挂钩。另外，TradeX 追踪的是 TCGPlayer 的裸卡价，代币化现货却是评级卡，两条腿的标的本身就对不上。所以目前**没有可交易的基差**。
- **bot 可执行性**：CC 最开放，开包、回购、marketplace 都有 API 或链上程序，开包接口不需要 key，有 429 限流（10 分钟内超过 50 次未付款的 generatePack；同一钱包同一包型 2 小时内超过 30 个已付款未开的包）。不过它的 ToS 禁止用机器人访问"网站"。DYLI 有带 key 的 Read API。Top.Market 的合约已在 BaseScan 验证。Courtyard 在 ToS 里明确禁止机器人和脚本。Phygitals、Gacha TCG、Beezie 没有公开 API。地区方面，Top.Market 明确不服务中国大陆，Phygitals 有 IP 屏蔽，其余未见明确的大陆禁令。
- **抽水率**：见 1.8 节。

延迟（以 AWS 东京为参照）[推断]：gacha 机会多数是按分钟到天计的库存和定价现象，对延迟不敏感。只有 2.2 节的"低价挂单狙击"和 2.4 节 Finite 池的尾段抢位，需要和其他 bot 比速度。前者要选离 Solana leader 近的 RPC，东京有不少验证者；后者在 Base 上，排序器在美国，从东京往返约 150 毫秒，是个劣势。

---

### 2.1 Top.Market Earn：把卡质押进抽卡池当"库存提供方"（id: TM-EARN-1）

- **机制**：用户把自己的卡质押进 Top.Market 的卡池（reveal pool），卡就成为别人开包时可能抽中的奖品。被抽中后有两种结果：抽中者卖回，卡回到池里，质押者获得这一抽的收益分成；抽中者留卡，池子按质押者设定的卖价（可以选"按预言机价"或"手动定价"）付 USDC，仓位结束。本质是**平台付钱请你提供库存**，收益来自"开包价减去回购价"的价差分成 [推断，依据是 DefiLlama 方法论里写的"recycle 时向第三方质押者支付利润分成"]。
- **证据与数字**：
  - Earn 总 TVL 690 万美元，质押 32,092 张卡，30 日年化收益区间 1.2% 到 3,697.4%（www.top.market/earn，2026-11-12）。
  - 收益最高的几种卡：Mega Evolution—Pitch Black PSA 10，FMV 7 美元，年化 3,697.4%，约合每张每年 258.8 美元，这一种卡的 TVL 9,000 美元、1,281 张；Lost Abyss PSA 10，FMV 8 美元，年化 3,425.5%，TVL 1.03 万美元、1,286 张；2020 日版 Pikachu #030 PSA 10，FMV 40 美元，年化 1,561%；2023 SV2a 日版 Mew ex #208 PSA 10，FMV 125 美元，年化 1,223.4%。
  - 平台把这些收益标注为"估算，不保证"。DefiLlama 的方法论显示平台自己的钱包也在质押，这部分收益计入平台收入。
  - 粗算 [推断]：Pitch Black 这一种卡的池子每月合计收益约 1,281 × 258.8 ÷ 12 ≈ 2.76 万美元，约占 Top.Market 月流水（约 785 万美元）的 0.35%，量级上讲得通。它大概率对应的是某个低价活动包里的 common，所以收益会随活动结束而消失。
- **资金与基础设施**：1 千美元就能开始，按 7 到 8 美元一张算可以买一百多张。需要 Base 钱包和 USDC。bot 要做三件事：盯 Earn 页上各种卡的 APY 和 TVL，在 marketplace 或抽卡中拿到对应的卡，再质押并调整卖价。
- **竞争**：任何人都可以质押，收益会被新进来的质押者稀释；平台自有钱包也在同一个池子里分收益。现有 TVL 690 万美元，说明已经有人在做。
- **风险**：
  - 收益是 30 日回看的估计值，活动包下线后可能归零。
  - 卡被留下时，若选了预言机价，按抽中时的预言机价结算，卡价下跌就跟着亏。
  - 平台很新（2026-09 才上线），实物由平台托管，存在对手方和 vault 风险。
  - 合约风险。
  - 不服务中国大陆，ToS 禁止用 VPN 规避。
- **补贴**：质押收益本身就是平台给的激励；推荐返佣是被推荐人消费的 0.1%。
- **来源**：S35（earn.md、pack-pricing.md、how-packs-work.md、ToS）、S36、S4（top.market 方法论）。

### 2.2 CC 刚抽出卡的"挂单低于回购价"狙击（id: CC-SNIPE-1）

- **机制**：CC 的 `/api/buyback` 和 `/api/buyback/available` 写明资格"按 NFT 判定，调用者不必是原始中奖者，但卖方必须签名转移这张卡"，条件是这张卡在过去 72 小时内从 gacha 发出，且还没有被确认回购过。所以，如果有人在 CC marketplace、Magic Eden 或 Tensor 上把一张刚抽出的卡挂到低于其回购金额 B 的价格 P，bot 可以买入后立刻卖回 CC，单笔利润 = B − P − 手续费。CC marketplace 买方不付平台费，费用从卖方扣。
  - 两条腿：腿 1 是 marketplace 买入，腿 2 是 CC 回购，两条腿可以在同一笔 Solana 交易里完成，`cc_buyback` 程序就支持"先转卡、再收款"的原子结构。
  - 价差为什么会出现：挂单者不知道回购价，或者是通过合作店面抽的卡，或者是 Jupiter UI 让他以为回购只属于原钱包，或者是急用钱。
- **证据与数字**：
  - CC API 文档明确写了"Eligibility is NFT-scoped"（S7）。
  - `/api/buyback/available?nft=` 不需要构建交易就能返回金额和到期时间，可以拿来批量扫描（S7）。
  - Bitquery：**14% 的钱包"卖回的比抽到的多"**，最大赢家是一个"像 bot 的高频账户"，抽了 73,496 次、花了约 2,100 万美元、净赚约 95.1 万美元（2025-12 至 2026-07）。这和"从别处拿卡再卖回"一致，但也可能只是同一个人在多个钱包之间转卡 [推断]。
  - **冲突**：Jupiter 文档写"回购属于抽到卡的钱包，要送卡给别人请先用回购"（S13、S15）。它和 CC API 的说法相反，可能只是 Jupiter 前端自己的限制。必须用一张卡小额实测。
  - 价差多大、多久出现一次：没有公开数据。
- **资金与基础设施**：1 千到 5 万美元都够，单张卡 25 美元到几千美元。需要：订阅 CC marketplace、Magic Eden、Tensor 的新挂单（CC marketplace API 不需要凭证；Magic Eden 和 Tensor 有各自的 API）；对每张挂单调用 `buyback/available`；满足 B − P > 阈值时，原子化地完成买入加回购。CC 的 API 不要求注册。
- **竞争**：未知。Bitquery 和 4Pillars 都记录了类似 bot 的高频账户，另有第三方"策略代币"会从部分机器里提取 common，说明有人在专门针对 CC 做程序化策略。
- **风险**：
  - 资格判定以 CC 服务端为准，CC 可能随时改成只认原钱包。
  - 回购额按抽卡时点的 insured value 算，显示值有时不同步；但 `available` 返回的是实际金额。
  - 窗口临近到期时，交易可能因为区块高度过期而失败。
  - 回购通道"浮动资金不足"时会返回 503（INSUFFICIENT_FLOAT）。
  - 腿 2 失败时，你就以接近回购价的成本持有一张卡，最坏情况是留着或折价再挂出去。
  - 地址被拉黑会返回 403。
- **补贴**：无。
- **边界**：只吃别人自愿挂出的低价单，属于合法的价格发现。如果利用 insured value 显示错位等**系统错误**，归为"利用缺陷"，不属于套利，已排除（Jupiter 文档要求遇到此类情况提交工单）。
- **来源**：S7、S8、S9、S13、S15、S25。

### 2.3 Phygitals 在 Jupiter 上的 100% FMV 回购包（id: PHY-JUP-1）

- **机制**：Jupiter 文档写明，Phygitals 包在 Jupiter 上的回购"目前为卡值的 100%"，窗口 7 天（S13、S14）。Phygitals 的地区政策页又承诺"每个包的定价都保证卡片 FMV 合计不低于售价"（S19）。如果两者同时成立，"开包后全部按 100% FMV 卖回"的现金 EV 就不低于 1。再加上当前战令：在 7 种 Phygitals 包上累计消费 500 美元，送一个价值 5 美元的 Sport Practice 包，约等于 1% 返利（S16）。
- **证据与数字**：
  - DefiLlama 显示 Phygitals 从 8 月到 11 月逐月净抽水在 −0.6% 到 +0.8% 之间，30 日为 −0.18%：平台整体按现金算是不赚钱的（S4）。这和"高回购率加 EV 约等于包价"相符。
  - 但"不低于售价"是指整包初始卡池，单次开包的实际 EV 会随卡池漂移；FMV 由 Phygitals 自己定。
  - 没有任何独立的实盘数据。
- **资金与基础设施**：从 5 美元的包开始就能测。没有公开开包 API，开包由 Phygitals 在服务端结算，只能通过 Jupiter 前端加钱包签名来自动化，可能需要逆向前端接口，这一点有 ToS 风险，Jupiter 条款未核实。
- **竞争**：未知。
- **风险**：
  - 回购比例可以随时下调，Phygitals 保留不通知就修改的权利。
  - 开包可能被"挂起审核"。
  - KYC 随时可能触发，大额和高频是典型触发场景。
  - IP 地域屏蔽，哪些地区可用未测试。
  - FMV 由平台主观定，可能为了限制损失而压低。
- **补贴**：战令约 1%。第一季（2026-07-13 至 08-10，共发放 10 万美元免费包，前 100 名按消费额瓜分）已经结束（S47）。
- **来源**：S4、S13、S14、S16、S18、S19、S20。

### 2.4 Top.Market Finite：不放回有限池的尾段 EV（id: TM-FINITE-1）

- **机制**：Finite 池有固定的卡单和固定数量的位置（示例是 1,000 个位置、每个 60 USDC）。每买一个位置就从剩余卡中随机抽一张，**抽出的卡永不回池，即使被卖回也不回**，抽卡历史完全公开（S35 finite.md）。
  - 剩余位置的期望卡值 = 剩余卡片总值 ÷ 剩余卡片数。
  - 剩余位置的现金 EV = 剩余卡片总值 × 回购率 ÷ (剩余卡片数 × 位价)。
  - 如果低价卡先被抽光、高价卡还留着，后段的 EV 就会高于 1，和日本"一番赏"末段的逻辑一样。
- **证据与数字**：平台公开了初始卡池总值、平均期望回报、各卡份数、初始赔率和抽卡历史，回购率和截止时间写在每个池子的 How to play 里。没有公开的尾段收益数据，当天的 Finite 页面也没能渲染出具体池子。
- **资金与基础设施**：单池总额约 6 万美元的量级（按示例），尾段只剩十几到几十个位置，几百到几千美元就够。bot 要实时读取抽卡历史、重算 EV，触发阈值后立即买入，每次最多买 10 个位置。
- **竞争**：任何人都能做同样的计算，尾段会被抢；Base 排序器在美国，东京有延迟劣势 [推断]。
- **风险**：池子可能因为"运营原因"被提前暂停或关闭；回购窗口有限，卖回只能按"抽出时的价值 × 回购率"；Top.Market 自己也可能参与尾段。
- **补贴**：无。
- **来源**：S35。

### 2.5 Top.Market 全站 Jackpot 滚存（id: TM-JACKPOT-1）

- **机制**：每开一包，都提取包价的 1% 进入全站奖池；每包有独立的 0.1% 中奖概率，中奖者拿走整个池子；池子上限 1 万美元，进入 7,000 到 10,000 美元区间后必定开出，具体触发点随机且不公开（S35 jackpot.md）。
  - 单包的奖池 EV ≈ 0.001 × 当前奖池（还没计入"必中"带来的额外概率），**与包价无关**。
  - 例如奖池 9,000 美元时，每包约 9 美元。对低价包来说，这能显著抬高总 EV：包价 p 时，奖池 EV 占包价的比例约为 9 ÷ p。
- **证据与数字**：规则是官方文档；Top.Market 的最低包价没有查到。如果最低包价远低于 180 美元，奖池接近上限时，奖池 EV 就能覆盖约 5% 的抽水 [假设：抽水按 1.8 节的 5.5% 计]。
- **资金与基础设施**：在奖池接近上限时连开最便宜的包，资金视包价而定，几百美元起。bot 需要读奖池数值，前端或合约里是否可读未核实。
- **竞争**：未知；奖池上限只有 1 万美元，容量很小。
- **风险**：中奖概率是否真的与包价无关、是否有最低包价门槛，都需要读合约确认；"必中"区间内的具体触发点是随机的。
- **补贴**：无，奖池来自玩家计提。
- **来源**：S35。

### 2.6 Beezie 爪机库存漂移的 +EV 窗口（id: BZ-CLAW-1）

- **机制**：Beezie 的赔率说明写"以满库存为准"，Top Items 随库存动态变化。补货或高价卡留存时，实际 EV 会偏离标称值。SWAP 价约为卡值的 90%，再扣 6% 费（S33）。
- **证据与数字**：第三方 Chrome 插件 "Monitor My Beezie" 专门轮询三台机器（TCG Gold、TCG Silver、Wildcard），按公式 EV = 平均卡值 × 90% × (1 − 6%) − 成本 计算，在接近 +EV 时把轮询间隔从 10 分钟缩到 5 秒，并推送 Telegram（S34）。这说明窗口至少被认为存在。要盈利，平均卡值必须超过成本 ÷ 0.846，也就是包价的 118%。窗口出现的频率和大小没有公开数据。
- **资金与基础设施**：TCG Gold 档单抽 250 美元，几千美元起。没有公开 API，只能轮询前端；Base 和 Solana 上可以看 BuybackExecuted 等事件。
- **竞争**：已经有现成的监控工具在免费分发，窗口会被更多人抢。
- **风险**：SWAP 窗口只有 15 分钟；平台可以随时补货或下架；有 6% 费。
- **补贴**：未查到。
- **来源**：S33、S34、S22。

### 2.7 Jupiter Offerbook：以卡为抵押放贷（id: OFFERBOOK-1）

- **机制**：在 Offerbook 的 Collectibles 市场，借款人用 CC 或 Phygitals 的卡发出借款意向，贷款人点 Lend 放款；违约时贷款人直接拿到卡（S17）。bot 扫描借款请求，只在借款额 ≤ k × 该卡可变现价时放款，可变现价可以取 CC 终身回购报价、marketplace 最高出价或 insured value 打折。不违约就赚 APR，违约就以折价拿到卡。
- **证据与数字**：机制来自官方文档，规模和利率分布都没有查到。
- **资金与基础设施**：1 千到 5 万美元都够，按单卡放款。需要 CC 的 insured value 数据（`/api/getNfts` 只覆盖池中卡；持有中的卡要另查元数据）和变现渠道。
- **竞争**：未知。
- **风险**：卡的流动性很差；CC 的终身回购报价比例没有公开；违约后拿到的是实物凭证，变现要靠 CC。
- **补贴**：NFT 抵押免收 0.1% 的转账费。
- **来源**：S17、S10。

### 2.8 CC 店面费（adopt 机器）（id: CC-PARTNER-1）

- **机制**：这不算套利，属于"返佣"类收入。获得 `can_adopt` 权限的 API key 可以把 CC 的机器复制成一个私有代码，每包加一笔费用。费用上限是包价的 10%，同时不能让 EV 低于池子底线。开启拆分计费时，一半在开包完成时到账，另一半要等卡被卖回才到账（S7）。店主拉来的玩家，EV 会比直接在 CC 开包少这笔费用。
- **证据与数字**：2026-06 有 21 个合作方标签，贡献 118 万美元，其中 5 家各超过 7 万美元（S24）。
- **资金与基础设施**：资金需求很低，但要有流量和与 CC 的商务关系，权限默认关闭；费用由 CC 管理员手动放款。
- **竞争**：Jupiter、Solflare 等大流量店面已经在做。
- **风险**：完全依赖 CC；放款需要人工审批。
- **补贴**：本身就是返佣。
- **来源**：S7、S24。

### 2.9 eBay → CC 代币化 → 回购或挂单（id: CC-EBAY-1）

- **机制**：用 CC 的 eBay 代拍工具（成功收 1%，CC 代为入库并代币化），或自己把评级卡寄到 CC（入库免费），然后用 CC 的"终身回购请求"拿报价，或者挂到 marketplace。只要 eBay 成交价 + 1% + 运费 < CC 报价，就有利可图。
- **证据与数字**：CC 的 insured value 来自每天抓取的 eBay 数据（4Pillars）；CC 进货成本约为市价的 85%，高价卡 90% 到 93%，所以它的回购报价大概率不超过这个水平 [推断]。eBay 拍卖在冷门时段可能成交偏低，但没有数据。
- **资金与基础设施**：单卡几十到几千美元，周期按周计。
- **竞争**：CC 自己每周买约 200 万美元的卡（Cointelegraph），是这条路最大的竞争者。
- **风险**：报价比例完全由 CC 决定；insured value 会更新；运输和鉴定周期长。
- **补贴**：无。
- **来源**：S10、S12、S21、S24、S26。

### 2.10 CC 机器 EV 区间择时（id: CC-EVBAND-1）

- **机制**：用 `/api/machines` 实时挑选"卡面 EV × 回购率 ÷ 包价"最高的机器，再结合积分和免费抽，只在接近上限时开包。
- **证据与数字**：2026-11-12 公开机器的现金 EV 在 0.926 到 0.987 之间；ewatch_500 最高，为 0.987，约亏 1.3%。因为有 OFF_BALANCE 上限，**单靠择时做不到正 EV**。要转正，必须靠留下高价卡后在二级市场以高于回购价卖出，可是 CC 的二级市场极薄；或者靠积分（pointsMultiplier 从 0.5 到 100 不等），而积分的价值未查到。
- **资金与基础设施**：每包 25 到 5,000 美元，有 API。
- **竞争**：Bitquery 统计超过 10 万美元消费的钱包里只有 19% 按现金算是赚的。
- **风险**：持续负 EV。
- **补贴**：积分（价值未知）。
- **来源**：S6、S7、S25。

### 2.11 跨平台同卡价差搬运（id: XPLAT-1）

- **机制**：同一卡名、同一评级在 Courtyard、CC、Phygitals、Beezie、Gacha TCG、eBay 之间的价差。腿 1 是低价平台买入并赎回实物，腿 2 是寄入高价平台重新代币化后卖出，或者直接在 eBay 卖出。
- **证据与数字**：没有找到公开研究。摩擦成本：
  - CC 出库运费 5.99 到 34.99 美元，外加每张 3 美元，超过 5,000 美元的卡另收 0.5% 保险费（S10）；CC 入库免费，只收评级卡（S12）。
  - Courtyard 出库要过 KYC，付运费、销售税，高峰期每张加 2 美元；个人入库仅限美国，而且当前暂停（S30）。
  - Phygitals 发货 1 到 4 周。
  - Gacha TCG 的香港 vault 13 到 17 天，美国 vault 2 到 3 个工作日加 7 到 14 天运输（S31）。
  - Courtyard 禁止把卡赎回到其他 Brink's 网点，直接在 vault 之间转移这条路被堵了。
- **资金与基础设施**：需要一个美国收货地址或转运服务；周期 3 到 8 周。
- **竞争**：线下卡商。
- **风险**：在途期间价格变动；运输损坏；税费；KYC。
- **补贴**：无。
- **来源**：S10、S12、S30、S31、S15。

### 2.12 卡价永续：基差、资金费与清算（id: TRADEX-1）

- **机制**：理论上有三种玩法：TradeX 永续对冲代币化现货、收资金费、当清算人赚 0.5% 清算费。
- **证据与数字**：2026-11-12 后端返回 525，前端显示 0 个市场和 0x 杠杆，GitHub 仓库 404，代币在 DexScreener 上没有交易对（S41、S42、S52）；PokeLiquid 只在 devnet（S43）。另外，TradeX 用的是 TCGPlayer 裸卡价，而代币化现货是评级卡，对冲两腿的标的不匹配。
- **资金与基础设施**：无意义。
- **竞争**：无。
- **风险**：场所基本停摆；预言机由单一签名方推送，中心化。
- **补贴**：清算费 0.5%。
- **边界**：用按需推送的签名预言机做价格操纵，不属于套利，已排除。
- **来源**：S41、S42、S43、S44、S52。

### 2.13 已排除的"非套利"类做法

- **多账户薅新用户保底包、首单折扣和推荐返佣**（Gacha TCG 的 Guaranteed Pull、首单九折、各平台推荐返佣）：属于女巫攻击，不属于套利，已排除。
- **利用 insured value 显示不同步或系统错误报价**：属于利用缺陷，不属于套利，已排除；Top.Market 的 ToS 也明确保留"明显错误"冲正的权利。
- **对敲刷排行榜和战令**：属于刷量，不属于套利，已排除。
- **操纵 TradeX 的按需签名预言机**：属于预言机操纵，不属于套利，已排除。

---

## 3. 已失效的机会

- **CC 有限库存"顶卡留下后 EV 冲高"的窗口**：已经被机制堵上。Dynamic EV 由后台任务开关卡片来控制区间；EV 超过上限时返回 OFF_BALANCE 拒售；Fixed EV 每包重解赔率；common 不足时强制 turbo（S7、S15）。2026-11-12 全部 173 台机器的现金 EV 都小于 1。
- **CC 早期较低的回购率**：曾有一段较高的抽水期，2025 年第三季度净抽水 11.2%；每卖回 1 美元拿到的钱从 2025-09 的 90.6% 升到 2025-12 的 94.8%（S24）。这对玩家是改善，但 2026 年季度净抽水仍稳定在 5% 到 6%。
- **Jupiter Gacha 第一季排行榜**：10 万美元免费包，2026-07-13 至 08-10，已经结束；当前战令只相当于约 1% 的返利（S16、S47）。
- **Monster（MegaETH）**：返还 97.9%，是抽水最低的头部场所，但 2026-10-31 起 DefiLlama 成交为 0，原因未查到（S4、S22）。
- **Pull.fun 的 Repool 寄售收益**（宣称年化 50% 以上）：平台流水从 6 月的 755 万美元跌到 11 月头 12 天不到 1 万美元，收益来源基本消失（S4、S37）。
- **Rankz 的 Pot 滚存**：2026-10-18 后无成交（S4）。
- **Gemint**：11-04 起日成交下跌约 95%，原因未查到（S4）。
- **Emporium、Chapool、Collex、NextRare**：分别在 2025-12、2026-05、2026-03、2026-09 后无活动（S4）。
- **Courtyard 入库套利**：Vault Your Cards 当前暂停，而且仅限美国（S30）。
- **卡价永续基差**：PokePerps 改名 TradeX 后在 2026-11-12 停摆；PokeLiquid 停在 devnet（S41、S43）。
- **Phygitals 2025-06 至 09 的"赎回时才采购"模式**：Blockworks 图表注释提到，属于历史情况，现在已改为自持库存 [声明]。

---

## 4. 未能核实的内容

- Jupiter 上 Phygitals 包 100% 回购的真实兑付情况，以及各包的实际 EV（只有 Jupiter 文档这一个来源）。
- CC 回购资格到底按 NFT 判定（CC API 文档的说法），还是绑定原钱包（Jupiter 文档的说法）。必须用一张卡实测。
- CC 终身回购请求的报价比例，以及它是否适用于任意卡。
- CC 积分（pointsMultiplier）的兑换价值，以及有没有 CARDS 空投。
- Top.Market 的单包价格、各 Finite 池的回购率、Earn 收益的逐抽计算公式、Jackpot 是否设最低包价门槛。
- Beezie 爪机 +EV 窗口出现的频率和大小、实际回购比例（90% 再扣 6% 来自第三方工具，没有官方页面原文）。
- Gemint 的回购比例、所在链（DappBay 列为 BSC，另有资料说是自有平台），以及 11 月流水暴跌的原因；Monster 停摆的原因。
- 同卡同评级的跨平台价差、Magic Eden 和 Tensor 上的成交价与 insured value 的系统性对比（没有找到数据）。
- Courtyard FMV 的具体数据源和更新频率；Courtyard Fee 的具体百分比；"90% 回购"只来自二手资料，官方帮助页没有写百分比。
- Courtyard 在 DefiLlama 上费用 ÷ 成交只有 2.8%，而 Messari 给出的净利率是 24.4%，口径差异的原因。
- 中国大陆限制：只有 Top.Market 明确不服务大陆。CC、Phygitals、Courtyard、Beezie、Gacha TCG 都没有找到明确的大陆条款。
- TradeX 的成交量、持仓量和历史资金费；Grade10 指数是否会授权给衍生品。
- Gacha TCG、Phygitals、Beezie 有没有非公开的合作方 API。
- Blockworks 的 Phygitals、Beezie 图表是付费墙后面的 JS 渲染页，无法读取具体数值。

### 4.1 对抗式自查记录

- **"现金 EV 小于 1 就说明没有机会"是否太武断**：守住了。这里只排除了"全卖回"的单一策略，留卡转卖、积分、奖池、质押这几种组合都在第 2 节单独列出。
- **"Phygitals 净抽水为负就等于玩家正 EV"**：没有守住，已改正。留卡者拿的是卡而不是现金，所以负抽水只说明卖回者整体拿回的现金可能超过 100%，不能推出单笔正 EV。正文已标为"信号"，并要求实测。
- **CC 狙击的证据是否被过度解读**：Bitquery 的"14% 的钱包卖回多于抽到"也能用同一人多钱包之间转卡来解释。正文已标 [推断]，并写出了与 Jupiter 文档的冲突。
- **Top.Market Earn 3,697% 的年化是否可信**：这是平台自报的 30 日估算，容量只有每种卡约 1 万美元的 TVL，而且很可能绑定某个活动包。因此评分没有给到"高把握"，置信度标为低。
- **DefiLlama 口径**：PumpBox 费用是成交的 6 倍、DYLI 的费用含服务费、Gemint 是估算值，这三家不用于计算抽水；Phygitals 的累计数因为两个序列起始时间不同而作废。
- **时效**：所有实时数字都取自 2026-11-12 的单次快照，CC 的 EV 和库存每 20 秒就可能变一次，不能当作长期均值。

---

## 5. 来源列表

- S1 DefiLlama 费用总览 API：https://api.llama.fi/overview/fees?excludeTotalDataChart=true&excludeTotalDataChartBreakdown=true （2026-11-12）
- S2 DefiLlama 协议列表 API：https://api.llama.fi/protocols （2026-11-12）
- S3 DefiLlama Collector Crypt：https://api.llama.fi/summary/fees/collector-crypt ，https://api.llama.fi/summary/dexs/collector-crypt （2026-11-12）
- S4 DefiLlama 各协议费用和成交：https://api.llama.fi/summary/fees/{slug} 与 https://api.llama.fi/summary/dexs/{slug}，slug 包括 courtyard、gacha-tcg、phygitals、beezie、top.market、gemint、pumpbox、cardz.game、dyli、ready-cards、raflux、rankz、yourgrails、monster、emporium、collex、chapool、nextrare、shiny、pull.fun （2026-11-12）
- S5 DefiLlama Gacha TCG 收入和供给侧：https://api.llama.fi/summary/fees/gacha-tcg?dataType=dailyRevenue ，?dataType=dailySupplySideRevenue （2026-11-12）
- S6 Collector Crypt 机器实时 API：https://gacha.collectorcrypt.com/api/machines （2026-11-12）
- S7 CC Gacha API 文档：https://docs.collectorcrypt.com/gacha/api
- S8 CC cc_buyback 程序文档：https://docs.collectorcrypt.com/gacha/cc-buyback
- S9 CC Marketplace API 文档：https://docs.collectorcrypt.com/marketplace/api ；用户指南 https://docs.collectorcrypt.com/marketplace/user-guide
- S10 CC 通讯《Major Updates to Collector Crypt Marketplace》（2026-04-30）：https://collector-crypt.beehiiv.com/p/major-updates-to-collector-crypt-marketplace
- S11 CC 服务条款：https://collectorcrypt.com/terms-of-service
- S12 CC 产品说明：https://docs.collectorcrypt.com/product-info ；入库说明：https://docs.collectorcrypt.com/vault/deposit
- S13 Jupiter Instant Buyback：https://docs.jup.ag/user-docs/trade/gacha/instant-buyback
- S14 Jupiter Providers：https://docs.jup.ag/user-docs/trade/gacha/providers
- S15 Jupiter Gacha 总览、FAQ、Marketplace：https://docs.jup.ag/user-docs/trade/gacha.md ，https://docs.jup.ag/user-docs/trade/gacha/faq.md ，https://docs.jup.ag/user-docs/trade/gacha/marketplace.md
- S16 Jupiter Gacha Rewards：https://docs.jup.ag/user-docs/trade/gacha/rewards.md
- S17 Jupiter Offerbook Markets：https://docs.jup.ag/user-docs/earn/offerbook/markets.md
- S18 Phygitals 开包与回购：https://docs.phygitals.com/platform-features/pack-opening-and-buyback.md
- S19 Phygitals 地区政策：https://docs.phygitals.com/user-agreements/restricted-jurisdictions.md
- S20 Phygitals KYC：https://docs.phygitals.com/platform-features/kyc-policy.md
- S21 Blockworks Collector Crypt 财务页：https://blockworks.com/analytics/collector-crypt/collector-crypt-financials （2026-11-12 读取）
- S22 Blockworks Intel（原 Messari）《Who Is Winning the Onchain Gacha Trade》（2026-08-20）：https://app.blockworks.com/report/who-is-winning-the-onchain-gacha-trade
- S23 4Pillars《Collector Crypt has no collectors》（2026-06-17）：https://research.4pillars.io/en/research/collector-crypt-has-no-collectors
- S24 4Pillars《Collector Crypt has one question left》（2026-07-10）：https://research.4pillars.io/en/research/collcector-crypt-has-one-question-left
- S25 Bitquery 链上调查：https://bitquery.io/investigations/collector-crypt-jupiter-gacha
- S26 Cointelegraph Magazine（2026-07-16）：https://cointelegraph.com/magazine/pokemon-cards-as-rwas-gacha-spending-hits-records-as-crypto-sinks
- S27 Courtyard 回购说明（2026-03-23）：https://help.courtyard.io/en/articles/11955231-understanding-buyback-offers
- S28 Courtyard Protected Pulls：https://help.courtyard.io/en/articles/17222932-how-protected-pulls-work
- S29 Courtyard 服务条款：https://docs.courtyard.io/courtyard/logistics-and-legal/user-agreements/terms-of-service.md
- S30 Courtyard 赎回、入库、KYC：https://docs.courtyard.io/courtyard/logistics-and-legal/asset-redemption-and-shipping.md ，https://docs.courtyard.io/courtyard/about-courtyard.io/vault-your-cards.md ，https://docs.courtyard.io/courtyard/logistics-and-legal/kyc-process.md
- S31 Gacha TCG 帮助中心：回购 https://intercom.help/sleek-1f0cb2335e91/en/articles/15312658-buyback-offer ，概率 https://intercom.help/sleek-1f0cb2335e91/en/articles/15312656-probability ，FAQ https://intercom.help/sleek-1f0cb2335e91/en/articles/15123734-50-common-questions
- S32 Gacha TCG 包页：https://pull.gacha.game/play/packs （2026-11-12）
- S33 Beezie Claw 与 FAQ：https://docs.beezie.com/our-offerings/the-claw ，https://docs.beezie.com/our-offerings/the-claw/the-claw-faq
- S34 Monitor My Beezie（第三方）：https://monitormybeezie.pages.dev/
- S35 Top.Market 文档：https://docs.top.market/llms.txt 及 collections/pack-pricing.md、packs-and-collection/how-packs-work.md、packs-and-collection/keep-or-sell-cards.md、marketplace-and-earn/earn.md、packs-and-collection/jackpot.md、activities-and-rewards/finite.md、policies-and-support/terms-of-service.md
- S36 Top.Market 实时页面：https://www.top.market/ ，https://www.top.market/earn （2026-11-12）
- S37 Pull.fun 首页：https://pull.fun/ （2026-11-12）
- S38 Rankz 首页：https://rankz.fun
- S39 DYLI API 文档：https://www.dyli.io/docs
- S40 CARDZ.GAME：https://cardz.game/
- S41 TradeX（原 PokePerps）：https://pokeperps.fun（跳转到 https://tradex.cards ），https://tradex.cards/SKILL.md ，https://backend.tradex.cards/api/trading/exchange（2026-11-12 返回 525）
- S42 PokePerps GitHub（404）：https://github.com/ankushKun/pokeperps ；Product Hunt：https://www.producthunt.com/products/pokeperps
- S43 PokeLiquid：https://web3.bitget.com/dapp/pokeliquid-33378 ；Pokeperp 代币：https://www.solflare.com/prices/pokeperp/pokeHAfu5hjQbKaHfQJns3BUVRYMLvPfKJHKx9sBBtX/
- S44 The Standard，Grade10 指数（2026-08-11）：https://www.thestandard.com.hk/finance/article/339614/
- S45 MegaETH MNSTR 生态介绍（2026-06-05）：https://www.megaeth.com/blog-news/ecosystem-highlight-mnstr ；The Spike：https://www.thespike.gg/reviews/mnstr ；Bankless：https://www.bankless.com/de/read/megaeth-monster-app
- S46 Gemint：https://dappbay.bnbchain.org/detail/gemint ，https://www.thespike.gg/reviews/gemint
- S47 The Block，Jupiter Gacha 上线（2026-07-13）：https://www.theblock.co/news/business/2026-07-13-onchain-pokemon-cards-come-to-solana-based-dex-jupiter-408059 ；第一季：https://jup.ag/rewards/gacha-s1 ；Solana Compass：https://solanacompass.com/news/jupiter-gacha-beta-opens-with-33m-in-pack-pulls-in-first-22-hours
- S48 Magic Eden × Collector Crypt：https://help.magiceden.io/en/articles/8498560-magic-eden-x-collector-crypt
- S49 4Pillars《Collector Crypt has a margin problem》（只读过检索摘要）：https://research.4pillars.io/en/research/collector-crypt-has-a-margin-problem
- S50 Koinly，onchain gacha 对比（只读过检索摘要）：https://koinly.io/blog/onchain-gacha/
- S53 PumpBox 首页：https://pumpbox.io （2026-11-12）
- S52 DexScreener，TradeX $CARD：https://api.dexscreener.com/latest/dex/tokens/7VqxQ9apBJuytha2jUeA1ZMKJmfGaA3nsoYzABRSBAGS （2026-11-12，0 个交易对）
