# Read19

**更安静、更有重点的 KataGo 围棋复盘。**

[打开 Read19](https://read19.com/zh) · [体验分析样例](https://read19.com/zh/review/sample) · [阅读教程](https://read19.com/zh/guides) · [查看服务状态](https://read19.com/zh/status)

Read19 是一款跨平台围棋复盘产品。它不鼓励逐手追逐 AI 数字，而是围绕三个问题组织复盘：棋局在哪里转折、候选着解决了什么问题、有什么判断能带进下一盘。导入 SGF 后，可以直接查看胜率、目差、候选着和可落子的 KataGo 变化图，无需配置本地引擎。

## 可以做什么

- 在浏览器中复盘 SGF，也可使用桌面端和移动端。
- 在棋盘上直接探索 KataGo 候选着与变化图。
- 结合胜率和目差趋势，不依赖单一数字判断。
- 通过加密 WebSocket 端点把 KaTrain 连接到 Read19 云端引擎。
- 创建账户前即可打开公开分析样例。

## 从一个具体任务开始

1. [如何用 AI 复盘一盘围棋](https://read19.com/zh/guides/review-go-games)
2. [如何在线分析 SGF 与 KataGo 候选着](https://read19.com/zh/guides/online-sgf-katago)
3. [如何把 KaTrain 连接到 Read19 云端 KataGo](https://read19.com/zh/guides/katrain-cloud-engine)

## 反馈与支持

- 可稳定复现的产品问题：提交 [Bug 报告](https://github.com/malusama/read19/issues/new?template=bug_report.yml)。
- 关于复盘体验的建议：提交 [功能建议](https://github.com/malusama/read19/issues/new?template=feature_request.yml)。
- 账户、付款或私人棋谱相关问题：请使用 [Read19 支持页面](https://read19.com/zh/support)，不要发布为公开 Issue。
- 安全问题：请阅读 [SECURITY.md](SECURITY.md)，不要公开披露。

## 关于这个仓库

这里是 Read19 的公开产品主页，用于存放文档、发布入口和产品反馈。生产服务与应用源代码在其他私有仓库中维护，不会在这里发布。

Read19 是使用 [KataGo](https://github.com/lightvector/KataGo) 的独立产品，与 KataGo 项目不存在隶属或官方背书关系。
