# 🤝 贡献指南

> 欢迎参与本项目，让我们一起打造更好的微服务架构助手！

## 📜 行为准则

### 基本原则

1. **尊重他人** - 友善对待所有贡献者
2. **建设性讨论** - 聚焦问题，不做人身攻击
3. **接受批评** - 虚心接受合理的建议
4. **关注社区** - 为社区创造价值

### 禁止行为

- 歧视性言论或行为
- 骚扰或威胁
- 发布个人隐私信息
- 恶意代码或后门

## 🚀 开始贡献

### 环境准备

```bash
# Fork 仓库
# 访问 https://gitee.com/Archive_Tom/skill-microservice-architect
# 点击右上角 "Fork" 按钮

# 克隆您的 Fork
git clone https://gitee.com/your-username/skill-microservice-architect.git
cd skill-microservice-architect

# 添加上游仓库
git remote add upstream https://gitee.com/Archive_Tom/skill-microservice-architect.git
```

### 工作流程

1. **同步上游**
   ```bash
   git fetch upstream
   git checkout main
   git merge upstream/main
   ```

2. **创建分支**
   ```bash
   # 功能分支
   git checkout -b feature/add-xxx
   
   # 修复分支
   git checkout -b fix/resolve-xxx
   
   # 文档分支
   git checkout -b docs/update-xxx
   ```

3. **提交更改**
   ```bash
   # 检查更改
   git status
   git diff
   
   # 提交
   git add .
   git commit -m "feat: 添加新功能 xxx"
   ```

4. **推送分支**
   ```bash
   git push origin feature/add-xxx
   ```

5. **创建 Pull Request**
   - 到 Gitee/GitHub 您的仓库
   - 点击 "Pull Request" 或 "合并请求"
   - 填写 PR 描述

### Commit 规范

使用 Conventional Commits 规范：

| 类型 | 说明 | 示例 |
|------|------|------|
| `feat` | 新功能 | `feat: 添加 Kubernetes 模板` |
| `fix` | Bug 修复 | `fix: 修复配置解析错误` |
| `docs` | 文档更新 | `docs: 更新使用说明` |
| `style` | 代码风格 | `style: 格式化 YAML` |
| `refactor` | 重构 | `refactor: 优化架构` |
| `perf` | 性能优化 | `perf: 减少模板体积` |
| `test` | 测试 | `test: 添加单元测试` |
| `chore` | 杂项 | `chore: 更新依赖` |

### PR 模板

```markdown
## 📋 PR 描述

### 改动类型
- [ ] 新功能 (feat)
- [ ] Bug 修复 (fix)
- [ ] 文档 (docs)
- [ ] 重构 (refactor)
- [ ] 其他

### 改动说明
清晰描述您的改动...

### 测试情况
- [ ] 已测试
- [ ] 未测试（说明原因）

### 截图/示例
（如适用）

### 关联 Issue
（如适用，关联相关 Issue）
```

## 📝 贡献方向

### 高优先级

- 🔴 **新的架构模式** - 添加更多微服务设计模式
- 🔴 **性能优化模板** - 实用的性能调优方案
- 🔴 **云服务集成** - AWS/阿里云/腾讯云配置

### 中优先级

- 🟡 **案例研究** - 真实场景的架构设计
- 🟡 **教程文章** - 详细的使用教程
- 🟡 **最佳实践** - 行业标准实践指南

### 低优先级

- 🟢 **文档优化** - 改进现有文档
- 🟢 **翻译支持** - 多语言文档

## 🎯 贡献奖励

### 贡献者身份

- 所有贡献者会被添加到 README 致谢列表
- 活跃贡献者会获得社区认可
- 重大贡献者可能成为 Maintainer

### 激励机制

- 🔥 月度优秀贡献者推荐
- ⭐ 优先查看贡献者的建议
- 📢 在技术社区分享贡献者经验

## ❓ 常见问题

### Q: 我不是专家能贡献吗？
A: 当然！任何形式的贡献都受欢迎，包括文档、测试、反馈等。

### Q: 贡献需要什么技能？
A: 基础的 Git 使用，以及对微服务架构的基本了解即可。

### Q: 我能分享自己公司的架构吗？
A: 可以！但请确保不包含敏感信息，并获得公司授权。

---

<p align="center">
  <strong>感谢每一位贡献者！💖</strong><br>
  <em>© 2026 Archive_Tom. All Rights Reserved.</em>
</p>
