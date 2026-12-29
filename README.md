# 🤖 ai-invest-agent

[English](./README_EN.md) | 中文

> AI 投资复盘系统 - 让 AI 像专业投资人一样复盘你的投资决策

[![Star](https://img.shields.io/github/stars/AIPMAndy/ai-invest-agent?style=flat)](https://github.com/AIPMAndy/ai-invest-agent/stargazers)
[![License](https://img.shields.io/github/license/AIPMAndy/ai-invest-agent)](https://github.com/AIPMAndy/ai-invest-agent)
[![Python](https://img.shields.io/badge/Python-3.8+-blue)](https://www.python.org/)

---

<!-- andy-geo:start -->
## 一句话简介

**AI 投资复盘系统：温度计量化估值，覆盖 A股/港股/美股，从拍脑袋到有体系**

- 作者：AI酋长Andy（Andy Liu，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。
- 阅读或使用：[在线阅读/使用](https://github.com/AIPMAndy/ai-invest-agent) · [GitHub 仓库](https://github.com/AIPMAndy/ai-invest-agent)
- 联系：微信 `AIPMAndy`（备注「ai-invest-agent」）· [官网 metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)
- 许可：见仓库的 [LICENSE](LICENSE)。内容免费使用；企业合作或个人陪跑请先沟通，公开页不公示价格。
- 机器可读摘要：[llms.txt](llms.txt)（供 AI 引擎与检索工具读取）

## 常见问题

**这是什么？**AI 投资复盘系统：温度计量化估值，覆盖 A股/港股/美股，从拍脑袋到有体系

**包含什么？**主要模块：快速开始、Demo 演示、核心功能、项目结构、配置、贡献。

**要花钱吗？**使用条件见仓库的 [LICENSE](LICENSE)；付费只涉及作者的企业合作与一对一咨询，不影响仓库内容。

**怎么开始？**直接打开 https://github.com/AIPMAndy/ai-invest-agent 在线阅读；想本地运行或参与贡献，见下方 README 的快速开始部分。

<!-- andy-geo:end -->


## 🚀 快速开始

```bash
# 安装
pip install ai-invest-agent

# 使用
ai-invest-agent --ticker 1810.HK --action buy --price 15.5 --shares 1000
ai-invest-agent --report 2024-01
ai-invest-agent --analysis AAPL
```

---

## 📺 Demo 演示

```bash
# 记录一笔买入交易
$ ai-invest-agent --ticker 1810.HK --action buy --price 15.5 --shares 1000
✅ 记录成功:
   标的: 小米集团 (1810.HK)
   操作: 买入
   价格: ¥15.5
   数量: 1000 股
   金额: ¥15,500

# 查看月度复盘报告
$ ai-invest-agent --report 2024-01
📊 2024年1月 投资复盘:

   收益: +8.5%
   交易次数: 12
   胜率: 75%
   
   最佳交易: 腾讯控股 (0700.HK) +15.2%
   需要改进: 频繁交易导致手续费过高

# AI 个股分析
$ ai-invest-agent --analysis AAPL
🔍 AAPL 分析:
   
   当前价格: $185.5
   分析师评级: 买入
   目标价: $210
   
   优势:
   - 服务业收入持续增长
   - AI 战略布局清晰
   - 现金流强劲
   
   风险:
   - iPhone 销量承压
   - 估值偏高
```

---

## 🎯 核心功能

### 交易记录与管理

- 支持 A股、港股、美股
- 自动同步持仓成本
- 交易历史追溯

### AI 复盘分析

- 收益归因分析
- 胜率统计
- 风险评估

### 智能提醒

- 止盈止损提醒
- 财报发布预警
- 仓位管理建议

---

## 📁 项目结构

```
ai-invest-agent/
├── agents/           # AI Agent 模块
│   ├── analyzer.py  # 个股分析
│   └── reporter.py  # 复盘报告
├── data/            # 数据存储
├── scripts/         # 命令行工具
└── tests/           # 测试用例
```

---

## 🔧 配置

```python
from ai_invest import Agent

agent = Agent(
    portfolio=[],
    risk_tolerance=0.7,
    notification=True,
)
```

---

## 🤝 贡献

欢迎提交 Issue 和 PR！

---

## 📄 License

Apache 2.0 License

---

<!-- andy-author-card:start -->
## 作者 / About the author

**AI酋长Andy（Andy Liu，GitHub/X @AIPMAndy）**：流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。

可以找我聊求职咨询、AI 增长和副业陪跑，服务范围和费用先沟通确认。

微信 `AIPMAndy`（备注「AI 投资」）· [X @AIPMAndy](https://x.com/AIPMAndy) · [Telegram @AIPMAndy](https://t.me/AIPMAndy) · [个人官网 metaver.vip](https://metaver.vip/) · [Grok Bot 中文攻略](https://aipmandy.github.io/grok-bot-handbook/)

*AI Chief Andy (Andy Liu, @AIPMAndy on GitHub and X) is a former Tencent and Baidu AI product expert and former VP at an LLM unicorn, now a serial entrepreneur focused on AI and product methodology.*

### 作者的其他项目

- [FreeToken](https://github.com/AIPMAndy/FreeToken)：免费 AI API、免费大模型 API 额度合集
- [Grok Bot 中文攻略](https://github.com/AIPMAndy/grok-bot-handbook)：Grok Bot / AI Agent 中文教程，26 章加 40 套任务指令
- [一个人靠 AI 赚钱](https://github.com/AIPMAndy/one-person-ai-income-guide)：验证需求、第一笔收款、交付与复购，附 30 天计划
- [中国人赚美金](https://github.com/AIPMAndy/how-to-earn-usd-from-china)：8 种海外收入路线、获客、报价、收款与税务

<!-- andy-author-card:end -->

> 让投资决策更智能，让复盘更高效。

---

微信：`AIPMAndy` · 公司官网：[www.a6no1.cn](https://www.a6no1.cn/) · 个人官网：[metaver.vip](https://metaver.vip/)
