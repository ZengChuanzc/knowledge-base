---
title: "Spring AI Agent 正式亮相：为 Java 与 Kotlin 带来类型安全的 Agentic 基础设施"
date: "2026-12-03"
tags: ["Spring AI", "Java", "Kotlin", "AI Agent", "Spring Boot", "A2A Protocol", "JetBrains"]
category: "技术热点"
source: "Spring Blog"
description: "Spring AI 团队发布全新项目 Spring AI Agent，基于 Spring AI 2.1 提供类型安全的 Agent 构建基础设施，支持图编排、持久化与 A2A 协议互操作，目前处于实验孵化阶段，计划于 2027 年并入 Spring AI 3.0。"
author: "sdeleuze"
---

# Spring AI Agent 正式亮相：为 Java 与 Kotlin 带来类型安全的 Agentic 基础设施

## 📝 一句话总结

Spring AI 团队发布全新项目 Spring AI Agent，基于 Spring AI 2.1 提供类型安全的 Agent 构建基础设施，支持图编排、持久化与 A2A 协议互操作，目前处于实验孵化阶段，计划于 2027 年并入 Spring AI 3.0。

---

## 📌 核心内容

- 🚀 **新项目发布**：Spring AI 团队正式推出 **Spring AI Agent**，为 Java 与 Kotlin 开发者提供类型安全的 Agentic 基础设施。
- 🧩 **Agent = Model + Harness**：官方定义 Agent 为「模型 + 执行框架」，Spring AI 已可通过 `ChatClient` 构建 Agent，而新项目在此基础上进一步抽象。
- ⚙️ **基于 Spring AI 2.1**：最新发布的 Spring AI 2.1 已带来会话记忆（含压缩）、工具调用确认、以及可跨模型往返保留的推理能力。
- 🏗️ **四大新增能力**：
  - 面向任意类型 Agent 的通用基础模块；
  - 全新的**类型安全图（Type-Safe Graph）** 方式构建与编排 Agent；
  - 企业级 Agentic 特性，如**持久化（Durability）**；
  - 支持 **A2A 协议** 的互操作性。
- 🧪 **孵化阶段**：项目目前托管在 `spring-projects-experimental/spring-ai-agent` 仓库，未来数月内收集社区反馈。
- 🗓️ **路线图**：计划合并进 **Spring AI 3.0**，预计 2027 年 5 月发布。
- 🤝 **战略合作**：与 **JetBrains** 深度协作设计，兼顾 Java/Kotlin 双语言生态。

## 🎯 为什么值得关注

- 🎯 **Java 生态正式拥抱 Agent 范式**：过去 Agent 框架多集中在 Python 生态（LangGraph、CrewAI 等），Spring AI Agent 让 Java 后端团队无需切换语言栈即可构建生产级 Agent。
- 🛡️ **类型安全是 Java 的核心优势**：相比 Python 的动态编排，类型安全的图结构能在编译期捕获错误，大幅降低复杂 Agent 工作流的维护成本。
- 🏢 **企业级特性原生支持**：持久化、A2A 协议互操作、工具调用确认等特性直击企业落地痛点，而非玩具级 Demo。
- 🔗 **与现有 Spring 生态无缝集成**：基于 Spring AI 2.1 构建，可复用 Spring Boot、Spring Security、可观测性等成熟基础设施。
- 🚀 **长期演进有保障**：明确并入 Spring AI 3.0 的路线图，意味着这不是一次性实验，而是官方战略方向。
- 🧑‍💻 **Java/Kotlin 双语言支持**：与 JetBrains 合作，Kotlin 开发者同样能享受一等公民体验。

## ✨ 技术亮点

