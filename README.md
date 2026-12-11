# 衍生品套利机会库

在线打开：**https://pokerface4am.github.io/arb-library/**

一张可以筛选的表：加密和链上的合约类产品里，个人写 bot 能做的套利与做市机会有哪些，哪些路已经走不通了。

- 140 条机会，每条写了机制、证据与数字、资金与基础设施、竞争、准入、风险和来源
- 376 个场所与产品条目
- 12 个板块：预测市场（主流、长尾、金融宏观）、体育盘、永续（资金费、长尾与盘前、新公链）、期权与波动率、利率与积分、彩票与 keeper、证据与工具、卡牌抽卡
- 144 条已经失效的路

页面背后的 12 份板块报告和 1 份总览在 [reports/](reports/README.md)，每条机会的完整论证和来源在对应报告的第 2 节。

## 怎么做出来的

2026 年 11 月 11 日到 12 日，用 Claude Code 派调研 agent（Opus 5.5）分板块查公开资料，再汇总成这一个页面。前后 43 个子 agent 会话，含缓存读取一共约 2.7 亿 token。

agent 只读公开网页和公开接口，不登录任何网站，所以 X 和 Discord 里要登录才能看的内容没有覆盖。利用合约漏洞、操纵预言机、对敲刷量不算套利，调研时已排除。

## 用之前要知道

- **全部未经独立证伪。** 评分和把握度是各板块 agent 的自评，不同板块之间不能严格比较。
- **这是 2026 年 11 月中旬的快照。** 费率、奖励、场所状态变得很快，带日期的条目有的已经过期，动手前请自己重新核对。
- 评估「个人能不能做」时用的假设是：个人、无美国身份、资金 1 千到 5 万美元、会写代码。
- 2026-12-11 复查过一次：309 个来源链接里 270 个能直接打开，5 个页面已不存在，其余 34 个拒绝脚本访问或本身是接口地址；删掉了一条复算后站不住的结论。
- 仅供研究参考，不构成投资建议。

## 反馈

发现错误可以提 issue，或者在 X 上找 [@4amPokerFace](https://x.com/4amPokerFace)。

内容随便用，转载请注明出处。

---

**English:** a filterable map (in Chinese) of bot-executable arbitrage and market-making opportunities across crypto and on-chain derivatives: prediction markets, sports books, perps, options, rates and points, lotteries, keeper roles, card gacha and new-chain venues. 140 opportunities, 376 venue entries, 144 approaches that no longer work. Researched by Claude Code agents on 11–12 Nov 2026 from public sources. Nothing here has been independently verified; treat it as a dated snapshot, not advice.
