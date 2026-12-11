# 链上合约与衍生品套利调研：总览

> 公开说明：这是调研 agent 在 2026 年 11 月 11 日至 12 日生成的原始报告，结论全部未经独立证伪，数字是当时的一次性快照。公开前只做了隐私清理和少量标注，没有重写内容。汇总页面见 https://pokerface4am.github.io/arb-library/ 。

> 写于 2026-11-12，同日补入 3 个补缺板块（10、11、12）。12 个板块的调研已完成，共 376 个场所条目、140 条机会，完整索引在文末附录，可筛选的页面版是 https://pokerface4am.github.io/arb-library/ 。
> **状态：未经独立证伪。** 各板块的数字来自调研 agent 的检索和它们自己拉的接口快照，我只抽查了 4 条有时效性的说法（见第六节）。评分是各板块 agent 的自评，跨板块不能严格比较。
> 评估口径（假设）：个人、无美国身份、资金 1 千到 5 万美元、会写代码。

## 一、最重要的结论

1. **吃单套利基本做不了了，能做的是挂单做市加补贴，再到流动的场所对冲。** 这是 9 个板块里重复出现次数最多的结论。2026 年 Polymarket 和 Kalshi 都改成向吃单方收费、挂单方免费或拿返佣；主要场所都加了吃单延迟来保护挂单方；期权所之间的静态套利有公开实测证明全部小于成本；Polymarket 对 Kalshi 的机械价差已被压到费后为零或负。
2. **低流动性本身不是机会。** Kalshi 低成交期里业余挂单方平均亏 2%；NBA 组合套利平均每次只能成交约 15 份；HIP-3 冷门股票盘粗算一个市场一天只有几十到一两百美元；Polymarket 有 2,170 个奖励市场每天奖励不到 10 美元。
3. **真正的机会是"补贴和流动性错配"。** 也就是官方给的奖励或返佣相对于实际竞争偏高的地方。目前找到的几处：Polymarket 的冷门体育和电竞盘、Polymarket Perps 的冷门市场、Predict.fun 的返佣池、Hyperliquid HIP-4 的价格二元合约、SX Bet 的挂单奖励。
4. **资金费率套利已经被压平。** Hyperliquid 对中心化交易所的资金费差最近 30 天平均只有 2.6 个百分点；对照基准是 sUSDe 约 4.3% 到 4.7% 的年化。长尾币的跨所资金费差很大（快照里 90 分位是 22% 到 54% 年化），但会回归甚至反向，简单追近期价差的规则不稳定。
5. **有一条证据较硬的跨品类价差。** 预测市场上的价格类合约（尤其"触及某价"类和远期尾部）系统性高于期权隐含概率，上线初期约 3 到 4 个百分点。要在 Polymarket 挂单、在 Deribit 对冲才吃得到。
6. **协议付钱请 bot 干活的岗位，值钱的都被挡住了。** 主网清算被 Chainlink 的拍卖回收了 53% 到 73% 的利润，CoW 和 1inch 的撮合角色要 KYC 或保证金。无许可的岗位盘子都小。
7. **场所死亡率非常高，这是第一位的风险。** 2026 年内：Drift 被盗约 2.85 亿美元，Limitless、Myriad、Opinion 的成交量崩掉九成以上，Azuro 暂停，Blast 关停，Megapot 12 月 1 日关闭官方应用。任何策略都要按"场所可能突然没了"来设计仓位上限。
8. **钱高度集中在少数人手里。** Polymarket 前 1% 的用户拿走 76.5% 的利润；Hyperliquid 上自称中性或套利的大金库，年化中位数是 −5.2%。（2026-12-11 复查：这个数字不稳健，同口径重算只匹配到 4 个金库且中位为正，按名字匹配还会误中，勿引用。）写了 bot 不等于能赚钱。

对调研最初设想的修正：最初的设想是"通过套利来做市、平衡市场"，证据支持的是后半句。付钱的角色是做市（并且对冲），而不是纯套利。

## 二、我认为最值得先看的 12 条

排序是我综合了证据硬度、个人可达性、竞争和是否适合 bot 之后的判断，不是简单按评分排。

| 排名 | 机会 | 出处与自评分 | 为什么排这里 | 最大的坑 |
|---|---|---|---|---|
| 1 | Polymarket 冷门体育、电竞盘挂单做市，拿流动性奖励和返佣 | 03 第 1 条（72），01 第 1 条（66），09 第 1 条（60） | 三个板块各自独立指向它。快照里 685 个日成交不到 1000 美元的体育奖励市场，合计每天约 2,087 美元奖励 | 转会、对手类盘口有内幕，消息一出挂单被扫；单个市场奖励很薄，要铺量 |
| 2 | HIP-4 价格二元合约做市，同账户用永续对冲 | 02 第 1 条（70），06 第 2 条（50） | 场所很新，对冲腿在同一个保证金账户里，长尾合约挂单稀疏 | 没有任何公开的做市盈利数据；收费状态两个板块说法冲突 |
| 3 | Predict.fun 做市，到 Polymarket 对冲 | 02 第 2 条（66） | 长尾里最大的真实手续费池（30 天约 807 万美元），返佣 25% 到 30%，和 Polymarket 用同一个结算预言机 | 返佣试行期可能已到期；积分价值不确定 |
| 4 | SX Bet 挂出优于共识线的赔率，拿挂单奖励 | 03 第 2 条（66），02 第 3 条（58） | 挂单不需要成交就计奖励；吃单方有 8 秒延迟，挂单方可以撤 | 需要买第三方的公允赔率数据（Pinnacle 公开接口已关）；奖池规模没查到 |
| 5 | Polymarket Perps 冷门市场拿做市奖励，外部对冲 | 01 第 3 条（56） | 每天 7.5 万美元奖励平均分给约 89 个市场，个人能达到 1% 份额门槛 | "冷门市场竞争低"是推断；链下撮合有对手方风险 |
| 6 | 预测市场价格合约对期权隐含概率 | 06 第 1 条（60） | 有两篇论文支持，是全部机会里学术证据最硬的一条 | 平均价差现在只有约 0.7 个百分点，只能挑早期的尾部合约；触及类合约对模型很敏感 |
| 7 | 长尾和中盘币的跨所资金费差 | 04 第 1 条（60） | 可以用零手续费的去中心化场所做腿 | 价差会回归或反向；自动减仓可能单砍一条腿 |
| 8 | 未上市公司永续的跨场所定价与上市转换（Anthropic） | 05 第 2 条（55） | 有时间窗口：Anthropic 预计 11 月 20 日前后上市，SpaceX 先例显示各场所会先收敛 | 上市日期未确认且已经推迟过一次；转换日波动极大 |
| 9 | HIP-3 同一标的在不同部署方之间的价差 | 05 第 1 条（60） | 两条腿都在 Hyperliquid 上，吃单费很低 | 各家预言机构造不同，有一部分价差永远不会回归；部署方可能随时关停 |
| 10 | ORE 网格最后几个时隙补最薄的格子 | 08 第 1 条（58） | 无许可、开源；有数据显示晚投的人盈亏更好 | 奖励是代币；有博彩性质；拼落地速度 |
| 11 | Liquity v2 及其分叉的赎回与清算 | 08 第 2 条（55），07 第 4 条（45） | 无许可；HyperEVM 上的分叉竞争可能更低 | 主网 BOLD 价格正好贴在赎回地板上，说明专业 bot 已经在场 |
| 12 | Pendle Boros 内部报价不一致 | 07 第 1 条（55） | 零手续费挂单加激励，价差市场与单所腿之间的一致性似乎没人维护 | 容量只有百万美元级；浮动腿定义没核实，不相等就不是套利 |

**补缺板块新增的几条**（排名表写完之后补入，没有重排上表）：

- **新公链场所的冷门股票永续挂单做市，到 trade.xyz 对冲**（12 第 1 条，62）。快照里 Phoenix 上个股永续的盘口价差是 trade.xyz 的 3 到 8 倍。坑：这批新场所今年已有多家被攻击或关停。按评分它应该排进上表前五。
- **新场所小币的负资金费**（12 第 2 条，56）。Phoenix 上 MON 的 7 天均值是 −69% 年化，Hyperliquid 同期是 +10.7%。坑：容量只有几万美元，样本只有一周。
- **Polymarket 12 月美联储议息两档的流动性奖励做市，到 Kalshi 对冲**（11 第 1 条，54）。两档合计每天 1,600 美元奖励，到 12 月 9 日。坑：这是热门池，专业做市商大概率在场。
- **Polymarket 金融长尾合约做市，用 trade.xyz 同名永续对冲**（11 第 3 条，52）。扫描到 76 个市场合计每天约 6,105 美元奖励，其中英伟达年末市值三档每天 970 美元而挂单只有一万多美元。
- **卡牌抽卡板块**（10）评分都不高，把握度全是低。它是平台当庄的抽卡，不是撮合市场。相对可试的是 Collector Crypt 上低于回购价的卡买入再卖回（50）。

没有排进来但你可能会问的：
- **Kalshi 的流动性激励**（03 第 4 条，55）：官方直接标出哪些市场竞争低，很实在。但 Kalshi 要强 KYC 且封锁 55 个国家，包括中国、新加坡、台湾、英国。
- **Polymarket 对 Kalshi 跨所套利**：三个板块都给了低分（28 到 42）。机械价差已被压缩，而且两边结算规则不一致时会两头都输，有过同一事件两边结算相反的案例。

## 三、各板块摘要

| 板块 | 报告 | 一句话 |
|---|---|---|
| 01 预测市场主流场所 | [01-pm-major.md](01-pm-major.md) | 两家都改成吃单收费，个人该做挂单方。NegRisk 再平衡历史上赚得最多（约 2,900 万美元），但那是零费率时期 |
| 02 预测市场长尾 | [02-pm-longtail.md](02-pm-longtail.md) | 判断激励值不值钱，要看返佣比例乘以真实手续费池。下半年有五六个平台崩掉，二手资料里的峰值数据已严重过时 |
| 03 体育盘 | [03-sports.md](03-sports.md) | 链上庄家池模式基本失败。实测跨场所套利费后利润中位数约 1 美分。出路是挂单拿补贴 |
| 04 永续资金费率 | [04-perps-funding.md](04-perps-funding.md) | 场所空前多，但主流币资金费套利只略高于稳定币利率。机会在长尾币和各所定价口径的差异 |
| 05 长尾永续与盘前 | [05-perps-longtail.md](05-perps-longtail.md) | HIP-3 高度集中在一家部署方。机会在冷门个股和未上市公司的跨场所价差。盘前市场已萎缩 |
| 06 期权与波动率 | [06-options-vol.md](06-options-vol.md) | 纯吃单的静态套利有实测证明赚不到钱。最强的方向是预测市场对期权的跨品类价差 |
| 07 利率与积分 | [07-rates-points.md](07-rates-points.md) | 这个板块的钱已大幅缩水，老牌固定利率协议基本全死。剩下 Boros 和几种赎回折价 |
| 08 彩票、冷门衍生品与 keeper | [08-lottery-exotic-keepers.md](08-lottery-exotic-keepers.md) | 付费高的岗位被拍卖和 KYC 挡住。彩票只有当庄一侧是正期望，而 Megapot 正在关闭 |
| 09 证据与准入 | [09-evidence-infra.md](09-evidence-infra.md) | 有人赚到钱但高度集中。最硬的证据支持当挂单方。对中国大陆居民，准入是最大变量 |
| 10 卡牌抽卡 | [10-gap-physical-tcg-gacha-ev.md](10-gap-physical-tcg-gacha-ev.md) | 月流水两三亿美元，但平台是唯一的买方报价者。公开机器全部卖回的现金期望值都小于 1，机会只在回购规则的边角 |
| 11 预测市场的金融宏观合约 | [11-gap-pm-tradfi-macro-rates.md](11-gap-pm-tradfi-macro-rates.md) | 没有扣费后稳定可吃的无模型套利。最明确的钱还是补贴：议息和个股市值合约的流动性奖励，可以在 Kalshi 或 trade.xyz 对冲 |
| 12 新公链永续场所 | [12-gap-non-eth-newchain-venues.md](12-gap-non-eth-newchain-venues.md) | 大多是 Hyperliquid 式订单簿加积分赛季，真发现金的激励已很少。最好的机会是在新场所的冷门股票永续上做市，到 trade.xyz 对冲 |

## 四、已经死掉的路（精选）

完整清单在各板块报告的第 3 节。下面这些是网上教程还在教、但已经不成立的：

