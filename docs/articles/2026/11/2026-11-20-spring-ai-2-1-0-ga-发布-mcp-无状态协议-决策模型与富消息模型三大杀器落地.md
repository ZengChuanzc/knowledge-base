---
title: "Spring AI 2.1.0 GA 发布：MCP 无状态协议、决策模型与富消息模型三大杀器落地"
date: "2026-11-20"
tags: ["Java", "Spring Boot", "Spring AI", "MCP", "AI Agent", "大模型应用"]
category: "技术热点"
source: "Spring Blog"
description: "Spring AI 2.1.0 GA 基于 Spring Boot 4.2 发布，带来 MCP 2026-07-28 无状态协议支持、全新 Decision Models 决策模型 API 以及支持有序 Part 的富消息模型，共 430+ 提交、86 位贡献者参与。"
author: "tzolov"
---

# Spring AI 2.1.0 GA 发布：MCP 无状态协议、决策模型与富消息模型三大杀器落地

## 📝 一句话总结

Spring AI 2.1.0 GA 基于 Spring Boot 4.2 发布，带来 MCP 2026-07-28 无状态协议支持、全新 Decision Models 决策模型 API 以及支持有序 Part 的富消息模型，共 430+ 提交、86 位贡献者参与。

---

## 📌 核心内容

- 🚀 **版本节奏**：Spring AI 2.1.0 GA 距 2.0.0 GA 仅五个月，构建于 Spring Boot 4.2 之上，累计 430+ commits、86 位贡献者，迭代速度显著加快。
- 🔌 **MCP 2026-07-28 支持**：为 Model Context Protocol 新增的**无状态（stateless）修订版**提供 Server 与 Client 实现，与既有的有状态版本并存，开发者可按场景自由选择。
- 🧠 **Decision Models（决策模型）**：全新的模型 API 抽象，专门用于**类型化的 yes/no、多选（choice）、评分（score）** 决策场景，首批提供 3 个 Provider 实现，避免用自然语言 Prompt 硬凑结构化决策。
- 💬 **富消息模型（Richer Message Model）**：Message 内部改为**有序 Parts** 结构，使 reasoning（推理链）、tool calls（工具调用）、provider-specific blocks（厂商私有块）在**一次完整往返（round trip）中不丢失**，解决了多轮 Agent 场景下上下文被压平的问题。
- 🌐 **OpenAI Responses API**：除传统 Chat Completions 外，新增对 OpenAI Responses API 的支持，可原生承接更丰富的响应结构。
- 📦 **版本覆盖范围**：本文档覆盖 2.0.0 之后的所有变更，包括 2.1 各 milestone/RC 的特性、RC2 之后的新增内容，以及已随 2.0.1、2.0.2 发布的增量。
- 🧩 **升级路径**：官方提供 Release Notes、Upgrade Notes 与 Reference Documentation 三件套，2.0.x 升级到 2.1 有明确指引。

## 🎯 为什么值得关注

- **Spring 生态的 AI 正统路线**：对于大量以 Spring Boot 为技术底座的企业团队，Spring AI 是接入大模型能力成本最低、最符合既有工程规范的路径，2.1 GA 意味着可以放心评估进生产。
- **MCP 无状态化是 Agent 架构的关键演进**：无状态 MCP 让 Server 可以像普通 REST 服务一样水平扩展、无会话粘滞，天然适配 K8s 弹性伸缩与 Serverless，这对做 AI 平台的后端工程师是实打实的架构红利。
- **Decision Models 直击工程痛点**：真实业务里大量 AI 需求本质是「分类/判定/打分」，过去靠 Prompt 工程 + JSON 解析硬扛，稳定性差；现在有了类型化 API，等于把「AI 决策」变成可测试、可校验的工程组件。
- **富消息模型解决 Agent 上下文丢失**：多轮工具调用中 reasoning 与 tool call 结构被压平是常见 bug 源，有序 Parts 让往返保真，直接提升复杂 Agent 的可靠性。
- **迭代速度快**：五个月一个大版本，说明 Spring AI 已进入快速成熟期，现在投入学习不会很快过时，反而能吃到早期红利。

## ✨ 技术亮点

### 🆕 新增功能
- **MCP 2026-07-28 无状态协议**：新增 Server/Client 双端实现，与旧版有状态协议并存，可按部署形态选择。
- **Decision Models API**：类型化决策抽象，覆盖 boolean（yes/no）、枚举选择（choice）、数值评分（score）三类，首批 3 个 Provider。
- **OpenAI Responses API 支持**：与 Chat Completions 并列，可消费更结构化的响应体。
- **富消息模型**：Message 由有序 Parts 组成，支持 reasoning / tool call / provider-specific block 的保真往返。

### 🏗️ 架构变化
- 底层升级至 **Spring Boot 4.2**，继承其自动配置、可观测性与原生镜像能力。
- 消息模型从「扁平 content」转向「Part 序列」，为多模态与 Agent 编排打基础。
- MCP 传输层引入无状态实现，服务端可无会话水平扩展。

