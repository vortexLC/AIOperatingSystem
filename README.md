# AI Operating System (AI OS)

## Building the Open Source Kernel for the Next Generation AI Operating System

[中文](#中文) | [English](#english)

---

# 中文

## 构建下一代 AI 操作系统的开源内核

> 从 Agent Runtime + Harness Kernel 开始，构建未来 AI 原生计算基础设施。

## 🌌 项目愿景

人工智能正在经历一次架构迁移：

```text
Chatbot
  ↓
AI Assistant
  ↓
AI Agent
  ↓
Multi-Agent System
  ↓
Autonomous AI Organization
```

未来 AI 不只是一个模型，而会成为：

- 软件开发组织
- 科研组织
- 企业运营系统
- 自动化数字公司

但是目前仍缺少一个核心基础设施：

> 一个能够管理 AI Agent 生命周期、协作、记忆、工具和自我优化的系统内核。

AI OS 的目标是：

**从 Agent Runtime + Harness Kernel 开始，逐步构建完整的 AI Operating System。**

## 🏗️ 技术路线

### Phase 1 — Agent Runtime + Harness Kernel

#### 构建 AI OS Kernel

第一阶段专注于打造 AI Agent 的基础运行环境，不做 Agent 应用，不做聊天界面，只做 Kernel。

```text
                 Foundation Models
                          │
                          ▼
                 ┌─────────────────┐
                 │  Harness Kernel │
                 └─────────────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │  Agent Runtime  │
                 └─────────────────┘
                          │
                          ▼
              Tools / Memory / Environment
```

#### Agent Runtime

负责 Agent 的基础执行能力：

- Agent 生命周期管理
- Task Execution
- Agent State
- Event Loop
- Agent Communication
- Scheduling

它类似于操作系统中的 **Process Runtime**。

#### Harness Kernel

AI OS 的核心控制层，负责：

**Task Management**

- Goal decomposition
- Task planning
- Workflow execution

**Agent Orchestration**

- Agent creation
- Agent routing
- Agent collaboration

**Context Management**

- Context assembly
- Information filtering
- Prompt optimization

**Permission System**

- Tool access control
- Data access control
- Execution policy

**Evaluation Loop**

- Result verification
- Error detection
- Self-correction

它类似于 **Linux Kernel + Distributed System Controller**。

### Phase 1 Roadmap

#### Runtime Core

- [ ] Agent lifecycle
- [ ] Async execution engine
- [ ] Event system
- [ ] Task scheduler

#### Harness Kernel

- [ ] Task planner
- [ ] Agent orchestrator
- [ ] Context manager
- [ ] Permission manager
- [ ] Evaluation loop

#### Developer Framework

- [ ] Agent SDK
- [ ] Plugin system
- [ ] Tool interface
- [ ] Local deployment

### Phase 2 — AI Operating System

#### 从 Kernel 到完整 AI OS

第二阶段将构建完整的 AI 原生操作系统：

```text
                         Human Intent
                              │
                              ▼
                    ┌──────────────────┐
                    │  AI Operating System │
                    └──────────────────┘
                              │
                              ▼
                             Agents
                              │
                              ▼
                    Tools + External Systems
```

目标架构：

```text
┌─────────────────────────────────────────────┐
│ Cognitive Layer     Foundation Models       │
├─────────────────────────────────────────────┤
│ Kernel Layer        Agent Runtime           │
│                     Harness Kernel          │
├─────────────────────────────────────────────┤
│ Intelligence Layer  Memory                  │
│                     Knowledge Graph         │
│                     Learning System         │
├─────────────────────────────────────────────┤
│ Capability Layer    Tools / Skills          │
│                     External Systems        │
├─────────────────────────────────────────────┤
│ Organization Layer  Multi-Agent Organization│
│                     Autonomous Workflow    │
└─────────────────────────────────────────────┘
```

长期目标包括：

- Long-term Memory
- Knowledge Graph
- Learning System
- Skill Marketplace
- Multi-Agent Organization
- Autonomous Workflow

## AI OS 最终目标

```text
Human Goal
    ↓
AI OS
    ↓
AI Agents
    ↓
Tools + Systems
    ↓
Real World Execution
```

让 AI 从 **Answer Generation** 进化到 **Goal Achievement**。

## 🌍 开放生态

AI OS 不绑定任何模型，目标是支持：

- OpenAI Models
- Anthropic Models
- Google Models
- Open Source Models
- Local Models

```text
One AI OS
Many Models
Unlimited Agents
```

## 🤝 如何参与

### AI Infrastructure Developers

- Runtime Engine
- Distributed Architecture
- Scheduling

### AI Researchers

- Agent Architecture
- Reasoning
- Memory
- Evaluation

### Developers

- Plugins
- Tools
- Integrations

### Everyone

- Ideas
- Discussions
- Documentation
- Testing

## 🌟 长期愿景

我们不是在创建：

> Another Agent Framework

我们希望创建：

> The Kernel and Operating System for the AI-native computing era.

未来：

```text
Application
    ↓
AI Agents
    ↓
AI Operating System
    ↓
Infrastructure
```

---

# English

## Building the Open Source Kernel for the Next Generation AI Operating System

> Starting from Agent Runtime + Harness Kernel, building the foundation of AI-native computing.

## 🌌 Vision

AI is evolving:

```text
Chatbot
  ↓
AI Assistant
  ↓
AI Agent
  ↓
Multi-Agent System
  ↓
Autonomous AI Organization
```

Future AI will become:

- Software engineering teams
- Research organizations
- Business operation systems
- Autonomous digital companies

However, AI still lacks a core infrastructure:

> A system kernel that manages agent lifecycle, collaboration, memory, tools, and continuous improvement.

AI OS starts from **Agent Runtime + Harness Kernel** and evolves into a complete AI Operating System.

## 🏗 Roadmap

### Phase 1 — Agent Runtime + Harness Kernel

#### Build the Kernel of AI Operating System

Phase 1 focuses on the foundational execution environment for AI agents. No agent applications and no chat interface—only the Kernel.

```text
                 Foundation Models
                          │
                          ▼
                 ┌─────────────────┐
                 │  Harness Kernel │
                 └─────────────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │  Agent Runtime  │
                 └─────────────────┘
                          │
                          ▼
              Tools / Memory / Environment
```

#### Agent Runtime

Responsibilities:

- Agent lifecycle
- Task execution
- State management
- Event loop
- Agent communication
- Scheduling

#### Harness Kernel

The control plane of AI OS.

Responsibilities:

**Task Management**

- Goal decomposition
- Planning
- Workflow execution

**Agent Orchestration**

- Agent creation
- Agent routing
- Collaboration

**Context Management**

- Context assembly
- Information selection
- Prompt optimization

**Permission System**

- Tool permissions
- Data permissions
- Execution policies

**Evaluation Loop**

- Result verification
- Error detection
- Self-correction

### Phase 1 Roadmap

#### Runtime Core

- [ ] Agent lifecycle
- [ ] Async execution engine
- [ ] Event system
- [ ] Task scheduler

#### Harness Kernel

- [ ] Task planner
- [ ] Agent orchestrator
- [ ] Context manager
- [ ] Permission manager
- [ ] Evaluation loop

#### Developer Platform

- [ ] Agent SDK
- [ ] Plugin system
- [ ] Tool interface
- [ ] Local deployment

### Phase 2 — AI Operating System

#### Build the Complete AI-native Operating System

Phase 2 expands the Kernel into a complete AI-native operating system.

```text
Human Intent
    ↓
AI Operating System
    ↓
Agents
    ↓
Tools + External Systems
```

Target capabilities:

- Long-term Memory
- Knowledge Graph
- Learning System
- Skill Marketplace
- Multi-Agent Organization
- Autonomous Workflow

## 🌍 Open Ecosystem

AI OS is model-independent and aims to support:

- OpenAI
- Anthropic
- Google
- Open-source models
- Local models

```text
One AI OS
Many Models
Unlimited Agents
```

## 🤝 Join Us

Contributors welcome:

- AI Infrastructure Engineers
- Researchers
- Developers
- Product Designers

Help us build:

> The foundation layer of the AI-native computing era.

## License

TBD