- Polymarket 15 分钟加密市场的零费延迟套利：2026 年 1 月起收吃单费，3 月扩展到所有加密时间框架。
- 靠 500 毫秒吃单延迟窗口的纯延迟套利：2026 年 2 月延迟被改掉后失效。
- 加密涨跌市场的末秒狙击：2026 年 8 月结算改成 60 秒均价。
- Polymarket 对 Kalshi 5% 到 10% 的机械价差：2024 年常见，现在费后多为零或负。
- 2024 年那种 20% 以上的期现套利：sUSDe 现在约 4.7%。
- 中心化交易所之间的主流币资金费套利：BTC 在 2025 年三季度有 78% 的时间资金费恰好是 0.01%。
- GMX 这类预言机定价永续的抢跑：2023 年 10 月上低延迟预言机后堵死。
- 期权金库周度拍卖抢便宜期权：相关协议在 2023 到 2025 年先后关停或被攻击。
- 买脱锚稳定币等赎回：Resolv 的 USR 在 2026 年 3 月被无抵押铸造后跌到 0.035 美元，这类策略在抵押品出事时会归零。
- 当链上庄家池的出资人（Azuro、Overtime）：出资人长期净亏，两家都已停止接受外部资金。
- Aave 主网清算：奖金大部分被 Chainlink 的拍卖回收。
- 网上的旧 Polymarket bot 和教程：v1 接口在 2026 年 4 月失效，不能直接用。

## 五、准入、合规与安全

这部分对你能不能做的影响比任何价差都大，而且**全部未核实**，要你自己确认。

- **Kalshi**：强 KYC，封锁 55 个国家和地区，报告称包括中国。
- **Polymarket 国际站**：报告称中国大陆不在地区限制名单里，一般不要 KYC。但预测市场在中国大陆有被认定为赌博的法律风险，报告没查到判例或官方定性。
- **中心化交易所对冲腿**：报告称 Binance 把中国大陆用户限制为只能提现，Bybit 条款排除中国大陆。很多策略的对冲腿依赖它们。
- **机房位置**：Polymarket 的服务器在伦敦，但英国 IP 只能平仓不能开新单；部署地点要以条款和限制名单为准。
- **恶意代码**：2026 年 GitHub 和 npm 上有大量伪装成 Polymarket 套利 bot 的仓库，会偷私钥。只用官方组织发布的 SDK，任何要读私钥的第三方代码先审计。
- **不算套利、已排除的**：利用合约漏洞、操纵预言机、对敲刷量领奖励。几个板块都碰到了这类"机会"，都没有写操作方法。

## 六、这份总览哪里可能是错的

我站在对立面检查了一遍，下面是没撑住或存疑的地方。

**抽查了 4 条有时效性的说法：**

| 说法 | 抽查结果 |
|---|---|
| Megapot 官方应用 12 月 1 日关闭 | 二手报道证实：11 月 4 日宣布，转做面向企业的平台。这推翻了此前说它"刚融资、在运营"的介绍 |
| Polymarket 11 月 23 日起迁移到 Protocol V2 | **没能证实这个日期。** 查到的是接口 V2 已在 2026 年 4 月 28 日切换。可能指另一阶段的迁移，也可能是错的 |
| Anthropic 约 11 月 20 日上市 | 有来源这么预期，但没有确认，而且之前已经从 10 月推迟过一次 |
| HIP-4 的零费期已在 8 月 15 日结束 | **没能证实。** 官方页面仍写着测试期零费，但页面可能过时。02 板块和 06 板块在这一点上互相矛盾 |

**其他存疑的地方：**

- **评分不可比。** 9 个 agent 各自打分，尺度不同。排名表是我的判断，不是数据。
- **"实测"是单次快照。** 报告里的"作者实测""2026-11-11 扫描"是 agent 当时拉接口得到的一次性数字，不是持续观测，只能当线索。
- **排在前面的几条都没有公开的盈利数据。** HIP-4 做市、Predict.fun 做市、SX Bet 挂单奖励、Polymarket Perps 做市，报告都写明"没有查到实盘收益"。它们排得高是因为机制清楚、竞争看起来少，不是因为有人证明过赚钱。
- **Polymarket Perps 上线日期冲突。** 01 板块说 2026 年 9 月 3 日公开；我更早搜到的报道说 4 月 21 日已上线。可能一个是美国站、一个是国际站。
- **Predict.fun 的返佣可能已过期。** 报告自己写了"试行期到 10 月下旬"。
- **第 1 名有幸存者偏差的嫌疑。** "冷门盘奖励多、竞争少"也可以解读为：专业做市商算过，觉得被内幕消息扫单的损失大于奖励，所以不来。
- **没有覆盖需要登录的信息源。** X、Discord、Telegram 上的从业者讨论完全没看，而这类机会的一手信息往往在那里。

## 七、还没覆盖的

完整性审查提出的 3 个缺口已在 2026-11-12 补完，见 10、11、12 三份报告：

1. **实物卡牌抽卡与回购**（Collector Crypt、Courtyard 等）。审查发现这个品类 30 天手续费比 Predict.fun 还高，现有清单完全没碰。
2. **预测市场里的金融和宏观合约**（股指区间、美联储、CPI）对传统期权期货和链上永续的定价关系，以及预测市场的持仓利息。
3. **非以太坊和新公链上的永续场所**（Aptos、Sui、TON、Tron、Monad 等），不少正在跑激励。

审查还列了 5 个次要缺口，都还没调研，其中一个值得注意：**二三线中心化交易所的合约和期权**（MEXC、Gate、Bitget、KuCoin 等）。审查认为这些可能是中国大陆用户实际最容易开户的场所。

## 八、建议的下一步

**不建议再做更多网页调研，建议改成自己测。** 理由：排在前面的几条机会，决定它们成不成立的数字（每个市场的奖励、挂单方数量、盘口深度、成交频率）都能从公开接口免费拿到，而且接口数据比任何二手文章都准。

具体做法是写一个只读的监测脚本，不下单、不放钱，跑一到两周：

1. **Polymarket 奖励市场**：每小时拉一次奖励接口，记录每个市场的奖励金额、竞争度字段、盘口价差和 24 小时成交。看"奖励高、竞争低"的市场是不是稳定存在，还是出现几分钟就被填满。
2. **HIP-4 价格二元合约**：记录盘口价差和深度，用期权隐含波动率算公允价，看报价偏离有多大、持续多久。
3. **Predict.fun 对 Polymarket 同题价差**：先确认返佣还在不在。

这三项测完，前 3 名里哪些是真的就清楚了，之后再决定放多少钱。

<!-- AUTO-APPENDIX -->

## 附录 A：全部机会（按板块自评分从高到低）

由脚本从各板块结果自动生成。评分和把握度都是各板块调研 agent 的自评，没有经过独立核查。

