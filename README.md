# OnyxCode

![OnyxCode](https://edubarthy2013.github.io/OnyxCode/og-banner.png)

Editor de código desktop **100% Rust nativo** (`eframe/egui` + `syntect` + `ropey` + `portable-pty` + `tokio`), construído para velocidade real, consumo mínimo de memória e zero Electron.

- **Site oficial:** https://edubarthy2013.github.io/OnyxCode/
- **Download (Windows x64):** https://github.com/EduBarthy2013/OnyxCode/releases/latest
- **Todas as versões:** https://github.com/EduBarthy2013/OnyxCode/releases

> Repositório de distribuição oficial: hospeda releases compiladas para Windows, documentação, assets públicos e a página do GitHub Pages.

## Interface

### Workbench & Onyx AI (estilo Antigravity)
![OnyxCode Workbench & Onyx AI](https://raw.githubusercontent.com/EduBarthy2013/OnyxCode/main/assets/preview-workbench.png)

### Onyx Hub (Modelos, Loja Skills/MCP & Projetos)
![Onyx Hub Marketplace](https://raw.githubusercontent.com/EduBarthy2013/OnyxCode/main/assets/preview-hub.png)

## Por que OnyxCode?
- **Leve de verdade:** inicia em **1 único processo (`~84 MB RAM`, `0,13% CPU` ociosa)** — sem Chromium embutido. Tanto o PowerShell quanto o Extension Host (`node.exe`) rodam **100% sob demanda** e hibernam automaticamente quando ociosos.
- **Onyx AI nativo em Rust (`~5 MB RAM`):** chat minimalista estilo Antigravity com comandos `/` e `@`, múltiplas conversas por projeto, autonomia prolongada com auto-avaliação (`0–10`), login OAuth (OpenRouter), GitHub Models, Ollama local e consulta automática de `/models`.
- **Onyx Hub integrado:** Marketplace de Modelos, Loja de Skills/Plugins/Conectores MCP, compartilhamento de repositórios do GitHub e vitrine de Projetos da Comunidade.
- **Configurações estilo Linear/Raycast:** painel limpo em cartões com `720px` de largura centralizada, detecção automática do idioma do Windows e suporte a 6 idiomas (PT-BR, PT-PT, EN, ES, FR, DE).
- **Extensões do VS Code:** busca no VS Marketplace e OpenVSX priorizando pacotes `win32-x64`, suporte a WebView2 e gerenciamento manual/sob demanda pelo indicador `ExtHost` na barra inferior.
- **Discord Rich Presence nativo:** conecta diretamente via Discord IPC (sem precisar de bot ligado), acompanha o idioma do app, exibe 218 ícones do `vscord` com a logo do OnyxCode no canto, aceita 34+ variáveis de template e inclui botões localizados para o site e download.

## Principais Recursos
- **Editor:** buffer `Rope`, multi-cursor (`Alt+Click`, `Ctrl+D`, `Alt+Shift+Click`), TextMate highlighting (`syntect`), minimapa, overview ruler, code folding, snippets nativos, find/replace inline e editor dividido.
- **Onyx AI:** leitura/edição segura no workspace, execução de comandos, `git status`/`git diff`, `web_fetch`, modo de autonomia prolongada (`grade_work` `0–10`) e modal próprio de configurações.
- **Onyx Hub:** catálogo sincronizável (`ai-catalog.json`) com modelos gratuitos/públicos/locais/oficiais, skills/plugins/MCPs oficiais e publicação de repositórios GitHub e projetos da comunidade.
- **Terminal integrado:** grade 2D nativa com `portable-pty` e repaint adaptativo ConPTY do Windows, split horizontal, múltiplas abas e Remote-SSH.
- **Live Server nativo:** botão **Go Live** direto na barra inferior em Rust puro (sem depender de `node.exe`).
- **LSP, DAP & Tasks:** cliente LSP JSON-RPC/stdio (completion, hover, definition, formatting, rename, diagnostics e semantic tokens), cliente DAP para depuração e Tasks Runner para `cargo`/`npm`.
- **Explorer & Busca:** árvore recursiva respeitando `.gitignore`, operações de arquivo completas, busca/replace com regex e watcher em tempo real.
- **Git & GitHub:** status, stage/unstage, discard, commit, histórico, timeline por arquivo, diff lado a lado, detecção de conflitos, login por Device Code e logout automático em token expirado (`HTTP 401`).
- **Personalização:** 15 temas integrados (Onyx Black padrão), assistente inicial guiado, pré-visualização de fontes sob demanda, atalhos configuráveis e auto-updater direto do GitHub Releases.

## Atalhos Principais

| Ação | Atalho |
| --- | --- |
| Paleta de comandos | `Ctrl+Shift+P` |
| Abrir arquivo rápido | `Ctrl+P` |
| Buscar em todos os arquivos | `Ctrl+Shift+F` |
| Adicionar próxima ocorrência | `Ctrl+D` |
| Multi-cursor manual | `Alt+Click` |
| Seleção em coluna | `Alt+Shift+Click` |
| Configurações | `Ctrl+,` |
| Alternar terminal | `Ctrl+\`` |
| Renomear arquivo / símbolo | `F2` |
| Salvar | `Ctrl+S` |

## Limitações atuais
- **Plataforma:** releases oficiais atualmente disponíveis para **Windows 10/11 (x64)**. Portes para Linux e macOS ficam para etapas futuras.
- **Aviso do SmartScreen:** o executável ainda não possui certificado EV de assinatura digital pago, então o Windows pode exibir aviso de editor desconhecido.
- **Login com o Google:** temporariamente desativado enquanto o OAuth permanece em modo *Testing* no Google Cloud. O login com o GitHub funciona normalmente.
- **Paridade de extensões:** extensões proprietárias da Microsoft ou que dependam de APIs internas muito específicas do VS Code ainda podem encontrar limitações.

## Nota sobre botões do Discord Rich Presence
O cliente desktop do Discord oculta botões clicáveis no seu próprio cartão *"Atividade atual"*, mas os exibe normalmente para outras pessoas que abrem o seu perfil.
