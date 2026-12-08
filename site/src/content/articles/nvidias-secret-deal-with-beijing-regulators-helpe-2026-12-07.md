---
title: "英伟达与中国监管机构的未公开协议引发对出口管制漏洞的关注"
titleOriginal: "Nvidia’s secret deal with Beijing regulators helped Chinese AI labs catch up"
description: "报道指出，2019年英伟达收购Mellanox时，中国反垄断监管机构要求其作出若干未公开承诺，以保障中国企业继续获得相关技术。DeepSeek称，训练2024年V3模型时使用H800芯片，并通过InfiniBand网络配置弥补芯片间带宽不足；这使该协议与中国AI实验室获取网络技术的方式受到关注。"
pubDate: 2026-12-07
sourceName: "TechCrunch AI"
sourceUrl: "https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/"
sourceLang: en
tags: ["china-ai", "chips-infra"]
---
英伟达首席执行官黄仁勋此前称，与中国政府的安排并非“秘密协议”，而是“未公开协议”。报道回溯称，英伟达2019年以69亿美元收购以色列网络设备公司Mellanox时，中国反垄断监管机构要求其接受若干未公开条款，其中一项涉及不将Mellanox关键技术迁至美国。DeepSeek在介绍V3模型训练方法时称，团队使用受出口限制的H800芯片，并为每个节点配置八张400G InfiniBand CX7网卡，以弥补GPU间通信带宽不足。报道据此指出，Mellanox网络技术可能帮助中国实验室缓解芯片出口限制带来的影响；美国芯片出口管制执行中还存在其他漏洞。英伟达未回应TechCrunch的置评请求。

## 对 AI 行业的影响

报道所呈现的机制是：即使高端GPU受到出口限制，网络互联等配套技术仍可能提高受限芯片集群的训练效率。对AI芯片供应商和监管者而言，这意味着管制审查需同时考虑加速器、网络设备及技术转移安排；对中国模型团队而言，集群互联优化可能部分缓解算力硬件差距。报道并未证明该协议本身违法，也未量化其对DeepSeek能力的独立贡献。

---

## 原文参考

来源：[TechCrunch AI](https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/) · 2026-12-07

> DeepSeek said it used technology subject to a secret deal between Nvidia and the Chinese government to train a frontier LLM in 2024.