| 评分 | 把握 | 板块 | 机会 | 准入 |
|---|---|---|---|---|
| 72 | 中 | 03 | Polymarket体育/电竞冷门盘：流动性奖励+maker返佣+公允价对冲 | 链上钱包无KYC，但美英法德澳新泰台等是只能平仓或封锁，马耳他只封体育。maker零费。 |
| 70 | 中 | 02 | HIP-4 价格二元合约做市 + HL 永续 delta 对冲 | 非美国个人可用，无KYC，美国被屏蔽。 |
| 66 | 中 | 01 | Polymarket 长尾市场流动性奖励 + maker 返佣做市 | 非美国可用，按 geoblock 名单判断；需要 CLOB API 凭证。 |
| 66 | 中 | 02 | Predict.fun 做市 + PP积分 + maker返佣 + Venus收益，Polymarket 对冲 | 无KYC，需API key；二手资料称禁美、英、法、新、澳、台等。 |
| 66 | 中 | 03 | SX Bet挂单做市+Maker Rewards奖池 | 不对美国开放，另有受限国家；链上钱包，基本无KYC[推断]。 |
| 62 | 中 | 12 | 新所股票永续挂单做市，到trade.xyz对冲 | 两边均无KYC；Phoenix地区名单未查到，trade.xyz禁美国。 |
| 60 | 中 | 03 | 跨场所挂单+吃单对冲（maker-taker） | 取决于你所在地对两个场所的准入，Kalshi还需要强KYC。 |
| 60 | 中 | 04 | 长尾与中盘币跨所资金费价差(永续对永续) | 多数DEX无KYC；用CEX腿需KYC；Lighter RH版、GRVT等限制中国、新加坡、香港等地。 |
| 60 | 中 | 05 | HIP-3 同标的跨部署方/跨场所价差 | 无KYC，非美国人可用。 |
| 60 | 中 | 06 | 预测市场价格合约 vs 期权隐含概率：挂单卖高估的尾部和触及合约，用 Deribit 价差对冲 | Polymarket 国际站多国 close-only，名单无 CN；Deribit 不含中国大陆；Kalshi 限 55 国。 |
| 60 | 中 | 09 | 预测市场挂单做市，吃 taker 偏差加返佣 | Polymarket 国际站一般不要 KYC，CN 不在 geoblock 名单。Kalshi 封锁中国。预测市场在中国大陆有赌博法律风险。 |
| 58 | 中 | 01 | NegRisk 多结果事件再平衡（YES 合计不等于 1、convert） | 非美国可用。 |
| 58 | 中 | 02 | SX Bet V3 体育做市：报价优于 Pinnacle 共识线拿奖池 + 外部对冲 | API 公开但需 key；KYC 和地区未核实；对冲场所 Betfair 需 KYC。 |
| 58 | 中 | 08 | ORE 网格末段补最薄格子（EV 平衡） | 无KYC，程序开源，无许可。 |
| 57 | 低 | 02 | HIP-4 事件和体育市场 vs Polymarket 跨场所做市 | 非美国可用，Outcome 禁美国。 |
| 56 | 中 | 01 | Polymarket Perps 冷门市场 LP 奖励 + 外部对冲 | 非美国可用（美国用户被导向 US 站）；对冲场所的地区准入需自查。 |
| 56 | 中 | 12 | 新所小币负资金费：新所做多收费、HL做空对冲 | 无KYC。 |
| 55 | 中 | 02 | XO Market 做市：35%返佣 + USDC/CP 流动性池 + taker 延迟保护 | 资格按地区实时检查，名单未核实，早期需邀请码。 |
| 55 | 中 | 03 | Kalshi体育期货流动性激励计划 | 强KYC，约140国可用，受限国清单在会员协议里（未核实原文）；非美国用户只能用借记卡、电汇（最少1000美元）或加密货币入金。 |
| 55 | 中 | 05 | 预IPO永续跨场所定价与上市转换（Anthropic） | 链上场所无KYC；CEX 需KYC。 |
| 55 | 中 | 07 | Boros 内部相对价值：价差市场与两条单所腿、不同抵押之间的报价不一致 | 链上无许可、无 KYC；官方地区清单未查到。 |
| 55 | 中 | 08 | Liquity v2 及分叉的赎回套利与清算 | 无KYC，合约开源，无许可。 |
| 55 | 低 | 10 | Top.Market Earn：把卡质押进抽卡池当库存提供方 | 链上合约，未见KYC；ToS明确不服务中国大陆，禁止用VPN规避。 |
| 54 | 低 | 01 | Polymarket Combos 串关 RFQ 报价 | 任何 Polymarket 账户都可报价。 |
| 54 | 中 | 11 | Polymarket 12月FOMC流动性奖励做市，Kalshi同事件对冲库存 | Polymarket无KYC但US/GB/SG/TW/AU等只能平仓；Kalshi需KYC且封锁中国大陆等55地。非美国用户在Kalshi不计息。 |
| 52 | 中 | 02 | MetaDAO Futarchy AMM 现货搬砖与 PASS/FAIL 条件市场 split/merge | 无KYC，链上直调。 |
| 52 | 低 | 04 | 零费新DEX上持有对冲仓位领积分/空投 | 多数无KYC；Lighter RH积分限中国、新加坡、英国、美国等；EEA用户XTEN上线时现货受限（二手）。 |
| 52 | 中 | 08 | 借贷协议长尾清算（Morpho、Euler、Aave、Compound 店面价） | 无KYC；Morpho和Euler有官方开源bot。 |
| 52 | 低 | 11 | Kalshi年度S&P区间形状偏差：卖上涨桶、买下跌桶（待期权核实） | Kalshi需KYC，中国大陆等55地受限；期权腿需IBKR期权权限，大陆居民开户需境外居住证明。 |
| 52 | 中 | 11 | Polymarket金融长尾做市（个股/商品/年末市值），xyz永续对冲 | Polymarket无KYC（部分国家只能平仓）；Hyperliquid无KYC，屏蔽美国。 |
| 50 | 低 | 02 | 场所内多结果组合约束套利（NegRisk 之和、NO→YES、split/merge、negate） | 同各场所准入。 |
| 50 | 高 | 04 | 空Hyperliquid、多Binance/Bybit的结构性资金费差 | CEX腿强制KYC；Hyperliquid限美国和安大略。 |
| 50 | 中 | 05 | HIP-3 长尾股票盘做市 | 无KYC，非美国人可用。 |
| 50 | 低 | 06 | HIP-4 BTC 日度二元期权零费做市，Hyperliquid 永续对冲 delta，跨场所比价 | Hyperliquid 条款限制美国等地区（未细查）；无 KYC。 |
| 50 | 中 | 07 | Boros 锁定跨所资金费价差（HL 对 CEX）加永续对冲 | CEX 腿需 KYC；Boros 地区限制未查到。 |
| 50 | 中 | 08 | Uniswap Firepit：烧 UNI 换走 TokenJar 协议费 | 无KYC，无许可，合约开源。 |
| 50 | 低 | 10 | CC刚抽出卡挂单低于回购价时买入再卖回 | CC API无需注册，marketplace API无需凭证；ToS禁止用机器人访问网站，但官方发布了API。 |
| 50 | 中 | 12 | 零费与份额返佣场所做市（BULK、Decibel、Bullet） | 无KYC；Decibel禁美国与安大略；Bullet主网门控。 |
| 48 | 中 | 01 | 短周期加密涨跌市场 maker 做市 | 非美国可用。 |
| 48 | 低 | 03 | Polymarket Combos串关RFQ报价做市 | 与Polymarket主站准入相同；Kalshi也有RFQ接口但要KYC。 |
| 48 | 中 | 07 | sUSDe 冷却期折价收敛（当赎回队列的流动性提供者） | 合约无 KYC，但 Ethena 条款限许可地区才能解质押，合约有限制地址角色。 |
| 48 | 中 | 09 | NegRisk 与赛中组合套利（零售级容量） | 同 Polymarket 国际站。 |
| 47 | 中 | 06 | Derive 山寨币期权订单簿做市，拿 DRV 和 USDC 做市奖励 | 无 KYC；条款禁止美国人、澳大利亚税务居民、安大略居民，禁止用 VPN。 |
| 47 | 低 | 12 | Storm Trade正资金费：Storm做空、CEX或HL做多 | 无KYC；地区名单未查到。 |
| 46 | 中 | 01 | 逻辑相关市场组合套利（阈值、日期阶梯、比赛衍生盘） | 非美国可用。 |
| 46 | 中 | 02 | 长尾 vs Polymarket/Kalshi 同题锁定型跨场所套利 | 受最严一边的场所限制。 |
| 46 | 低 | 11 | Kalshi整点S&P/纳指（INXU/NASDAQ100U）做市加xyz永续delta对冲 | Kalshi需KYC，中国大陆受限；非美用户拿不到LIP（INX当前也没有LIP）。 |
| 45 | 中 | 05 | 当庄金库（HLP/JLP/GM/LLP）与对冲版 | HLP、JLP、GM 无KYC；LLP 只对 LIT 质押者开放。 |
| 45 | 中 | 07 | Liquity V2 BOLD 及分叉（Felix 等）的赎回套利 | 无 KYC，无许可。 |
| 45 | 中 | 09 | 抢先在新增奖励的市场上做市 | 同 Polymarket 国际站。 |
| 44 | 中 | 04 | 零费或负maker费DEX做市+官方做市奖励 | 多数无KYC；Pacifica需邮件报名，Hyperliquid与Nado返佣门槛个人够不到。 |
| 44 | 低 | 06 | Derive V3 清算荷兰拍卖竞拍（keeper） | 同 Derive：无 KYC，禁美国、澳大利亚税务居民、安大略。 |
| 44 | 低 | 12 | 美股休市时段各场所内部定价差的回归 | 无KYC。 |
| 42 | 中 | 01 | Polymarket 与 Kalshi 跨所套利（含错位行权价中间盘） | Kalshi 需 KYC，且 55 国受限（含 CN/SG/TW/UK/CA）；能否做完全取决于居住地。 |
| 42 | 低 | 01 | 预测市场 BTC 阈值二元 vs 期权定价楔子 | 期权场所的地区准入需自查。 |
| 42 | 中 | 02 | Opinion 做市：50% maker 返佣 + PTS 积分 | 无KYC，受限地区未核实。 |
| 42 | 低 | 03 | BetDEX交易所挂单做市并对冲到其他交易所 | 需要Basic Verification，每周成交至少500美元才能用API；有地区封锁并检测VPN。 |
| 42 | 低 | 04 | Pendle Boros资金费互换：锁定carry与跨所spread | 链上合约，限制名单未查到。 |
| 42 | 低 | 05 | 订单簿永续上接清算单 | 无KYC。 |
| 42 | 中 | 08 | PoolTogether v5 领奖、清算、开奖三类 keeper | 无KYC，开源。 |
| 42 | 低 | 10 | Top.Market Finite不放回有限池的尾段EV | Base链上，不服务中国大陆。 |
| 42 | 中 | 11 | 近乎确定合约当短期票据：吃尾部风险溢价 | Kalshi需KYC（中国大陆受限）；Polymarket无KYC。 |
| 42 | 高 | 12 | 主流币资金费停在底线：新所做空、HL做多 | 无KYC。 |
| 40 | 低 | 04 | RWA/HIP-3永续的周末与休市定价差 | 券商需KYC；GRVT SFP休市时拒绝减仓单。 |
| 40 | 高 | 04 | 单所现货-永续carry | Hyperliquid无KYC；CEX需KYC。 |
| 40 | 低 | 05 | 链上与CEX股票永续及现货之间的基差 | CEX 和券商都需要 KYC。 |
| 40 | 中 | 06 | Deribit 线性日期权 0 maker 费期间做市（山寨币日期权） | 需 KYC；限制名单不含中国大陆，但含美国、加拿大、日本、英国零售等。 |
| 40 | 低 | 07 | Pendle 限价单与 LP 类做市 | 合约无许可；前端可能地理封锁。 |
| 40 | 高 | 09 | Hyperliquid 对 CEX 资金费溢价对冲（已拥挤） | HL 不要 KYC。Binance 把中国大陆用户限制为只能提现，Bybit 条款排除中国大陆。 |
| 40 | 低 | 10 | Jupiter上Phygitals包的100% FMV回购循环 | Phygitals有IP地域屏蔽，名单未公开；KYC随时可能触发，大额和高频最容易触发。 |
| 40 | 中 | 11 | 同日S&P收盘二元跨所：PM SPX涨跌 vs Kalshi INXU/DUD vs HIP-4 | Kalshi需KYC（中国大陆受限）；PM和HL无KYC；XSPBW对非美客户未核实。 |
| 40 | 低 | 11 | Kalshi WTI日内区间做市/跨所，xyz:CL永续对冲 | Kalshi需KYC（中国大陆受限）；HL无KYC。 |
| 38 | 低 | 01 | 结算期终局收割与 UMA 争议博弈 | 非美国可用；提案需白名单。 |
| 38 | 中 | 02 | PancakeSwap Prediction 对赌池截止前注入 | 合约直调，无KYC。 |
| 38 | 低 | 03 | 对预言机定价的链上庄家做+EV下注（Overtime等） | 无KYC、无注册，钱包即可。 |
| 38 | 中 | 05 | HIP-3 周末/休市做市与开盘回归 | xyz 无KYC；CME 对冲需要期货账户。 |
| 38 | 低 | 06 | 小型链上期权所的盘口扫描与做市（Hypercall、Paradex、Pacifica、Aevo、CallPut） | 各场所地区限制都未核实；Paradex 散户零费，Pro maker 1bp。 |
| 38 | 中 | 08 | Megapot 当庄（backer LP） | backer无KYC，协议无许可。 |
| 38 | 低 | 10 | Top.Market全站奖池接近上限时开低价包 | Base链上，不服务中国大陆。 |
| 38 | 高 | 11 | FOMC同事件跨所：Kalshi vs Polymarket锁定1美元 | Kalshi需KYC（中国大陆受限）；PM部分国家只能平仓。 |
| 38 | 中 | 12 | 现金激励的跨所对冲参与（Perpl mPoints等） | 无KYC。 |
| 36 | 低 | 07 | PT 抵押品与循环仓位清算（Aave、Morpho、Euler） | 无 KYC，无许可。 |
| 36 | 低 | 08 | Reserve Index DTF 再平衡荷兰拍卖出价 | 无KYC，但治理可以按Folio关掉无许可出价。 |
| 36 | 低 | 10 | Beezie爪机库存漂移带来的+EV窗口 | KYC和地区限制未查到。 |
| 36 | 低 | 11 | XSPBW二元 vs XSP/SPX窄垂直价差（同OCC同结算值） | 目前仅通过IBKR，非美国客户可否交易未核实；大陆居民开户需境外居住证明。 |
| 35 | 高 | 03 | Polymarket与Kalshi同一事件纯套利（两腿都吃单） | Kalshi强KYC加国家限制，Polymarket有地区封锁。 |
| 35 | 低 | 08 | crvUSD 和 LlamaLend 的 LLAMMA 软清算套利 | 无KYC，无许可。 |
| 34 | 低 | 06 | CEX 庄家定价二元合约（OKX Event Contracts、Bybit Odds）vs 期权或 HIP-4 公允价 | OKX Event Contracts 只对亚洲、CIS、拉美开放；Bybit Odds 地区未查到。 |
| 33 | 低 | 02 | 结算 keeper：UMA 提议/争议、Opinion 争议、Reality.eth 答题 | 无KYC。 |
| 33 | 低 | 04 | 结算周期与上限错配(触顶事件) | CEX需KYC。 |
| 33 | 低 | 07 | PT 固定收益对借款利率的正利差循环与跨协议固定利率 | 无 KYC。 |
| 33 | 低 | 09 | Boros 加 CrossEx 四腿锁定资金费价差 | CrossEx 的 KYC 和地区规则未核实。 |
| 33 | 低 | 12 | 积分赛季的对冲参与（Decibel、TxFlow、RISEx、N1等） | 多数无KYC；Arcus禁美加英。 |
| 32 | 高 | 03 | 交易所或预测市场对软庄（含加密软庄）的经典surebet | 每家软庄都要KYC，有地区限制。 |
| 32 | 中 | 04 | 收益型保证金叠加 | Backpack强制KYC；其余未查到。 |
| 32 | 低 | 06 | 当链上备兑或结构化产品的对手方，在 RFQ 或拍卖里买入散户卖出的期权 | 入驻条件未查到。 |
| 32 | 中 | 08 | 跨链 relayer 和 taker（Across、deBridge） | Across和deBridge的relayer或taker都无许可，有开源软件。 |
| 30 | 低 | 01 | Kalshi 串关 RFQ 报价 | Kalshi 55 国受限；国际用户能否用 RFQ 未核实。 |
| 30 | 高 | 02 | Limitless 官方 cross-market-mm（Limitless 挂单 + Polymarket 对冲） | 禁美国和 Republic of China（条款原文）。 |
| 30 | 低 | 03 | 代币化Kalshi（Solana）与Polymarket或其他链上场所的价差 | 买入结果代币需要Proof KYC，应用方还要做地区封锁，并不是免KYC的Kalshi。 |
| 30 | 低 | 06 | BVIV 波动率指数永续资金费套利，用 Deribit 期权或 DVOL 期货对冲 vega | 按各平台规则；CME 需要期货账户。 |
| 30 | 低 | 07 | crvUSD PegKeeper update() keeper 调用 | 无 KYC，无许可。 |
| 30 | 中 | 09 | HLP 金库作为个人 bot 的收益基准 | 不要 KYC，条款排除美国和安大略。 |
| 30 | 低 | 10 | Jupiter Offerbook以CC或Phygitals卡为抵押放贷 | Jupiter前端，未见KYC。 |
| 30 | 中 | 11 | Polymarket持仓奖励：Yes加No一对锁定1美元赚3.25% | Polymarket国际站规则。 |
| 30 | 低 | 11 | ForecastEx 3.38%息票加与Kalshi/PM跨所对价 | IB LLC/加拿大/香港/爱尔兰/新加坡21岁以上合格客户；美国大选合约仅限美国居民。 |
| 30 | 低 | 12 | 被动挂单承接新所追保清算单 | 无KYC。 |
| 28 | 低 | 03 | 欧洲交易所之间价差（Betfair与Smarkets、Matchbook、Betdaq、Orbit） | 英欧以外很难开户；Betfair受限国包括美中法德等。 |
| 28 | 低 | 05 | 新币上线首日跨所价差 | CEX 需KYC。 |
| 28 | 低 | 06 | 重定价慢的期权 AMM 或池（Hegic、Panoptic、Deri）vs Deribit IV | 无 KYC；Deribit 按其限制名单。 |
| 28 | 中 | 07 | LST/LRT 二级折价买入走赎回队列 | 无 KYC。 |
| 28 | 低 | 08 | Chiliz 粉丝代币多链和 CEX 之间的价差 | DEX无KYC，CEX要KYC。 |
| 28 | 中 | 09 | Polymarket 对 Kalshi 跨所套利 | Kalshi 封锁中国、新加坡、台湾、英国等 55 国。 |
| 26 | 低 | 05 | 盘前永续、积分OTC、FDV预测盘一致性 | 链上无KYC；CEX 盘前需KYC。 |
| 26 | 低 | 12 | 协议做市与后备清算金库（DLP、SLP等） | 无KYC。 |
| 25 | 高 | 01 | 单市场 YES+NO 不等于 1 的 split/merge 套利 | 非美国可用。 |
| 25 | 高 | 04 | 定期期货期限基差(cash-and-carry) | 需KYC，Deribit限美国。 |
| 25 | 低 | 07 | 积分与盘前多市场一致性（Pendle YT 积分溢价、Whales、Hyperps、Polymarket FDV） | Polymarket 封锁美国；Whales 列 12 国受限。 |
| 25 | 低 | 08 | PancakeSwap Lottery 滚存正期望窗口检测 | 无KYC，合约可直接调用。 |
| 25 | 中 | 10 | CC复制机器收店面费(返佣类) | 需要CC人工开通，费用由管理员手动放款。 |
| 22 | 中 | 06 | IBIT 期权 vs Deribit 的偏度和持有成本相对价值 | 非美个人通常可以开美国券商账户（未逐家核实）；Deribit 按其限制名单。 |
| 22 | 低 | 07 | 同一底层在 Pendle、Spectra、Exponent、RateX 之间的隐含利率差 | 无 KYC。 |
| 20 | 低 | 05 | GMX平衡单收资金费并在HL对冲 | 无KYC。 |
| 20 | 低 | 08 | GPU 算力永续（Injective SICI）薄订单簿做市 | CME、ICE等可对冲的场所要经FCM开户，个人做不到，所以没有第二条腿。 |
| 20 | 低 | 10 | eBay代拍或入库到CC，再申请终身回购或挂单 | 无KYC要求的说明。 |
| 18 | 低 | 07 | Whales Market 盘前 OTC 挂卖单加盘前永续对冲 | Whales 无 KYC、12 国受限；CEX 腿需 KYC。 |
| 18 | 中 | 11 | Kalshi宏观合约 vs FedWatch/ZQ/SOFR期权（多为模型差异） | 需期货账户；Kalshi封锁中国大陆。 |
| 18 | 低 | 12 | 冷门标的做市：N1的TCGX卡牌指数、AnyHedge BCH对冲合约 | 无KYC。 |
| 15 | 中 | 04 | 跨所同币价格价差(延迟套利) | 多数无KYC。 |
| 15 | 中 | 09 | DeFi 借贷清算 | 无 KYC。 |
| 15 | 中 | 10 | CC机器EV区间择时 | 公开API，无KYC。 |
| 12 | 中 | 01 | Kalshi LIP 流动性激励挂单 | 非美国用户无资格领取，超过 IRS 门槛还需验证 SSN。 |
| 12 | 高 | 03 | 当链上庄家池LP（Azuro、Overtime、Divvy、Levr Vault） | 主要池子已关闭；Levr Vault的条件未查到。 |
| 12 | 低 | 10 | 跨平台同卡同评级价差搬运 | Courtyard只接受美国个人入库且当前暂停。 |
| 12 | 高 | 12 | 新所主流币与HL、Binance的直接价差套利 | 无KYC；SunX禁中国大陆等。 |
| 10 | 低 | 05 | 冷门：BVIV波动率永续/杠杆代币/H100 | 无KYC。 |
| 8 | 高 | 05 | 无许可清算/keeper奖励 | 无KYC。 |
| 8 | 高 | 06 | CEX 之间的静态期权套利（IV 差、PCP、日历、蝶式、延迟）——反例 | 各 CEX 都需要 KYC。 |
| 8 | 高 | 09 | CEX-DEX 与链上 MEV 套利 | 无 KYC。 |
| 5 | 中 | 10 | 卡价永续基差、资金费与清算 | Solana，无KYC说明。 |

