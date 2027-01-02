<div align="center">

**🇺🇸 English** · [🇧🇷 Português (BR)](locales/README.pt-BR.md) · [🇪🇸 Español](locales/README.es.md) · [🇫🇷 Français](locales/README.fr.md) · [🇩🇪 Deutsch](locales/README.de.md) · [🇯🇵 日本語](locales/README.ja.md) · [🇨🇳 简体中文](locales/README.zh-CN.md)

# OnyxCode

**100% Native Rust Desktop Code Editor — Built-in Onyx AI Agent, Onyx Hub & Zero Electron**

[![Release](https://img.shields.io/badge/release-v1.0.0-4ade80?style=flat-square)](https://github.com/edubarthy/OnyxCode/releases/tag/v1.0.0)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-7ca6f7?style=flat-square)](https://github.com/edubarthy/OnyxCode/releases/latest)
[![RAM](https://img.shields.io/badge/idle%20RAM-60.8%20MB-4ade80?style=flat-square)](#benchmarks)
[![Binary](https://img.shields.io/badge/binary-20.6%20MB-c586c0?style=flat-square)](#benchmarks)
[![Website](https://img.shields.io/badge/Live%20Preview-edubarthy.github.io-fbbf24?style=flat-square)](https://edubarthy.github.io/OnyxCode/#preview)

[Download v1.0.0](https://github.com/edubarthy/OnyxCode/releases/tag/v1.0.0) · [Live Interactive Preview](https://edubarthy.github.io/OnyxCode/#preview) · [Report Issue](https://github.com/edubarthy/OnyxCode/issues) · [Privacy Policy](https://edubarthy.github.io/OnyxCode/privacy.html)

</div>

---

## Screenshots

<p align="center">
  <img src="assets/preview-workbench.png" alt="OnyxCode v1.0.0 Workbench & Onyx AI" width="100%" />
</p>

<p align="center">
  <img src="assets/preview-hub.png" alt="Onyx Hub — Model Marketplace & 1,454+ Store" width="49%" />
  <img src="assets/preview-themes.png" alt="OnyxCode v1.0.0 Settings UI" width="49%" />
</p>

---

## What is OnyxCode?

**OnyxCode** is a fast, lightweight, desktop code editor written in **100% native Rust** with zero Electron and zero Chromium bloat. It ships as a single **20.6 MB** Windows executable, idles at **60.8 MB of RAM**, and includes a built-in autonomous AI coding agent (**Onyx AI**), a synchronized marketplace (**Onyx Hub**), 15 full dark & light themes, a ConPTY terminal with full Windows shortcuts, and an on-demand VS Code-compatible extension host.

---

## Key Features

### Native Code Editor & Workbench
- Rope-based text buffer for instant editing of large files with undo/redo, multi-cursor (`Ctrl+D`), folding, sticky scroll, minimap, overview ruler, bracket matching, and Emmet expansion.
- TextMate syntax highlighting, built-in LSP client support, snippets, auto-save, format-on-save, and fuzzy Quick Open (`Ctrl+P`) / Command Palette (`Ctrl+Shift+P`).
- Colored file icons covering dozens of languages and config formats, plus Git status badges (`M`, `A`, `U`, `D`) in Explorer.
- Flexible split layouts with horizontal/vertical placement picker and side-scrolling tabs when narrow.

### Built-in Onyx AI Agent
- Native Rust sidebar agent with minimal memory overhead compared to webview-based coding extensions.
- **Floating Model Picker Overlay** anchored cleanly above the composer — never pushes or clips the input area, with embedded provider logos and `ScrollArea`.
- Prolonged autonomous mode with tool calling (file read/edit/search, shell execution, workspace checks), `@` file mentions, and `/` commands.
- Local-first API key storage with SSRF protection on web fetch tools and dedicated header authentication for Gemini.

### Onyx Hub (Model Marketplace, Store & APIs)
- **Model Marketplace:** 1-click ready models (Public Relays, local Ollama, and connected APIs) with embedded provider logos.
- **Publish Models & APIs:** Requires GitHub login and a valid API Key or Relay URL. Fetches available models with auto-matched logos, shows `FREE` / `LOCAL` / `API` badges, lets you exclude individual models with `×`, and publishes all remaining models without ever leaking your API key.
- **Skills, Plugins & MCP Store:** Synchronized catalog of **1,454+ GitHub repositories** with multi-token search, pagination with direct page-number input, **GitHub-style Markdown README viewer**, unified deduplicated **Installed** tab, and working **Uninstall**.
- **APIs & Login:** Supports OpenRouter OAuth login (with fixed multi-connection local callback), GitHub Models, Ollama Local, OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Groq, Mistral AI, xAI Grok, and a dedicated **`+` Custom Provider** card.
- **Community Projects:** Share and discover projects with descriptions, tags, screenshots, and links.

### 15 Full Dark & Light Themes + Fluid Animations
- Every surface — Editor, Explorer, Tabs, Terminal (including light-theme foreground remapping), Settings, Onyx AI, Onyx Hub, dropdowns, modals, and text cursor — adapts seamlessly via `UiTheme`.
- Includes *Onyx Black*, *Onyx Obsidian Violet*, *Onyx Crimson Ember*, *Onyx Cyber Jade*, *Onyx Gold Noir*, *Onyx Monochrome*, *Onyx Frost Daylight*, *Dark Modern*, *GitHub Dark*, *One Dark Pro*, *Dracula*, *Tokyo Night*, *Nord*, *Catppuccin Mocha*, and *Light Modern*, plus `.json` VS Code theme import.
- Smooth cubic-eased animations across the caret, auto-fade scrollbar, Activity Bar indicator, editor tabs, file tree hover, panels (`0.18s`), settings cards, model picker popover, and modals.

### Integrated ConPTY Terminal
- Real Windows ConPTY terminal with truecolor ANSI support and split terminals.
- Full Windows shortcuts: `Ctrl+A`, `Ctrl+Backspace`, `Ctrl+Delete`, `Shift`/`Ctrl+Arrows`, `Home`/`End`, `PageUp`/`PageDown`, `Ctrl+C`, `Ctrl+Shift+C`, `Ctrl+V`, `Ctrl+L`, `Ctrl+U`, `Ctrl+K`, `Ctrl+W`, `Ctrl+X`, `Ctrl+Z`, `Ctrl+Y`.

### On-Demand Extension Host & Integrations
- Node.js extension host starts **only when an extension needs it** and shuts down when idle — keeping RAM low on every machine.
- Open VSX Registry browser with install/enable/disable/uninstall.
- Localized **Discord Rich Presence** with file-type icons and custom buttons (*View Website* / *Download*).
- Integrated **Git** status, side-by-side diff viewer, merge conflict helper, and **Code Drives** for cloning repositories from GitHub, GitLab, Codeberg, and Bitbucket.

---

## Benchmarks

Directly measured on **Windows x64** with the compiled `v1.0.0` release binary:

| Metric | OnyxCode v1.0.0 | Typical Electron Editor |
| :--- | :---: | :---: |
| Idle RAM (Working Set) | **60.8 MB** | 350 – 900+ MB |
| Binary Size | **20.64 MB** | 100 – 450 MB installer |
| Extension Host | **On-demand Node.js** | Always-on processes |
| Built-in AI Agent | **Native Rust (~5 MB)** | 300 – 900 MB webview |
| Automated Tests | **62 / 62 passed (0 warnings)** | — |

---

## Installation

1. Go to the [v1.0.0 Release page](https://github.com/edubarthy/OnyxCode/releases/tag/v1.0.0).
2. Download `OnyxCode-v1.0.0-windows-x64.exe` (or the portable `.zip`).
3. Run it directly — **no installer required**.
4. Optionally verify integrity using `SHA256SUMS.txt`.

---

## Common Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+P` | Quick Open files |
| `Ctrl+Shift+P` | Command Palette |
| `Ctrl+S` | Save file |
| `Ctrl+D` | Select next occurrence (multi-cursor) |
| `Ctrl+/` | Toggle comment |
| `Ctrl+F` | Find in file |
| `Ctrl+,` | Open Settings |
| `Ctrl+`\` | Split editor / pane |
| `Ctrl+` \` ` | Toggle Terminal |

---

## Privacy & Security

OnyxCode is **local-first**: your code, chat history, settings, and API keys remain on your machine. Optional GitHub Sign-In is stored locally only. Web fetch tools include an SSRF guard blocking private/loopback addresses. Note: Google Sign-In remains disabled in `v1.0.0` while Google Cloud OAuth Branding & verification are being finalized.

- [Privacy Policy](https://edubarthy.github.io/OnyxCode/privacy.html)
- [Terms of Service](https://edubarthy.github.io/OnyxCode/terms.html)

---

<div align="center">
  Made with Rust · <a href="https://edubarthy.github.io/OnyxCode/">Official Website</a> · <a href="https://github.com/edubarthy/OnyxCode/releases">Releases</a>
</div>
