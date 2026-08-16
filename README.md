# AI Operating System (AI OS)

## 面向 AI 原生计算的开源系统内核

> 让模型成为能力，让 Agent 成为组织，让目标真正抵达现实。

[中文](#中文) | [English](#english)

---

# 中文

## 我们正在构建什么

AI OS 是一个面向长期的开源项目：我们希望为 AI Agent 构建一层类似操作系统的基础设施，负责把**人的目标、模型的智能、Agent 的协作、工具与数据的能力**组织成可以运行、可以观察、可以恢复、也可以不断改进的系统。

它不是一个聊天界面，也不只是把几个模型 API 串起来的 Agent Framework。我们更关心的是更底层的问题：

当一个 Agent 需要拆解复杂目标、调用不同工具、记住过去的工作、与其他 Agent 协作，并对结果负责时，谁来管理这一切？

这正是 AI OS 想要回答的问题。

## 🌌 为什么需要 AI OS

今天的 AI 大多被困在一次性的对话和孤立的应用里。模型可以写出一段代码、总结一份报告、生成一个方案，但从“得到答案”到“完成目标”之间，仍然有很长的路：任务如何拆分，权限如何控制，状态如何保存，失败如何恢复，结果如何验证，多个 Agent 如何形成真正的协作关系。

与此同时，模型本身正在快速变化。今天最适合推理的模型，明天可能会被更快、更便宜或更专业的模型替代；不同地区、不同组织也会有自己的模型、数据合规要求和部署方式。应用不应该因为更换模型而重写，Agent 也不应该被锁定在某一家供应商的接口上。

AI OS 的愿景，就是提供这层稳定的“系统层”：让模型可以被替换，让能力可以被组合，让 Agent 可以从一个脚本成长为一支能够完成工作的数字团队。

## 🌱 我们想让什么成为可能

想象一下，你只需要提出一个目标：

> “分析这个代码库，找出性能瓶颈，提出改进方案，完成修改，并用测试证明修改没有破坏现有功能。”

AI OS 应该能够协调一组 Agent：有人负责理解代码，有人负责定位问题，有人负责实现和测试，还有人负责审查结果。它们可以使用不同的模型、共享必要的上下文，在权限边界内调用工具，并在失败时留下清晰的状态和原因。

同样的基础设施也可以服务于科研、产品设计、企业运营和个人工作流。变化的不是一套又一套孤立的应用，而是目标、能力和组织方式。

```text
Human Intent
      │
      ▼
┌─────────────────────────┐
│       Harness Kernel     │  目标、上下文、权限、评估与协作
└─────────────────────────┘
      │
      ▼
┌─────────────────────────┐
│       Agent Runtime      │  生命周期、状态、事件与执行
└─────────────────────────┘
      │
      ▼
Models · Memory · Tools · Data · External Systems
      │
      ▼
Verified Outcomes
```

AI OS 不试图替代模型，而是让模型的能力真正进入一个可持续运行的系统。

## 🧩 核心组成

### Harness Kernel

AI OS 的控制平面，负责把模糊的目标变成可执行、可追踪的工作流：

- 目标理解与任务拆解
- Agent 创建、路由与协作
- 上下文组装、过滤与压缩
- 工具、数据和执行权限
- 结果验证、错误检测与自我修正
- 工作流状态、事件和可观测性

### Agent Runtime

Agent 的执行环境，类似传统操作系统中的进程运行时：

- Agent 生命周期管理
- 异步任务执行与调度
- 状态、事件和检查点
- Agent 间通信
- 失败恢复与重试
- 执行记录和运行时观测

### Model & Provider Layer

模型应该像计算资源一样可以选择和替换。AI OS 将通过统一的 Provider 接口连接云端模型、开源模型和本地模型，并支持根据任务的难度、延迟、成本、隐私和上下文需求进行路由。

### Tools, Skills & External Systems

Agent 的价值不只来自回答问题，还来自采取行动。工具和 Skill 将成为 AI OS 的能力单元，连接代码仓库、文件系统、数据库、浏览器、企业服务、机器人和其他现实系统。

### Memory, Context & Knowledge

一次对话的上下文不等于记忆。AI OS 需要区分短期任务状态、长期记忆、项目知识和组织经验，让 Agent 在需要时获得恰当的信息，而不是把所有内容都塞进提示词。

## 🌍 开放模型生态

AI OS 不绑定任何一家模型供应商。选择模型应该像选择计算资源：由任务决定，而不是由基础设施限制。

我们的目标是通过清晰、可扩展的适配层连接多元模型生态，包括但不限于：

### 全球商业模型

- OpenAI Models
- Anthropic Claude Models
- DeepSeek Models
- Qwen（通义千问）Models
- Moonshot / Kimi Models
- Zhipu / GLM Models
- Google Gemini Models
- MiniMax Models
- Doubao Models

### 开源与本地模型

- Llama Models
- Mistral Models
- Gemma Models
- Qwen Open-Weight Models
- DeepSeek Open-Weight Models
- 其他可自托管的开源模型

这些模型并不会被硬编码进 AI OS。它们将通过统一的 Provider、模型能力描述和路由机制接入，因此一个 Agent 可以在不同任务中选择不同模型，也可以让多个模型共同完成一个目标：

- 复杂规划使用更强的推理模型
- 代码修改交给更擅长编程的模型
- 大规模信息整理使用长上下文模型
- 高频、低风险任务使用更快更经济的模型
- 敏感数据在本地模型或私有部署中完成

我们相信，真正有生命力的 AI 生态不会只有一个“最佳模型”。未来更可能是许多模型、许多工具和许多 Agent 的协作网络，而 AI OS 负责让它们能够一起工作。

```text
One Operating System
Many Models
Composable Agents
Open Capabilities
```

## 🏗️ 演进路线

项目目前处于早期阶段。下面的路线图代表我们希望逐步建立的能力方向，并不意味着所有模块已经完成。

### Phase 1 — Agent Runtime + Harness Kernel

先把 AI Agent 的基础运行环境做扎实：

#### Runtime Core

- [ ] Agent 生命周期
- [ ] 异步执行引擎
- [ ] 事件系统与任务调度
- [ ] 状态管理与检查点
- [ ] 执行日志与可观测性

#### Harness Kernel

- [ ] 目标解析与任务规划
- [ ] Agent 编排与路由
- [ ] 上下文管理
- [ ] 权限与策略系统
- [ ] 评估、重试与自我修正

#### Provider & Developer Platform

- [ ] 统一模型 Provider 接口
- [ ] Agent SDK
- [ ] Plugin / Skill 系统
- [ ] Tool 接口与外部系统连接
- [ ] 本地开发与部署

### Phase 2 — Intelligence & Capability Layer

让 Agent 不只会执行单次任务，还能积累经验、理解环境并调用更丰富的能力：

- [ ] 长期记忆
- [ ] 知识库与知识图谱
- [ ] 多模态输入输出
- [ ] Skill Marketplace
- [ ] 工作流模板与可复用 Agent
- [ ] 更细粒度的评估与成本控制

### Phase 3 — AI-native Organization

当运行时、记忆和能力层逐渐成熟，AI OS 将进一步支持由多个 Agent 组成的数字组织：

- [ ] Multi-Agent Organization
- [ ] 角色、职责与协作协议
- [ ] 长周期自主工作流
- [ ] 人机协同与审批机制
- [ ] 面向组织的知识与经验沉淀
- [ ] 在边界和规则内持续改进

## 🤝 如何参与

AI OS 需要的不只是代码，也需要对未来工作方式的共同想象。

- **AI Infrastructure Developers**：运行时、调度、分布式系统和可靠性
- **AI Researchers**：Agent 架构、推理、记忆、评估和学习机制
- **Developers**：Provider、Plugin、Skill、Tool 和外部系统集成
- **Product Designers**：人机协作、工作流和复杂系统的使用体验
- **Everyone**：想法、讨论、文档、测试和真实场景

如果你也认为 AI 的下一步不只是生成更多内容，而是更可靠地完成真实目标，欢迎一起把这层基础设施做出来。

## 🌟 长期愿景

我们不是在创建又一个只能回答问题的 Agent 应用，也不希望创建一个把开发者锁在单一模型生态中的框架。

我们希望 AI OS 最终成为 AI 原生计算时代的基础层：人类表达目标，AI OS 组织能力，Agent 代表不同角色协作，工具和系统负责执行，评估与反馈让结果越来越可靠。

```text
Human Goals
     ↓
AI Operating System
     ↓
Agents · Models · Memory · Skills
     ↓
Tools · Organizations · Real-world Systems
     ↓
Achieved Outcomes
```

这是一条从 **Answer Generation** 走向 **Goal Achievement** 的路，也是一项需要长期建设的开放工程。

## License

本项目采用 [Apache License 2.0](LICENSE) 开源。

---

# English

## An Open System Kernel for Agent-native Computing

> Turn models into capabilities, agents into organizations, and intent into outcomes.

## What We Are Building

AI OS is a long-term open-source project to build an operating-system-like foundation for AI agents. It sits between **human intent, model intelligence, agent collaboration, tools, data, and real-world execution**—making them composable, observable, recoverable, and capable of improvement.

It is not a chat interface, and it is not another framework that simply chains a few model APIs together. The deeper question is:

When an agent has to decompose a complex goal, use tools, remember previous work, collaborate with other agents, and take responsibility for the result, what coordinates the whole process?

AI OS is an attempt to build that coordination layer.

## 🌌 Why an AI Operating System

Most AI today lives inside one-off conversations and isolated applications. A model can write code, summarize research, or draft a plan. The difficult part starts after the answer: how should the goal be broken down, how should permissions be enforced, where should state live, what happens when a step fails, how do we verify the result, and how can several agents work as a coherent team?

Models are also changing faster than applications can be rewritten. The best model for reasoning today may be replaced tomorrow by one that is faster, cheaper, more private, or better at a specific domain. Applications should not have to be rebuilt whenever the model changes, and agents should not be locked into one provider's API.

AI OS aims to provide a stable system layer beneath that change: models can be replaced, capabilities can be composed, and agents can grow from isolated scripts into digital teams that get real work done.

## 🌱 The Future We Want to Enable

Imagine giving the system a goal such as:

> “Understand this codebase, find its performance bottlenecks, propose improvements, implement them, and prove with tests that existing behavior still works.”

AI OS should be able to coordinate a group of agents: one understands the code, another investigates the bottleneck, another implements and tests the change, and another reviews the result. They can use different models, share the right context, call tools within explicit permissions, and leave behind a clear record of state and failure when something goes wrong.

The same foundation could support research, product design, business operations, and personal workflows. The applications will vary; the underlying primitives—goals, capabilities, memory, coordination, and verification—can remain shared.

```text
Human Intent
      │
      ▼
┌─────────────────────────┐
│       Harness Kernel     │  goals, context, policy, evaluation, collaboration
└─────────────────────────┘
      │
      ▼
┌─────────────────────────┐
│       Agent Runtime      │  lifecycle, state, events, execution
└─────────────────────────┘
      │
      ▼
Models · Memory · Tools · Data · External Systems
      │
      ▼
Verified Outcomes
```

AI OS does not try to replace models. It gives their capabilities a system in which they can operate continuously and responsibly.

## 🧩 Core Components

### Harness Kernel

The control plane of AI OS. It turns an ambiguous goal into an executable and traceable workflow:

- Goal understanding and task decomposition
- Agent creation, routing, and collaboration
- Context assembly, filtering, and compression
- Tool, data, and execution permissions
- Result verification, error detection, and self-correction
- Workflow state, events, and observability

### Agent Runtime

The execution environment for agents, similar to a process runtime in a traditional operating system:

- Agent lifecycle management
- Asynchronous execution and scheduling
- State, events, and checkpoints
- Agent-to-agent communication
- Failure recovery and retries
- Execution history and runtime inspection

### Model & Provider Layer

Models should behave like selectable compute resources. AI OS will connect cloud, open-weight, and local models through a common Provider interface, with routing based on task difficulty, latency, cost, privacy, and context requirements.

### Tools, Skills & External Systems

An agent's value is not limited to producing an answer. Tools and Skills will be the capability units of AI OS, connecting agents to code repositories, filesystems, databases, browsers, enterprise services, robots, and other real-world systems.

### Memory, Context & Knowledge

Conversation context is not the same as memory. AI OS needs to distinguish short-term task state, long-term memory, project knowledge, and organizational experience, giving agents the right information at the right moment instead of placing everything into one prompt.

## 🌍 An Open Model Ecosystem

AI OS is model-agnostic by design. Choosing a model should be like choosing a compute resource: the task should drive the choice, not the infrastructure.

Our goal is to connect a diverse model ecosystem through clear and extensible adapters, including but not limited to:

### Global Commercial Models

- OpenAI Models
- Anthropic Claude Models
- Google Gemini Models

### Chinese Model Ecosystem

- DeepSeek Models
- Qwen Models（通义千问）
- Moonshot / Kimi Models
- Zhipu / GLM Models
- Baichuan Models
- MiniMax Models
- Yi / 01.AI Models
- Doubao and other Chinese model services

### Open and Local Models

- Llama Models
- Mistral Models
- Gemma Models
- Qwen open-weight models
- DeepSeek open-weight models
- Other self-hostable open-source models

These models will not be hard-coded into the kernel. They will connect through Providers, capability descriptions, and routing policies. One agent may choose different models for different tasks, and several models may work together on the same goal:

- A stronger reasoning model for complex planning
- A coding-specialized model for implementation
- A long-context model for large-scale information work
- A fast and economical model for frequent low-risk tasks
- A local or private model for sensitive data

We do not expect the future to have one “best model.” We expect a network of models, tools, and agents—and an operating system that lets them work together.

```text
One Operating System
Many Models
Composable Agents
Open Capabilities
```

## 🏗️ Roadmap

The project is at an early stage. This roadmap describes the direction we want to build toward; it does not imply that every module is already implemented.

### Phase 1 — Agent Runtime + Harness Kernel

Build a dependable execution foundation for AI agents:

#### Runtime Core

- [ ] Agent lifecycle
- [ ] Async execution engine
- [ ] Event system and task scheduler
- [ ] State management and checkpoints
- [ ] Execution logs and observability

#### Harness Kernel

- [ ] Goal parsing and task planning
- [ ] Agent orchestration and routing
- [ ] Context management
- [ ] Permission and policy system
- [ ] Evaluation, retries, and self-correction

#### Provider & Developer Platform

- [ ] Unified model Provider interface
- [ ] Agent SDK
- [ ] Plugin / Skill system
- [ ] Tool interfaces and external integrations
- [ ] Local development and deployment

### Phase 2 — Intelligence & Capability Layer

Help agents understand their environment, accumulate experience, and use richer capabilities:

- [ ] Long-term memory
- [ ] Knowledge bases and knowledge graphs
- [ ] Multimodal input and output
- [ ] Skill Marketplace
- [ ] Reusable workflow templates and agents
- [ ] Finer-grained evaluation and cost control

### Phase 3 — AI-native Organization

As the runtime, memory, and capability layers mature, AI OS can support digital organizations made of many specialized agents:

- [ ] Multi-Agent Organization
- [ ] Roles, responsibilities, and collaboration protocols
- [ ] Long-running autonomous workflows
- [ ] Human-in-the-loop approvals
- [ ] Organizational knowledge and experience
- [ ] Continuous improvement within explicit boundaries

## 🤝 Join Us

AI OS needs more than code. It needs a shared imagination for how work may be organized in an AI-native world.

- **AI Infrastructure Developers** — runtimes, scheduling, distributed systems, and reliability
- **AI Researchers** — agent architecture, reasoning, memory, evaluation, and learning
- **Developers** — Providers, Plugins, Skills, Tools, and integrations
- **Product Designers** — human-agent collaboration and complex workflow experiences
- **Everyone** — ideas, discussions, documentation, testing, and real-world use cases

If you believe the next step for AI is not just generating more content, but completing real goals more reliably, we would love to build this foundation with you.

## 🌟 Long-term Vision

We are not trying to build another agent application that only answers questions, nor another framework that locks developers into a single model ecosystem.

We want AI OS to become a foundation layer for the AI-native computing era: people express goals, AI OS organizes capabilities, agents collaborate as different roles, tools and systems carry out the work, and evaluation and feedback make the outcomes more reliable over time.

```text
Human Goals
     ↓
AI Operating System
     ↓
Agents · Models · Memory · Skills
     ↓
Tools · Organizations · Real-world Systems
     ↓
Achieved Outcomes
```

It is a path from **Answer Generation** to **Goal Achievement**, and an open engineering effort that will take time to build well.

## License

This project is released under the [Apache License 2.0](LICENSE).