共 140 条。每条的机制、证据、风险和来源见对应板块报告的第 2 节。

## 附录 B：全部场所与产品索引

09 板块列的是论文、工具、数据源和主要玩家，不是交易场所。

### 01-pm-major（16 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Polymarket 国际站 | 预测市场 CLOB+NegRisk | Polygon，pUSD | 活跃；11-23 起迁移到 Protocol V2 | OI 6.31 亿美元（DefiLlama 11-11） | 无美国身份可用；US/UK/SG/TW 为 close-only |
| Polymarket US | CFTC DCM 预测市场 | 中心化，美元 | 活跃 | 10 月 147.7 亿美元，另有来源称近 100 亿 | 仅限美国人，需 KYC |
| Polymarket Combos | RFQ 串关 | Polygon，Protocol V2 | 国际站 2026-06 上线，US 站 beta | US beta 期 740 万美元（2026-08） | 任何账户都可报价；Last Look 需审批 |
| Polymarket Perps | 永续合约，混合式交易所 | 链下撮合，Polygon 结算 | 2026-09-03 公开，89 个市场 | OI 约 1.12 亿美元，10 月成交 18.6 亿 | 非美国可用，每天 7.5 万美元 LP 奖励 |
| Kalshi | CFTC DCM 事件合约 | 中心化，美元或加密入金 | 活跃 | 10 月 981.5 亿美元，占 81.3% | 需 KYC；55 国受限，含 CN/SG/TW/UK |
| Kalshi Combos(MVE) | RFQ 串关 | 中心化 | 活跃；8-20 起 maker 收费 | 7 月 137.8 亿美元，hold 约 10–15% | 同 Kalshi；机构做市商主导 |
| Kalshi Perps | CFTC 监管永续合约 | 中心化 | 2026-06-03 上线，28 个市场 | 上线两周成交 55 亿美元 | 仅美国保证金账户 |
| UMA MOOV2 | 乐观预言机（结算） | Polygon/以太坊 | 活跃；提案需白名单 | 白名单提案准确率 99.7%（2025） | 任何人可争议，保证金约 750 美元 |
| Robinhood/Rothera | 券商入口加自有 DCM | 中心化 | Rothera 2026-05 起运营 | Q2 处理 35 亿张（未核实） | 仅美国，无公开 API |
| Coinbase 预测市场 | 券商入口（路由到 Kalshi） | 中心化 | 2026-01-28 覆盖 50 州 | 未查到单独数据 | 仅美国 |
| Crypto.com OG/CDNA | 自有 DCM+DCO | 中心化 | 活跃，向多家平台供货 | 10 月 21.9 亿美元 | 以美国为主 |
| IBKR ForecastEx | DCM 事件合约 | 中心化 | 活跃 | 10 月 1440 万美元 | 仅限美国 IBKR 客户（多源） |
| PredictIt | 政治市场（无异议函） | 中心化 | 活跃，限额已放宽 | 未查到 | 美国；10% 盈利费 |
| DraftKings Predictions/DKeX | 券商入口加自有 DCM | 中心化 | 活跃，覆盖 38 州 | 未查到 | 仅美国 |
| FanDuel Predicts/CME | 券商入口加 CME 事件合约 | 中心化 | 活跃，覆盖 50 州 | CME 日均超过 400 万张（Q2） | 仅美国 |
| Novig/Underdog/ProphetX/Gemini | 美国体育/事件交易所 | 中心化 | 活跃（名单外新发现） | 10 月 Novig 32.7 亿美元 | 仅美国 |

### 02-pm-longtail（40 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Predict.fun | CLOB 预测市场 | BNB Chain | 活跃，长尾第一 | 30天成交4.04亿美元（2026-11-11） | 无KYC；需API key；禁美英法新澳等[二手] |
| Opinion (opinion.trade) | CLOB 预测市场 | BNB Chain | 活跃但萎缩，有刷量质疑 | 30天成交2.17亿美元，费用仅3.6万 | 无KYC；Open API 15次/秒；地区未核实 |
| Hyperliquid HIP-4 Outcomes | 全额抵押结果合约 CLOB | Hyperliquid L1 | 活跃，08-29起开放外部部署 | 30天成交1.25亿美元，+233% | 无KYC；公开API；屏蔽美国 |
| Outcome / Skew / txyz / fox | HIP-4 部署方前端 | Hyperliquid L1 | 活跃，Outcome约占85%量 | 305个outcome、27个question | Outcome 禁美国；有返利活动 |
| XO Market | CLOB（原LS-LMSR） | XO 自有链 | 活跃 beta | 30天成交8644万美元，+114% | API；资格按地区实时检查 |
| SX Bet V3 | 体育 P2P 订单簿 | SX Rollup | 活跃，快速增长 | 30天成交1.38亿美元，+667% | 需API key；地区未核实 |
| OmenX | 杠杆预测市场 | Base | 2026-05-19 主网上线 | 30天成交1.92亿美元 | 机制、费率、地区未核实 |
| Limitless Exchange | CLOB+AMM 短周期预测 | Base | 流量崩塌 | 30天成交58.7万美元，-89% | 官方SDK；禁美国和 Republic of China（条款原文） |
| Myriad Markets | AMM+订单簿 | Abstract/Linea/BNB | 流量崩塌 | 30天成交15.7万美元，-94% | API/CLI/SDK；地区未核实 |
| TurboFlow | 短周期预测+永续 | BSC | 活跃 | 30天成交5882万美元 | API未查到 |
| MagicMarkets | 体育 P2P 交易所 | 链下 | 活跃 | 30天成交1.03亿美元 | 无牌照，地区受限[二手] |
| PancakeSwap Prediction | 5分钟对赌池 | BNB Chain | 活跃 | 30天成交1056万美元，抽水3% | 合约直调，无KYC |
| MetaDAO Futarchy AMM | futarchy 条件市场+现货池 | Solana | 活跃 | 30天成交1818万美元 | 链上程序+API，无KYC |
| Seer | 条件代币+futarchy | Gnosis/Ethereum | 活跃但很小 | 30天成交10.7万美元 | 开源合约，无KYC |
| Omen / Presagio | FPMM，AI agent 为主 | Gnosis | 活跃，美元量很小 | 日活agent 362（2026-06） | subgraph，无KYC |
| Trueo（原Truemarkets） | Uniswap v3 YES/NO 池 | Base→Ethereum | 迁移中 | 30天成交82.4万美元 | 合约，无KYC |
| Overtime / Thales Speed | 体育AMM+短期涨跌 | Arbitrum/Base/OP等 | 活跃 | 30天成交973万美元 | 合约，无KYC |
| Azuro | 体育 LP 池 | Polygon/Gnosis等 | 很小 | 30天成交14.2万美元 | 合约+SDK |
| Sport.fun（原Football.fun） | 球员份额联合曲线 | Base | 萎缩 | 30天成交309万美元 | 未查到 |
| Zeitgeist | LMSR 专用链 | Polkadot | 半死 | 30天commit为0[二手] | 链上 |
| Melee Markets | 联合曲线预测市场 | Solana | alpha/beta 冲突 | 未查到 | 等候名单[二手] |
| PNP Exchange | 联合曲线预测市场 | Solana | 活跃[二手] | 未查到 | 链上 |
| 42.space / Event Rush | 结果代币联合曲线 | BNB Chain | 接入Binance Wallet | 未查到 | Binance Wallet 路径需验证 |
| Rain | 无许可预测市场 | Arbitrum | TVL高但近30天无量 | TVL 753万美元 | 未查到 |
| Noise | 注意力永续 | Base（原MegaETH） | beta | 单市场24h约20万[二手] | 5美元入场[二手] |
| Kaito×Polymarket 注意力 | mindshare 二元 | Polygon | 2026-02 试点 | 试点成交130万美元 | 跟 Polymarket 规则 |
| Closer / world | 未查机制 | Solana | 活跃 | 30天各约1600万美元 | 未查到 |
| Meridian Predict 等 | Robinhood Chain 预测 | Robinhood Chain | 小 | 30天成交16.2万美元 | 未查到 |
| Pascal | 类永续预测 | Solana（有冲突） | 2026-07 公测 | TVL 204万美元 | 未查到 |
| Betfair Exchange | 博彩交易所 | 链下 | 活跃 | 未查 | 需KYC，佣金2-5%[二手] |
| Smarkets | 博彩交易所 | 链下 | 活跃 | 未查 | 需KYC，佣金2%[二手] |
| Novig / ProphetX | 美国 CFTC DCM | 链下 | 活跃，CFTC 限制部分合约 | Novig首日1800万美元 | 只服务美国 |
| Railbird / Sporttrade | 美国交易所 | 链下 | 被收购 / 退出 | — | 只服务美国 |
| Pluto (PMEX) | GPU 算力事件期货 | 链下 | 待CFTC批准 | 未上线 | 美国监管 |
| Manifold / Metaculus | 游戏币 / 纯预测 | 链下 | 不可交易真钱 | — | 无套利价值 |
| Probable | BNB 预测市场 | BNB Chain | 死，被Predict收购 | 30天成交427美元 | — |
| Drift BET | Solana 预测市场 | Solana | 大概率停摆 | Drift 30天成交为0 | — |
| Augur | 老牌预测市场 | Ethereum | 死，Lituus 复活中 | TVL 125万（遗留） | — |
| Hedgehog Markets | Solana 预测市场 | Solana/Eclipse | 半死，30天无交易 | TVL 4.6万美元 | — |
| Trepa / Fireplace / Forkast | 预测市场 / 终端 | 多链 | 2026-08到11月关站 | — | — |

