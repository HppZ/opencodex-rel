# OpenCodex

[English](README.md) | 简体中文

[Codex](https://github.com/openai/codex) 的 Windows 原生桌面客户端。Codex 照常运行在 WSL 里，OpenCodex 在 Windows 上给它一个快速、GPU 绘制的窗口，所有项目、会话和账号都在一处。

![项目是标签，会话在侧栏：看着 Codex 边读文件、改代码、跑命令边工作](images/hero.png)

**[下载最新版本](https://github.com/HppZ/opencodex-rel/releases/latest)**

（界面为英文。）

## 为什么用 OpenCodex

- **原生、快。** 用 Rust 编写，GPU 绘制。启动快，输出成千上万行的会话也能流畅滚动。
- **还是你的 Codex。** OpenCodex 连接 WSL 里 Codex CLI 自带的 app server。你的 `config.toml`、`AGENTS.md`、技能、MCP 服务器、插件、hooks 和登录都和在终端里一样生效。会话保存在你的 Codex 目录里，终端里的 `codex resume` 也能看到。
- **同时开多个项目。** 每个项目一个标签，各用各的连接。首页列出所有项目和会话，需要你处理的排在最前。
- **由你掌控。** 审批、计划模式、权限和提问都是清楚的卡片，不是一堆文字。Codex 在做什么一目了然，随时可以停下。
- **不怕断线。** 和 Codex 的连接断了会自动重连，接着原来的会话继续。Codex 工作时排队的消息会按顺序发出。

## 功能

![首页把所有项目和所有会话并排列出，需要你处理的排在最前](images/home.png)

**对话**
- Markdown、代码块、改动对比、带实时输出和已运行时间的命令、子代理、图片和音频
- 会话内查找、逐步查看的详细视图、不打断主对话的旁路对话
- 一轮结束或 Codex 需要你时，响一声或弹出桌面通知

**输入框**
- 在输入框旁选择模型、推理强度、速度和权限
- 计划模式：Codex 先提问、出计划，等你确认 "Implement this plan?"
- `@` 提及文件，`$` 提及技能和应用，`/` 输入命令，`!` 自己运行 shell 命令
- Codex 还在工作时就能排好下一条消息；Ctrl R 搜索以前发过的内容
- 附加图片；随记放在输入框旁

![Codex 运行命令前先问你，按一个键就能回答](images/approval.png)

**审查与改动**
- 审查未提交的改动、某个分支或某次提交
- 查看 Codex 在这个会话里做的所有改动

**侧边面板**
- 本会话问过的所有问题、会话搜索、终端和 MCP 服务器状态，和对话并排显示

![在会话里查找，侧边面板列出全部匹配](images/side-panel.png)

**账号与设置**
- 多个 ChatGPT 账号：在标题栏切换，查看每个账号的用量额度；也支持 API key
- 管理技能、MCP 服务器、插件和插件市场、应用、hooks、记忆和实验功能
- 全部操作都有快捷键；浅色、深色两种主题

![深色主题下的同一界面](images/dark.png)

## 运行要求

- Windows 10 或 11，64 位
- WSL 2，装有一个 Linux 发行版，例如 Ubuntu
- 该发行版里装有 Codex CLI **0.166.0** 并已登录（`codex login`）。OpenCodex 会检查版本，每个版本只支持一个 Codex 版本。

## 安装

- **安装版**：下载 `OpenCodex.Desktop-win-Setup.exe` 并运行。只装给当前用户，不需要管理员权限，装好后在开始菜单里。
- **便携版**：下载 `OpenCodex.Desktop-win-Portable.zip`，解压到自己有写权限的目录（不要放在 `Program Files`），运行 `OpenCodex.exe`。

第一次启动时，打开 **Settings › Connection**，选择 WSL 发行版，填写 `codex` 可执行文件的路径（在 WSL 里运行 `which codex` 可以看到）。

## 更新

安装版和便携版每天都会到本仓库检查一次新版本。发现新版本时标题栏会出现一个按钮：什么时候下载由你决定，重启 OpenCodex 时安装。也可以跳过某个版本、在 **About** 里手动检查，或在 **Settings › General** 里关掉自动检查。

## 隐私

正式版会把崩溃（panic）和匿名的会话次数报告给 Sentry，用来发现和修复问题。发送前会去掉路径里的用户名。你的对话内容只发给 Codex，和在终端里使用一样。

## Release 里的文件

| 文件 | 用途 |
| --- | --- |
| `OpenCodex.Desktop-win-Setup.exe` | 安装程序 |
| `OpenCodex.Desktop-win-Portable.zip` | 便携版 |
| `OpenCodex.Desktop-<版本>-full.nupkg` | 完整更新包，由更新程序使用 |
| `OpenCodex.Desktop-<版本>-delta.nupkg` | 从上一版更新用的增量包，更小 |
| `releases.win.json`、`assets.win.json`、`RELEASES` | 程序读取的更新清单 |
