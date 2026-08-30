# TradingAgents-CN Wiki

欢迎来到 TradingAgents-CN 的知识库！

**TradingAgents-CN** 是面向中文用户的 AI 多智能体股票分析学习平台（A股 / 港股 / 美股），基于 LangGraph 编排多个 LLM 智能体，模拟真实交易团队的研究决策过程。只做分析研究，不提供实盘交易指令。

## 📚 文档导航

| 页面 | 内容 |
|------|------|
| **[架构说明](/moypray88/TradingAgents-CN/wiki/架构说明)** | 核心理念、三层整体架构、四阶段工作流程、关键源码速查 |
| **[股票进入交易系统流程](/moypray88/TradingAgents-CN/wiki/股票进入交易系统流程)** | 单只/批量股票从提交 → 队列 → Agent 分析 → 决策 → 模拟盘的全链路流程图 |

## 🚀 快速上手

- 主仓库：[TradingAgents-CN](https://github.com/moypray88/TradingAgents-CN)
- 快速开始：[docs/QUICK_START.md](https://github.com/moypray88/TradingAgents-CN/blob/main/docs/QUICK_START.md)
- 项目文档：[docs/](https://github.com/moypray88/TradingAgents-CN/tree/main/docs)

## 🧭 一句话理解本项目

**串行的"取数分析师" → "多空对抗辩论" → "经理综合" → "交易员出方案" → "三方风险评估" → "风险裁判终审"**，配合角色级向量记忆形成经验回流，快慢双模型控制成本。详见[架构说明](/moypray88/TradingAgents-CN/wiki/架构说明)。