### 03-sports（21 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Azuro | LP当庄体育博彩协议 | Polygon/Gnosis/Arbitrum/Base等 | 暂停：2026-10-22起停收新注 | TVL约5.4万美元(2026-11-11) | 无KYC，各前端自做地区封锁 |
| Overtime | 预言机定价体育AMM | Optimism/Arbitrum/Base | 运行；2026-07-21起仅国库LP | 30天成交973万美元(2026-11-11) | 无KYC；API key不发个人 |
| SX Bet | P2P体育订单簿交易所 | SX Rollup(chainId 4162) | 运行；2026-08-26升级V3 | 30天1.38亿美元(双边计,2026-11) | 不对美国开放，另有受限国 |
| BetDEX | 体育交易所(back/lay) | Solana(Monaco Protocol) | 运行 | 单价位深度数百到数千美元 | API需验证且周成交≥500美元 |
| Polymarket Sports | 预测市场CLOB体育盘 | Polygon(pUSD) | 运行；体育taker费率0.05 | 体育周成交4.99亿美元(2026-09) | 美英法德澳新等只能平仓或封锁 |
| Kalshi Sports | CFTC监管事件合约交易所 | 中心化(另有Solana代币化) | 运行 | 体育周成交32.7亿美元(2026-09) | 强KYC；约140国可用 |
| Kalshi代币化(DFlow/Jupiter) | Kalshi合约SPL代币 | Solana | 运行(2025-12上线) | 2025-12中旬累计2860万美元 | 买入需Proof KYC+地区封锁 |
| Novig | 体育预测市场DCM | 中心化 | 2026-06获CFTC批准 | 未查到 | 仅美国 |
| ProphetX | 体育预测交易所 | 中心化 | 2026-06获批后全美上线 | 未查到 | 仅美国 |
| Sporttrade | 美国体育交易所 | 中心化 | 已退出美国OSB(2026-06) | 无 | 仅美国 |
| Betfair Exchange | 体育交易所 | 中心化 | 运行；Expert Fee 20%/40% | 未查到 | KYC；美中法德等受限；key £499 |
| Smarkets/Matchbook/Betdaq | 欧洲体育交易所 | 中心化 | 运行 | 未查到 | KYC；主要面向英欧 |
| Pinnacle | 低水位尖锐庄家 | 中心化 | 运行；公开API于2025-07关闭 | 胜负盘水位中位4.02%(2026-10) | 美英法德荷西新等受限 |
| BetInAsia/Sportmarket等经纪商 | 下注经纪商(亚洲庄家) | 中心化 | 运行 | 未查到 | KYC；有提现纠纷投诉 |
| Divvy.bet | Solana庄家池博彩 | Solana | 网站在线，接近休眠 | TVL约4万美元(2026-11) | 未查到 |
| Levr Bet | 杠杆单场体育盘+Vault | Monad | 运行(2026年新上) | TVL约184万美元(2026-11) | 未查到 |
| BetSwirl | 链上赌场+Azuro体育 | 多条EVM链 | 体育随Azuro暂停[推断] | DefiLlama TVL为0 | 未查到 |
| Purebet | Solana体育赔率聚合器 | Solana | 疑似已停运 | 无 | 无 |
| PredictStreet | 体育等二元份额 | ADI Chain | 运行，量小 | 30天成交15.9万美元(2026-11) | 未查到 |
| Hyperliquid HIP-4 | 链上结果合约订单簿 | Hyperliquid | 已上线；体育盘未核实 | 未查到 | 无KYC；前端限地区 |
| OddsJam/RebelBetting | 比价、套利、+EV扫描工具 | 无 | 运行 | 199.99-999美元/月；89欧元起 | 订阅制 |

### 04-perps-funding（37 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Hyperliquid | 订单簿永续DEX | Hyperliquid L1 | 活跃，龙头 | OI 66亿/24h 98亿美元(DefiLlama 11-12) | 无KYC；ToS限美国、安大略 |
| Hyperliquid HIP-3(trade[XYZ]等) | 无许可部署永续(股票商品) | Hyperliquid L1 | 活跃，高增长 | trade[XYZ] OI 45亿美元(11-12) | 同Hyperliquid |
| Lighter | 订单簿永续(ZK rollup) | zkLighter/Robinhood Chain | 活跃 | OI 6.9亿/24h 26.9亿美元 | RH版限中美英新加等；KYC未查到 |
| Aster | 订单簿永续+Shield | Aster Chain | 活跃 | OI 13.3亿/24h 17.7亿美元 | 限制名单未查到 |
| Variational Omni | RFQ永续(OLP对手) | Arbitrum | 活跃，VAR待Q4 TGE | OI 8.0亿/24h 23.1亿美元 | 限制名单未查到 |
| GRVT | 混合订单簿永续+SFP | Grvt ZK链 | 活跃，2026-07-30 TGE | OI 3.8亿/24h 5.2亿美元 | 禁美、新、港、加等 |
| edgeX | 订单簿永续 | StarkEx/EDGE Chain | 活跃，2026-03-31 TGE | OI 1.5亿/24h 3.9亿美元 | 未查到 |
| Paradex | 订单簿永续+期权 | Paradex(Starknet) | 活跃，永续很小 | 永续OI 1300万；期权OI 1.1亿 | 零售0费；二手称限美国 |
| Extended | 订单簿永续+RFQ | Circle Arc(10-22迁入) | 活跃，XTEN计划11月 | OI 6300万/30天68亿美元 | 有限制地区，名单未读到 |
| Pacifica | 订单簿永续 | Solana | 活跃，积分进行中 | OI 5400万/30天112亿美元 | 未查到 |
| Nado | 订单簿永续(Kraken系) | Ink | 活跃，S2积分 | OI 3800万/30天111亿美元 | 美加仅可浏览 |
| ApeX Omni | 订单簿永续 | 多链 | 活跃，现货已下线 | OI 7000万/30天96亿美元 | 未查到 |
| dYdX v4 | 订单簿永续 | dYdX Chain | 活跃但萎缩 | OI 3800万/30天11亿美元 | 限美、加、英 |
| Orderly | 共享订单簿 | Orderly(多链) | 活跃 | OI 2400万/30天18亿美元 | 取决于前端 |
| Ethereal | 订单簿永续(USDe保证金) | Ethereal | 活跃，数据缺失 | DefiLlama无有效数据 | 未查到 |
| Reya | 订单簿永续 | Reya Chain | 存疑(30天成交0) | OI 210万美元 | 未查到 |
| Aevo | 永续+期权 | Aevo L2 | 萎缩 | 永续OI 1000万美元 | 未查到 |
| Bluefin Pro | 订单簿永续 | Sui | 萎缩 | OI 67万美元 | 未查到 |
| SynFutures V3 | oAMM永续 | Base/Blast | 活跃，成交可疑 | OI 111万/30天23亿美元 | 未查到 |
| Backpack | CEX永续 | 中心化 | 活跃 | 未查到 | 强制KYC |
| Polymarket Perps | 永续 | Polygon结算 | 活跃 | OI 1.14亿美元 | 美国用户不可用 |
| Kalshi Perps | CFTC监管永续 | 中心化 | 活跃 | 见01号报告 | 仅美国会员 |
| GMX | 池子型永续 | Arbitrum/Avax/Solana等 | 活跃 | OI 2.2亿/24h 14.2亿美元 | 未查到 |
| Jupiter Perps | 池子型永续(无资金费) | Solana | 活跃 | OI 4400万/30天59亿美元 | 未查到 |
| Veranta(原Avantis) | 池子型永续 | Base | 活跃，改名未官方确认 | OI 8100万/30天158亿美元 | 未查到 |
| Ostium | 池子型RWA永续 | Arbitrum | 活跃但小 | OI 970万美元 | 未查到 |
| Velocity DEX(原Drift) | 永续 | Solana | 被盗后私测 | OI约20万美元 | 白名单 |
| MYX Finance | 永续 | BSC/Arbitrum/Linea | 基本停摆 | 30天费用0，TVL约10万 | — |
| Vertex | 订单簿永续 | Arbitrum | 已关停(2025-08) | — | 继任者Nado |
| RabbitX | 订单簿永续 | Starknet | 已关停(2025-10，弱来源) | OI 0 | — |
| Binance USDⓈ-M | CEX永续 | 中心化 | 活跃 | 未单独抓取 | 强制KYC |
| OKX | CEX永续 | 中心化 | 活跃 | 未抓取 | 强制KYC |
| Bybit | CEX永续 | 中心化 | 活跃 | 未抓取 | 强制KYC，限美英等 |
| Deribit | CEX永续+定期 | 中心化 | 活跃 | BTC永续OI 6.8亿美元 | KYC，限美国 |
| Pendle Boros | 资金费率互换(YU) | Arbitrum | 活跃，10-15上spread | OI 1.6亿美元(11-12) | 未查到 |
| Ethena sUSDe | 合成美元(期现carry) | Ethereum等 | 活跃但收缩 | TVL约54亿；30天收益4.74% | 铸赎需白名单 |
| Antarctic/QFEX/SoDEX/Arcus等 | 新永续场所 | 多种 | 活跃，未读文档 | OI 0.8亿到3.3亿美元 | 未核实 |

### 05-perps-longtail（36 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Hyperliquid 主站永续 | 加密永续 CLOB | Hyperliquid L1 | 活跃 | OI 84.6亿、24h成交42.7亿（2026-11-12 API） | 无KYC，前端屏蔽美国 |
| trade.xyz（HIP-3 xyz） | 股票/指数/商品/预IPO永续 | HyperCore | 活跃，占HIP-3约97% | OI 45.2亿、24h成交51.6亿（2026-11-12） | 无KYC，条款禁止美国人 |
| EntropyIO（HIP-3 io） | 预IPO估值永续+美股 | HyperCore | 活跃，OI 7天+67% | OI 2.37亿，ANTH占2.02亿（11-12） | 无KYC，地区未核实 |
| Paragon（HIP-3 para） | 美债收益率+股票永续 | HyperCore | 活跃但小 | OI 1590万、24h成交810万（11-12） | 无KYC，地区未核实 |
| Markets by Kinetiq（km/mkts） | HIP-3 指数/股票/BVIV | HyperCore | 2026-10底关停，仅BVIV在挂 | BVIV OI 19万（11-12） | — |
| Felix Exchange（flx） | HIP-3 股票/商品 | HyperCore | 2026-06-20 全部下架 | 累计约30亿成交 | — |
| Ventuals（vntl） | HIP-3 预IPO估值永续 | HyperCore | 2026-06 关停 | 累计6.5亿+成交 | — |
| HyENA / dreamcash / ABCDEx | HIP-3 部署方 | HyperCore | 市场全部下架 | 0 | — |
| HLP | 协议当庄金库 | HyperCore | 活跃，月流出约3160万 | TVL 1.50亿，API apr 24.6%（11-12） | 无KYC，存款锁4天 |
| Polymarket Perps | 股票/加密/预IPO永续 | 链下撮合+Polygon结算 | 活跃，2026-09上线 | 90个市场，OI 1.14亿（11-12） | 禁美、加、制裁地区 |
| Aevo | 加密+RWA+预IPO永续 | Aevo L2 | 萎缩，无盘前市场 | OI 1009万、TVL 1482万（11-12） | 地区未核实 |
| Ostium | RWA永续（无订单簿） | Arbitrum | 活跃但大幅缩水 | OI 970万、TVL 230万（11-12） | 未查到 |
| Veranta（原 Avantis） | 预言机定价RWA永续 | Base | 活跃，OI 7天+31% | OI 8061万、TVL 1140万（11-12） | 未查到 |
| Gains Network gTrade | 预言机定价永续 | Arbitrum/Base/Polygon等 | 萎缩，费用月环比-75% | OI 298万、TVL 661万（11-12） | 无KYC（未核实） |
| Jupiter Perps / JLP | LP池永续 | Solana | 活跃 | JLP TVL 6.30亿、OI 4449万（11-12） | 无KYC，keeper由官方运行 |
| GMX v2 EVM | LP池永续，许可keeper | Arbitrum/Avalanche等 | 活跃 | TVL 1.95亿、OI 5360万（11-12） | 无KYC |
| GMX Solana | LP池永续 | Solana | 活跃，数据可疑 | OI 1.68亿、TVL 2287万（11-12） | 未核实 |
| Lighter / LLP | 订单簿永续+当庄池 | zkLighter / Robinhood Chain | 活跃 | OI 4.97亿+1.96亿，LLP 1.0亿 | LLP仅限LIT质押者 |
| Variational Omni | RFQ永续，OLP唯一对手 | Arbitrum | 活跃 | OI 8.12亿（11-12） | 未查到 |
| QFEX | 24/7股票/商品永续 | 链下 | 活跃 | OI 2.03亿（11-12） | KYC说法冲突，多为强制 |
| CEX预IPO永续（币安/OKX/CB/Kraken） | 预IPO与股票永续 | 中心化 | 活跃 | SpaceX期间币安占成交54.7% | 需KYC，CB国际站禁美 |
| Hyperliquid Hyperps | 未发币盘前永续 | HyperCore | 机制在，当前在挂未核实 | 未查到 | 无KYC |
| Whales Market | 积分/盘前OTC | Solana/Base/Arbitrum等 | 很小 | TVL 60万（11-12） | 无KYC |
| Drift → Velocity | Solana永续 | Solana | 2026-04被盗后重启，近空 | OI 20万（11-12） | — |
| Synthetix V3/V4、Kwenta | 永续 | Ethereum/Base/Arbitrum | V3归零，V4很小 | V4 TVL 87万、OI 34万 | 无KYC |
| Perennial | 永续 | Arbitrum | 死亡（2026-06-30） | 0 | — |
| Polynomial Trade | 永续 | Optimism/Polynomial | 死亡（2026-02-13） | 0 | — |
| IntentX | 意图型永续 | Base/Arbitrum等 | 死亡（2026-01-08） | 0 | — |
| Vela Exchange | 预言机永续 | Arbitrum/Base | 死亡（2025-01-01） | 0 | — |
| Level / HMX / MUX | 预言机LP池永续 | BSC/Arbitrum等 | 休眠或归零 | MUX TVL 870万、OI 16万 | — |
| Opyn Squeeth | ETH²幂永续 | Ethereum | 2024-11-04 关闭 | 残留TVL 51万待领 | — |
| nftperp | NFT地板价永续 | Arbitrum | TVL为0，疑似停止 | 0 | — |
| Volmex / mkts:BVIV | 波动率指数永续 | Arbitrum / HyperCore | Volmex近停，BVIV残存 | BVIV OI 19万 | — |
| Bounce.Tech | HL杠杆代币 | HyperEVM | 很小 | TVL 35万、OI 42万 | 未查到 |
| Chainlink Data Streams | 低延迟拉取式预言机 | 多链 | 活跃 | 约300–400ms（厂商口径） | 付费、需认证 |
| Pyth Lazer / Pyth Pro | 低延迟价格流 | 多链 | 活跃 | 1/50/200ms档；30天费用104万 | 付费、需认证 |

