<div align="center">

# OnyxCode

**A lightweight, native Rust code editor inspired by VS Code — zero Electron, zero Chromium.**

[![Latest Release](https://img.shields.io/github/v/release/EduO1/OnyxCode?style=flat-square&color=1f6feb&label=release)](https://github.com/EduO1/OnyxCode/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/EduO1/OnyxCode/total?style=flat-square&color=238636&label=downloads)](https://github.com/EduO1/OnyxCode/releases)
[![Built with Rust](https://img.shields.io/badge/built%20with-Rust-000000?style=flat-square&logo=rust)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?style=flat-square&logo=windows)](https://github.com/EduO1/OnyxCode/releases/latest)

<br />

<a href="https://github.com/EduO1/OnyxCode/releases/latest/download/onyx.exe">
  <img src="https://img.shields.io/badge/Download%20OnyxCode%20for%20Windows-onyx.exe-1f6feb?style=for-the-badge&logo=windows" alt="Download OnyxCode for Windows" />
</a>

</div>

---

## ✨ Highlights

- **100% Native Rust Core & UI** — Fast startup, low memory footprint, no Electron/Chromium overhead.
- **VS Code-style Workbench** — Familiar layout with Explorer, Search, Source Control, Run & Debug, Extensions, Command Palette (`Ctrl+Shift+P`), Quick Open (`Ctrl+P`), Split Editor, and Status Bar.
- **Code Editing & IntelliSense** — Rope-based editor with syntax highlighting, multi-cursor (`Alt+Click`, `Ctrl+D`), Find & Replace (`Ctrl+F` / `Ctrl+H`), Go to Line (`Ctrl+G`), and local + LSP autocomplete.
- **Extensions (Open VSX)** — Browse, install with live download progress, enable/disable themes, snippets, grammars, and extensions with on-demand JS/TS host support.
- **Integrated Terminal (PTY)** — Native PowerShell/CMD terminal with ANSI colors, multiple tabs, and split view.
- **Git & Code Drives** — Real-time status, staging, commits, side-by-side diff viewer, and remote repository browsing (GitHub, GitLab, Bitbucket, Codeberg/Gitea).
- **Profiles & Localization** — Connect your GitHub/Google account, customize fonts (including custom imports), and switch UI language (`English`, `Português (BR/PT)`, `Español`, `Français`, `Deutsch`).
- **Built-in Auto-Updater** — Checks GitHub Releases on startup and lets you **Download now**, skip (**Not now**), or **Remind me later** (up to 1 week max). You can also check manually anytime via `Help → Check for Updates...`.

---

## 📥 Installation

1. Download **`onyx.exe`** from the [latest release](https://github.com/EduO1/OnyxCode/releases/latest).
2. Run **`onyx.exe`** directly — no installer required.
3. > **Windows SmartScreen note:** Because this preview build is not yet code-signed, Windows may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway**.

---

## ⌨️ Essential Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+Shift+P` | Command Palette |
| `Ctrl+P` | Quick Open File |
| `Ctrl+Shift+F` | Search in Workspace |
| `Ctrl+F` / `Ctrl+H` | Find / Replace in File |
| `Ctrl+G` | Go to Line |
| `Ctrl+B` | Toggle Side Bar |
| ``Ctrl+` `` | Toggle Integrated Terminal |
| `Ctrl+,` | Open Settings |

---

## 🔒 Project Status

OnyxCode is currently in **closed-source preview**. This repository hosts official **binary releases and auto-updates** only; source code is kept private until the project is ready for a public release.

Bug reports and feature suggestions are welcome in the [Issues](https://github.com/EduO1/OnyxCode/issues) tab!

<div align="center">
  <sub>Built with Rust • OnyxCode</sub>
</div>