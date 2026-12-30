# BrowserAutoAssistant (BAA)

Declarative browser automation desktop framework & plugin ecosystem inspired by [MaaFramework](https://github.com/MaaXYZ/MaaFramework), powered by [Electron](https://www.electronjs.org/) and [Playwright](https://playwright.dev/).

借鉴 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 声明式 Pipeline 与 Project Interface V2 理念构建的浏览器自动化桌面应用框架与插件生态，基于 Electron 与 Playwright (`playwright-core` / CDP)。

## Repositories / 核心仓库

| Repository | Description |
| --- | --- |
| [BrowserAutoAssistant](https://github.com/BrowserAutoAssistant/BrowserAutoAssistant) | Core framework monorepo (`sdk`, `core`, `cli`, `desktop`) & GitHub Releases / 框架主仓库与发布 |
| [baa-plugin-template](https://github.com/BrowserAutoAssistant/baa-plugin-template) | Official template repository for standalone BAA apps & plugins / 官方独立项目模板 |

## Packages (GitHub Releases) / 框架包（GitHub Releases 分发）

All framework packages are published as `.tgz` tarballs on [GitHub Releases](https://github.com/BrowserAutoAssistant/BrowserAutoAssistant/releases) (no npm registry required):

| Package | Purpose |
| --- | --- |
| `@browser-auto-assistant/sdk` | Pure authoring SDK & contracts (zero Electron dependencies) / 纯业务编写 SDK 与契约 |
| `@browser-auto-assistant/core` | Pure Node.js automation engine, PI V2 loader & `/testing` utilities / 纯 Node.js 引擎与测试工具 |
| `@browser-auto-assistant/desktop` | Prebuilt generic Electron desktop shell (`out/`) / 预构建通用桌面壳 |
| `@browser-auto-assistant/cli` | Local dev, plugin build, validation & standalone packaging CLI (`baa`) / 本地运行、插件构建与独立打包 CLI |

## Quick Links / 快速入口

- **Start a New Project**: [Use `baa-plugin-template`](https://github.com/BrowserAutoAssistant/baa-plugin-template)
- **Releases & Package Tarballs**: [GitHub Releases](https://github.com/BrowserAutoAssistant/BrowserAutoAssistant/releases)
- **Plugin Authoring Guide**: [English](https://github.com/BrowserAutoAssistant/BrowserAutoAssistant/blob/master/docs/plugin-contract.md) | [简体中文](https://github.com/BrowserAutoAssistant/BrowserAutoAssistant/blob/master/docs/plugin-contract.zh-CN.md)