### 06-options-vol（36 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Deribit | CEX 期权、期货、DVOL 期货 | 中心化 | 活跃；2025-08 起归 Coinbase | 2026 上半年期权成交份额 49.3% | 需 KYC；限美加日、英零售等，不含中国大陆 |
| Bybit 期权 | CEX USDT 期权 | 中心化 | 活跃 | 2026 上半年份额 22.4%，ETH 期权第一 | 需 KYC；限制名单未核实 |
| OKX 期权 | CEX 期权 | 中心化 | 活跃 | 2026 上半年份额 13.3% | 需 KYC；费率来源冲突 |
| Binance 期权 | CEX 欧式期权，含黄金白银 | 中心化 | 活跃 | 2026 上半年份额 13.4% | 需 KYC；限制名单未核实 |
| Bullish 期权 | CEX BTC 期权（USDC 结算） | 中心化 | 2025-10 上线 | 2026-04 OI 超 60 亿美元，全球第二 | 疑似以机构为主，未核实 |
| IBIT 期权 | 美股 ETF 美式期权 | 中心化 | 活跃；2026 年限额提到 100 万张 | 2026-04-25 OI 276 亿美元（二手） | 美国券商开户，需期权权限 |
| CME BVX 波动率期货 | 受监管 BTC 波动率期货 | 中心化 | 2026-06 上线 | 成交量未查到 | 需 FCM 期货账户 |
| Derive（原 Lyra） | 链上 CLOB 与 RFQ 期权 | 以太坊 L1（V3 ZK 应用） | 活跃，链上龙头 | 30 天名义成交 32.6 亿美元 | 无 KYC；禁美国人、澳税务居民、安大略 |
| Paradex Options | 永续期权与日期期权 | Paradex 自有链 | 活跃；2026-09 接入 RFQ | 30 天名义 2.68 亿美元，OI 2.02 亿 | 散户 0 费；地区限制未核实 |
| Pacifica Options | 期权 | 链下撮合（Solana 系） | 活跃，2026-11 刚被收录 | 30 天名义成交 5.6 亿美元 | 产品细节未核实 |
| Rysk V12 | 备兑期权 RFQ 与拍卖 | HyperEVM、以太坊 | 活跃，TVL 下滑 | 30 天名义 1.15 亿，TVL 4,053 万 | 做市商入驻方式未查到 |
| Aevo | 期权与永续订单簿 | Aevo L2 | 活跃，份额小 | 30 天名义 7,837 万，TVL 1,482 万 | 地区限制未核实 |
| Hypercall | 期权（含非加密标的） | 在 Hyperliquid 上结算 | Mainnet Alpha | 30 天名义成交 7,773 万美元 | API 加做市商专章；地区未查 |
| CallPut | 链上期权 | Base | 活跃 | 30 天名义成交 6,220 万美元 | 细节未查到 |
| Hypersurface | 备兑期权，周结算 | HyperEVM、Base | 萎缩 | TVL 56 万（9 月高点 685 万） | 无 KYC；细节未核实 |
| Thetanuts V4 / Odette | RFQ 与 0DTE 期权 | Base、以太坊、Robinhood Chain | 活跃，小；旧金库 2026-06 被利用 | 30 天名义 58 万加 188 万美元 | 合约可调用 |
| Panoptic V2 | 基于 Uniswap LP 的永续期权 | 以太坊、Robinhood Chain | 活跃 | TVL 130 万，30 天名义 1,168 万 | 全链上，无 KYC |
| Hegic | 期权池 | Arbitrum | 活跃但衰退 | TVL 864 万，30 天名义 121 万 | 无 KYC |
| Deri V4 | 永续期权 | Deri Chain | 活跃，小 | TVL 669 万，30 天名义 639 万 | 无 KYC |
| Premia V3 / Kyan | 期权 AMM 转订单簿 | Arbitrum | V3 于 2026-11-01 被利用 | TVL 6.3 万 / 26 万美元 | Kyan 成交近 0 |
| Stryke CLAMM（原 Dopex） | 集中流动性期权 AMM | Arbitrum 等多链 | 已重启但 30 天成交为 0 | TVL 17.2 万美元 | 无 KYC |
| Typus DOV | 荷兰拍卖期权金库 | Sui | 近乎停摆 | TVL 89.5 万，30 天期权费 0 | 无 KYC |
| SOFA.org | 链上结构化产品 | 以太坊、Arbitrum、BSC 等 | 活跃，大幅缩水 | TVL 124 万美元 | 机制未核实 |
| Polymarket 加密价格合约 | 二元、区间、触及合约 | Polygon | 活跃 | 论文样本 4,860 个合约 | 多国 close-only；名单无 CN |
| Kalshi 加密合约 | 受监管事件合约 | 中心化 | 活跃 | 见 01 报告 | 需 KYC；55 国受限，含 CN |
| Hyperliquid HIP-4 | 全额抵押二元合约 | Hyperliquid L1 | 2026-05 上线，测试期零费 | 2026-06 日成交峰值 8,000 万 | 条款限制美国等，未细查 |
| OKX Event Contracts | CEX 二元涨跌合约 | 中心化 | 2026-04-20 上线 | 未查到 | 仅亚洲、CIS、拉美 |
| Bybit Odds | CEX 固定收益价格合约 | 中心化 | 2026-09 上线，做市商定价 | 未查到 | 地区与 API 未查到 |
| Overtime Speed Markets | AMM 固定赔率极速二元 | Optimism、Arbitrum、Base | 活跃 | Overtime 整体 TVL 110 万美元 | 无 KYC |
| Volmex BVIV 永续 | 波动率指数永续 | Bitfinex、gTrade、Orderly、HL | HL 市场状态冲突 | HL 盘 OI 约 3.8 万美元 | 各平台规则 |
| CVI | 链上波动率指数 | 以太坊等 | 休眠 | TVL 11.6 万美元 | 无 KYC |
| Ribbon 旧 DOV | DOV | 以太坊 | 已死：2025-12 被利用 | 残留 TVL 355 万美元 | 永久停用 |
| Opyn Squeeth | Power perp | 以太坊 | 已死：2024-11-04 关停 | 残留 TVL 50.6 万美元 | 只能赎回 |
| Friktion、Cega、PsyOptions | DOV、奇异期权、订单簿 | Solana 等 | 已死：2023 至 2024 年关停 | — | — |
| Polynomial | 衍生品（含期权） | 自有链 | 已死：2026-02 至 03 关停 | — | — |
| Moby、Buffer、Arrow | 期权 AMM 与二元期权 | Arbitrum、Avalanche | 实质死亡，死因未查到 | TVL 约 0 | — |

### 07-rates-points（36 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Pendle V2 | 收益代币化 PT/YT + AMM + 限价单 | 14 条链，Ethereum 为主 | 活跃，TVL 大幅缩水 | TVL 10.1 亿；AMM 流动性 1.12 亿（11-12） | API 免费 200CU/分；地区清单未查到 |
| Pendle Boros | 资金费率互换（YU）订单簿 | Arbitrum | 活跃，36 个未到期市场 | OI 1.62 亿，24h 成交 3940 万（11-12） | Open API+SDK；地区限制未查到 |
| Spectra V2 | 收益代币化，Curve 池 | Flare、Sonic、Base、Ethereum 等 | 活跃，小 | TVL 1246 万（11-12） | 合约；KYC 未查到 |
| Exponent | 收益代币化 + 链上利率订单簿 | Solana | 活跃 | 三产品合计约 7570 万（11-12） | Solana 程序；API 未查到 |
| RateX | 杠杆 YT 保证金交易 | Solana、BNB | 萎缩 | TVL 194 万（11-12） | 未查到 |
| Strata Markets | sUSDe 分级 srUSDe/jrUSDe | Ethereum | 活跃 | TVL 1521 万（11-12） | 合约 |
| Napier | 收益代币化 | Ethereum、Base 等 | 近乎停滞 | TVL 7.5 万（11-12） | 合约 |
| Timeswap V2 | 无预言机固定期限借贷 | HyperEVM、Base 等 | 极小 | TVL 26 万（11-12） | 合约 |
| Rho X | 利率与资金费互换、资金费期货 | Ethereum 存取 | 活跃，偏机构 | 约 109 万（11-12） | 未查到 |
| PARE | 利率衍生品 | Robinhood Chain、Ethereum | 新，极小 | TVL 8 万（11-12） | 未查到 |
| IPOR Derivatives | 利率互换 AMM | Arbitrum、Ethereum、Base | 停滞，转 Fusion 金库 | TVL 47 万（11-12） | 合约 |
| Treehouse tETH/TESR | ETH 利率基准 + 协议化循环 | Ethereum 等 | 活跃 | TVL 5546 万（11-12） | 合约；TESR 远期走机构 |
| Morpho Midnight | 固定利率固定期限借贷 | Base、Ethereum | 2026-07 上线，活跃 | TVL 1.67 亿（11-12） | 合约 + SDK |
| Term Finance / TermMax | 拍卖式固定期限回购 / 固定利率 | 多条 EVM 链 | 活跃，小 | 合计约 600 万（11-12） | 合约；TermPrime 需 KYB |
| Ethena USDe/sUSDe | 合成美元，sUSDe 冷却赎回 | Ethereum 为主 | 活跃但收缩 | TVL 48.95 亿（11-12） | 铸赎限 KYC 白名单；质押限许可地区 |
| Falcon USDf/sUSDf | 合成美元 | Ethereum | 活跃 | TVL 16.6 亿（11-12） | 铸赎需 KYC（未核实） |
| Resolv USR | Delta 中性稳定币 | Ethereum | 2026-03 被铸币攻击，实质死亡 | TVL 615 万；USR 0.035 美元 | — |
| Lido stETH | LST，提款队列 | Ethereum | 活跃，无折价 | TVL 199.6 亿；stETH/WETH 1.0002 | 无 KYC |
| ether.fi eETH/weETH | LST | Ethereum、L2 | 活跃，无折价 | TVL 38.96 亿；eETH/WETH 1.0005 | 无 KYC |
| Kelp rsETH | LRT | Ethereum + L2 | 2026-04 被盗 11.65 万枚后恢复 | TVL 7.55 亿（11-12） | 无 KYC |
| Renzo ezETH | LRT | Ethereum、L2 | 活跃，体量大降 | TVL 9186 万（11-12） | 无 KYC |
| Origin ARM | 协议化折价买入再赎回金库 | Ethereum | 活跃，直接竞争者 | stETH/eETH ARM 累计超 30 亿 | 合约 |
| Morpho Blue | 隔离借贷（循环/清算） | 多链 | 活跃 | TVL 108.2 亿（11-12） | 无 KYC |
| Euler V2 | 模块化借贷 | 多链 | 活跃 | TVL 2.50 亿（11-12） | 无 KYC |
| Aave V3 PT 抵押 | PT 线性折价预言机 E-Mode | 多链 | 活跃 | 单个 PT 曾有 4680 万抵押 | 无 KYC |
| Liquity V2 BOLD | CDP，无许可赎回 | Ethereum | 活跃 | TVL 8121 万；BOLD 0.9955 | 无 KYC |
| Felix feUSD | Liquity V2 分叉 | HyperEVM | 活跃 | CDP TVL 1896 万（11-12） | 无 KYC |
| crvUSD PegKeeper | CDP + 锚定 keeper | Ethereum | 活跃 | 9757 万；crvUSD 0.9977 | update() 无许可 |
| Whales Market | 盘前与积分 OTC | Ethereum、Solana、Base 等 | 活跃但极小 | TVL 60 万（11-12） | 无 KYC；12 国受限 |
| Polymarket FDV 盘 | 上线次日 FDV 阶梯二元盘 | Polygon | 活跃，单盘很薄 | 多数单盘日成交数百至数千美元 | 美国封锁 |
| Rumpel Labs | 积分代币化 | Ethereum、HyperEVM | 团队 2026-03 并入 0x | TVL 4 万 | — |
| Pichi Finance | 积分市场 | 未查到 | 无 2026 资料 | DefiLlama 未收录 | — |
| Element/DELV Hyperdrive | 固定利率 AMM | Ethereum 等 | DELV 2025-06 关闭 | TVL 6 万 | — |
| Notional V3 | 固定利率借贷 | Arbitrum、Ethereum | 实质停止 | TVL 617 美元 | — |
| Voltz | 利率互换 AMM | Ethereum、Arbitrum | 已关闭，团队转 Reya | 残留 22 万 | 只能合约提款 |
| Sense / Tempus | 收益代币化 / 固定利率 | Ethereum | 已关闭 | TVL 约 0 | — |

