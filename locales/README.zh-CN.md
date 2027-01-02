<div align="center">

[🇺🇸 English](../README.md) · [🇧🇷 Português (BR)](README.pt-BR.md) · [🇪🇸 Español](README.es.md) · [🇫🇷 Français](README.fr.md) · [🇩🇪 Deutsch](README.de.md) · [🇯🇵 日本語](README.ja.md) · **🇨🇳 简体中文**

# OnyxCode

**100% 原生 Rust 代码编辑器 — 内置 Onyx AI 智能体、Onyx Hub 与零 Electron**

[![Release](https://img.shields.io/badge/release-v1.0.0-4ade80?style=flat-square)](https://github.com/edubarthy/OnyxCode/releases/tag/v1.0.0)
[![RAM](https://img.shields.io/badge/空闲内存-60.8%20MB-4ade80?style=flat-square)](#性能测试)
[![Binary](https://img.shields.io/badge/体积-20.6%20MB-c586c0?style=flat-square)](#性能测试)
[![Website](https://img.shields.io/badge/在线预览-edubarthy.github.io-fbbf24?style=flat-square)](https://edubarthy.github.io/OnyxCode/#preview)

</div>

---

<p align="center">
  <img src="../assets/preview-workbench.png" alt="OnyxCode v1.0.0" width="100%" />
</p>
<p align="center">
  <img src="../assets/preview-hub.png" alt="Onyx Hub" width="49%" />
  <img src="../assets/preview-themes.png" alt="15 套完整主题" width="49%" />
</p>

## 什么是 OnyxCode？
**OnyxCode** 是一款使用 **100% 原生 Rust** 构建的轻量级桌面代码编辑器，完全不依赖 Electron 或 Chromium。Windows 单文件仅 **20.6 MB**，空闲内存仅 **60.8 MB**，内置自主 AI 智能体 **Onyx AI**、**Onyx Hub**（1,454+ Skills/Plugins/MCP）、**15 套完整深浅色主题**、ConPTY 终端及按需启动的扩展宿主。

## 核心特性
- **原生高速编辑器：** Rope 缓冲区、多光标 (`Ctrl+D`)、代码折叠、缩略图、Emmet、LSP、TextMate 语法高亮与分屏布局。
- **内置 Onyx AI 智能体：** 长时间自主模式、`@` 文件引用、`/` 快捷命令、文件/终端工具及带图标的悬浮模型选择器。
- **Onyx Hub：** 一键模型市场、需验证 API Key 的模型发布（带 `FREE`/`LOCAL`/`API` 标签与 `×` 移除按钮）、**1,454+ 同步仓库商店**、GitHub 风格 README 阅读器及统一的 **已安装** 页面。
- **15 套完整主题与流畅动画**，覆盖所有界面组件与终端前景。
- **ConPTY 终端（完整 Windows 快捷键）**、**Discord Rich Presence**、**Git diff** 与 **Code Drives**。

## 性能测试 (`v1.0.0`)
| 指标 | OnyxCode v1.0.0 | 典型 Electron 编辑器 |
| :--- | :---: | :---: |
| 空闲内存 (Working Set) | **60.8 MB** | 350 – 900+ MB |
| 可执行文件大小 | **20.64 MB** | 100 – 450 MB |
| 自动化测试 | **62 / 62 通过** | — |

## 安装
从 [GitHub Releases v1.0.0](https://github.com/edubarthy/OnyxCode/releases/tag/v1.0.0) 下载 `OnyxCode-v1.0.0-windows-x64.exe`（或便携 `.zip`），直接运行即可，无需安装器。
