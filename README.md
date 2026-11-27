# OpenCodex

English | [简体中文](README.zh-CN.md)

A native Windows desktop app for [Codex](https://github.com/openai/codex). Codex keeps running where it works best, in WSL. OpenCodex gives it a fast, GPU-rendered window on Windows, with every project, conversation and account in one place.

![Projects as tabs, conversations in the sidebar: watch Codex read, edit and run commands as it works](images/hero.png)

**[Download the latest release](https://github.com/HppZ/opencodex-rel/releases/latest)**

## Why OpenCodex

- **Native and fast.** Written in Rust and drawn on the GPU. It starts quickly, and conversations with thousands of lines of output still scroll smoothly.
- **Your Codex, unchanged.** OpenCodex talks to the app server built into the Codex CLI in WSL. Your `config.toml`, `AGENTS.md`, skills, MCP servers, plugins, hooks and sign-in all work as they do in the terminal. Conversations live in your Codex home, so `codex resume` sees them too.
- **Many projects at once.** Each project opens in its own tab with its own connection. Home shows every project and conversation, and the ones that need you come first.
- **You stay in control.** Approvals, Plan mode, permissions and questions show up as clear cards, never as a wall of text. You can see what Codex is doing and stop it at any time.
- **It keeps going.** If the connection to Codex drops, OpenCodex reconnects and picks the conversation back up. Messages you queue while Codex works are sent in order.

## Features

![Home lists every project next to every conversation, with what needs you on top](images/home.png)

**Conversations**
- Markdown, code blocks, diffs, commands with live output and elapsed time, sub-agents, images and audio
- Find in conversation, a detailed view of every step, and side conversations that don't interrupt the main one
- A sound or desktop notification when a turn finishes or Codex needs you

**Composer**
- Choose model, reasoning effort, speed and permissions next to the input
- Plan mode: Codex asks, plans, and waits for "Implement this plan?"
- `@` for files, `$` for skills and apps, `/` for commands, `!` to run a shell command yourself
- Queue the next message while Codex is still working; search earlier prompts with Ctrl R
- Attach images, and keep project notes beside the input

![Codex asks before it runs a command, and one key answers](images/approval.png)

**Review and changes**
- Review uncommitted changes, a branch or a commit
- See every change Codex made in this conversation

**Side panel**
- Every question you asked in the conversation, conversation search, a terminal and MCP server status, next to the chat

![Find in a conversation, with every match listed in the side panel](images/side-panel.png)

**Accounts and settings**
- Several ChatGPT accounts: switch between them from the title bar and see each one's usage limits; API keys work too
- Manage skills, MCP servers, plugins and marketplaces, apps, hooks, memories and experimental features
- Keyboard shortcuts for everything, a light and a dark theme

![The same view in the dark theme](images/dark.png)

## Requirements

- Windows 10 or 11, 64-bit
- WSL 2 with a Linux distribution, such as Ubuntu
- Codex CLI **0.166.0** installed in that distribution, and signed in (`codex login`). OpenCodex checks the version, and each release supports one Codex version.

## Install

- **Installer**: download `OpenCodex.Desktop-win-Setup.exe` and run it. OpenCodex installs for your user only, without admin rights, and appears in the Start menu.
- **Portable**: download `OpenCodex.Desktop-win-Portable.zip`, extract it to a folder you can write to (not `Program Files`), and run `OpenCodex.exe`.

On first start, open **Settings › Connection** and choose your WSL distribution and the path of the `codex` executable (`which codex` in WSL prints it).

## Updates

Both the installed and the portable copy check this repository for new versions once a day. When one is found, a button appears in the title bar: you decide when to download it, and it installs when you restart OpenCodex. You can skip a version, check by hand in **About**, or turn automatic checks off in **Settings › General**.

## Privacy

Release builds report crashes (panics) and anonymous session counts to Sentry, so problems can be found and fixed. User names are removed from paths before anything is sent. Your conversations go only to Codex, as they would from the terminal.

## Release files

| File | What it is |
| --- | --- |
| `OpenCodex.Desktop-win-Setup.exe` | The installer |
| `OpenCodex.Desktop-win-Portable.zip` | The portable copy |
| `OpenCodex.Desktop-<version>-full.nupkg` | The full update package, used by the updater |
| `OpenCodex.Desktop-<version>-delta.nupkg` | The smaller update from the previous version |
| `releases.win.json`, `assets.win.json`, `RELEASES` | The update feed the app reads |