### 🆕 新增功能
- **类型安全图编排（Type-Safe Graph）**：以强类型方式定义 Agent 节点与流转，编译期即可校验工作流正确性。
- **Durability（持久化）**：Agent 执行状态可持久化，支持长时任务与故障恢复，是企业级 Agent 的关键能力。
- **A2A 协议支持**：实现 Agent-to-Agent 互操作，便于构建多 Agent 协作系统。
- **工具调用确认机制**：Spring AI 2.1 引入，让敏感工具调用可人工介入审核。
- **带压缩的会话记忆**：解决长对话上下文膨胀问题。

### 🏛️ 架构变化
- 从单一 `ChatClient` 抽象，升级为「基础模块 + 图编排 + 企业级特性」的分层架构。
- 模块化设计，各能力可独立引入，避免强耦合。

### ⚡ 性能与可靠性优化
- 会话记忆压缩降低 Token 消耗与上下文窗口压力。
- 持久化机制提升长任务可靠性。

### ✅ 最佳实践
- 推荐以图（Graph）方式组织复杂 Agent 逻辑，而非线性 Prompt 拼接。
- 敏感工具调用应启用确认机制。

### 🔌 API 变化
- 新增类型安全的图构建 API，与既有 `ChatClient` 保持兼容。
- 提供 A2A 协议客户端与服务端接口。

### 🔄 兼容性
- 基于 Spring AI 2.1 构建，向后兼容现有 Spring AI 应用。
- 实验阶段 API 可能变动，正式版将随 Spring AI 3.0 稳定。

## 💭 我的思考

站在 Java 后端工程师的角度，Spring AI Agent 的出现可以说是「迟到的正确」。过去一年 Agent 框架几乎被 Python 生态垄断，Java 团队要么被迫用 Python 写 Agent 服务，要么用 HTTP 桥接，工程化体验极差。Spring AI Agent 用类型安全图编排补齐了这块短板，对熟悉 Spring 生态的团队来说，学习曲线会非常平缓。

**是否值得学习？** 绝对值得。即便目前处于孵化阶段，但它明确了并入 Spring AI 3.0 的路线图，提前熟悉其图编排模型和 A2A 协议，等于提前锁定未来两年的技术红利。

**适用场景**：我认为最适合三类场景——一是企业内部复杂业务流程自动化（如审批、工单、运维排障），这类场景需要持久化和人工确认；二是多 Agent 协作系统（A2A 协议正好派上用场）；三是需要与现有 Spring Boot 微服务深度集成的 AI 增强场景。

**未来趋势**：Agent 正在从「Demo 玩具」走向「生产基础设施」，类型安全、持久化、可观测性、协议标准化（A2A）是必然方向。Spring AI Agent 的四大能力几乎精准踩在这些趋势上。

**是否值得生产环境使用？** 现阶段建议谨慎。孵化期 API 不稳定，且计划 2027 年才并入 3.0，短期内可用于 PoC 和技术预研，核心生产系统建议等 3.0 正式版。

**与 Spring AI 的关系**：Spring AI Agent 是 Spring AI 2.1 之上的扩展层，而非替代品。已有 Spring AI 应用可平滑叠加，`ChatClient` 依然是基础构建块。

**能否结合 RAG？** 完全可以。RAG 本质是工具/检索能力的封装，可作为图中的一个节点接入；Spring AI 的 VectorStore 生态可直接复用，配合类型安全图能构建「检索→推理→工具调用→确认」的完整链路。

**是否值得写专题？** 非常值得。建议后续围绕「类型安全图编排实战」「A2A 多 Agent 协作」「Agent 持久化与故障恢复」三个方向做专题，尤其是与 LangGraph 的对比分析，对 Java 团队选型极有参考价值。总体而言，这是 Java 生态 Agent 化的里程碑事件，值得持续跟踪。

---

> 📎 **原文链接**: [https://spring.io/blog/2026/12/03/spring-ai-agent-announcement](https://spring.io/blog/2026/12/03/spring-ai-agent-announcement)

> 📅 **文章日期**: 2026-12-06
> 🏷️ **标签**: Spring AI, Java, Kotlin, AI Agent, Spring Boot, A2A Protocol, JetBrains
> 📂 **分类**: 技术热点
