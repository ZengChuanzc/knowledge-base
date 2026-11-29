---
title: "Spring AI 2.0 Tool Calling 入门：让大模型安全可控地调用你的 Java 方法"
date: "2026-11-24"
tags: ["Java", "Spring Boot", "Spring AI", "Tool Calling", "LLM", "Function Calling", "AI 工程化"]
category: "技术热点"
source: "Baeldung"
description: "Spring AI 2.0 的 Tool Calling 让 LLM 能按需调用 Java 方法，本文讲解如何配置工具、控制可用范围与执行时机，实现安全可控的函数调用。"
author: "Polivakha Mikhail"
---

# Spring AI 2.0 Tool Calling 入门：让大模型安全可控地调用你的 Java 方法

## 📝 一句话总结

Spring AI 2.0 的 Tool Calling 让 LLM 能按需调用 Java 方法，本文讲解如何配置工具、控制可用范围与执行时机，实现安全可控的函数调用。

---

## 📌 核心内容

- 🔧 **Tool Calling 是什么**：让 LLM 在推理过程中主动请求调用开发者注册的 Java 方法（如查询数据库、调用外部 API），Spring AI 负责把工具定义（名称、描述、参数 Schema）传给模型，并解析模型返回的调用请求。
- ⚙️ **工具注册方式**：通过 `@Tool` 注解标注方法，或使用 `MethodToolCallback` / `FunctionToolCallback` 显式构建工具回调，再注册到 `ChatClient` 或 `ChatModel` 的调用链中。
- 🎛️ **控制工具可用性**：可按请求动态筛选可暴露给模型的工具集合，避免把全部工具一次性塞进 Prompt，减少 Token 消耗与误调用风险。
- 🛡️ **控制执行时机与权限**：在工具真正执行前做校验（参数合法性、用户权限、限流），Spring AI 提供拦截/回调机制，确保模型只能触发被允许的操作。
- 🔁 **多轮调用循环**：模型返回工具调用请求 → 框架执行工具 → 结果回填给模型 → 模型继续推理，形成完整的 agentic 循环。
- 📦 **结构化参数映射**：基于 JSON Schema 自动把模型输出的参数反序列化为 Java 对象，降低手工解析成本。
- 🧪 **可测试性**：工具方法本身是普通 Java Bean，可独立单元测试，便于与 LLM 解耦验证。

## 🎯 为什么值得关注

- 🚀 **从「聊天」到「干活」的关键一步**：单纯对话的 LLM 只能生成文本，Tool Calling 才让它真正接入业务系统、执行动作，是构建 AI Agent 的基础设施。
- ☕ **Java 生态的原生方案**：过去做 Function Calling 往往要手写 Prompt 解析和 JSON 映射，Spring AI 把这套流程标准化，Java 后端可以沿用熟悉的注解与依赖注入范式。
- 🔐 **安全可控是生产落地的前提**：文章重点讲「控制哪些工具可用、何时允许执行」，这正是企业级应用最关心的治理问题，而非 Demo 级别的玩具调用。
- 🧩 **与 Spring 体系无缝集成**：工具就是 Spring Bean，可复用现有 Service、事务、鉴权、监控能力，迁移成本低。

## ✨ 技术亮点

- **新增功能**：`@Tool` 注解声明式定义工具；`ToolCallback` 抽象统一函数与方法的注册；支持按请求动态过滤工具集合。
- **架构变化**：Tool Calling 被抽象为独立的回调层，与 `ChatClient` 解耦，工具定义、执行、结果回填职责清晰分离。
- **API 变化**：`ChatClient` 提供 fluent API 链式注册工具（如 `.tools(...)`），并支持在调用时指定工具子集。
- **最佳实践**：工具描述要精准（模型靠描述选工具）；参数 Schema 要严格；执行前做参数与权限校验；控制单次暴露的工具数量。
- **兼容性**：基于 Spring Boot 3.x / Spring AI 2.0，需关注与旧版 Function Calling API 的差异，早期写法可能需要迁移。
- **可观测性**：工具调用链可结合日志与 Micrometer 观测，便于排查模型误调用与性能瓶颈。

## 💭 我的思考

站在 Java 后端工程师的角度，Tool Calling 是这一波 AI 工程化里最值得投入学习的方向之一，因为它把「模型能力」和「业务能力」真正连了起来。以前我们做 LLM 应用，多半是拼 Prompt 让模型输出 JSON，再自己解析、校验、调用 Service，代码又脏又脆；Spring AI 把这层协议标准化后，工具就是一个带注解的 Spring Bean，复用现有的事务、鉴权、监控，工程体验非常顺。

**是否值得学习？** 非常值得。它不是又一个花哨的框架特性，而是 Agent 架构的地基。理解工具注册、参数 Schema、多轮调用循环，是后续做 RAG、Agent、工作流编排的前提。

**适用场景**：客服机器人查订单、运维助手执行诊断脚本、数据分析助手调用内部 API、审批流中的智能填单等——凡是「模型需要读取实时数据或触发动作」的场景都适用。

**生产环境可用性**：可以用，但必须加治理。文章强调的「控制工具可用性与执行时机」是关键——绝不能把写操作工具无脑暴露给模型。我的经验是：读操作可放开，写操作必须走人工确认或白名单；工具参数要做严格校验；单次暴露工具数控制在 5~10 个以内，否则模型选择准确率明显下降；还要加限流和审计日志，防止模型陷入循环调用烧钱。

**与 Spring AI 的关系**：本文正是 Spring AI 2.0 的核心能力之一，Tool Calling 与 ChatClient、Advisors、Vector Store 共同构成 Spring AI 的能力矩阵。

**能否结合 RAG？** 天然互补。RAG 负责「给模型喂知识」，Tool Calling 负责「让模型去取知识或执行动作」。更高级的做法是把检索本身封装成一个 Tool，由模型自主决定何时检索、检索什么，比固定 pipeline 更灵活。

**未来趋势**：MCP（Model Context Protocol）正在成为工具接入的标准协议，Spring AI 也在跟进。未来工具可能不再局限于本地 Java 方法，而是跨进程、跨语言的能力市场。建议尽早把工具抽象成独立、可描述的单元，为 MCP 化做准备。

**是否值得写专题？** 值得。可以拆成系列：工具定义与 Schema 设计、动态工具路由与权限治理、多工具编排与 Agent 循环、Tool Calling + RAG 融合实践、可观测性与成本控制。这套内容对团队落地 AI 应用有直接价值。

---

> 📎 **原文链接**: [https://www.baeldung.com/spring-ai-2-tool-calling](https://www.baeldung.com/spring-ai-2-tool-calling)

> 📅 **文章日期**: 2026-11-29
> 🏷️ **标签**: Java, Spring Boot, Spring AI, Tool Calling, LLM, Function Calling, AI 工程化
> 📂 **分类**: 技术热点
