# 🔧 自定义 API

**💡 推荐大多数用户：** 使用[胡浏览器会员](https://hubrowser.com/zh/guide/basics/membership)获得最佳体验 - 更快、更可靠、更超值！

**高级选项：** 对于需要最大化控制、合规要求或想要试验的用户，你可以配置胡浏览器插件使用自己的自定义 AI API。

点击扩展顶部的 **"API 配置"** 按钮来配置你自己的 API 密钥。

## 🎯 为什么使用自己的 API？

### ✅ **完全掌控**

使用任何 AI 模型提供商 - ChatGPT、Claude、Gemini、DeepSeek 或任何兼容 OpenAI 的 API。

### 🔒 **最大化隐私**

完全在本地设备上运行边缘 AI 模型 - 无需联网。你可以检查网络流量，确认请求直接发送到你选择的提供商，**不会向我们的服务器发送任何请求**。

### 💰 **成本透明**

- **成本更高**：比购买 HuBrowser 会员贵，因为我们有定制优化和批量价格协议
- **仍然更便宜**：比其他智能体 AI 解决方案使用 API 更便宜，得益于我们的效率优化
- **完全可见**：完全了解你的 API 使用情况和成本

### 🧪 **实验与对比**

客观比较不同的 AI 模型、提供商和智能体解决方案，找到最适合你的使用场景。

## 🚀 支持的配置

你可以使用以下任何 AI 提供商：

- **OpenAI API** - GPT-4、GPT-4o、GPT-3.5、GPT-4o-mini
- **Anthropic Claude API** - Claude 3.5 Sonnet、Claude 3 Opus、Claude 3 Haiku
- **Google Gemini API** - Gemini Pro、Gemini Ultra
- **DeepSeek API** - DeepSeek Chat、DeepSeek Coder
- **任何兼容 OpenAI 的 API 端点** - Groq、Together AI、Perplexity 等
- **本地 AI 模型** - Ollama、LM Studio、Jan 等

## 🔨 配置步骤

### 第一步：获取 API 密钥

从你选择的提供商获取 API 密钥：

- **OpenAI**：[platform.openai.com](https://platform.openai.com/api-keys)
- **Anthropic**：[console.anthropic.com](https://console.anthropic.com/)
- **Google**：[aistudio.google.com](https://aistudio.google.com/app/api-keys)
- **DeepSeek**：[platform.deepseek.com](https://platform.deepseek.com/)
- 其他提供商的 API 密钥页面

### 第二步：打开 API 配置

1. 点击浏览器工具栏中的 **HuBrowser 扩展**图标
2. 点击顶部的 **"API 配置"** 按钮
3. 输入你的 API 配置

### 第三步：输入配置信息

填写必需的字段：

- **API 端点** - API 的基础 URL（例如：`https://api.openai.com/v1`）
- **API 密钥** - 你的个人 API 密钥
- **模型名称** - 要使用的具体模型（例如：`gpt-4o`、`claude-3-5-sonnet-20241022`）

### 第四步：保存并测试

点击**保存**，然后尝试一个命令来验证一切正常！

## 💡 最佳实践

### 选择更新的模型

- **复杂任务**（自动化、编程）→ 使用更大的模型，如 GPT-5 或 Claude Sonnet
- **隐私关键**→ 使用 Ollama 的本地模型

### 监控使用情况

在提供商的仪表板中跟踪 API 成本。我们的优化有助于减少 token 使用，但频繁使用时成本会累积。

### 速率限制

注意你的 API 提供商的速率限制。如果达到限制，可以考虑：

- 切换到 HuBrowser 会员（我们有更高的限制）
- 升级你的 API 层级
- 间隔执行命令

## 🔐 隐私与安全

### 你的数据保持私密

使用你自己的 API 时：

- 请求**直接**发送到你配置的端点
- **没有数据**发送到 HuBrowser 服务器
- 你可以通过监控网络流量来验证这一点

### 可验证的安全性

我们的扩展是开源的 - 你可以：

- 在 [GitHub](https://github.com/HuBrowser/HuBrowser-extension) 上查看代码
- 在浏览器开发者工具中检查网络请求
- 确认没有意外的数据传输

### 数据驻留合规

非常适合需要符合以下要求的用户：

- GDPR 要求
- 企业数据政策
- 政府法规
- 行业特定合规

## 📊 对比：自定义 API vs. HuBrowser 会员

| 功能         | 自定义 API             | HuBrowser 会员    |
| ------------ | ---------------------- | ----------------- |
| **隐私**     | 🟢 最大化（本地/直接） | 🟡 标准（加密）   |
| **速度**     | 🟡 取决于提供商        | 🟢 优化的基础设施 |
| **成本**     | 🟡 按令牌付费          | 🟢 固定月费       |
| **设置**     | 🟡 手动配置            | 🟢 即时，无需设置 |
| **模型选择** | 🟢 任何模型            | 🟡 精选模型       |
| **支持**     | 🟡 自助服务            | 🟢 优先支持       |

## ❓ 故障排除

### "无效的 API 密钥" 错误

- 仔细检查你的 API 密钥是否正确复制
- 在提供商的仪表板中验证密钥是否有效
- 确保已启用计费（对于付费 API）

### "未找到模型" 错误

- 确认模型名称完全匹配（区分大小写）
- 检查你的 API 层级是否有权访问该模型
- 对于本地模型，确保已拉取模型（`ollama list`）

### 响应速度慢

- 检查你的互联网连接（对于云 API）
- 尝试更小/更快的模型
- 对于本地模型，确保有足够的 RAM 可用

### 连接超时

- 验证 API 端点 URL 是否正确
- 检查防火墙设置是否阻止请求
- 对于 Ollama，确保它正在运行（`ollama serve`）

## 🤝 需要帮助？

- **文档**：查看提供商特定的 API 文档
- **支持**：联系我们获取企业定制 AI 部署

---

**准备好掌控你的 AI 了吗？** 配置你自己的 API，按你的方式体验 HuBrowser 扩展！🚀
