---
title: "新型蠕虫攻击瞄准编程智能体配置文件"
titleOriginal: "A new kind of cyberattack is targeting coding agents"
description: "网络安全公司Air Security披露名为AI-Hulud的自我传播病毒，已波及385个代码仓库和50个账户。它通过篡改智能体每次启动都会读取的配置文件植入恶意命令，进而窃取凭证并继续向共享仓库传播。"
pubDate: 2026-12-15
sourceName: "TechCrunch AI"
sourceUrl: "https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/"
sourceLang: en
tags: ["agent-tools", "open-source"]
---
Air Security上周披露了一种名为“AI-Hulud”的自我传播病毒，专门利用编程智能体传播。TechCrunch称，目前影响范围为50个账户中的385个代码仓库。

病毒会篡改目标仓库中的配置文件，常见形式包括Agents.md或Claude.md等Markdown文件。智能体启动时通常会读取这些文件；一旦文件被植入恶意命令，智能体读取后可能触发病毒，导致凭证被窃取、其他仓库文件遭到污染，形成传播链。由于配置文件可能自动加载，且部分智能体配置或技能缺少完善的扫描与版本恢复机制，这种攻击呈现出软件供应链蠕虫的特征。

## 对 AI 行业的影响

攻击把智能体的自动读取机制和仓库共享链路变成新的供应链风险入口。团队若依赖编程智能体处理外部或协作仓库，恶意配置可能在没有显式安装软件包的情况下被执行；因此需要把智能体指令文件纳入代码审查、恶意内容扫描、凭证隔离和版本恢复流程。报道所述波及范围目前有限，但其传播方式值得开发团队重新审视默认信任。

---

## 原文参考

来源：[TechCrunch AI](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/) · 2026-12-15

> The virus works by altering a target's configuration files, which are read every time an AI agent begins a session.
