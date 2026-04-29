# 📋 产品一览与核心价值

## 🚀 核心价值

以下是各产品独家功能的精选概览。

- **🌐 浏览器**
- **👤 大众用户**：一次付费，终身享受更快、更私密的上网体验。AI 时代个人数据价值持续攀升；AI 智能去广告让网页更清爽、浏览更专注。
- **⚙️ 进阶用户**：插件与多窗口支持大幅提升手机和平板的生产力；AI 自动填表、智能问答、音量增强、视频加速等功能让日常操作更便捷高效。
- **🔒 隐私敏感组织**：P2P 聊天让通信更安全。胡浏览器历经多年深度清理内核追踪代码，是目前唯一真正实现零追踪联网的渠道。
- **⚡ 网页自动化用户**：胡浏览器由浏览器内核直接控制原生自动化。其他方案均依赖十余年前谷歌用于测试的 CDP 协议——能力有限、易被检测封号，速度与稳定性均更差。
- **📱 安卓自动化用户**：胡浏览器巧妙利用浏览器联通安卓系统底层接口，是目前唯一的通用移动端自动化方案。其他方案均依赖 ADB 协议，配置繁琐，需要专用硬件或开发者权限。
- **👨‍💻 开发者**：AI 让普通人也能构建应用，但移动端分发门槛高、审核繁、抽成重。胡浏览器在移动端原生支持网页应用与插件，让开发者无需任何专项适配，即可自由、免费地向全球用户即时分发。
- **🔩 硬件用户**：作为完整操作系统，可部署于手机、平板、电脑、电视、玩具等各类硬件，带来统一体验。原生支持插件和网页应用，间接兼容安卓与 Linux 应用，并通过脚本支持 Windows 和 Mac 应用。
- **💡 自由一号离线 AI**：
- 首款支持离线运行多模态 AI 的安卓应用
- 未来专注处理信用卡等敏感数据，与云端模型形成互补
- 让隐私敏感组织能够完全离线地完成自动化工作流
- **🛡️ 中央控制器**：
- 一键安装，实时查看安卓设备上每个应用向哪些服务器发送了哪些数据
- 智能拦截大幅减少移动端 App 的广告
- 帮助企业和个人更好地管理移动设备与数据安全

> 对以上功能有任何疑问，欢迎随时咨询。

## 🏗️ 产品一览图

点击产品方块查看具体介绍。

```mermaid
flowchart TB
%% 顶层 - AI 服务
SRAI["🧠 自由一号云"]
AWS["☁️ 亚马逊云"]

%% AWS 内部
Bedrock["Amazon Bedrock<br/>AgentCore"]
Nova["Amazon Bedrock<br/>Nova"]

AWS --> Bedrock
AWS --> Nova

%% 中间层 - 负载均衡器
LB["⚖️ 负载均衡器"]

LB --> SRAI
LB --> AWS

%% 网页应用
HBExt["🧩 胡浏览器插件"]
HBDesktop["💻 胡浏览器桌面版(即将推出)"]
SRWeb["🌐 自由一号网页版"]
SRDesktop["💻 自由一号桌面版"]
SRBot["🤖 自由一号电报机器人"]

HBExt --> LB
HBDesktop -.-> LB
SRWeb --> SRAI
SRDesktop --> SRAI
SRBot --> SRAI

%% 网页应用可点击链接
click HBExt "/guide/ecosystem/hubrowser-extension" "胡浏览器插件"
click SRWeb "/guide/ecosystem/selfreason/webapp" "自由一号网页版"
click SRDesktop "/guide/ecosystem/selfreason/desktop" "自由一号桌面版"
click SRBot "/guide/ecosystem/selfreason/telegram" "自由一号电报机器人"

%% 安卓应用生态网格布局
subgraph AndroidApps["📱 安卓应用(互联互通)"]
direction TB
subgraph Row1[" "]
direction LR
HBAndroid["胡浏览器"]
SRAndroid["自由一号端侧AI"]
MM["中央控制器"]
end
subgraph Row2[" "]
direction LR
Lucky["好运启动器"]
Space["空间管理器"]
Parrot["鹦鹉助手"]
end
subgraph Row3[" "]
direction LR
Fantasy["美梦播放器"]
Money["钞票下载器"]
end
end

HBAndroid --> LB
HBAndroid --> SRAndroid
SRAndroid --> SRAI

%% 安卓应用可点击链接
click HBAndroid "/guide/basics" "胡浏览器"
click SRAndroid "/guide/ecosystem/selfreason/android" "SelfReason Android"
click MM "/guide/ecosystem/middle-monitor" "Middle Monitor"
click Lucky "/guide/ecosystem/lucky-launcher" "Lucky Launcher"
click Space "/guide/ecosystem/space-manager" "Space Manager"
click Parrot "/guide/features/parrot-assistant" "Parrot Assistant"
click Fantasy "/guide/ecosystem/fantasy-player" "Fantasy Player"
click Money "/guide/ecosystem/money-downloader" "Money Downloader"

%% 图例
subgraph Legend["图例"]
direction LR
L1["🟣 跨平台/桌面应用"]
L2["🟢 安卓应用"]
end

%% 样式
classDef webApp fill:#7A56D6,stroke:#5a3ca6,color:#fff
classDef webAppComing fill:#7A56D6,stroke:#5a3ca6,color:#fff,stroke-dasharray: 5 5
classDef middleware fill:#4A90E2,stroke:#2a70c2,color:#fff
classDef ai fill:#ffffff,stroke:#000000,color:#000000
classDef cloud fill:#FF9500,stroke:#df7500,color:#fff
classDef androidApp fill:#3DDC84,stroke:#2db56e,color:#000
classDef androidAppsBox fill:#f0f0f0,stroke:#3DDC84,stroke-width:3px,color:#000
classDef legendBox fill:#f9f9f9,stroke:#ccc,color:#666
classDef invisible fill:none,stroke:none

class HBExt,SRWeb,SRDesktop,SRBot webApp
class HBDesktop webAppComing
class HBAndroid,SRAndroid,MM,Lucky,Space,Parrot,Fantasy,Money androidApp
class AndroidApps androidAppsBox
class LB middleware
class SRAI ai
class AWS,Bedrock,Nova cloud
class L1,L2 legendBox
class Row1,Row2,Row3 invisible
```

## 了解更多

- [🌟 浏览器功能详解](https://hubrowser.com/zh/guide/features)
- [🔖 动态书签](https://hubrowser.com/zh/guide/features/dynamic-bookmarks)
- [💡 离线 AI（自由一号）](https://hubrowser.com/zh/guide/ecosystem/selfreason)
- [🤖 智能体自动化](https://hubrowser.com/zh/guide/features/parrot-assistant/agent)
- [❓ 浏览器为什么重要？](https://hubrowser.com/zh/guide/how/browser-importance)
- [⚡ 胡浏览器有多快？](https://hubrowser.com/zh/guide/how/fast)
- [👑 成为专业用户](./membership)
