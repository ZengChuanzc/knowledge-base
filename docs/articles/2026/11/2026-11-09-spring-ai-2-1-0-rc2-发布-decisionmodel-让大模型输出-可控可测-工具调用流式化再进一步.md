---
title: "Spring AI 2.1.0-RC2 发布：DecisionModel 让大模型输出「可控可测」，工具调用流式化再进一步"
date: "2026-11-09"
tags: ["Java", "Spring AI", "Spring Boot", "LLM", "MCP", "RAG", "AI工程化"]
category: "技术热点"
source: "Spring Blog"
description: "Spring AI 2.1.0-RC2 引入 DecisionModel 将大模型的自由文本输出收敛为强类型决策结果，同时补齐工具调用增量流式、预计算 Embedding 多向量库支持与新版 MCP 协议服务端能力。"
author: "dimitarproynov"
---

# Spring AI 2.1.0-RC2 发布：DecisionModel 让大模型输出「可控可测」，工具调用流式化再进一步

## 📝 一句话总结

Spring AI 2.1.0-RC2 引入 DecisionModel 将大模型的自由文本输出收敛为强类型决策结果，同时补齐工具调用增量流式、预计算 Embedding 多向量库支持与新版 MCP 协议服务端能力。

---

## 📌 核心内容

- 🎯 **DecisionModel 全新 API**：面向「结果集有限且已知」的决策场景（是/否、多分类、评分刻度），开发者只需声明可选结果，框架负责把模型输出解析为可靠的类型化决策，替代「让模型返回自由文本 + 自己写正则/JSON 解析」的脆弱做法。
- 🧱 **构建在 DecisionModel 之上的首批能力**：RC2 不只是引入接口，还带来了基于它实现的首批上层组件，说明这是一个被官方当作基础设施来推进的方向。
- 🌊 **工具调用增量流式（Tool Call Delta Streaming）**：Function Calling / Tool Calling 的参数不再需要等完整 JSON 拼装完成，支持按 delta 增量下发，显著改善多工具、长参数场景下的首字延迟与交互体验。
- 🗄️ **预计算 Embedding 扩展至 5 个新向量库**：pre-computed embeddings（离线算好向量、运行时只做检索）能力覆盖更多 Vector Store，降低大规模 RAG 场景的在线推理成本。
- 🔌 **支持新版 MCP 协议修订版的服务端**：Spring AI 应用不仅能作为 MCP Client 消费工具，也能作为 MCP Server 对外暴露能力，向「AI 能力标准化供给」迈进一步。
- ⬆️ **升级 Anthropic Java SDK 3.x**：跟进底层 SDK 大版本，保持与 Claude 系列模型能力的同步。
- 📦 **版本定位**：2.1.0-RC2 基于 2.1.0-RC1 增量演进，已发布至 Maven Central，官方同步提供 Release Notes、Upgrade Notes 与 Reference Documentation。

## 🎯 为什么值得关注

- **它解决的是 AI 应用落地时最痛的一环**：把「不可控的自然语言输出」变成「可断言、可单测、可监控的结构化结果」。写过 `JSON.parse(modelOutput)` 然后被模型多吐一个逗号搞崩的工程师，会立刻明白这个 API 的价值。
- **Spring 生态的正统路线**：对于已经在 Spring Boot 体系内的团队，Spring AI 是接入 LLM 成本最低、心智负担最小的选择，不用引入 Python 侧的一套栈。
- **MCP 双向能力补齐**：服务端支持意味着 Java 后端可以把既有业务能力（订单查询、库存、工单）以标准协议暴露给任意 AI 客户端，这是企业内 AI 平台化的关键拼图。
- **成本优化有实招**：预计算 Embedding 覆盖更多向量库，直接对应 RAG 场景的 Token 与算力账单。
- **RC 阶段意味着 API 仍有变动**：现在关注，正好赶在 GA 前把设计吃透，避免上线后被 breaking change 打脸。

## ✨ 技术亮点

### 🆕 新增功能
- **DecisionModel**：声明式描述候选结果集，框架负责提示词构造、输出约束与结果反序列化，返回强类型对象而非 String。
- **Tool Call Delta Streaming**：工具调用参数支持增量流式消费，配合 `ChatClient` 的流式响应链路。
- **MCP Server 支持**：基于新版 MCP 协议修订版，Spring AI 应用可作为工具/资源提供方被外部 AI 客户端调用。
- **预计算 Embedding 扩展**：新增 5 个 Vector Store 支持，累计覆盖面进一步扩大。

