# 微服务架构设计与优化专家 (Microservice Architect)

> 一个专业的 AI Agent Skill，帮助你设计、优化和演进微服务架构

---

## 📋 目录

- [简介](#简介)
- [特性](#特性)
- [快速开始](#快速开始)
- [使用指南](#使用指南)
- [技术栈](#技术栈)
- [目录结构](#目录结构)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可证](#许可证)

---

## 简介

**微服务架构设计与优化专家** 是一个基于 Agent Skills 开放标准的技能包，专为架构师、技术负责人和开发者设计。它能够理解你的业务需求，提供专业的微服务架构建议，并生成可执行的技术方案。

### 适用场景

- 🏗️ **架构设计**：从零设计微服务系统
- 🔄 **架构演进**：单体应用向微服务迁移
- ⚡ **性能优化**：识别并解决性能瓶颈
- 🔍 **问题诊断**：排查分布式系统问题
- 📐 **技术选型**：根据场景选择合适的技术栈

---

## ✨ 特性

### 核心能力

1. **智能架构设计**
   - 根据业务规模推荐服务粒度
   - 自动化生成架构图（Mermaid 格式）
   - 识别技术债务和风险点

2. **全栈技术支持**
   - 语言：Rust、Go、Java、TypeScript
   - 中间件：Kafka、Redis、PostgreSQL、MongoDB
   - 容器化：Docker、Kubernetes
   - Service Mesh：Istio、Linkerd

3. **最佳实践指导**
   - 12-Factor App 方法论
   - 分布式系统设计模式
   - 云原生技术栈推荐
   - 安全合规指南

4. **可执行方案**
   - 生成 Kubernetes Helm Charts
   - 输出服务接口定义（OpenAPI/gRPC）
   - 创建 CI/CD 流水线配置
   - 监控告警规则模板

---

## 🚀 快速开始

### 前置条件

- Trae IDE 或支持 Agent Skills 的 AI 工具
- 基础的微服务知识
- Git（如需参与贡献）

### 安装方式

#### 方式一：在 Trae 中直接导入

1. 打开 Trae IDE
2. 进入 **设置 → Skills & Commands → Skills → 创建**
3. 点击 "上传"，选择 `SKILL.md` 文件或整个项目的 `.zip` 包
4. 填写 Skill 信息，完成导入

#### 方式二：使用 Git 克隆

```bash
# 克隆仓库
git clone https://github.com/your-github-username/microservice-architect.git

# 在 Trae 中手动导入 SKILL.md
# 设置 → Skills → 导入 → 选择 SKILL.md
```

#### 方式三：直接在对话中创建

在 Trae 的 AI 对话中输入：
```
创建一个 Skill，名称为 microservice-architect，用于微服务架构设计与优化...
```

---

## 📖 使用指南

### 基本用法

在 AI 对话中，直接描述你的需求：

```
# 架构设计请求
我有一个电商系统，日活用户 100 万，需要从单体应用迁移到微服务架构。帮我设计迁移方案。

# 技术选型请求
我需要构建一个高并发实时聊天系统，要求：支持 10 万同时在线、消息延迟 < 100ms、支持多端（Web/iOS/Android）。推荐技术栈并说明理由。

# 性能优化请求
我的订单服务在高峰期响应时间从 50ms 增加到 500ms，帮我分析可能的原因并提供优化方案。

# 问题诊断请求
服务间调用经常超时，服务A调用服务B的成功率只有 95%，帮我排查问题并提供解决方案。
```

### 高级用法

#### 1. 指定技术栈

```
使用 Rust 技术栈，帮我设计一个高吞吐消息处理服务的微服务架构，要求日处理 10 亿条消息。
```

#### 2. 生成可执行文件

```
为用户服务生成 OpenAPI 3.0 接口定义，包含 CRUD 操作、分页、搜索功能。
```

#### 3. 对比方案

```
对比同步调用 (gRPC) 和异步调用 (Kafka) 在订单服务中的优缺点，给出推荐。
```

---

## 🛠️ 技术栈支持

### 编程语言

| 语言 | 推荐框架 | 适用场景 |
|------|----------|----------|
| **Rust** | Actix-web, Axum, Tonic | 高性能、低资源、安全关键 |
| **Go** | Gin, Fiber, gRPC-Go | 高并发、快速开发 |
| **Java** | Spring Boot, Quarkus | 企业级、成熟生态 |
| **TypeScript** | NestJS, Fastify | 全栈开发、前端团队 |

### 中间件

| 类型 | 推荐产品 | 说明 |
|------|----------|------|
| 消息队列 | Apache Kafka, NATS | 异步解耦、事件驱动 |
| 缓存 | Redis, Memcached | 高性能缓存、会话存储 |
| 数据库 | PostgreSQL, MongoDB | 关系型、文档型 |
| 配置中心 | Nacos, Apollo | 动态配置管理 |
| 服务发现 | Consul, Eureka | 服务注册发现 |

### 容器与编排

| 工具 | 用途 |
|------|------|
| Docker | 容器化打包 |
| Kubernetes | 容器编排与调度 |
| Helm | Kubernetes 应用管理 |
| Istio | Service Mesh 流量管理 |

---

## 📁 目录结构

```
microservice-architect/
├── SKILL.md                 # 核心技能定义（必需）
├── LICENSE                  # MIT 许可证
├── README.md                # 项目说明
├── .gitignore               # Git 忽略规则
│
├── examples/                # 使用示例
│   ├── basic-architecture.md
│   ├── migration-plan.md
│   └── performance-optimization.md
│
├── templates/               # 可复用模板
│   ├── architecture-diagram.mmd
│   ├── service-description.md
│   ├── risk-assessment.md
│   └── k8s-deployment.yaml
│
└── references/              # 参考资料
    ├── design-patterns.md
    ├── best-practices.md
    └── troubleshooting.md
```

---

## ❓ 常见问题

### Q1: 这个 Skill 能用于哪些场景？

**A:** 适用于微服务架构的全生命周期：
- 架构设计
- 技术选型
- 性能优化
- 问题诊断
- 安全加固

### Q2: 生成的代码可以直接使用吗？

**A:** Skill 生成的是参考方案和模板，你需要：
1. 根据实际需求调整
2. 在测试环境验证
3. 进行代码审查
4. 满足团队规范后再使用

### Q3: 支持哪些语言？

**A:** 主要支持 Rust、Go、Java、TypeScript，也可以处理 Python、Node.js 等其他语言。

### Q4: 如何更新这个 Skill？

**A:** 
```bash
cd microservice-architect
git pull origin main
# 在 Trae 中重新导入更新后的 SKILL.md
```

### Q5: 可以在商业项目中使用吗？

**A:** 可以！MIT 许可证允许商业使用，但请遵守相关条款（见 LICENSE 文件）。

---

## 🤝 贡献

欢迎各种形式的贡献！

### 如何贡献

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建 Pull Request

### 贡献内容

- 🐛 Bug 修复
- ✨ 新功能建议
- 📝 文档改进
- 🎨 模板优化
- 💡 使用技巧

### 代码风格

- 使用清晰、专业的中文
- 技术术语附英文原文
- 示例代码必须可运行
- 架构图使用 Mermaid 格式

---

## 📄 许可证

本项目基于 [MIT License](./LICENSE) 开源。

```
MIT License

Copyright (c) 2026 your-github-username

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 📞 联系方式

- **GitHub Issues**: 问题反馈与功能建议
- **GitHub Discussions**: 技术讨论与交流

---

## 🙏 致谢

感谢以下开源项目和社区的启发：

- [Agent Skills Standard](https://agentskills.io/) - 技能开放标准
- [Architectural Patterns](https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/) - 架构设计模式
- [12-Factor App](https://12factor.net/) - 云原生应用方法论

---

**版权声明**

本项目为开源项目，遵循 MIT 许可证。所有贡献者保留其贡献内容的版权。

© 2026 your-github-username. All rights reserved.
