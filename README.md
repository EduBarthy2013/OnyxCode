# OnyxCode

Editor de código desktop **100% Rust nativo** (`eframe/egui` + `syntect` + `ropey` + `portable-pty` + `tokio`), sem Electron e sem Chromium embutido.

- **Site oficial:** https://edubarthy2013.github.io/OnyxCode/
- **Releases (Windows x64):** https://github.com/EduBarthy2013/OnyxCode/releases/latest

> Repositório fechado para código-fonte: este repositório hospeda apenas releases oficiais, README, assets públicos e a página do GitHub Pages.

## Destaques da v0.1.11
- **Consumo enxuto de memória (~80–91 MB de RAM no boot):** pré-visualização de fontes carregada sob demanda (`preview_fonts_active`), sem Chromium embutido.
- **Extensões do VS Code funcionando no Windows:** download priorizado por plataforma (`win32-x64` no VS Marketplace e OpenVSX), suporte a `ctx.extension.packageJSON`, `WebviewViewProvider` com WebView2 na barra lateral, encerramento limpo do `node.exe` ao fechar o app e ocultação automática do WebView2 ao abrir menus (`File`, `Edit`, etc.) para nunca sobrepor a interface.
- **Discord Rich Presence completo e traduzido:** integração direta via Discord IPC (sem precisar de bot ligado), acompanha automaticamente o idioma ativo do app, exibe **218 ícones** do `vscord` com a logo do OnyxCode no canto, suporta **34+ variáveis de template** (`{file_name}`, `{git_branch}`, `{workspace}`, `{problems_count}`, `{line_count}`, etc.) e envia os botões localizados **Ver Site** e **Baixar OnyxCode**.
- **Interface e temas:** 15 temas integrados com padrão **Onyx Black**, modais centralizados e contornos nítidos, logo HiDPI 1:1, assistente de primeira execução (tema, fonte, atalhos e conta), espaçamento real do `×` nas abas e suporte a 6 idiomas (PT-BR, PT-PT, EN, ES, FR, DE).
- **Terminal ConPTY 2D:** grade 2D com sequências de cursor do Windows ConPTY (`CUP`/`CUU`/`CUD`/`ECH`/`DCH`/`ED`/`EL`), repintura rápida e atalhos padrão do PowerShell/CMD.
- **Git & GitHub:** login GitHub por Device Code, navegador de repositórios, abertura silenciosa do navegador (`CREATE_NO_WINDOW`) e logout automático ao detectar token expirado/revogado (`HTTP 401`).

## Principais Recursos
- **Editor:** buffer `Rope`, multi-cursor (`Alt+Click`, `Ctrl+D`, `Alt+Shift+Click`), TextMate highlighting (`syntect`), minimapa, code folding, snippets nativos, find/replace inline e split editor.
- **LSP & DAP:** cliente LSP JSON-RPC/stdio (completion, definition, hover, formatting, rename, diagnostics, semantic tokens) e cliente DAP para depuração.
- **Explorer & Busca:** árvore recursiva respeitando `.gitignore`, file ops completos, busca/replace com regex e watcher em tempo real.
- **Source Control:** status, stage/unstage, discard, commit, histórico, timeline por arquivo, diff lado a lado e detecção de conflitos.
- **Auto-updater:** verificação e download direto das releases do GitHub.

## Limitações atuais (transparente)
- **Plataforma inicial:** releases oficiais atualmente apenas para **Windows 10/11 (x64)**. Linux e macOS ficam para etapas futuras.
- **Aviso do SmartScreen:** o executável ainda não possui certificado EV de assinatura digital pago, então o Windows pode exibir aviso de editor desconhecido.
- **Login com o Google desativado:** temporariamente pausado enquanto o OAuth permanece em modo *Testing* no Google Cloud. O login com o GitHub funciona normalmente.
- **Paridade de extensões:** extensões proprietárias da Microsoft ou que dependam de APIs internas muito específicas do VS Code ainda podem encontrar limitações.

## Nota sobre botões do Discord Rich Presence
O cliente desktop do Discord **não exibe os botões clicáveis** no seu próprio cartão *"Atividade atual"* — eles aparecem normalmente para **outras pessoas** que abrem o seu perfil (já confirmado na resposta `SET_ACTIVITY ok` da IPC do Discord).
