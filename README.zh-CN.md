<p align="center">
  <a href="https://www.thesecondbrain.dev"><img src="https://www.thesecondbrain.dev/logos/sb-lockup.svg" alt="Second Brain" width="400"></a>
</p>

<p align="center"><strong>为 Claude、ChatGPT、Cursor、Codex CLI 等 MCP 工具准备的一套记忆，运行在你自己的 Cloudflare 账号里。</strong></p>

<p align="center"><a href="README.md">English</a> · 简体中文</p>

---

## 关于这个仓库

这是 [rahilp/second-brain-cloudflare](https://github.com/rahilp/second-brain-cloudflare) 的中文分支，由社区维护，持续跟进上游代码。

与上游相比，唯一的区别是**面板支持中文**：

- 语言切换中新增「中文」，选择后整个面板（首页、记忆、看板、项目、团队、设置等）显示为简体中文
- 浏览器语言为 `zh-CN`、`zh-TW` 等时自动选中中文
- 日期、数字按 `zh-CN` 格式化
- 英文、意大利文、西班牙文界面保持不变

功能、API、MCP 工具与上游完全一致。升级方式也相同：同步上游代码后重新部署即可。

## 它是做什么的

你用到的 Claude、ChatGPT、Cursor、Codex CLI 之间并不共享上下文，同一件事常常要在每个应用里重复交代。

Second Brain 给这些工具一套持久的记忆系统：它运行在你自己的 Cloudflare 账号里，由你掌控，并按**语义**而不是字面措辞找回合适的内容。

- **按意思回忆**：用自然语言提问，即使当初保存时换了说法也能找到。
- **跨工具、跨设备**：所有客户端连接同一个 Worker，应用之间不需要复制或同步。
- **始终由你掌控**：在面板里浏览、编辑、追加、建立连接、分享、导出或永久删除任何一条记忆。
- **自动积累有用的上下文**：自动分类、查重、建立关系、按时间加权排序，并可选生成每周洞察。
- **从你原本工作的地方记录**：MCP 客户端、命令行、浏览器扩展、Obsidian、Notion、日历、邮件、iOS 快捷指令或网页面板。
- **该提醒时会提醒**：给记忆加上日期，查看已逾期和即将到期的承诺，安装 PWA 后到期会主动推送通知。
- **数据留在你的账号里**：记忆、向量、凭据和应用资源都在你自己的 Cloudflare 账号中。

## 团队版

Second Brain 可以是团队的记忆，同时仍然属于每个人自己。

- 每个人都有一个别人无法读取的**个人**空间，以及一个团队可见的**共享**层。
- 记忆默认私有，只有主动分享时才会进入共享层。
- 分享是把一条规范记忆移动过去，而不是复制一份。作者始终可见，只有作者或管理员可以编辑、删除或取消分享。
- 管理员可以管理成员、访问权限、记录默认值和集成，但无法访问任何人的个人空间。

| 层 | 谁可以读 | 谁可以编辑或删除 |
| --- | --- | --- |
| 个人 | 只有你 | 只有你 |
| 共享 | 团队所有人 | 作者或管理员 |

同一个 Worker 同时支持个人与团队使用，不需要单独部署一套团队版。在 API、CLI 和 MCP 工具中，共享层用固定的 workspace 值 `company` 表示。

## 工作原理

Second Brain 是一个 Cloudflare Worker，底层使用 D1、Vectorize、Workers AI 和 KV。每个应用和 AI 客户端通过 REST 或 Model Context Protocol（MCP）连接它。

1. **记录**：从任意已连接的客户端保存一个决定、偏好、项目进展、笔记或资料。
2. **整理**：自动分类，检查重复与矛盾，建立关联，并建立语义索引。
3. **回忆**：用自然语言提问，Second Brain 找回相关记忆、沿有用的关联继续查找，并把带来源的上下文交给你正在使用的工具。

Vectorize 不可用时，记录和关键词搜索仍然可用；语义索引恢复后记忆照常使用。

### 记忆工具

| 工具 | 作用 |
| --- | --- |
| `remember` | 保存想法、决定、偏好和项目上下文；可指定某个事实从何时开始或不再为真 |
| `append` | 给已有记忆追加一条带时间戳的更新 |
| `update` | 替换已有记忆；可指定它何时不再为真 |
| `recall` | 按语义而非字面措辞查找；可指定「某个过去日期时为真」的内容 |
| `brief` | 显示到期事项、未结承诺、可能过时的记忆和待处理的洞察 |
| `resolve` | 处理一条任务、日期、洞察或过时的事实 |
| `digest` | 读取某个项目或标签最新的自动摘要 |
| `history` | 读取一条记忆的变更记录，含每次变更前的文本 |
| `list_recent` | 浏览最近保存的记忆 |
| `explore_memory` | 在支持 MCP Apps 的应用中打开只读的记忆浏览器 |
| `list_teams` | 列出你所属的共享团队 |
| `list_projects` | 列出范围内的项目及记忆数量 |
| `get_prompt_capsule` | 读取确定性的核心或项目上下文投影 |
| `get` | 按 ID 读取一条记忆 |
| `forget` | 把记忆移入回收站（可撤销） |
| `undo` | 撤销最近一次更改，或从回收站恢复 |
| `set_status` | 把记忆标记为 `canonical`、`draft` 或 `deprecated` |
| `link` / `unlink` | 建立或移除两条记忆之间的关联 |
| `connections` | 列出与某条记忆相连的内容 |
| `share` | 在个人层与共享层之间移动记忆 |

## 开始使用

### 1. 桌面应用（推荐）

从 [Releases](https://github.com/rahilp/second-brain-cloudflare/releases/latest) 下载安装包，打开后设置密码并登录 Cloudflare。应用会自动创建 Worker 及其资源，并帮你连接 AI 客户端、CLI、浏览器扩展、Obsidian 和 Notion。

### 2. 一键部署到 Cloudflare

使用 [Deploy to Cloudflare](https://deploy.workers.cloudflare.com/?url=https://github.com/rahilp/second-brain-cloudflare) 按钮，无需克隆仓库。

`AUTH_TOKEN` 就是你的 Second Brain 密码，所有客户端都用它连接。可以是一句容易记的话，也可以随机生成：

```bash
openssl rand -base64 32
```

在 Cloudflare 的配置表单中填写：

| 字段 | 值 |
| --- | --- |
| AUTH_TOKEN | 你创建的令牌（替换字段里预填的内容） |
| DIMENSION | `384` |
| METRIC | `cosine` |

部署完成后，把客户端连接到：

```text
https://YOUR-WORKER-URL/mcp
```

客户端支持时优先使用 OAuth，静态客户端使用 `Authorization: Bearer <token>` 请求头。v3 起不再支持把令牌放在查询参数里，因为 URL 可能通过浏览历史或日志泄露。

在 MCP 地址后加上 `?client=<名称>`，面板就能显示每次更改是哪个工具做的。

### 3. 手动部署

```bash
npm install
npm run vectors:create
npm run deploy
```

`vectors:create` 会同时创建 `workspace_id` 元数据索引，让语义搜索只在你可读的空间内查找。

**本地开发：**

```bash
npm run dev      # 本地启动 Worker
npm test         # 运行测试
npm run smoke    # 在 workerd 中运行部署产物，像 AI 客户端一样使用它
```

**验证部署**（替换 `YOUR-WORKER-URL` 和 `YOUR-TOKEN`）：

```bash
curl -X POST https://YOUR-WORKER-URL/capture \
  -H "Authorization: Bearer YOUR-TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"content":"second brain is working","source":"test"}'
```

成功时返回 `{"ok":true,"id":"..."}`。

## 可以从哪里记录

- **AI 客户端**：Claude、ChatGPT、Cursor、Codex 以及其他支持 MCP 的客户端
- **命令行**：[`second-brain-cf-cli`](https://github.com/rahilp/second-brain-cli)
- **浏览器**：Chrome 扩展，或 [`integrations/bookmarklet.js`](integrations/bookmarklet.js)
- **笔记**：Obsidian 的 Second Brain Sync 插件，以及 Notion
- **日历与邮件**：Google、Outlook、iCloud、Gmail
- **iPhone / iPad**：语音、文字和分享菜单快捷指令，见 [`integrations/ios-shortcuts/`](integrations/ios-shortcuts/)
- **Claude Code / Codex CLI / Cursor / Devin / OpenCode / Gemini CLI / VS Code Copilot**：会话开始回忆、结束时保存，见 [`integrations/`](integrations/)
- **网页面板**：记录、回忆、浏览、关系图、分享、备份和恢复；可选看板页把 `#task` 记忆按待办、进行中、评审中、阻塞、完成分列

## 中文界面

登录后打开「设置」→「语言」，选择 **中文** 即可。选择会保存在本机，下次打开自动沿用。若想改回英文，选择 **English**。

面板中的专有标识保持原文，例如 `#task`、`capsule:project:<slug>`、`slug`，以免与 MCP 工具和标签语法不一致。

## 文档

上游 Wiki 是完整文档来源（英文）：

- [Setup Guide](https://github.com/rahilp/second-brain-cloudflare/wiki/Setup-Guide)：桌面版、一键部署与手动部署
- [Team Setup](https://github.com/rahilp/second-brain-cloudflare/wiki/Team-Setup)：团队模式、成员权限、分享规则
- [Connect to AI Clients](https://github.com/rahilp/second-brain-cloudflare/wiki/Connect-to-AI-Clients)：各客户端的连接方法
- [API Reference](https://github.com/rahilp/second-brain-cloudflare/wiki/API-Reference)：REST 接口与 MCP 工具
- [How It Works](https://github.com/rahilp/second-brain-cloudflare/wiki/How-It-Works)：检索、排序、分类与架构

## 技术与隐私

Second Brain 使用 Cloudflare Workers、D1 SQLite、Vectorize、Workers AI、KV、Model Context Protocol 和 TypeScript，个人使用规模下可运行在 Cloudflare 免费套餐内。

应用资源和数据都留在你的 Cloudflare 账号中，项目维护者看不到你的记忆和凭据。集成只会联系你主动连接的服务。

## 许可

[MIT License](LICENSE)。上游项目版权归 [Rahil P (@rahilp)](https://github.com/rahilp) 所有。