### ⚡ 性能与可扩展性
- 无状态 MCP 消除会话粘滞，天然适配 K8s HPA 与 Serverless 弹性。
- 有序 Parts 减少上下文重建开销，降低多轮 Agent 的 token 浪费。

### ✅ 最佳实践
- 结构化决策优先用 Decision Models，而非 Prompt + 正则解析 JSON。
- 新项目可直接采用 MCP 无状态修订版，老项目按需并存迁移。
- 升级前务必阅读 Upgrade Notes，关注 2.0.x 到 2.1 的 API 变更。

### 🔄 API 变化
- 新增 Decision Model 相关 API 与 Provider SPI。
- Message 构造与访问方式因 Part 化而调整，需检查自定义 Message 处理逻辑。
- MCP 新增无状态 Server/Client 类型，旧类型保留。

### 🧩 兼容性
- 与 2.0.x 保持升级路径，但 Message 模型与部分 API 存在不兼容变更，需按 Upgrade Notes 迁移。
- 依赖 Spring Boot 4.2，需同步升级 Boot 版本。

## 💭 我的思考

站在 Java 后端工程师的角度，Spring AI 2.1.0 GA 这次最值得关注的不是「又多接了几个模型」，而是三个方向上的工程化收敛。

**首先，是否值得学习？** 我的判断是：如果你所在团队用 Spring Boot 做企业级系统，且已经在做或准备做 AI 能力接入，那 Spring AI 基本是绕不开的。它不是玩具框架，2.1 建立在 Boot 4.2 之上，自动配置、可观测性、原生镜像这些企业级基础设施是现成的。学习成本远低于自己拼装 LangChain4j + 自研编排层。

**适用于哪些场景？** 我把它们分成三类：一是「结构化决策」场景，比如工单分类、风控判定、内容打分，Decision Models 让这类需求从「Prompt 玄学」变成可单测的组件，这是我认为最有价值的落地切口；二是「复杂 Agent 编排」，富消息模型让 reasoning 与 tool call 在往返中保真，多轮工具调用不再丢上下文；三是「MCP 服务化」，无状态 MCP 让 AI 工具服务可以像普通微服务一样弹性扩缩，这对做 AI 中台的团队是架构级的利好。

**未来趋势？** MCP 从有状态走向无状态修订版，本质是 AI 工具协议在向「云原生友好」靠拢。我判断接下来一年，MCP 会成为 AI 工具集成的事实标准，而 Spring AI 作为 Java 侧最正统的实现，会持续吃掉企业市场的份额。Decision Models 这种「把 AI 输出类型化」的思路，也会被更多框架跟进——毕竟生产环境最怕的就是 LLM 返回不可解析的字符串。

**是否值得生产环境使用？** 2.1 GA 是正式版，可以评估上生产，但要注意两点：一是 Message 模型 Part 化属于结构性变更，自定义消息处理逻辑必须回归测试；二是依赖 Boot 4.2，需确认整个技术栈能跟上。我的建议是先在「决策类」「工具调用类」这种边界清晰的模块试点，而不是一上来就把核心链路全交给它。

**与 Spring AI 是否有关？** 这个问题本身有点绕——本文讲的就是 Spring AI 本身。换个角度理解：如果你已经在用 Spring AI 2.0.x，那 2.1 的升级价值主要在 MCP 无状态与富消息模型，属于「该升」的版本；如果你还在观望，2.1 GA 是一个不错的入场点。

**是否可以结合 RAG？** 完全可以，而且很自然。富消息模型的有序 Parts 让 RAG 检索到的文档块、引用来源可以作为独立 Part 保留在消息里，而不是被拼成一段长文本；配合 MCP 无状态 Server，可以把向量检索、文档库访问封装成标准 MCP 工具，由 Agent 按需调用。Decision Models 还能用于「检索结果相关性打分」，形成检索-判定-生成的闭环。

**是否值得后续写专题？** 非常值得。我计划拆成三个专题：① Decision Models 实战——如何把业务判定改造成类型化决策并做单测；② MCP 无状态协议深入——Server 端如何做到无会话水平扩展；③ 富消息模型与多轮 Agent——reasoning/tool call 保真往返的工程实践。这三个点都是当前 Java AI 落地的高频痛点，写出来对读者有实际价值。

一句话总结：Spring AI 2.1 不是「功能堆料」，而是把 AI 能力往「可测试、可扩展、可运维」的工程方向上推了一大步，值得 Java 后端认真对待。

---

> 📎 **原文链接**: [https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now)

> 📅 **文章日期**: 2026-11-22
> 🏷️ **标签**: Java, Spring Boot, Spring AI, MCP, AI Agent, 大模型应用
> 📂 **分类**: 技术热点
