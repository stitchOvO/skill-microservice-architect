# 🎯 微服务架构设计与优化专家

> 一个专业的 AI Agent Skill，帮助你设计、优化和演进微服务架构

<p align="center">
  <a href="https://gitee.com/Archive_Tom/skill-microservice-architect/stargazers">
    <img src="https://gitee.com/Archive_Tom/skill-microservice-architect/badge/star.svg?theme=dark" alt="Gitee Star">
  </a>
  <a href="https://gitee.com/Archive_Tom/skill-microservice-architect">
    <img src="https://gitee.com/Archive_Tom/skill-microservice-architect/badge/fork.svg?theme=dark" alt="Gitee Fork">
  </a>
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  <img src="https://img.shields.io/badge/trae-IDE-blue" alt="Trae IDE">
  <img src="https://img.shields.io/badge/microservice-architecture-orange" alt="Architecture">
</p>

<p align="center">
  <a href="https://gitee.com/Archive_Tom">
    <img src="https://img.shields.io/badge/Author-Archive_Tom-brightgreen?logo=gitee" alt="Author">
  </a>
  <a href="https://gitee.com/Archive_Tom/skill-microservice-architect/watchers">
    <img src="https://img.shields.io/badge/watchers-active-blue" alt="Watchers">
  </a>
</p>

<p align="center">
  <strong>如果这个项目对你有帮助，请给个 ⭐ Star 支持一下！</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Gitee-推荐-orange?style=for-the-badge&logo=gitee" alt="Gitee 推荐">
  <img src="https://img.shields.io/badge/微服务架构-blue?style=for-the-badge" alt="微服务架构">
  <img src="https://img.shields.io/badge/AI-Agent-green?style=for-the-badge" alt="AI Agent">
  <img src="https://img.shields.io/badge/云原生-purple?style=for-the-badge" alt="云原生">
</p>

<p align="center">
  📦 <strong>国内下载推荐使用 Gitee</strong> ⬇️<br>
  <a href="https://gitee.com/Archive_Tom/skill-microservice-architect">👉 立即克隆</a> | 
  <a href="https://gitee.com/Archive_Tom/skill-microservice-architect/repository/archive/master.zip">📥 下载 ZIP</a>
</p>

---

## 📌 快速导航

