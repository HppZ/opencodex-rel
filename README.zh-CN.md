<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
    <img alt="OpenCodex" src="images/logo-light.png" width="260">
  </picture>
</h1>

[![Latest release](https://img.shields.io/github/v/release/HppZ/opencodex-rel)](https://github.com/HppZ/opencodex-rel/releases/latest) [![Downloads](https://img.shields.io/github/downloads/HppZ/opencodex-rel/total)](https://github.com/HppZ/opencodex-rel/releases) ![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078D4)

[English](README.md) | 简体中文

[Codex](https://github.com/openai/codex) 的 Windows 原生桌面客户端。Codex 照常运行在 WSL 里，OpenCodex 在 Windows 上给它一个快速、GPU 绘制的窗口，所有项目、会话和账号都在一处。

![你发过的每条消息都列在侧边面板里，点一下就跳回去，Codex 照常工作](images/hero.png)

![深色主题下的同一界面](images/hero-dark.png)

## 为什么用 OpenCodex

- **原生、快。** 用 Rust 编写，GPU 绘制。启动快，输出成千上万行的会话也能流畅滚动。
- **长会话也不迷路。** 对话旁的提问列表列出你发过的每一条消息，点一下就跳回那里。
- **还是你的 Codex。** OpenCodex 连接 WSL 里 Codex CLI 自带的 app server。你的 `config.toml`、`AGENTS.md`、技能、MCP 服务器、插件、hooks 和登录都和在终端里一样生效。会话保存在你的 Codex 目录里，终端里的 `codex resume` 也能看到。
- **同时开多个项目。** 每个项目一个标签，各用各的连接。首页列出所有项目和会话，需要你处理的排在最前。

  ![首页把所有项目和所有会话并排列出，需要你处理的排在最前](images/home.png)

- **由你掌控。** 审批、计划模式、权限和提问都是清楚的卡片，不是一堆文字。Codex 在做什么一目了然，随时可以停下。

  ![Codex 运行命令前先问你，按一个键就能回答](images/approval.png)

- **多账号切换。** 多个 ChatGPT 账号同时保存，每个账号的用量额度一目了然。切换后所有打开的项目自动重连，回到你刚才所在的会话。

  ![多个 ChatGPT 账号同时保存，各自的用量额度一目了然，点一下就切换](images/accounts.png)

## 使用要求

需要 WSL 2 和 Codex CLI 0.174.0。

## 开源说明

不久后将完全开源。

## 反馈

遇到问题或有想法，欢迎[提 Issue](https://github.com/HppZ/opencodex-rel/issues)。