### 🏗️ 架构变化
- 决策抽象从「应用层自行封装」上移为「框架层一等公民」，形成 `ChatModel → DecisionModel → 业务语义` 的分层。
- MCP 从单向 Client 消费演进为 Client/Server 双向，Spring 应用在 AI 拓扑中的角色更灵活。

### ⚡ 性能与成本优化
- 增量流式降低感知延迟（TTFT），尤其利于多工具编排场景。
- 预计算 Embedding 把向量化开销从在线请求中剥离，RAG 查询链路更轻。

### 📐 API 变化
- 新增 `DecisionModel` 及其配套的结果描述 DSL（候选值、类型、约束）。
- 流式 API 的 chunk 结构中新增 tool call delta 承载。

### 🔄 兼容性
- 基于 2.1.0-RC1 增量演进，官方提供 Upgrade Notes；Anthropic SDK 跃迁至 3.x 属于需要留意的依赖侧变更。
- 仍为 RC 版本，生产引入需评估 API 稳定性风险。

## 💭 我的思考

先说结论：**这一版最值得学的不是某个具体 API，而是 Spring AI 团队对「AI 工程化」这件事的判断——把不确定性关进类型系统的笼子里。**

**是否值得学习？** 非常值得，但要分清学什么。DecisionModel 本身实现不复杂，真正值得琢磨的是它的设计动机：LLM 的输出天然是概率性的，而企业系统的下游（if/else、状态机、风控规则）需要确定性。过去两年我们团队在项目里反复写「让模型输出 JSON → 解析 → 校验 → 失败重试 → 兜底默认值」这套胶水代码，每个项目重写一遍，每个模型换一遍提示词。DecisionModel 把这套模式抽象成框架能力，这是典型的「把最佳实践产品化」，学习它的接口设计比学习它的用法更有价值。

**适用场景**：意图分类（客服工单路由）、内容审核的是/否判定、评分型场景（线索质量打分、风险等级）、多分类打标。凡是「候选结果可枚举」的地方都适合。反过来，开放式生成、长文本摘要、代码生成这类场景不要硬套——DecisionModel 的边界感要拿捏住。

**与 Spring AI 的关系与 RAG 结合**：DecisionModel 和 RAG 是正交但可组合的。典型链路是：RAG 检索出候选文档 → 交给 DecisionModel 判断「这批文档是否足以回答用户问题」（yes/no）→ 不足则触发二次检索或转人工。这种「检索质量自检」在线上非常实用，比盲目把 top-k 塞进上下文省钱得多。再叠加预计算 Embedding 扩展，离线建库 + 在线检索 + 决策自检，是一条完整的低成本 RAG 流水线。

**是否值得上生产？** 我的建议是：**架构上可以现在设计，生产上等 GA。** RC 阶段 API 变更是常态，尤其是 DecisionModel 这种新抽象，2.1.0 正式版大概率还会调整结果描述的 DSL 细节。稳妥做法是在非核心链路（如内部工具、运营后台）先试点，把踩坑记录沉淀成团队规范，等 GA 后再推核心业务。另外 Anthropic SDK 3.x 的跃迁要重点回归测试，SDK 大版本升级往往伴随请求/响应模型的字段变更。

**未来趋势判断**：我认为接下来 Spring AI 会沿着三条线走——① 结构化输出体系继续深化（DecisionModel 只是开始，后面可能有 ExtractionModel、ClassificationModel 之类的细分抽象）；② MCP 双向能力成熟后，Java 后端会成为企业 AI 能力的主要供给方，这可能是 Java 工程师在 AI 时代最现实的切入点；③ 可观测性与评测（Evaluation）会补上，因为「可控」之后必然是「可测」。

**是否值得写专题？** 值得。我计划拆成三篇：第一篇讲 DecisionModel 的源码与设计模式，重点分析它如何做提示词约束与结果校验；第二篇做 RAG + DecisionModel 的检索自检实战，带完整代码和压测数据；第三篇讲 MCP Server 落地，把 Spring Boot 业务接口暴露成标准 AI 工具。这三篇串起来，正好覆盖「模型输出可控 → 知识检索可靠 → 能力对外可复用」的完整闭环，对团队落地价值最大。

---

> 📎 **原文链接**: [https://spring.io/blog/2026/11/09/spring-ai-2-1-0-RC2-available-now](https://spring.io/blog/2026/11/09/spring-ai-2-1-0-RC2-available-now)

> 📅 **文章日期**: 2026-11-15
> 🏷️ **标签**: Java, Spring AI, Spring Boot, LLM, MCP, RAG, AI工程化
> 📂 **分类**: 技术热点
