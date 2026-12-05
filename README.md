<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
    <img alt="OpenCodex" src="images/logo-light.png" width="260">
  </picture>
</h1>

[![Latest release](https://img.shields.io/github/v/release/HppZ/opencodex-rel)](https://github.com/HppZ/opencodex-rel/releases/latest) [![Downloads](https://img.shields.io/github/downloads/HppZ/opencodex-rel/total)](https://github.com/HppZ/opencodex-rel/releases) ![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078D4)

English | [简体中文](README.zh-CN.md)

A native Windows desktop app for [Codex](https://github.com/openai/codex). Codex keeps running in WSL. OpenCodex gives it a fast, GPU-rendered window on Windows, with every project, conversation and account in one place.

![Every message you sent is listed in the side panel: click one to jump back to it while Codex keeps working](images/hero.png)

![The same view in the dark theme](images/hero-dark.png)

## Why OpenCodex

- **Native and fast.** Written in Rust and drawn on the GPU. It starts quickly, and conversations with thousands of lines of output still scroll smoothly.
- **Find your way in long conversations.** The Questions list beside the chat shows every message you sent. Click one to jump straight back to it.
- **Your Codex, unchanged.** OpenCodex talks to the app server built into the Codex CLI in WSL. Your `config.toml`, `AGENTS.md`, skills, MCP servers, plugins, hooks and sign-in all work as they do in the terminal. Conversations live in your Codex home, so `codex resume` sees them too.
- **Many projects at once.** Each project opens in its own tab with its own connection. Home shows every project and conversation, and the ones that need you come first.

  ![Home lists every project next to every conversation, with what needs you on top](images/home.png)

- **You stay in control.** Approvals, Plan mode, permissions and questions show up as clear cards, never as a wall of text. You can see what Codex is doing and stop it at any time.

  ![Codex asks before it runs a command, and one key answers](images/approval.png)

- **Switch between accounts.** Keep your ChatGPT accounts signed in side by side and see each one's usage limits. Switching reconnects every open project and brings you back to the conversation you were in.

  ![Keep several ChatGPT accounts signed in, see each one's usage limits, and switch in one click](images/accounts.png)

## Requirements

WSL 2 and Codex CLI 0.174.0.

## Open source

OpenCodex will be fully open source soon.

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/HppZ/opencodex-rel/issues).
