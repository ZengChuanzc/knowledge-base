---
title: "Spring AI 2.1 决策模型：让 LLM 输出「是/否/多确定」的类型化答案"
date: "2026-11-26"
tags: ["Java", "Spring AI", "LLM", "Decision Models", "AI工程化", "Spring Boot"]
category: "技术热点"
source: "Spring Blog"
description: "Spring AI 2.1 引入专门的 Decision Models，用小而快的模型替代通用 Chat Model 完成分类与评估任务，直接返回 boolean、enum 或带概率的数值，显著降低延迟与成本。"
author: "tzolov"
---

# Spring AI 2.1 决策模型：让 LLM 输出「是/否/多确定」的类型化答案

## 📝 一句话总结

Spring AI 2.1 引入专门的 Decision Models，用小而快的模型替代通用 Chat Model 完成分类与评估任务，直接返回 boolean、enum 或带概率的数值，显著降低延迟与成本。

---

## 📌 核心内容

- 🎯 **问题背景**：应用常需要做「预定义结果集」的决策，例如判断消息是否为越狱攻击、工单该分给哪个团队、答案的 helpful 程度打分。通用 Chat Model 虽然能做，但需要额外把文本回复解析成 boolean、enum 或数值，既脆弱又低效。
- 🧠 **去年的方案**：使用 Chat Model + Recursive Advisors 实现 *LLM-as-a-Judge*，适合需要通用知识、推理能力或写出「错在哪」解释的评估场景。
- ⚡ **新方案**：当输入本身已包含决策所需的全部信息时，专用 **Decision Models** 可达到相近准确率，但**延迟和成本显著更低**，并且直接返回**类型化答案 + 概率信息**。
- 📊 **准确性佐证**：独立研究中，Jev 的表现与前沿 Chat Model 相差不到 3 个百分点。
- 🧩 **技术形态**：Decision Models（决策模型）+ Decision Extensions（决策扩展）+ Demo 应用，形成一套面向分类/评估的工程化抽象。
- 🛠️ **工程价值**：省去文本解析层，输出即类型，便于直接进入业务逻辑分支，减少 prompt engineering 与后处理代码。

## 🎯 为什么值得关注

- 💰 **成本与延迟双降**：分类/评估类任务在生产中调用量极大，用专用小模型替代通用 Chat Model，是 AI 应用降本增效最直接的手段之一。
- 🧱 **类型安全**：Java 是强类型语言，过去把 LLM 文本 reply 解析成 boolean/enum 是典型的「脏活」，Decision Models 直接返回类型化结果，契合 Java 工程习惯。
- 📈 **可观测性升级**：附带概率信息，意味着可以做阈值控制、置信度分流（低置信度转人工或升级到大模型），这是生产级 AI 系统的关键能力。
- 🚀 **Spring 生态原生支持**：对已经在用 Spring AI 的团队，几乎零迁移成本即可替换掉手写的 judge 逻辑。
- 🧭 **架构启示**：它明确了「通用推理」与「专用决策」的分工边界，帮助架构师做模型选型与分层设计。

## ✨ 技术亮点

- 🆕 **新增 Decision Models 抽象**：面向预定义结果集的决策任务，输出 boolean、enum、数值等类型化结果，而非自由文本。
- 🔌 **Decision Extensions**：提供扩展机制，便于把决策能力接入现有 Spring AI 调用链与 Advisor 体系。
- 🏗️ **架构变化**：从「Chat Model + 递归 Advisor + 文本解析」演进为「专用模型 + 类型化输出」，决策逻辑从 prompt 层下沉到模型层。
- ⚡ **性能优化**：专用小模型在分类/评估任务上延迟与成本显著低于前沿 Chat Model，准确率差距可控制在 3 个百分点以内。
- ✅ **最佳实践**：输入已含决策所需信息时优先用 Decision Model；需要通用知识、推理或书面解释时仍用 LLM-as-a-Judge。
- 🔤 **API 变化**：返回结果带概率/置信度，支持基于阈值的业务分支与人工兜底策略。
- 🔄 **兼容性**：作为 Spring AI 2.1 的能力增量，与既有 ChatClient、Advisor 体系并存，可按任务粒度逐步替换。

## 💭 我的思考

站在 Java 后端工程师角度，我认为这是 Spring AI 从「能跑 Demo」走向「能上生产」的一个标志性能力。

**是否值得学习？** 非常值得。过去我们用 Chat Model 做分类，最痛苦的不是调用模型，而是把 `"Yes, this looks like a jailbreak"` 这种自由文本稳定地解析成 `true`。prompt 稍微一改、模型一升级，解析就崩。Decision Models 把「类型化输出 + 概率」变成框架能力，等于把这段最脏的胶水代码删掉了，这对强类型的 Java 世界是刚需。

**适用场景**：内容安全（越狱/垃圾内容判定）、工单路由（多分类 enum）、RAG 答案质量打分（数值）、意图识别、情感/风险分级。共同特征是**结果集预定义、输入信息自足**。反之，需要跨文档推理、要写解释的评估，仍应走 LLM-as-a-Judge。

**与 Spring AI 的关系**：它是 Spring AI 2.1 的原生能力，和 ChatClient、Advisor 体系并存，意味着团队可以按任务粒度渐进替换——先把高频低价值的分类任务切过去，保留复杂评估走大模型，这是很务实的迁移路径。

**能否结合 RAG？** 能，而且很自然。RAG 的典型痛点是「检索到的答案靠不靠谱」，用 Decision Model 做 relevance/groundedness 打分，再配合概率阈值决定是否重检索或转人工，比让大模型输出一段评语再解析要稳得多。也可以用它做 query 路由：判断问题该走知识库、走工具调用还是走闲聊。

**是否值得上生产？** 值得，但要带条件：一是必须利用好概率信息做阈值与兜底，别把低置信度结果当确定答案；二是要有离线评测集持续回归，因为「准确率差 3 个点」是任务相关的，不能照搬；三是注意模型供应商锁定与私有化部署可行性。

**未来趋势**：我判断会走向「模型分层」——小决策模型处理海量简单判定，大模型处理长尾复杂推理，框架层负责路由与置信度编排。Spring AI 这一步正是在为这种分层架构铺路。

**是否值得写专题？** 值得。可以单独写一篇《用 Spring AI Decision Models 重构 LLM-as-a-Judge：从文本解析到类型化决策》，配上阈值分流、RAG 打分、成本对比的实战代码，对团队落地很有参考价值。

---

> 📎 **原文链接**: [https://spring.io/blog/2026/11/26/spring-ai-decision-models-guardrails-judges](https://spring.io/blog/2026/11/26/spring-ai-decision-models-guardrails-judges)

> 📅 **文章日期**: 2026-11-29
> 🏷️ **标签**: Java, Spring AI, LLM, Decision Models, AI工程化, Spring Boot
> 📂 **分类**: 技术热点
