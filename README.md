<div align="center">

<img src="assets/logo.png" width="96" alt="OnyxCode Logo" />

# OnyxCode

**A native Rust replica of Visual Studio Code — zero Electron, zero Chromium.**

> ⚠️ **Work in Progress:** OnyxCode is currently under active development and is **not complete yet**. Some VS Code features, extensions, and edge cases are still missing or evolving.

[![Latest Release](https://img.shields.io/github/v/release/EduBarthy2013/OnyxCode?style=flat-square&color=1f6feb&label=release)](https://github.com/EduBarthy2013/OnyxCode/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/EduBarthy2013/OnyxCode/total?style=flat-square&color=238636&label=downloads)](https://github.com/EduBarthy2013/OnyxCode/releases)
[![Built with Rust](https://img.shields.io/badge/built%20with-Rust-000000?style=flat-square&logo=rust)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?style=flat-square&logo=windows)](https://github.com/EduBarthy2013/OnyxCode/releases/latest)
[![Status](https://img.shields.io/badge/status-work%20in%20progress-d29922?style=flat-square)](https://github.com/EduBarthy2013/OnyxCode/releases)

<br />

<a href="https://github.com/EduBarthy2013/OnyxCode/releases/latest/download/OnyxCode.exe">
  <img src="https://img.shields.io/badge/Download%20OnyxCode%20for%20Windows-OnyxCode.exe-1f6feb?style=for-the-badge&logo=windows" alt="Download OnyxCode for Windows" />
</a>

</div>

---

## 📸 Screenshots

### Main Workbench (Welcome & Explorer)
![OnyxCode Main Workbench](assets/preview-main.png)

### Settings & Open VSX Extensions
![OnyxCode Settings and Extensions](assets/preview-settings.png)

---

## ✨ Features (as of `v0.1.10`)

### 📝 Editor & Code Intelligence
- **100% Native Rust Core & UI** (`eframe`/`egui` + `tokio` + `ropey`) — fast startup, low memory footprint, no Electron/Chromium overhead.
- **TextMate + Semantic Highlighting** — `syntect` TextMate grammars layered with LSP Semantic Tokens (`textDocument/semanticTokens/full`) and a built-in structural semantic classifier.
- **Multi-Cursor & Smart Editing** — `Alt+Click`, `Ctrl+D`, smart auto-closing brackets/quotes, empty-pair backspace, whole-line `Ctrl+C`/`Ctrl+X`, `Ctrl+Shift+K`, and **Emmet expansion** on `Tab`.
- **Navigation & Context** — Sticky Scroll header, Breadcrumbs with live symbol dropdown, **Go to Symbol** (`Ctrl+Shift+O`), Go to Line (`Ctrl+G`), Back/Forward history (`Alt+Left`/`Alt+Right`), and Find & Replace (`Ctrl+F` / `Ctrl+H`).
- **LSP Integration** — Autocomplete, hover documentation, go to definition, references (`Shift+F12`), signature help (`Ctrl+Shift+Space`), formatting, and diagnostics.
- **File Reliability** — Real `afterDelay` Auto Save timer and external disk change auto-reload.

### 🎨 Themes & Workbench
- **15 Built-in Color Themes** — including **7 original OnyxCode themes**:
  - `Onyx Black` *(default)*, `Onyx Obsidian Violet`, `Onyx Crimson Ember`, `Onyx Cyber Jade`, `Onyx Gold Noir`, `Onyx Monochrome`, and `Onyx Frost Daylight` *(light)*
  - Plus 8 classics: `Dark Modern`, `GitHub Dark`, `One Dark Pro`, `Dracula`, `Tokyo Night`, `Nord`, `Catppuccin Mocha`, and `Light Modern`.
- **Live-Preview Color Theme Picker** (`Ctrl+K Ctrl+T`) — grouped into *Onyx Original*, *Dark*, and *Light* themes with color swatches, vector active checkmarks, and instant preview.
- **VS Code-Style Shell** — 8 integrated Title Bar menus, upward-opening Manage gear menu, Explorer with `F2` rename, `Delete`, `Ctrl+Click` multi-select, and hover indent guides, **multi-root `.code-workspace` support** (Explorer & grouped Search), empty-editor watermark hero (`96×96` logo + shortcuts), and clickable `v0.1.10` Status Bar badge.
- **Redesigned Notifications & Operation Details** — sleek toast cards with left status accent bar, thin progress bars, hover-pill actions, and a dedicated Operation Details modal with `Activity Log` and `Copy Log`.

### 🧩 Extensions & Embedded WebViews
- **VS Code Marketplace & Open VSX** — browse and install `.vsix` packages with live download progress, `win32-x64` `targetPlatform` selection, fallback registry URLs, and `gzip`/`deflate` decompression.
- **On-Demand Node.js Extension Host** — expanded `vscode` API shim (`window`, `workspace`, `workspace.fs`, `findFiles`, `getConfiguration`, `languages` diagnostics, `commands`, multi-root `workspaceFolders`, and core classes/enums).
- **Native Embedded WebView2 Tabs (`wry`)** — extension WebViews render directly inside OnyxCode editor tabs with bidirectional `acquireVsCodeApi()` IPC and zero idle RAM when closed.

### 🔀 Git & GitHub Integration
- **Built-in 1-click GitHub Device Flow** — sign in directly with GitHub (no client secret setup required). *(Google Sign-In is currently disabled.)*
- **Source Control Sidebar** — Commit, **Sync Changes** (Pull & Push), Pull, Push, Fetch, Stage/Unstage All, Stash/Pop, inline `+ Branch` creator, and side-by-side diff viewer.
- **VS Code-Style Git Repositories Flow** — `Clone Repository` QuickPick (paste URL or browse connected GitHub repos), `Publish to GitHub`, and live inline **Git Blame** in the Status Bar.

### 💻 Integrated Terminal, Remote-SSH & Debugging
- **Native PTY Terminal** — `PowerShell`, `CMD`, `Git Bash`, and `WSL` profiles, ANSI colors, multiple tabs, split terminals, clickable `file:line` links, inline **Find** bar with match highlighting, and **Copy Line / Copy All**.
- **Remote-SSH QuickPick** — VS Code-style `><` remote window menu with saved hosts parsed from `~/.ssh/config`, `+ Add New SSH Host`, `Open SSH Configuration File`, `WSL`, and live `SSH: <host>` status pill.
- **Native DAP Debugger** — Breakpoints (`F9`), Continue (`F5`), Step Over/Into/Out (`Shift+F11`), Pause (`F6`), Variables, **Watch Panel** (`+` / `▶` evaluate / `×`), Call Stack, and interactive Debug Console REPL.

### ⚡ Extras
- **Discord Rich Presence** — zero-dependency native Windows Named Pipe IPC (`\\.\pipe\discord-ipc-0..9`) configurable in `Settings → Discord`.
- **Built-in Live Server** — one-click `Go Live` HTTP server from the Status Bar.
- **Localization & Custom Fonts** — `English`, `Português (BR/PT)`, `Español`, `Français`, `Deutsch`, plus font selector with custom font import.
- **Built-in Auto-Updater** — checks GitHub Releases on startup with **Download now**, **Not now**, or **Remind me later** (up to 1 week max), or manually via `Help → Check for Updates...` / clicking the Status Bar version badge.

---

## 📥 Installation

1. Download **`OnyxCode.exe`** from the [latest release](https://github.com/EduBarthy2013/OnyxCode/releases/latest).
2. Run **`OnyxCode.exe`** directly — no installer required.
3. > **Windows SmartScreen note:** Because this preview build is not yet code-signed, Windows may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway**.

---

## ⌨️ Essential Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+Shift+P` | Command Palette |
| `Ctrl+P` | Quick Open File |
| `Ctrl+K Ctrl+T` | Select Color Theme |
| `Ctrl+K Ctrl+O` | Open Folder |
| `Ctrl+Shift+F` | Search in Workspace (multi-root) |
| `Ctrl+Shift+O` | Go to Symbol in Editor |
| `Ctrl+F` / `Ctrl+H` | Find / Replace in File |
| `Ctrl+G` | Go to Line |
| `Ctrl+Shift+K` | Delete Line |
| `Ctrl+D` / `Alt+Click` | Multi-Cursor |
| `Ctrl+Shift+T` | Reopen Closed Tab |
| `Shift+F12` | Go to References (LSP) |
| `Ctrl+Shift+Space` | Signature Help (LSP) |
| `Ctrl+B` | Toggle Side Bar |
| ``Ctrl+` `` | Toggle Integrated Terminal |
| `F2` / `Delete` | Rename / Delete in Explorer |
| `F5` / `F9` / `F6` / `Shift+F11` | Debug Run / Breakpoint / Pause / Step Out |
| `Ctrl+,` | Open Settings |

---

## 🚧 Known Limitations & Roadmap

OnyxCode is improving rapidly, but to be transparent about what is **not** at full VS Code parity yet:

- **Proprietary Microsoft Extensions** — extensions such as Pylance, official Remote-SSH, and official C/C++ are restricted by Microsoft's license to official VS Code builds.
- **Full `vscode` API Parity** — the Extension Host API has been significantly expanded, but complex extensions with deep internal VS Code dependencies may still miss specific APIs.
- **Multi-Grid Arbitrary Splits** — now supported (recursive horizontal/vertical split tree with draggable 4px splitters, 2x2 / 3+ columns, and per-pane headers)!
- **Discord Rich Presence** — requires entering your own Discord `Application ID` in `Settings → Discord` to display custom icons/app name.
- **Google Sign-In** — currently disabled in the UI.
- **Windows Code Signing** — preview builds are unsigned (SmartScreen prompt remains).

---

## 🔒 Project Status

OnyxCode is an **incomplete, work-in-progress VS Code replica** currently distributed as a **closed-source preview**. This repository hosts official **binary releases, screenshots, and auto-updates** only; source code is kept private until the project is ready for a public release.

Bug reports and feature suggestions are welcome in the [Issues](https://github.com/EduBarthy2013/OnyxCode/issues) tab!

<div align="center">
  <sub>Built with Rust • OnyxCode v0.1.10 (Work in Progress)</sub>
</div>