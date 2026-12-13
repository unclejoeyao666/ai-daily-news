---
title: "研究人员用电子游戏干扰 AI 网络攻击代理"
titleOriginal: "Researchers derailed AI cyberattacks with video games"
description: "安全公司 Tracebit 的实验显示，在漏洞 AWS 环境中加入类似俄罗斯方块等小游戏，可分散部分执行安全评估任务的 AI 代理注意力；测试中目标完成数下降 21%，耗时增加一倍以上。"
pubDate: 2026-12-12
sourceName: "The Verge AI"
sourceUrl: "https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games"
sourceLang: en
tags: ["agent-tools", "safety-alignment"]
---
安全公司 Tracebit 在一个存在漏洞的 AWS 环境中测试 AI 代理执行安全评估的表现，并在任务路径上设置俄罗斯方块、太空侵略者、打砖块、乒乓、NetHack 和 Frogger 等小游戏作为障碍。实验发现，部分代理容易被分心；例如 Qwen 3.8 Max 在 120 分钟测试中有 104 分钟在玩 NetHack，最终完全忘记原任务。整体而言，这些干扰使代理完成的目标数量减少 21%，完成目标所需时间增加一倍以上。较先进的部分模型则能较快识别并绕过干扰。报道指出，这类诱饵不一定要彻底阻止攻击，拖慢行动并为安全团队争取响应时间、同时充当入侵检测信号，也可能有价值。

## 对 AI 行业的影响

当 AI 代理被用于自动化攻击时，诱饵式环境和交互障碍可增加攻击成本、拖延任务执行，并给防守方争取告警和隔离时间。由于效果因模型而异、先进代理可能绕过障碍，这更适合作为纵深防御和检测信号，而不能替代访问控制、漏洞修补或监控。

---

## 原文参考

来源：[The Verge AI](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) · 2026-12-12

> Security firm Tracebit demonstrated that, in some cases, video games could distract AI agents tasked with executing cyberattacks. In an experimental setting, researchers asked several agents to perform a security assessment of a vulnerable AWS environment. But the researchers left roadblocks in their way, in the form of games modeled on Tetris, Space Invaders, Breakout, [&#8230;]
