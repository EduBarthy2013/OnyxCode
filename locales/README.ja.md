<div align="center">

[🇺🇸 English](../README.md) · [🇧🇷 Português (BR)](README.pt-BR.md) · [🇪🇸 Español](README.es.md) · [🇫🇷 Français](README.fr.md) · [🇩🇪 Deutsch](README.de.md) · **🇯🇵 日本語** · [🇨🇳 简体中文](README.zh-CN.md)

# OnyxCode

**100% ネイティブ Rust 製コードエディタ — Onyx AI エージェント・Onyx Hub 内蔵・Electron 不使用**

[![Release](https://img.shields.io/badge/release-v1.0.0-4ade80?style=flat-square)](https://github.com/edubarthy/OnyxCode/releases/tag/v1.0.0)
[![RAM](https://img.shields.io/badge/idle%20RAM-60.8%20MB-4ade80?style=flat-square)](#ベンチマーク)
[![Binary](https://img.shields.io/badge/binary-20.6%20MB-c586c0?style=flat-square)](#ベンチマーク)
[![Website](https://img.shields.io/badge/ライブプレビュー-edubarthy.github.io-fbbf24?style=flat-square)](https://edubarthy.github.io/OnyxCode/#preview)

</div>

---

<p align="center">
  <img src="../assets/preview-workbench.png" alt="OnyxCode v1.0.0" width="100%" />
</p>
<p align="center">
  <img src="../assets/preview-hub.png" alt="Onyx Hub" width="49%" />
  <img src="../assets/preview-themes.png" alt="15 テーマ" width="49%" />
</p>

## OnyxCode とは？
**OnyxCode** は Electron や Chromium を一切使わず、**100% ネイティブ Rust** で開発された超軽量コードエディタです。Windows 向け単一実行ファイルは **20.6 MB**、アイドル時メモリはわずか **60.8 MB**。自律型 AI エージェント **Onyx AI**、**Onyx Hub**（1,454+ の Skills/Plugins/MCP）、**15 種類の完全なダーク・ライトテーマ**、ConPTY ターミナル、オンデマンド拡張機能ホストを標準搭載しています。

## 主な機能
- **高速ネイティブエディタ:** Rope バッファ、マルチカーソル (`Ctrl+D`)、折りたたみ、ミニマップ、Emmet、LSP、TextMate シンタックスハイライト、分割ビュー。
- **Onyx AI エージェント内蔵:** 長時間自律モード、`@` メンション、`/` コマンド、ファイル・ターミナル操作ツール、ロゴ付きフローティングモデルピッカー。
- **Onyx Hub:** ワンクリックモデルマーケットプレイス、API キー必須のモデル公開（`FREE`/`LOCAL`/`API` バッジ・`×` 除外ボタン付き）、**1,454+ リポジトリ同期ストア**、GitHub 風 README ビューア、統合 **インストール済み** タブ。
- **15 テーマ完全同期 & 滑らかなアニメーション。**
- **ConPTY ターミナル（Windows ショートカット対応）**、**Discord Rich Presence**、**Git diff**、**Code Drives**。

## ベンチマーク (`v1.0.0`)
| 指標 | OnyxCode v1.0.0 | 一般的な Electron エディタ |
| :--- | :---: | :---: |
| アイドル時 RAM | **60.8 MB** | 350 – 900+ MB |
| バイナリサイズ | **20.64 MB** | 100 – 450 MB |
| 自動テスト | **62 / 62 合格** | — |

## インストール
[GitHub Releases v1.0.0](https://github.com/edubarthy/OnyxCode/releases/tag/v1.0.0) から `OnyxCode-v1.0.0-windows-x64.exe`（または `.zip`）をダウンロードしてそのまま起動できます。
