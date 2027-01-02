<div align="center">

[🇺🇸 English](../README.md) · **🇧🇷 Português (BR)** · [🇪🇸 Español](README.es.md) · [🇫🇷 Français](README.fr.md) · [🇩🇪 Deutsch](README.de.md) · [🇯🇵 日本語](README.ja.md) · [🇨🇳 简体中文](README.zh-CN.md)

# OnyxCode

**Editor de Código 100% Rust Nativo — Agente Onyx AI Integrado, Onyx Hub & Zero Electron**

[![Release](https://img.shields.io/badge/release-v1.0.0-4ade80?style=flat-square)](https://github.com/edubarthy/OnyxCode/releases/tag/v1.0.0)
[![Platform](https://img.shields.io/badge/plataforma-Windows%20x64-7ca6f7?style=flat-square)](https://github.com/edubarthy/OnyxCode/releases/latest)
[![RAM](https://img.shields.io/badge/RAM%20ociosa-60.8%20MB-4ade80?style=flat-square)](#benchmarks)
[![Binary](https://img.shields.io/badge/bin%C3%A1rio-20.6%20MB-c586c0?style=flat-square)](#benchmarks)
[![Website](https://img.shields.io/badge/Pr%C3%A9via%20ao%20Vivo-edubarthy.github.io-fbbf24?style=flat-square)](https://edubarthy.github.io/OnyxCode/#preview)

[Baixar v1.0.0](https://github.com/edubarthy/OnyxCode/releases/tag/v1.0.0) · [Testar Prévia ao Vivo](https://edubarthy.github.io/OnyxCode/#preview) · [Reportar Bug](https://github.com/edubarthy/OnyxCode/issues) · [Política de Privacidade](https://edubarthy.github.io/OnyxCode/privacy.html)

</div>

---

## Capturas de Tela

<p align="center">
  <img src="../assets/preview-workbench.png" alt="OnyxCode v1.0.0 Workbench e Onyx AI" width="100%" />
</p>

<p align="center">
  <img src="../assets/preview-hub.png" alt="Onyx Hub — Marketplace de Modelos e Loja 1.454+" width="49%" />
  <img src="../assets/preview-themes.png" alt="15 Temas Completos Claros e Escuros" width="49%" />
</p>

---

## O que é o OnyxCode?

O **OnyxCode** é um editor de código desktop rápido, leve e feito **100% em Rust nativo**, sem Electron e sem Chromium. Ele roda a partir de um único executável de **20,6 MB** para Windows, consome apenas **60,8 MB de RAM ociosa** e já vem com agente de IA autônomo (**Onyx AI**), marketplace sincronizado (**Onyx Hub**), 15 temas completos (claros e escuros), terminal ConPTY com atalhos do Windows e host de extensões sob demanda.

---

## Principais Funcionalidades

- **Editor Nativo Rápido:** buffer em rope para arquivos grandes, múltiplos cursores (`Ctrl+D`), dobramento, sticky scroll, minimapa, régua de visão geral, Emmet, realce TextMate, LSP, snippets, auto-save, abas deslizáveis e splits horizontais/verticais.
- **Agente Onyx AI Integrado:** sidebar leve em Rust com modo de autonomia prolongada, menções `@`, comandos `/`, ferramentas de arquivo/terminal e **seletor de modelo flutuante** acima do campo de texto (com logos embutidas).
- **Onyx Hub Completo:**
  - **Marketplace de Modelos (1 clique):** modelos prontos com logos automáticas (Relays públicos, Ollama local e APIs conectadas).
  - **Publicar Modelo / API:** exige login GitHub e API Key/Relay válida, lista todos os modelos retornados com logos, etiquetas `FREE` / `LOCAL` / `API` e botão `×` para pular modelos antes de publicar (sem vazar sua chave).
  - **Loja de Skills, Plugins & MCP:** catálogo sincronizado com **1.454+ repositórios GitHub**, busca avançada, paginação por número, **visualizador de README no estilo GitHub**, aba unificada **Instalados** sem duplicatas e **Desinstalar** funcional.
  - **APIs & Login:** login OAuth no OpenRouter (callback local corrigido), GitHub Models, Ollama, OpenAI, Claude, Gemini, DeepSeek, Groq, Mistral, xAI Grok e card dedicado **`+` Adicionar Provedor Personalizado**.
  - **Projetos da Comunidade:** publique e descubra projetos com descrição, tags, fotos e links.
- **15 Temas Completos & Animações Fluidas:** `UiTheme` altera 100% das superfícies, cards, dropdowns padronizados, inputs, modais, cursor e terminal (incluindo temas claros como *Onyx Frost Daylight* e *Light Modern*), com transições suaves com easing cúbico.
- **Terminal ConPTY do Windows:** suporte ANSI truecolor, split e atalhos reais do Windows (`Ctrl+A`, `Ctrl+Backspace`, `Ctrl+Delete`, `Shift`/`Ctrl+Setas`, `Home`/`End`, `Ctrl+C`/`V`, `Ctrl+L`, etc.).
- **Extensões sob Demanda (Node.js):** o host de extensões só inicia quando necessário e desliga quando ocioso.
- **Discord Rich Presence Traduzido & Git:** ícones por linguagem, botão *Ver Site*, diff lado a lado, resolução de conflitos e **Code Drives** (GitHub, GitLab, Codeberg, Bitbucket).

---

## Benchmarks Reais (`v1.0.0`)

| Métrica | OnyxCode v1.0.0 | Editor Electron Típico |
| :--- | :---: | :---: |
| RAM ociosa (Working Set) | **60,8 MB** | 350 – 900+ MB |
| Tamanho do binário | **20,64 MB** | 100 – 450 MB |
| Host de extensões | **Node.js sob demanda** | Sempre ativo |
| Agente de IA integrado | **Rust nativo (~5 MB)** | Webview de 300 – 900 MB |
| Testes automatizados | **62 / 62 passando (0 warnings)** | — |

---

## Instalação

1. Acesse a [página da release v1.0.0](https://github.com/edubarthy/OnyxCode/releases/tag/v1.0.0).
2. Baixe `OnyxCode-v1.0.0-windows-x64.exe` (ou o `.zip` portátil).
3. Execute diretamente — **não precisa de instalador**.
4. Opcionalmente valide a integridade usando `SHA256SUMS.txt`.

> **Privacidade:** seu código, configurações, histórico e chaves API ficam **exclusivamente no seu PC**. O login com Google permanece desabilitado na `v1.0.0` enquanto a configuração/verificação OAuth no Google Cloud é concluída.