### 08-lottery-exotic-keepers（43 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Megapot | 链上大乐透，LP当庄 | Base | 官方前端12-01关闭，协议仍在 | 边际12.5美分/1美元票款(2026-06起) | 领奖超500美元要KYC，backer无KYC |
| PoolTogether v5 | 无损奖金储蓄，bot维护 | ETH/OP/Base/Arbitrum | 运行中，核心合约不可升级 | TVL 721万美元(2026-11-03) | 无KYC，bot开源 |
| PancakeSwap Lottery v2 | 6位数字彩票，滚存 | BNB Chain | 运行中 | 30天销毁额1.82万美元(2026-11-12) | 无KYC，合约可直接调用 |
| LottoPGF | 公益彩票 | 5条链 | 2026年状态未查到 | 1.6万玩家(2024-10) | 无KYC |
| ORE v4 | 挖矿型网格彩票 | Solana | 运行中，活跃 | 10月投入约4500万美元(2026) | 无KYC，程序开源 |
| Shuffle SHFL Lottery | 中心化周彩票 | 中心化平台 | 运行中 | 奖池约201万美元(2026-06-26) | 平台账户，限制未核实 |
| YOLO Games | 链上赌场与抽奖 | Blast | 实质死亡(Blast关停) | 代币FDV约36万美元 | 10-26后只能走L1桥 |
| BetSwirl | 链上赌场bank池 | 多链EVM | 池TVL为0(2026-11-11) | 累计fees 166万美元 | 无KYC |
| WINR/JustBet | 赌场LP当庄 | WINR链 | 已弃用，TVL为0(2026-07) | 0 | — |
| Rollbit | 中心化赌场加合约 | 中心化，RLB在ETH | 运行中，无外部庄家池 | RLB约6美分(2026-08) | 账户制，禁区未查到 |
| Nexus Mutual | 链上互助保险 | Ethereum | 运行中 | 资本池4.61万ETH(2026-05) | 会员必须KYC |
| OpenCover | 保险分销层 | 多链含Solana | 运行中 | 未查到 | KYC未核实 |
| Cork Protocol | 脱锚互换，转风险基础设施 | Ethereum | 2025-05被攻击，转机构业务 | 未查到 | 散户入口未查到 |
| Y2K Finance | 脱锚保险金库 | Arbitrum | 实质死亡 | TVL约2500美元(2026-11-12) | — |
| Luxor/Bitnomial哈希率期货 | 哈希价格期货 | 链下CFTC交易所 | 运行中(2024起) | OI未查到 | 要经FCM开户 |
| Alkimiya | 区块空间gas衍生品 | Ethereum/Base | 实验阶段 | TVL约8740美元 | 未查到 |
| ETHGas | 区块空间期货与预确认 | Ethereum | 2025-12上线 | 承诺量8亿美元，ether.fi 30亿 | 偏机构，未核实 |
| Injective SICI永续 | GPU租赁指数永续 | Injective | 2026-10上线 | OI未查到 | 地区限制未查到 |
| CME/ICE/Nodal算力期货 | GPU算力期货 | 链下 | 计划中或刚上线 | 未查到 | 要经FCM，机构 |
| Pluto Perps/Pluto Mobile | 小型永续 | Hyperliquid/Solana | 量极小，Mobile将关停 | 30天成交30万美元 | 未查到 |
| Chiliz Fan Tokens | 粉丝代币 | Chiliz/Solana/Base | 2026-04起OFT多链 | 170多家交易所(官方口径) | DEX无KYC |
| Sport.fun | 球员份额AMM | Base | 运行中 | 30天成交309万美元(11-11) | 未查到 |
| Sorare | 体育卡牌NFT | Solana | 运行中 | 2026年成交量未查到 | 账户制 |
| Liquity v2 (BOLD) | CDP赎回与清算 | Ethereum | 运行中 | BOLD约3000万(2026-09) | 无许可 |
| Liquity v2分叉(Felix等) | CDP赎回与清算 | HyperEVM/Arbitrum等 | 运行中 | 分叉合计TVL约3690万美元 | 无许可 |
| Sky Clipper | 荷兰拍卖清算 | Ethereum | 运行中 | tip/chip现值未查到 | 无许可 |
| Ajna v2 | 无预言机借贷 | Ethereum等 | 2026-08被攻击 | TVL 4.3万美元(2026-11-07) | — |
| Morpho | 借贷清算 | 多链 | 运行中 | LIF最高1.15 | 无许可，官方开源bot |
| Aave v3加SVR | 借贷清算 | 多链 | 运行中 | 累计清算46.5亿美元(2026-02) | SVR部分要竞拍 |
| Euler v2 | 借贷清算 | 多链 | 运行中 | 未查到 | 无许可，官方开源bot |
| Compound III | absorb加折价卖抵押品 | 多链 | 运行中 | TVL 27亿美元(2026-04) | 无许可 |
| crvUSD LLAMMA | 软清算AMM套利 | Ethereum等 | 运行中 | TVL 1.37亿美元(2026-10) | 无许可 |
| Uniswap Firepit | 烧UNI换协议费 | Ethereum与L2 | 运行中 | 10-07单日烧3.8万UNI | 无许可 |
| Euler Fee Flow | 协议费拍卖 | 多链 | 2026-04起暂停 | — | — |
| Reserve Index DTF | 再平衡荷兰拍卖 | Ethereum/Base | 运行中 | 18个DTF共4670万美元 | 默认无许可出价 |
| CoW Protocol solver | 批量拍卖solver | 多链 | 运行中 | 未查到 | 要公司加护照KYC加保证金 |
| UniswapX filler | 意图filler | 多链 | 运行中，Arbitrum改RFQ | 未查到 | filler无许可 |
| 1inch Fusion resolver | 意图resolver | 多链 | 运行中 | 未查到 | 要KYC或KYB加Access NFT |
| Across relayer | 跨链垫资 | 多链 | 运行中，ACX将作废 | 前5名约占70%(二手) | relayer无许可 |
| deBridge DLN taker | 跨链垫资 | 24条链以上 | 运行中 | taker利润约4bps | 官方称无许可 |
| Chainlink Automation | 托管keeper | 多链 | 运行中，转向CRE | — | 节点要许可 |
| Gelato Web3 Functions | 托管自动化 | 多链 | 2026-03-31关停 | — | — |
| Beefy harvest | 收获调用奖励 | 多链 | 运行中 | 收益的0.05%–0.5% | 无许可 |

### 09-evidence-infra（32 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Saguillo 等 Probabilistic Forest | 论文 AFT2025 | Polygon | 已发表 | 1年套利利润3959万美元(2024-04~2025-04) | 公开 |
| Cheng 等 Polymarket NBA 套利 | 论文 arXiv2605.00864 | Polygon | 2026-04预印本 | 组合套利中位101bps,平均可成交14.8份 | 公开 |
| Becker Kalshi 微结构研究 | 研究+36GiB数据集 | Kalshi | 2026发布 | 7210万笔:maker+1.12%,taker-1.12% | GitHub免费 |
| Akey 等 SSRN 6443103 | 工作论文 | Polygon | 未同行评审 | 240万用户,68.8%亏,前1%拿76.5%利润 | SSRN |
| Galaxy Research 散户报告 | 行业研究 | Polygon | 2026-10-01 | 散户亏3.39亿,自动化账户赚2.47亿 | 公开 |
| He 等 Fundamentals of Perps | 论文 v7 | Binance | 2026-09修订 | 2022后期现偏离缩小近80% | arXiv |
| BIS WP1087 Crypto carry | 论文 | CEX期货 | Management Science接收 | carry平均年化10%以上,最高60% | 公开 |
| Wu 等 CEX-DEX MEV 论文 | 论文 AFT2025 | 以太坊 | 已发表 | 19个searcher提取2.34亿,前3约3/4 | arXiv |
| Telonex | 预测市场数据商 | Polygon | 活跃 | 赞助奖励后maker数几分钟翻倍 | 有免费档 |
| Hummingbot | 开源做市套利框架 | CEX+DEX | 活跃 v2.17.0 | 21.2k star,含HL-Binance资金费脚本 | Apache-2.0 |
| NautilusTrader | Rust交易引擎 | 多场所 | 活跃 v1.231.0 | 31.5k star;Polymarket稳定,Kalshi beta | LGPL-3.0 |
| ccxt | 统一交易API | 100+CEX+预测市场 | 活跃 v4.5.92 | 44.9k star,已含Polymarket/Kalshi | MIT |
| pmxt | 预测市场统一API | Polymarket/Kalshi等 | 活跃 | 2.2k star(2026-01创建) | 开源 |
| Polymarket v1 SDK 三件套 | 官方SDK | Polygon | 2026-05已归档 | CLOB v1于2026-04-28失效 | 改用v2 SDK |
| Polymarket v2 SDK/py-sdk | 官方SDK | Polygon | 活跃 | py-sdk最近提交2026-11-11 | MIT,受geoblock约束 |
| hyperliquid-python-sdk | 官方SDK | HyperCore | 活跃 0.24.0 | 1.9k star | MIT |
| Pendle arbitrage-with-crossex | 官方开源工具 | Arbitrum+Gate | 2026-07新建 | 90 star,Boros加CrossEx锁价差 | 自担风险 |
| Gate CrossEx | 跨所统一账户 | 中心化 | API 2026-01-20首发 | 覆盖Binance/OKX/HL/Lighter等9所 | KYC未核实 |
| DefiLlama | 链上数据面板 | 多链 | 活跃 | 免费API可拉收益率与TVL | 免费 |
| Dune | 链上SQL面板 | 多链 | 活跃 | 价格表未渲染 | 看板免费 |
| Coinglass | 衍生品数据API | CEX | 活跃 | Hobbyist 273美元/年起 | 付费 |
| Tardis.dev | tick级历史数据 | 50+CEX含HL | 活跃 | 永续350~3000美元/月 | 不含Polymarket/Kalshi |
| Laevitas / Velo | 期权与期货数据 | CEX | 活跃 | API需付费,价格二手 | 付费 |
| Amberdata | 机构数据 | CEX+链上 | 2026-06-02被Kaiko收购 | 合并后约250家机构客户 | 需约demo |
| Glassnode Latency Monitor | 延迟监测 | 多场所 | 活跃 | Polymarket伦敦,Kalshi俄亥俄 | 免费 |
| SIG / Jump / DRW | 预测市场做市机构 | Kalshi/Polymarket | 2026年大举进场 | Jump以做市换两所股权 | 机构 |
| Wintermute | 加密做市商 | 多场所+HL | 2026-05-29进预测市场 | HL上报价96~111个币 | 机构 |
| Kalshi 关联做市/DLP | 交易所关联做市 | Kalshi | 提议季度5%上限 | CFTC审查中 | 美国 |
| HLP 金库 | 协议做市清算金库 | HyperCore | 活跃,资金流出 | TVL1.50亿,apr字段24.6%(11-12) | 无KYC,锁4天 |
| Ethena | 最大资金费套利池 | 以太坊+CEX | 规模缩小 | TVL从145亿降到49亿美元 | 合约 |
| Chainlink SVR(Aave) | 清算价值拍卖 | 以太坊 | 2025-10起覆盖几乎全部 | 10.5亿美元清算抵押品 | 拍卖 |
| Drift keeper-bots-v2 | keeper bot | Solana | 已归档(2026-04被盗) | Drift被盗约2.85亿 | 不可用 |

