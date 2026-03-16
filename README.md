# 在 VSCode 中使用 Claude Opus 4.6 模型

> 我在 VSCode 里面能用 Claude Opus 4.6 模型吗？

**可以。** Claude Opus 4.6 已正式上线（GA），可通过 GitHub Copilot 的模型选择器在 VSCode 中直接使用。

---

## 前提条件

| 条件 | 说明 |
|------|------|
| **VSCode 版本** | 建议 1.109 或更高版本 |
| **GitHub Copilot 扩展** | 需安装最新版 GitHub Copilot 扩展 |
| **订阅计划** | 需要以下任一订阅：Copilot Pro、Copilot Pro+、Copilot Business 或 Copilot Enterprise |
| **组织/企业设置** | 如为企业或组织用户，管理员需在 Copilot 设置中启用 Claude Opus 4.6 策略 |

---

## 使用步骤

### 1. 安装或更新 GitHub Copilot 扩展

打开 VSCode → 扩展面板（`Ctrl+Shift+X`）→ 搜索 **GitHub Copilot** → 安装或更新至最新版本。

### 2. 确认 Claude Opus 4.6 已启用

- **个人用户**：前往 [GitHub Settings → Copilot](https://github.com/settings/copilot)，确认 Claude 模型已在模型选择器中开启。
- **组织/企业用户**：请联系管理员，在组织的 Copilot 设置中启用 Claude Opus 4.6 策略（路径：Settings → Copilot → Policies）。

### 3. 在 Copilot Chat 中选择 Claude Opus 4.6

1. 打开 Copilot Chat（快捷键 `Ctrl+Shift+I`）。
2. 点击聊天窗口顶部的 **模型选择器**（Model Picker 下拉菜单）。
3. 从列表中选择 **Claude Opus 4.6**。
4. 输入你的提示，Claude Opus 4.6 即会为你生成回答。

---

## Claude Opus 4.6 特性

- **百万级上下文窗口**：支持最多 100 万 token 的上下文（Beta），适合大型代码库。
- **增强的代码能力**：在复杂编码任务的规划和执行上有显著提升。
- **代码审查与调试**：在代码审查和调试方面表现优异。
- **多文件重构**：特别擅长大规模重构和跨文件操作。

---

## 常见问题排查

| 问题 | 解决方法 |
|------|----------|
| 模型选择器中看不到 Claude Opus 4.6 | 确认订阅计划是否符合要求；如为组织用户，请确认管理员已启用该模型策略 |
| 已启用但仍不显示 | 尝试重启 VSCode 或重新登录 GitHub 帐号，新策略可能需要一些时间生效 |
| 使用时响应缓慢 | Claude Opus 4.6 作为高级模型，推理时间可能较长，属于正常现象 |

---

## 其他使用方式

除了通过 GitHub Copilot，你还可以通过以下方式使用 Claude Opus 4.6：

- **Claude Code 扩展**：Anthropic 官方发布的 VSCode 扩展，需要 Anthropic API 密钥。
- **Anthropic API**：直接通过 API 调用。
- **云平台**：通过 Amazon Bedrock、Google Cloud Vertex AI 或 Microsoft Foundry 访问。

---

## 参考链接

- [Claude Opus 4.6 正式上线 GitHub Copilot](https://github.blog/changelog/2026-02-05-claude-opus-4-6-is-now-generally-available-for-github-copilot/)
- [Claude Opus 4.6 现已支持 Visual Studio、JetBrains 等 IDE](https://github.blog/changelog/2026-02-18-claude-opus-4-6-is-now-available-in-visual-studio-jetbrains-ides-xcode-and-eclipse/)
- [Anthropic 发布 Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6)
- [VSCode Copilot 第三方 Agent 文档](https://code.visualstudio.com/docs/copilot/agents/third-party-agents)