- [✨ 项目亮点](#-项目亮点)
- [🚀 快速开始](#-快速开始)
- [📖 使用指南](#-使用指南)
- [🛠️ 技术栈](#️-技术栈)
- [📂 目录结构](#-目录结构)
- [❓ 常见问题](#-常见问题)
- [🤝 贡献](#-贡献)
- [📄 许可证与知识产权](#-许可证与知识产权)
- [💝 支持与赞助](#-支持与赞助)
- [📞 联系方式](#-联系方式)

---

## ✨ 项目亮点

### 🎯 专为架构师设计
- 🏗️ **智能架构设计** - 根据业务规模推荐服务粒度，自动生成架构图
- 🔄 **架构演进** - 从单体到微服务的完整迁移方案
- ⚡ **性能优化** - 识别瓶颈，提供可落地的优化建议
- 📐 **技术选型** - 基于场景的最佳实践推荐

### 🔧 全栈技术支持
- **语言**: Rust, Go, Java, TypeScript, Python
- **中间件**: Kafka, Redis, PostgreSQL, MongoDB
- **容器化**: Docker, Kubernetes, Helm
- **Service Mesh**: Istio, Linkerd

### 📦 开箱即用
- 内置丰富的 Mermaid 架构图模板
- 可直接使用的 Kubernetes 配置
- 完整的 CI/CD 流水线示例

---

## 🚀 快速开始

### 方式一：Gitee 下载（推荐国内用户）

```bash
# 克隆仓库
git clone https://gitee.com/Archive_Tom/skill-microservice-architect.git

# 或下载 ZIP
# 访问 https://gitee.com/Archive_Tom/skill-microservice-architect
# 点击"克隆/下载" → "下载 ZIP"
```

### 方式二：GitHub 下载

```bash
git clone https://github.com/stitchOvO/skill-microservice-architect.git
```

### 安装到 Trae

1. 打开 Trae IDE
2. 进入 **设置 → Skills & Commands → Skills → 创建**
3. 点击"上传"，选择 `SKILL.md` 文件
4. 完成导入，开始使用！

---

## 📖 使用指南

### 基础用法

在 AI 对话中描述你的需求：

```
# 架构设计
我有一个电商系统，日活100万，需要从单体迁移到微服务。帮我设计迁移方案。

# 技术选型
我要构建高并发实时聊天系统，10万同时在线，延迟<100ms。推荐技术栈。

# 性能优化
订单服务在高峰期响应从50ms增到500ms，帮我分析原因并优化。
```

### 进阶用法

```
# 指定技术栈
使用 Rust + gRPC，帮我设计日处理10亿消息的消息系统架构。

# 生成可执行配置
为用户服务生成 Kubernetes 部署配置，要求 HPA 自动扩缩容。

# 方案对比
对比 Kafka 和 RocketMQ 在订单系统中的优劣，给出推荐。
```

---

## 🛠️ 技术栈

| 分类 | 推荐技术 |
|------|----------|
| **编程语言** | Rust, Go, Java, TypeScript |
| **消息队列** | Kafka, RocketMQ, NATS |
| **数据库** | PostgreSQL, MySQL, MongoDB |
| **缓存** | Redis, Memcached |
| **容器化** | Docker, Kubernetes, Helm |
| **Service Mesh** | Istio, Linkerd |
| **监控** | Prometheus, Grafana |

---

## 📂 目录结构

```
skill-microservice-architect/
├── SKILL.md                 # 核心技能定义 ⭐
├── README.md                # 项目说明
├── LICENSE                  # MIT 许可证
├── SECURITY.md              # 安全说明
├── .gitignore
│
├── examples/                # 实战示例
│   └── basic-architecture.md
│
├── templates/               # 可复用模板
│   └── architecture-diagram.mmd
│
└── references/              # 参考资料
    └── design-patterns.md
```

---

## ❓ 常见问题

<details>
<summary><strong>Q1: 这个 Skill 适合什么人？</strong></summary>
<br>
✅ 架构师 / 技术负责人<br>
✅ 准备从单体迁移的开发者<br>
✅ 学习微服务的初级开发者<br>
✅ 需要快速产出架构方案的技术人员
</details>

<details>
<summary><strong>Q2: 生成的方案可以直接用吗？</strong></summary>
<br>
生成的是参考方案和模板，使用前需要：<br>
1. 根据实际业务调整<br>
2. 在测试环境验证<br>
3. 进行代码审查
</details>

<details>
<summary><strong>Q3: 免费吗？可以商用吗？</strong></summary>
<br>
✅ 完全免费开源<br>
✅ 可以商用（MIT 许可证）<br>
✅ 欢迎二次开发
</details>

<details>
<summary><strong>Q4: 如何更新？</strong></summary>
<br>
```bash
git pull origin main
# 在 Trae 中重新导入 SKILL.md
```
</details>

---

## 🤝 贡献

欢迎各种形式的贡献！

### 如何贡献

1. 🍴 Fork 本仓库（Gitee 或 GitHub）
2. 🌿 创建特性分支
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. ✍️ 提交更改
   ```bash
   git commit -m 'feat: 添加新功能'
   ```
4. 📤 推送分支
   ```bash
   git push origin feature/amazing-feature
   ```
5. 🎉 创建 Pull Request

### 贡献方向

- 🐛 Bug 修复
- ✨ 新功能
- 📝 文档优化
- 🎨 模板改进
- 💡 使用技巧

---

## 📄 许可证与知识产权

### 开源许可证

本项目基于 **MIT License** 开源。

```
MIT License

Copyright (c) 2026 Archive_Tom

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

### 🛡️ 知识产权声明

**© 2026 Archive_Tom. All Rights Reserved.**

#### 允许的使用

- ✅ 个人学习和研究
- ✅ 商业项目使用
- ✅ 修改和二次开发
- ✅ 分享和传播

#### 需要授权的行为

- ⚠️ 将本项目作为商业产品单独销售
- ⚠️ 去除或修改版权声明
- ⚠️ 假冒原作者的身份

#### 署名要求

使用本项目时，请保留以下信息：
- 原始版权声明
- 项目来源链接
- 作者信息

---

## � 开发路线图

### 即将推出 (Q1 2026)

- [ ] 🔌 **更多框架支持** - 适配 LangChain、CrewAI 等
- [ ] 📊 **可视化界面** - Web 版架构设计工具
- [ ] 🌐 **云服务集成** - 阿里云、腾讯云、华为云配置
- [ ] 📱 **移动端支持** - 手机端快速查询

### 进行中

- [ ] ✍️ **更多架构案例** - 微电商、金融、游戏等场景
- [ ] 🛠️ **工具链增强** - 代码生成、测试覆盖
- [ ] 📚 **学习资源** - 入门教程、进阶指南

### 已完成

- [x] ✅ 基础 SKILL 模板
- [x] ✅ Mermaid 架构图生成
- [x] ✅ Kubernetes 配置模板
- [x] ✅ 多语言支持 (中/英)
- [x] ✅ 版本管理 (CHANGELOG)

---

## �💝 支持与赞助

如果这个项目对你有帮助，欢迎：

1. ⭐ **Star** 我们的项目
   - [Gitee Stars](https://gitee.com/Archive_Tom/skill-microservice-architect/stargazers)
   - [GitHub Stars](https://github.com/stitchOvO/skill-microservice-architect)

2. 🍴 **Fork** 并参与贡献
   - [贡献指南](CONTRIBUTING.md)

3. 📢 **分享** 给你的朋友和同事

4. 💬 在评论区留下你的建议

5. 🐛 **报告 Bug** 或提出新功能建议
   - [Gitee Issues](https://gitee.com/Archive_Tom/skill-microservice-architect/issues)

你的每一个 Star 和反馈，都是我们持续迭代的动力！🚀

---

## 📈 项目数据

<p align="center">
  <img src="https://img.shields.io/badge/Gitee-Star-ff6a00?style=social&logo=gitee" alt="Gitee Star">
  <img src="https://img.shields.io/badge/Fork-项目-brightgreen?style=social" alt="Fork">
  <img src="https://img.shields.io/badge/Watch-项目-blue?style=social" alt="Watch">
</p>

<p align="center">
  <strong>📊 仓库统计数据：</strong><br>
  <img src="https://img.shields.io/badge/代码行数-正在统计-lightgrey" alt="代码行数">
  <img src="https://img.shields.io/badge/贡献者-1+-orange" alt="贡献者">
  <img src="https://img.shields.io/badge/最近更新-2026--07--30-green" alt="最近更新">
</p>

---

## 🔗 相关项目

| 项目 | 描述 | Gitee | GitHub |
|------|------|-------|--------|
| **Skill 版本** | 轻量级 Skill 格式 | [链接](https://gitee.com/Archive_Tom/skill-microservice-architect) | [链接](https://github.com/stitchOvO/skill-microservice-architect) |
| **trae-agent 版本** | 完整 Python Agent | [链接](https://gitee.com/Archive_Tom/trae-agent-microservice) | [链接](https://github.com/stitchOvO/trae-agent-microservice) |
| **OpenAgent 版本** | 标准 YAML 配置 | [链接](https://gitee.com/Archive_Tom/openagent-microservice-architect) | [链接](https://github.com/stitchOvO/openagent-microservice-architect) |

---

## 📞 联系方式

- 🐙 **Gitee**: [@Archive_Tom](https://gitee.com/Archive_Tom)
- 🐱 **GitHub**: [@stitchOvO](https://github.com/stitchOvO)
- 💬 **Issues**: 欢迎提交 Bug 和建议
- 📧 **邮箱**: 通过 Gitee/GitHub Issues 联系

---

## 🙏 致谢

感谢以下开源项目和社区的启发：

- [Agent Skills Standard](https://agentskills.io/) - 技能开放标准
- [12-Factor App](https://12factor.net/) - 云原生方法论
- [Gitee](https://gitee.com) - 优秀的代码托管平台
- [GitHub](https://github.com) - 开源社区

---

<p align="center">
  <strong>Made with ❤️ by Archive_Tom</strong><br>
  <em>Happy Coding! 🎉</em>
</p>