### 10-gap-physical-tcg-gacha-ev（30 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Collector Crypt | gacha+marketplace+vault | Solana/Base/Robinhood Chain | 运行中，板块最大 | 30日毛包销2.02亿，净1473万(11-12) | 公开API无需key；未见国家禁区 |
| Jupiter Gacha | CC与Phygitals聚合店面 | Solana | 2026-07-13上线，运行中 | 7月贡献CC流水2620万美元 | 走前端；Phygitals包有地域屏蔽 |
| Courtyard | gacha+marketplace | Polygon | 运行中 | 30日成交7484万美元(含市场) | ToS禁bot；赎回需Persona KYC |
| Gacha TCG | gacha+marketplace | Abstract | 运行中 | 30日毛包销199万，净抽水22.9% | 无公开API；国际发货含香港 |
| Phygitals | gacha+marketplace+爪机 | Solana | 运行中 | 30日包销2321万，净费用-4.2万 | 按需KYC；制裁区+IP屏蔽 |
| Beezie | 爪机+marketplace | Base/Solana/Flow | 运行中 | 30日成交606万美元 | 无公开API；SWAP窗口15分钟 |
| Top.Market | gacha+Earn质押+Finite池 | Base | 2026-09上线，运行中 | 30日785万；Earn TVL 690万 | 合约已验证；不服务中国大陆 |
| Monster (mnstr) | gacha | MegaETH | 2026-10-31起成交为0 | 累计成交5408万美元 | 未查到 |
| Gemint | gacha+对战 | BSC(DefiLlama标注) | 11月日成交跌约95% | 30日成交508万美元 | 未查到 |
| DYLI | 包+售货机回购+3PL | Abstract/Base | 运行中 | 30日成交32.5万美元 | 有带key的Read API |
| CARDZ.GAME | gacha(积分回购) | Sui | 运行中 | 30日71.5万，净抽水24.6% | 未查到 |
| PumpBox | 盲盒 | Base/Robinhood Chain | 运行中，量小 | 30日成交4.1万美元 | 未查到 |
| Raflux | gacha | Solana/Base | 运行中，小 | 30日27万，净抽水9.3% | 未查到 |
| Shiny | gacha+对战 | Base/Abstract/Solana | 运行中，小 | 30日16.9万，净费用为负 | 未查到 |
| Ready Cards | gacha | Solana | 小、间歇 | 30日6.2万，净抽水约55% | 未查到 |
| Pull.fun | gacha+Repool寄售 | 链下 | 2026-10起萎缩 | 30日成交6万美元 | 未查到 |
| YourGrails | gacha+对战 | Avalanche | 很小 | 30日成交1.1万美元 | 未查到 |
| Rankz | 箱子gacha+Pot奖池 | Robinhood Chain | 2026-10-18后无成交 | 累计成交22.2万美元 | 未查到 |
| NextRare | 移动端gacha | MegaETH | 2026-09-27后无成交 | 累计成交16.4万美元 | — |
| Emporium | gacha | Solana | 死亡(2025-12起无活动) | 累计费用21.5万美元 | — |
| Collex | 代币化+质押 | Aptos | 2026-03后无活动 | TVL 1.95万美元 | — |
| Chapool | NFT质押+潮玩 | opBNB | 死亡(2026-05起) | 累计成交2653万美元 | — |
| Grail.xyz | 体育收藏品市场 | — | 未查到 | 无数据 | — |
| StonkBrokers Card Wall | 卡牌gacha | — | 未查到 | 无数据 | — |
| CC集成店面(Rarible/Solflare等) | CC机器分销店面 | Solana/EVM | 多数运行中 | 6月21家合计118万美元 | CC API；可加≤10%店面费 |
| TradeX(原PokePerps) | 宝可梦单卡永续 | Solana | 后端525宕机，显示0市场 | 成交和持仓未查到 | 有REST和程序ID |
| PokeLiquid | 卡价永续 | Solana | 仅devnet | TVL 2.64美元 | — |
| Grade10指数 | PSA10卡指数 | 链下 | 2026-08发布，无衍生品 | PTCG100/500、OPCG100 | — |
| Jupiter Offerbook | 卡牌抵押P2P借贷 | Solana | Beta | 未查到 | 前端；违约时贷方拿卡 |
| GameStop Power Packs | 链下包+回购(参照) | 链下 | 参照 | 未查到 | Card Ladder价90%再扣6% |

### 11-gap-pm-tradfi-macro-rates（17 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Kalshi KXINX/INXU/INXDUD | S&P日内区间/整点阈值/涨跌二元 | 中心化 | 活跃 | INXU每小时中位19.1万张(11-11) | KYC；55国受限含中国大陆 |
| Kalshi KXINXY/NASDAQ100Y | 年末指数区间二元 | 中心化 | 活跃 | INXY OI 599万张(2026-11-12) | KYC；55国受限含中国大陆 |
| Kalshi FEDDECISION/FED/降息次数 | FOMC与利率事件合约 | 中心化 | 活跃 | 12月会议OI 536万张(11-12) | KYC；55国受限含中国大陆 |
| Kalshi CPI/非农/失业率/GDP | 宏观数据阈值合约 | 中心化 | 活跃，CPI有LIP奖励 | CPI单月事件约150万张 | LIP仅限美国用户 |
| Kalshi WTI/美债/外汇 | 商品利率外汇区间合约 | 中心化 | WTI活跃，外汇极薄 | WTI日均约30万张(2026-11) | KYC；55国受限 |
| Kalshi APY与永续7%计划 | 现金与持仓利息 | 中心化 | 3.50%，仅美国 | 7%计划总付上限700万美元 | 仅美国及属地 |
| Polymarket 金融类(股票/SPX/商品) | 官方收盘或Pyth结算二元 | Polygon | 活跃，量小 | stocks标签24h 17.5万美元(11-12) | 无KYC；部分国家仅能平仓 |
| Polymarket 联储/利率 | FOMC多结果市场 | Polygon | 活跃，有LP奖励 | 12月FOMC OI 407万美元(11-12) | 无KYC；部分国家仅能平仓 |
| Polymarket Holding Rewards | 持仓利息3.25% | Polygon | 活跃，由4%下调 | 19个政治/加密长期事件 | 同Polymarket国际站 |
| Cboe Predicts XSPBW | 0DTE/1DTE证券类二元期权 | 中心化(OCC清算) | 2026-06-23上线 | 二元单独成交量未披露 | 经IBKR；非美可否未核实 |
| IBKR ForecastEx | DCM事件合约+3.38%息票 | 中心化 | 活跃 | 2026-10成交1440万美元 | IB美/加/港/爱/新合格客户 |
| CME事件合约/FanDuel Predicts | 股指商品经济事件合约 | 中心化 | 活跃 | Q2日均超400万张(二手) | 仅美国 |
| Robinhood/Rothera | 券商入口+自营DCM | 中心化 | 活跃 | Q2事件合约136亿张(二手) | 仅美国，无公开API |
| trade.xyz HIP-3 指数商品永续 | 永续(对冲腿) | Hyperliquid | 活跃 | SP500 OI 4.55亿美元(11-12) | 无KYC；屏蔽美国 |
| trade.xyz Events / HIP-4 | 全额抵押结果合约 | Hyperliquid | 活跃，盘口极宽 | HIP-4共286个outcome | 无KYC；屏蔽美国 |
| Ondo Perps | 个股/QQQ/商品永续 | 链下撮合 | 活跃，无SPX永续 | OI约8200万美元(DefiLlama) | 不对美国开放 |
| CME FedWatch/ZQ/SOFR期权 | 利率期货基准 | 中心化 | 参照基准 | 未取得11月读数 | 需期货账户 |

### 12-gap-non-eth-newchain-venues（32 个）

| 名称 | 类型 | 链 | 状态 | 规模 | 准入 |
|---|---|---|---|---|---|
| Decibel | 永续+现货CLOB | Aptos | 活跃，2026-02主网 | OI 297万/TVL 2928万(11-12) | API需Node Key；禁美国、安大略 |
| Phoenix Perp | 永续CLOB+Spline曲线做市 | Solana | 活跃，109个市场含47只股票 | OI 1605万(API 11-12) | 公共REST/WS；地区名单未查到 |
| BULK | 永续CLOB，含股票 | BULK网络(Solana旁) | 活跃，2026-06主网 | OI 1346万，24h成交4316万 | 公共API；节点在欧洲 |
| Bullet | 永续+现货+借贷 | Bullet ZK rollup/Solana | 主网门控，零交易费 | OI 400万(DefiLlama) | REST/WS；门控准入 |
| N1 Exchange | 永续CLOB+RFQ，含TCGX卡牌指数 | N1(入金Solana) | 活跃，已收购01 | OI 81万 | 公共API/SDK；名单未查到 |
| GUM Perps | 全链账户内永续 | Jupnet | 活跃但小 | OI 108万 | Trading API |
| Aftermath Perps | 永续CLOB | Sui | 2026-04被攻击114万后仍运行 | OI 107万 | 未查到 |
| DipCoin Perps | 永续+策略金库 | Sui | 活跃，S1已结束 | OI 57万/TVL 185万 | Perp API |
| Storm Trade | 预言机定价+金库对手方 | TON | 活跃，321个市场 | OI约107万，TVL 389万 | 公共API+JS/Go SDK |
| Tradoor | NDMM永续，转向多链 | TON | 萎缩 | TVL 14万 | 未查到 |
| SunX | 永续订单簿，含股票外汇 | Tron | 活跃，负费活动已结束 | OI 779万，成交/OI约63倍 | 无KYC；禁中国大陆港台美新 |
| Perpl | 永续CLOB | Monad | 活跃，mPoints约11月中结束 | OI 64万，30天费用17.6万 | REST/WS+SDK |
| LeverUp | 1001倍、亏损零费永续 | Monad | 活跃 | TVL 199万 | 合约 |
| PopDEX | 永续CLOB+LP池+MegaPop彩票 | Morph | 2026-10-19公测 | OI 9093万，Bridge TVL 7741万 | API未查到 |
| TxFlow | 永续+预测市场，HL式API | TxFlow L1 | 活跃，242个市场 | OI 3945万，BTC占3084万 | 公共/info API |
| RISEx | 永续CLOB | RISE | 活跃，2026-08被攻击67万 | OI 3859万/TVL 2152万 | 未细查 |
| Gate Perp | 永续，469个交易对 | GateLayer | 活跃 | OI 689万 | 未查到 |
| SoDEX | 永续订单簿 | ValueChain | 近7天费用骤降，存疑 | OI 1.53亿 | 未查到 |
| StandX | 永续，DUSD保证金 | BNB/Solana | 2026-10-15宣布关停 | OI 65万 | DUSD空投领取至12-31 |
| Vest Markets | 永续，数百只美股+自营资助账户 | 链下，多EVM存款 | 活跃 | OI 8393万/TVL 17.9万 | 资助账户禁用API |
| Hibachi | 永续，maker零费 | Arbitrum/Base | 活跃 | OI 137万 | API |
| Lighter Robinhood Perps | 加密永续 | Robinhood Chain | 活跃，零费推广期已过 | OI 1.919亿/TVL 1.133亿 | 禁美英加瑞阿新等 |
| Arcus | 股票代币+永续+pTokens | Robinhood Chain | 活跃；11-10疑被攻击未核实 | OI 9936万/TVL 6189万 | 禁美加英，按批放开 |
| Meridian Perps | RWA永续+预测 | Robinhood Chain | 小 | OI 43万 | 未查到 |
| Katana Perps | 永续 | Katana | 活跃 | OI 49万/TVL 260万 | 未查到 |
| Sai | 永续 | Nibiru | 小 | OI 12万 | 未查到 |
| JetBit | 预言机池对手方，2000倍 | BSC | 新，2026-09 | OI 84万 | 合约 |
| Strike Finance | 永续+期权+远期 | Cardano | 活跃 | OI 123万/TVL 356万 | 合约 |
| AnyHedge | BCH全额注资对冲合约 | Bitcoin Cash | 活跃但小 | TVL 185万 | JS库 |
| LN Markets | BTC永续期货 | Lightning | 活跃 | 未查到 | API Key；Python客户端已归档 |
| Hermetica USDh | BTC基差合成美元 | Stacks | 活跃 | TVL 303万 | 合约 |
| Merkle Trade 等Aptos老所 | 永续 | Aptos | 已死，TVL为0 | 0 | — |

合计 376 个条目。
