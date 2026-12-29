# 🎭 姿颜社 (PoseMuse) - 官方支持与文档中心

<p align="center">
  <strong>一款离线优先、零追踪的移动端 AI 角色参考图库与三合一合成工作台</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-iOS%20%7C%20Android-7E22CE?logo=apple&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/Data%20Privacy-Zero%20Telemetry-blue" alt="Privacy">
  <img src="https://img.shields.io/badge/Local%20Library-5%2C176%20Assets-DB2777" alt="Library">
  <img src="https://img.shields.io/badge/AI-BYOK%20Multi--Provider-orange" alt="AI BYOK">
</p>

<p align="center">
  <a href="README.zh.md">简体中文</a> •
  <a href="README.md">English</a> •
  <a href="posemuse_privacy_policy.html?lang=zh" target="_blank" rel="noopener noreferrer">隐私协议</a>
</p>

---

## 📌 仓库说明 (Repository Notice)

本仓库为 **姿颜社 (PoseMuse)** 的官方用户支持中心、问题跟进平台与文档主页（**不包含应用源代码**）。

如果您在使用过程中遇到任何异常、崩溃，或有新功能建议，欢迎随时提交 [GitHub Issue](https://github.com/Hakim-Fan/posemuse/issues)。

---

## 📖 关于姿颜社 (About PoseMuse)

无论是插画分镜构图还是 AI 角色设计，创作者常常需要在**人脸/发型特征、服饰造型与多视角动作姿态**之间反复翻找与搭配。

**姿颜社 (PoseMuse)** 是一款面向移动端触控体验的**纯本地角色参考图库与三合一 AI 合成工作台**。坚持 **“离线优先（Offline-First）”** 与 **“零数据收集（Zero Telemetry）”** 两大核心原则，无需注册登录，随手选取三图参考即可直连自配大模型完成创作，并通过可视化的版本演进树清晰沉淀每一次衍生迭代。

---

## ✨ 核心功能亮点 (Highlights)

### 🖼️ 5,176 本地离线合规参考图库
- **三大结构化图库**：内置 **1,498** 位 AI 虚拟人像与发型参考（非现实真人）、**2,643** 套服装穿搭（覆盖现实四季时尚、派对礼服、二次元风格及中国历代服饰）以及 **1,035** 张（384 组）动作姿势。
- **多视角与素体/深度切换**：支持 5 视角姿势自由切换、素体白模与 Depth 深度图一键切换，以及多视角服饰预览。
- **暗黑全出血瀑布流**：支持跨库关键词检索、快速收藏与一键选入创作台卡槽。

### 🎨 三合一 AI 角色合成工作台（BYOK）
- **三卡槽舞台组合**：锁定「人像 + 服装 + 姿势」三要素，并支持从手机相册、相机拍摄或 HTTPS 链接追加背景/配饰参考图。
- **12 种画风预设与提示词精修**：自动拼装结构化英文 Prompt，支持全屏手动精修与一键附带三合一参考拼图卡。
- **多协议直连（自带密钥）**：支持配置 **Google Gemini**、**OpenAI GPT Image**、**阿里云百炼 Qwen**、**火山方舟 Doubao** 及兼容自定义接口，由设备端直接通过 HTTPS 发起生图请求，无任何中转服务器。

### 🌳 创作版本演进树
- **衍生分支沉淀**：基于任意历史成片一键切换姿势、服装或画风再次生成，自动形成可追溯父子关系的分支演进树。
- **双模式作品对比**：支持版本树舞台缩放漫游、滑杆对比与并排对比，以及完整参数快照回看。

### 🔒 零追踪、端侧内容安全防护与纯本地私密空间
- **纯本地私密空间（无公共社区）**：应用无注册账号、无公开广场、无用户间浏览或互动功能，所有生成作品仅保存在用户设备本地沙箱（及可选的个人私有加密 iCloud 备份），其他用户无法查看或发现。
- **端侧内容安全过滤与真人肖像保护**：在生成前对自定义提示词、改图要求及用户主动上传的照片执行端侧多语种文本过滤与图像安全检测；检测到上传照片含人脸时，须先完成本人/合法授权肖像权确认，同时保留第三方 AI 服务商默认安全护栏。
- **即时举报与屏蔽**：支持在任意生成作品或内置模板详情页提交举报，提交后立即删除作品或隐藏模板并生成举报工单回执。
- **硬件级凭据加密**：API Key 依托系统安全存储（iOS Keychain / Android EncryptedSharedPreferences 与 KeyStore）在本地加密持久化。

### 💎 应用内购买（一次性买断，无自动续费）
- **免费版**：内置 2,169 条基础人像、常规穿搭（含中国历代古风）与标准动作参考，以及完整 BYOK 创作与版本树功能。
- **自定义图片上传**（`pose_muse_custom_upload`）：解锁本地相册、相机与外部链接导入自定义参考图。
- **精选风格拓展包**（`pose_muse_pack_low`）：解锁 1,546 条拓展风格素材，并自动附带自定义图片上传权限。
- **进阶艺术造型包**（`pose_muse_pack_medium`）：解锁全部 1,461 条进阶造型素材（派对礼服、魅力时尚、高表现力美术素体与氛围人像），并自动包含以上全部权限。实际价格以 App Store 实时展示为准。

### 🌙 暗夜烟熏玻璃美学与双语支持
- **暗夜烟熏玻璃视觉系统**：极深丝绒黑背景搭配烟熏半透明毛玻璃容器与克制的魅影紫玫强调色，突出高对比画作本身。
- **中英双语原生切换**：支持简体中文与英文界面及词条切换。

---

## 📥 获取与安装 (Download & Install)

- **iOS / Android 用户**：请在对应发布渠道搜索 **`姿颜社`** 或 **`PoseMuse`**。

---

## 💡 反馈与支持指南 (Feedback & Support)

### 1. 提交 Bug 报告
如遇到问题或异常崩溃，请前往 [New Issue](https://github.com/Hakim-Fan/posemuse/issues) 并附带：
- 设备机型与系统版本（如 iPhone 15 Pro, iOS 18.2 / Android 15）
- 应用版本及使用的 AI 接口协议/模型名称
- 详细复现步骤与截图（**请务必打码遮蔽您的 API Key 与个人隐私照片**）

### 2. 功能建议
如果您希望新增画风预设、接口参数支持或工作台交互改进，欢迎开帖描述具体创作场景。

---

## ❓ 常见问题 (FAQ)

<details>
<summary><strong>Q1: 我的 API Key、上传的参考照片或生成作品会被上传到开发者的服务器吗？</strong></summary>
<p><strong>绝对不会。</strong> 姿颜社为纯客户端应用，没有自建后端或任何用户行为追踪 SDK。API Key 仅保存在本机系统加密存储中，作品记录与图片全部留在您的设备本地沙箱。</p>
</details>

<details>
<summary><strong>Q2: AI 生图请求是如何发送的？</strong></summary>
<p>应用采用 BYOK（自带密钥）模式。您点击生成时，本地设备会通过 HTTPS 直接向您自己配置的第三方 AI 服务商（如 Google Gemini、OpenAI、阿里云百炼或火山方舟）发送所选参考图、提示词与生成参数，不经过任何第三方中转代理。</p>
</details>

<details>
<summary><strong>Q3: 应用如何保障内容安全与真人肖像权？</strong></summary>
<p>内置参考图库全部经过合规审查且人像均为 AI 合成虚拟角色（非现实真人）。在发起生成前，应用会在端侧对自定义提示词、改图要求及用户主动上传的照片进行文本与图像安全过滤，上传含人脸照片须确认本人或合法授权，同时保留上游 AI 厂商默认安全护栏。应用内无公开社区，生成作品仅本地私密可见，并支持随时举报与即时隐藏/删除。</p>
</details>

---

## 📄 隐私协议 (Privacy Policy)

- 查看完整中英双语隐私协议：<a href="posemuse_privacy_policy.html?lang=zh" target="_blank" rel="noopener noreferrer">隐私协议 (简体中文 / English)</a>

---

<p align="center">
  由 <strong>PoseMuse Team</strong> 倾心打造 • 感谢您的支持与反馈
</p>
