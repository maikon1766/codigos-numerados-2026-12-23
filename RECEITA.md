# 🧬 Receita para recriar: Maikon Caldeira — Aplicativos

_Gerada sem IA, lendo 99 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** Maikon Caldeira — Aplicativos
- **Partes de código:** 71 (71 tela, 0 logica, 0 servidor, 0 dados, 0 estilo)
- **Tem servidor (rotas /api):** não — dá para ser só HTML
- **Peças de fora (bibliotecas):** react, react-dom, sk-mod:, wouter

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-1.js            ← AI Studio PC — Título (era 1.html)
js/15-10.js           ← Oficina SK — 📂 ' + e(titulo(r, nome)) + ' (era 10.html)
js/20-11.js           ← Sem Chiclete — tira o esticar sem travar — 🫧 Sem Chiclete (era 11.html)
js/25-12.js           ← TSX para HTML — ⚛️ TSX → HTML (teste) (era 12.html)
js/30-13.js           ← Gerador de Texto — 📝 Gerador de Texto (era 13.html)
js/35-14.js           ← Chat Leve (econômico) — 💬 Chat Leve econômico (era 14.html)
js/40-15.js           ← Recorta e Monta — ✂️ Recorta e Monta — sem IA, não gasta crédito (era 15.html)
js/45-16.js           ← Meu App Modular — 🧩 Meu App Modular (era 16.html)
js/50-17.js           ← Testador de APIs — 🧪 Testador de APIs (era 17.html)
js/55-18.js           ← Chat Leve — 💬 Chat Leve (era 18.html)
js/60-19.js           ← SK Um por Um (era 19.html)
js/65-2.js            ← Meu Chat — Meu Chat (era 2.html)
js/70-20.js           ← Manual Único — SK Jurídico — ⚖️ SK Jurídico — MANUAL ÚNICO (todos os m (era 20.html)
js/75-21.js           ← Meu Caminho (era 21.html)
js/80-22.js           ← Testar IA — 🧪 Testar IA (era 22.html)
js/85-23.js           ← Juntar MDs — 📚 Juntar MDs num só (era 23.html)
js/90-24.js           ← Juntar MDs — 📚 Juntar MDs num só (era 24.html)
js/91-25.js           ← Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor (era 25.html)
js/92-26.js           ← Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor (era 26.html)
js/93-27.js           ← 🧹 Faxina SK — ♻️ Restaurador Universal v21/11-A (era 27.html)
js/94-28.js           ← ExtractorJuridico.tsx (versão HTML) (era 28.html)
js/95-29.js           ← guia.tsx (versão HTML) (era 29.html)
js/96-3.js            ← SK Um por Um — '+U.esc(cv.titulo)+' (era 3.html)
js/97-31.js           ← Receitas Prontas — 📜 Receitas Prontas (era 31.html)
js/98-32.js           ← AI Studio PC — Título (era 32.html)
js/98-33.js           ← Raio-X da Pasta — 🗂 Raio-X da Pasta (era 33.html)
js/98-35.js           ← Receitas Prontas — 📜 Receitas Prontas (era 35.html)
js/98-36.js           ← Receitas Prontas — 📜 Receitas Prontas (era 36.html)
js/98-37.js           ← TSX para HTML — ⚛️ TSX → HTML (teste) (era 37.html)
js/98-38.js           ← Receitas Prontas — 📜 Receitas Prontas (era 38.html)
js/98-39.js           ← TSX para HTML — ⚛️ TSX → HTML (teste) (era 39.html)
js/98-4.js            ← Cesta de Ideias — 🧺 Cesta de Ideias (era 4.html)
js/98-40.js           ← Juntador de Projetos — Plus — 🔧 Juntador de Projetos — Plus (era 40.html)
js/98-41.js           ← Monta Projeto — 🧩 Monta Projeto (era 41.html)
js/98-42.js           ← Monta Projeto — 🧩 Monta Projeto (era 42.html)
js/98-43.js           ← Gerador de Estrutura de Pastas — 📁 Gerador de Estrutura de Pastas (era 43.html)
js/98-44.js           ← 🔧 Juntador Pro — 🔧 Juntador Pro (era 44.html)
js/98-45.js           ← Mesa: Divisor-22.html + Juntador-2.html (era 45.html)
js/98-46.js           ← 🔍 Explorador de ZIP — 🔍 Explorador de ZIP — abre um arquivo por vez, (era 46.html)
js/98-47.js           ← Sem Chiclete — tira o esticar sem travar — 🫧 Sem Chiclete (era 47.html)
js/98-48.js           ← Cofre SK — 🔐 Cofre SK (era 48.html)
js/98-49.js           ← Analisador Local de Projetos — V2 — Analisador Local de Projetos — V2 (era 49.html)
js/98-5.js            ← Analisador Local de Projetos — V2 — Analisador Local de Projetos — V2 (era 5.html)
js/98-50.js           ← Conversor de Imagem Econômico — 🖼️ Conversor de Imagem Econômico (era 50.html)
js/98-51.js           ← Restaurador Universal — ♻️ Restaurador Universal v21/11-A (era 51.html)
js/98-52.js           ← Detector e Corretor de API — 🔍 Detector de Problemas de API (era 52.html)
js/98-53.js           ← 🔬 Dissecador de Código — 🔬 Dissecador de Código (era 53.html)
js/98-54.js           ← Cofre SK — 🔐 Cofre SK (era 54.html)
js/98-55.js           ← Arrumador de Backups — 🗃 Arrumador de Backups (era 55.html)
js/98-56.js           ← Comparador de Versões — ⚖️ Comparador de Versões (era 56.html)
js/98-57.js           ← Restaurador Universal — ♻️ Restaurador Universal v21/11-A (era 57.html)
js/98-58.js           ← Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar (era 58.html)
js/98-59.js           ← 🔬 Dissecador de Código — 🔬 Dissecador de Código (era 59.html)
js/98-6.js            ← Conversor de Imagem Econômico — 🖼️ Conversor de Imagem Econômico (era 6.html)
js/98-60.js           ← Faxina de Projetos — 🧹 Faxina de Projetos (era 60.html)
js/98-61.js           ← 🧹 Faxina de Repetidos — 🧹 Faxina de Repetidos (era 61.html)
js/98-62.js           ← Numerador de Códigos — 🔢 Numerador de Códigos (era 62.html)
js/98-63.js           ← Faxina SK — Celular — 🧹 Faxina SK — celular (era 63.html)
js/98-64.js           ← Liberar Espaço no Celular — 🧹 Liberar espaço no celular (era 64.html)
js/98-65.js           ← Regras do Jurídico — Regras do Jurídico (era 65.html)
js/98-66.js           ← AI Studio PC — Título (era 66.html)
js/98-67.js           ← catalogo-codigos-2026-12-04.md — catalogo-codigos-2026-12-04.md (era 67.html)
js/98-68.js           ← Extrator de Regras — 🧩 Extrator de Regras (era 68.html)
js/98-69.js           ← Gerador de Arquivo .env — Gerador de Arquivo .env (era 69.html)
js/98-7.js            ← 🔓 Destravar HTML — 🔓 Destravar HTML (era 7.html)
js/98-70.js           ← Manual 1 — Manual Básico: Variáveis de Ambiente e Chaves Secretas (era 70.html)
js/98-71.js           ← Extrator Jurídico — Maikon Caldeira OAB/MG 183712 (era 71.html)
js/98-8.js            ← Detector e Corretor de API — 🔍 Detector de Problemas de API (era 8.html)
js/98-9.js            ← Juntador de Projetos — Plus — 🔧 Juntador de Projetos — Plus (era 9.html)
js/98-hub.js          ← codigos-numerados-2026-12-23 — codigos-numerados-2026-12-23 (era hub.html)
js/98-inicio.js       ← Maikon Caldeira — Aplicativos — MAIKON CALDEIRA (era index.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `1.html` | `js/10-1.js` | tela | AI Studio PC — Título | — |
| 2 | `10.html` | `js/15-10.js` | tela | Oficina SK — 📂 ' + e(titulo(r, nome)) + ' | — |
| 3 | `11.html` | `js/20-11.js` | tela | Sem Chiclete — tira o esticar sem travar — 🫧 Sem Chiclete | — |
| 4 | `12.html` | `js/25-12.js` | tela | TSX para HTML — ⚛️ TSX → HTML (teste) | — |
| 5 | `13.html` | `js/30-13.js` | tela | Gerador de Texto — 📝 Gerador de Texto | — |
| 6 | `14.html` | `js/35-14.js` | tela | Chat Leve (econômico) — 💬 Chat Leve econômico | — |
| 7 | `15.html` | `js/40-15.js` | tela | Recorta e Monta — ✂️ Recorta e Monta — sem IA, não gasta crédito | app.css, app.js |
| 8 | `16.html` | `js/45-16.js` | tela | Meu App Modular — 🧩 Meu App Modular | 30-meu-modulo.js |
| 9 | `17.html` | `js/50-17.js` | tela | Testador de APIs — 🧪 Testador de APIs | x |
| 10 | `18.html` | `js/55-18.js` | tela | Chat Leve — 💬 Chat Leve | — |
| 11 | `19.html` | `js/60-19.js` | tela | SK Um por Um | , main.jsx |
| 12 | `2.html` | `js/65-2.js` | tela | Meu Chat — Meu Chat | manifest.json |
| 13 | `20.html` | `js/70-20.js` | tela | Manual Único — SK Jurídico — ⚖️ SK Jurídico — MANUAL ÚNICO (todos os manuais juntos, sem r | storage.js |
| 14 | `21.html` | `js/75-21.js` | tela | Meu Caminho | — |
| 15 | `22.html` | `js/80-22.js` | tela | Testar IA — 🧪 Testar IA | — |
| 16 | `23.html` | `js/85-23.js` | tela | Juntar MDs — 📚 Juntar MDs num só | — |
| 17 | `24.html` | `js/90-24.js` | tela | Juntar MDs — 📚 Juntar MDs num só | — |
| 18 | `25.html` | `js/91-25.js` | tela | Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor | — |
| 19 | `26.html` | `js/92-26.js` | tela | Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor | — |
| 20 | `27.html` | `js/93-27.js` | tela | 🧹 Faxina SK — ♻️ Restaurador Universal v21/11-A | — |
| 21 | `28.html` | `js/94-28.js` | tela | ExtractorJuridico.tsx (versão HTML) | — |
| 22 | `29.html` | `js/95-29.js` | tela | guia.tsx (versão HTML) | — |
| 23 | `3.html` | `js/96-3.js` | tela | SK Um por Um — '+U.esc(cv.titulo)+' | , main.jsx |
| 24 | `31.html` | `js/97-31.js` | tela | Receitas Prontas — 📜 Receitas Prontas | — |
| 25 | `32.html` | `js/98-32.js` | tela | AI Studio PC — Título | jszip.min.js, segredos.js, pc-extras.js, pc-acoes.js |
| 26 | `33.html` | `js/98-33.js` | tela | Raio-X da Pasta — 🗂 Raio-X da Pasta | — |
| 27 | `35.html` | `js/98-35.js` | tela | Receitas Prontas — 📜 Receitas Prontas | — |
| 28 | `36.html` | `js/98-36.js` | tela | Receitas Prontas — 📜 Receitas Prontas | — |
| 29 | `37.html` | `js/98-37.js` | tela | TSX para HTML — ⚛️ TSX → HTML (teste) | — |
| 30 | `38.html` | `js/98-38.js` | tela | Receitas Prontas — 📜 Receitas Prontas | — |
| 31 | `39.html` | `js/98-39.js` | tela | TSX para HTML — ⚛️ TSX → HTML (teste) | — |
| 32 | `4.html` | `js/98-4.js` | tela | Cesta de Ideias — 🧺 Cesta de Ideias | manifest.json |
| 33 | `40.html` | `js/98-40.js` | tela | Juntador de Projetos — Plus — 🔧 Juntador de Projetos — Plus | — |
| 34 | `41.html` | `js/98-41.js` | tela | Monta Projeto — 🧩 Monta Projeto | — |
| 35 | `42.html` | `js/98-42.js` | tela | Monta Projeto — 🧩 Monta Projeto | — |
| 36 | `43.html` | `js/98-43.js` | tela | Gerador de Estrutura de Pastas — 📁 Gerador de Estrutura de Pastas | — |
| 37 | `44.html` | `js/98-44.js` | tela | 🔧 Juntador Pro — 🔧 Juntador Pro | — |
| 38 | `45.html` | `js/98-45.js` | tela | Mesa: Divisor-22.html + Juntador-2.html | — |
| 39 | `46.html` | `js/98-46.js` | tela | 🔍 Explorador de ZIP — 🔍 Explorador de ZIP — abre um arquivo por vez, sem travar | — |
| 40 | `47.html` | `js/98-47.js` | tela | Sem Chiclete — tira o esticar sem travar — 🫧 Sem Chiclete | — |
| 41 | `48.html` | `js/98-48.js` | tela | Cofre SK — 🔐 Cofre SK | — |
| 42 | `49.html` | `js/98-49.js` | tela | Analisador Local de Projetos — V2 — Analisador Local de Projetos — V2 | — |
| 43 | `5.html` | `js/98-5.js` | tela | Analisador Local de Projetos — V2 — Analisador Local de Projetos — V2 | — |
| 44 | `50.html` | `js/98-50.js` | tela | Conversor de Imagem Econômico — 🖼️ Conversor de Imagem Econômico | — |
| 45 | `51.html` | `js/98-51.js` | tela | Restaurador Universal — ♻️ Restaurador Universal v21/11-A | — |
| 46 | `52.html` | `js/98-52.js` | tela | Detector e Corretor de API — 🔍 Detector de Problemas de API | — |
| 47 | `53.html` | `js/98-53.js` | tela | 🔬 Dissecador de Código — 🔬 Dissecador de Código | jszip.min.js |
| 48 | `54.html` | `js/98-54.js` | tela | Cofre SK — 🔐 Cofre SK | — |
| 49 | `55.html` | `js/98-55.js` | tela | Arrumador de Backups — 🗃 Arrumador de Backups | — |
| 50 | `56.html` | `js/98-56.js` | tela | Comparador de Versões — ⚖️ Comparador de Versões | — |
| 51 | `57.html` | `js/98-57.js` | tela | Restaurador Universal — ♻️ Restaurador Universal v21/11-A | — |
| 52 | `58.html` | `js/98-58.js` | tela | Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar | ,  |
| 53 | `59.html` | `js/98-59.js` | tela | 🔬 Dissecador de Código — 🔬 Dissecador de Código | jszip.min.js |
| 54 | `6.html` | `js/98-6.js` | tela | Conversor de Imagem Econômico — 🖼️ Conversor de Imagem Econômico | — |
| 55 | `60.html` | `js/98-60.js` | tela | Faxina de Projetos — 🧹 Faxina de Projetos | — |
| 56 | `61.html` | `js/98-61.js` | tela | 🧹 Faxina de Repetidos — 🧹 Faxina de Repetidos | — |
| 57 | `62.html` | `js/98-62.js` | tela | Numerador de Códigos — 🔢 Numerador de Códigos | — |
| 58 | `63.html` | `js/98-63.js` | tela | Faxina SK — Celular — 🧹 Faxina SK — celular | — |
| 59 | `64.html` | `js/98-64.js` | tela | Liberar Espaço no Celular — 🧹 Liberar espaço no celular | — |
| 60 | `65.html` | `js/98-65.js` | tela | Regras do Jurídico — Regras do Jurídico | — |
| 61 | `66.html` | `js/98-66.js` | tela | AI Studio PC — Título | guia-maikon.js, jszip.min.js, segredos.js, pc-extras.js |
| 62 | `67.html` | `js/98-67.js` | tela | catalogo-codigos-2026-12-04.md — catalogo-codigos-2026-12-04.md | — |
| 63 | `68.html` | `js/98-68.js` | tela | Extrator de Regras — 🧩 Extrator de Regras | jszip.min.js |
| 64 | `69.html` | `js/98-69.js` | tela | Gerador de Arquivo .env — Gerador de Arquivo .env | — |
| 65 | `7.html` | `js/98-7.js` | tela | 🔓 Destravar HTML — 🔓 Destravar HTML | — |
| 66 | `70.html` | `js/98-70.js` | tela | Manual 1 — Manual Básico: Variáveis de Ambiente e Chaves Secretas | — |
| 67 | `71.html` | `js/98-71.js` | tela | Extrator Jurídico — Maikon Caldeira OAB/MG 183712 | — |
| 68 | `8.html` | `js/98-8.js` | tela | Detector e Corretor de API — 🔍 Detector de Problemas de API | — |
| 69 | `9.html` | `js/98-9.js` | tela | Juntador de Projetos — Plus — 🔧 Juntador de Projetos — Plus | — |
| 70 | `hub.html` | `js/98-hub.js` | tela | codigos-numerados-2026-12-23 — codigos-numerados-2026-12-23 | hub.webmanifest, favicon.ico, icon.svg, apple-touch-icon.png |
| 71 | `index.html` | `js/98-inicio.js` | tela | Maikon Caldeira — Aplicativos — MAIKON CALDEIRA | manifest.json, favicon.ico, icon.svg, apple-touch-icon.png |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "Maikon Caldeira — Aplicativos" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-1.js` (era `1.html`, 5772 linhas)

```text
Crie js/10-1.js. Ele faz: AI Studio PC — Título.
O original usava as bibliotecas react, react-dom: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search, http://127.0.0.1:7790/falar, kits/, dados/x.json, kits/servir.py, https://openrouter.ai/api/v1/models, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-10.js` (era `10.html`, 498 linhas)

```text
Crie js/15-10.js. Ele faz: Oficina SK — 📂 ' + e(titulo(r, nome)) + '.
No app original ele tinha estas funções/partes: lerPdf, lerDocx, dataBr, escRe, trecho, organizar, limpar, titulo, paraIA, textoLimpo, paginaHtml, filtros, pintar, escolhidos, aplicar, escolher, abrir_pasta, garantir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-11.js` (era `11.html`, 206 linhas)

```text
Crie js/20-11.js. Ele faz: Sem Chiclete — tira o esticar sem travar — 🫧 Sem Chiclete.
No app original ele tinha estas funções/partes: rola, esc, analisar, consertar, pintar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-12.js` (era `12.html`, 254 linhas)

```text
Crie js/25-12.js. Ele faz: TSX para HTML — ⚛️ TSX → HTML (teste).
No app original ele tinha estas funções/partes: esc, norm, achar, resolver, ehPacote, pacoteDe, carregarBabel, b64, visita, useSk, createRoot, fazerMapa, usadas, montar, aviso, desc, pulo.
O original usava as bibliotecas sk-mod:, react-dom, react, wouter: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-13.js` (era `13.html`, 577 linhas)

```text
Crie js/30-13.js. Ele faz: Gerador de Texto — 📝 Gerador de Texto.
No app original ele tinha estas funções/partes: anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, provedorDaChave, chave, mascarar, montarPedido, escolherIA, falarComIA, respostaSSE, mandar.
Ele chamava estes endereços: http://127.0.0.1:7790/falar, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-14.js` (era `14.html`, 492 linhas)

```text
Crie js/35-14.js. Ele faz: Chat Leve (econômico) — 💬 Chat Leve econômico.
No app original ele tinha estas funções/partes: aviso, chaves, provAtual, status, todos, nova, salvarConv, arquivarConv, desenharProntos, cliqueChip, limpaFala, desenhar, nomeBloco, partes, balao, verCodigo, copiar, explicar.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/, http://127.0.0.1:7790/ping, http://127.0.0.1:7790/falar, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, https://api.github.com/repos/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-15.js` (era `15.html`, 186 linhas)

```text
Crie js/40-15.js. Ele faz: Recorta e Monta — ✂️ Recorta e Monta — sem IA, não gasta crédito.
No app original ele tinha estas funções/partes: aviso, salvarMont, carregarZip, fechaChave, pedacos, add, pintarProj, verArquivo, etiqueta, sugerido, levar, pintarMont, editar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-16.js` (era `16.html`, 141 linhas)

```text
Crie js/45-16.js. Ele faz: Meu App Modular — 🧩 Meu App Modular.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-17.js` (era `17.html`, 224 linhas)

```text
Crie js/50-17.js. Ele faz: Testador de APIs — 🧪 Testador de APIs.
No app original ele tinha estas funções/partes: aviso, carregarJSZip, lerZip, linhaDe, analisar, add, uniq, casa, problemas, desenharResumo, linhaRota, desenharLista, preencherParams, reception, abrirCaixa, pedirCaixa, classificar, testar.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:11434/api/tags. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/55-18.js` (era `18.html`, 451 linhas)

```text
Crie js/55-18.js. Ele faz: Chat Leve — 💬 Chat Leve.
No app original ele tinha estas funções/partes: aviso, chaves, provAtual, status, todos, nova, salvarConv, arquivarConv, desenharProntos, cliqueChip, limpaFala, desenhar, balao, copiar, explicar, ollamaUrl, perguntarIA, enviar.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, https://api.github.com/repos/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 11 — `js/60-19.js` (era `19.html`, 898 linhas)

```text
Crie js/60-19.js. Ele faz: SK Um por Um.
No app original ele tinha estas funções/partes: abrir, lerZip, importar, ghTok, b64txt, importarRepo, pega, ligarGH, grupo, desenhar, dir, juntarCaminho, achar, resolver, aliasesDe, calcular, fatiar, cfg.
O original usava as bibliotecas react, react-dom: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://raw.githubusercontent.com/, /api/..., /proxy/ia, dados/x.json, /pc/verificar, /pc/preparar-exe. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 12 — `js/65-2.js` (era `2.html`, 5660 linhas)

```text
Crie js/65-2.js. Ele faz: Meu Chat — Meu Chat.
No app original ele tinha estas funções/partes: rola, abrir, req, loja, temFotos, semFotos, ligado, guardarSemInternet, subirPendentes, liberar, ocupa, codsDaNuvem, enxugar, papelJwt, achar, tampar, ehSecreta, traduzir.
Ele chamava estes endereços: http://127.0.0.1:11434/api/tags, /proxy/ia, https://corsproxy.io/?, https://openrouter.ai/api/v1/models, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, https://api.github.com/repos/, docs/, https://google.serper.dev/search, https://api.tavily.com/search, https://api.search.brave.com/res/v1/web/search?count=8&country=BR&search_lang=pt-br&q=, https://r.jina.ai/, http://127.0.0.1:, https://api.github.com, voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 13 — `js/70-20.js` (era `20.html`, 2200 linhas)

```text
Crie js/70-20.js. Ele faz: Manual Único — SK Jurídico — ⚖️ SK Jurídico — MANUAL ÚNICO (todos os manuais juntos, sem repetição).
No app original ele tinha estas funções/partes: baixar, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 14 — `js/75-21.js` (era `21.html`, 472 linhas)

```text
Crie js/75-21.js. Ele faz: Meu Caminho.
No app original ele tinha estas funções/partes: pintar, reg, qualProv, cfg, jeito, promptDe, modelo, explicar, perguntar, lista, status, chaveDigitada, naoReconheci, texto, pedido, ics, fim, item.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models?key=, https://api.groq.com/openai/v1/models, https://openrouter.ai/api/v1/models, https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 15 — `js/80-22.js` (era `22.html`, 449 linhas)

```text
Crie js/80-22.js. Ele faz: Testar IA — 🧪 Testar IA.
No app original ele tinha estas funções/partes: anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, provedorDaChave, chave, mascarar, montarPedido, escolherIA, falarComIA, respostaSSE, mandar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 16 — `js/85-23.js` (era `23.html`, 216 linhas)

```text
Crie js/85-23.js. Ele faz: Juntar MDs — 📚 Juntar MDs num só.
No app original ele tinha estas funções/partes: aviso, ler, gravar, tema, ehMd, natural, carregarJSZip, receber, desenhar, ancora, juntar, nomeArq, copiarTexto, montarP.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 17 — `js/90-24.js` (era `24.html`, 200 linhas)

```text
Crie js/90-24.js. Ele faz: Juntar MDs — 📚 Juntar MDs num só.
No app original ele tinha estas funções/partes: aviso, ler, gravar, tema, ehMd, natural, carregarJSZip, receber, desenhar, ancora, juntar, nomeArq, copiarTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 18 — `js/91-25.js` (era `25.html`, 343 linhas)

```text
Crie js/91-25.js. Ele faz: Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor.
No app original ele tinha estas funções/partes: anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, chave, mascarar, montarPedido, escolherIA, falarComIA, respostaSSE, mandar, crud.
Ele chamava estes endereços: /api/settings/keys, /api/ai/process, /api/ementas, /api/export/docx. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 19 — `js/92-26.js` (era `26.html`, 364 linhas)

```text
Crie js/92-26.js. Ele faz: Teste do Porteiro — 🚪 Teste do Porteiro — SK Jurídico sem servidor.
No app original ele tinha estas funções/partes: anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, provedorDaChave, chave, mascarar, montarPedido, escolherIA, falarComIA, respostaSSE, mandar.
Ele chamava estes endereços: /api/settings/keys, /api/ai/process, /api/ementas, /api/export/docx. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 20 — `js/93-27.js` (era `27.html`, 519 linhas)

```text
Crie js/93-27.js. Ele faz: 🧹 Faxina SK — ♻️ Restaurador Universal v21/11-A.
No app original ele tinha estas funções/partes: rola.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 21 — `js/94-28.js` (era `28.html`, 1391 linhas)

```text
Crie js/94-28.js. Ele faz: ExtractorJuridico.tsx (versão HTML).
No app original ele tinha estas funções/partes: aviso, fetchViaProxy, parseMeta, parseAssets, parseLinks, parseScripts, parseApis, detectTech, parseAll, dlBlob, ExtractorJuridico, doExtract, getSameOriginLinks, filteredScripts, filteredAssets, filteredLinks, dlScripts, dlHtml.
O original usava as bibliotecas react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ${base}/api/proxy?url=${encodeURIComponent(url)}. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 22 — `js/95-29.js` (era `29.html`, 625 linhas)

```text
Crie js/95-29.js. Ele faz: guia.tsx (versão HTML).
No app original ele tinha estas funções/partes: aviso, tabCls, Card, Badge, GuiaPage.
O original usava as bibliotecas react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 23 — `js/96-3.js` (era `3.html`, 879 linhas)

```text
Crie js/96-3.js. Ele faz: SK Um por Um — '+U.esc(cv.titulo)+'.
No app original ele tinha estas funções/partes: rola.
O original usava as bibliotecas react, react-dom: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://raw.githubusercontent.com/, /proxy/ia, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:7790/ping, http://127.0.0.1:7790/falar, http://127.0.0.1:11434/api/tags, https://api.github.com, /pc/verificar, http://127.0.0.1:, /pc/preparar-exe. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 24 — `js/97-31.js` (era `31.html`, 32 linhas)

```text
Crie js/97-31.js. Ele faz: Receitas Prontas — 📜 Receitas Prontas.
No app original ele tinha estas funções/partes: escolher, abrir_pasta, garantir, limpar, trecho, data_br, pegar_projeto, linha_de, padrao, existe, sec, roda.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 25 — `js/98-32.js` (era `32.html`, 1942 linhas)

```text
Crie js/98-32.js. Ele faz: AI Studio PC — Título.
No app original ele tinha estas funções/partes: desligar, rol, est, uid, isMobile, escapeHtml, copyText, activeConv, MODULE_Storage, pacote, idb, salvarIdb, lerIdb, marcarSalvo, save, carregarIdb, saveSoon, load.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 26 — `js/98-33.js` (era `33.html`, 236 linhas)

```text
Crie js/98-33.js. Ele faz: Raio-X da Pasta — 🗂 Raio-X da Pasta.
No app original ele tinha estas funções/partes: esc, fmt, pausa, indiceZip, u64, bytesDe, SUSPEITO, montar, somar, linhaArq, pintar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 27 — `js/98-35.js` (era `35.html`, 32 linhas)

```text
Crie js/98-35.js. Ele faz: Receitas Prontas — 📜 Receitas Prontas.
No app original ele tinha estas funções/partes: escolher, abrir_pasta, garantir, limpar, trecho, data_br, pegar_projeto, linha_de, padrao, existe, sec, roda.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 28 — `js/98-36.js` (era `36.html`, 32 linhas)

```text
Crie js/98-36.js. Ele faz: Receitas Prontas — 📜 Receitas Prontas.
No app original ele tinha estas funções/partes: escolher, abrir_pasta, garantir, pegar_projeto, linha_de, padrao, existe, sec, roda, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 29 — `js/98-37.js` (era `37.html`, 229 linhas)

```text
Crie js/98-37.js. Ele faz: TSX para HTML — ⚛️ TSX → HTML (teste).
No app original ele tinha estas funções/partes: esc, norm, achar, resolver, ehPacote, pacoteDe, carregarBabel, b64, visita, useSk, createRoot, montar, aviso, pulo.
O original usava as bibliotecas sk-mod:, react-dom, react, wouter: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 30 — `js/98-38.js` (era `38.html`, 32 linhas)

```text
Crie js/98-38.js. Ele faz: Receitas Prontas — 📜 Receitas Prontas.
No app original ele tinha estas funções/partes: escolher, abrir_pasta, garantir, roda, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 31 — `js/98-39.js` (era `39.html`, 209 linhas)

```text
Crie js/98-39.js. Ele faz: TSX para HTML — ⚛️ TSX → HTML (teste).
No app original ele tinha estas funções/partes: esc, norm, achar, resolver, ehPacote, pacoteDe, carregarBabel, b64, visita, montar, aviso.
O original usava as bibliotecas sk-mod:, react-dom, react: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 32 — `js/98-4.js` (era `4.html`, 349 linhas)

```text
Crie js/98-4.js. Ele faz: Cesta de Ideias — 🧺 Cesta de Ideias.
No app original ele tinha estas funções/partes: aviso, abrirDB, guardar, ler, salvar, pintarOnde, carregarZip, novoId, tam, pintar, profundidades, blocosJS, tenta, fecha, blocosCSS, blocosMD, blocosDe, linhaDe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 33 — `js/98-40.js` (era `40.html`, 280 linhas)

```text
Crie js/98-40.js. Ele faz: Juntador de Projetos — Plus — 🔧 Juntador de Projetos — Plus.
No app original ele tinha estas funções/partes: esc, fmt, ICO, por, adicionar, render, log, pega, resolver, acha, b64, rola, semChiclete, diagnosticar, embutirPagina, abrir, baixarF.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 34 — `js/98-41.js` (era `41.html`, 341 linhas)

```text
Crie js/98-41.js. Ele faz: Monta Projeto — 🧩 Monta Projeto.
No app original ele tinha estas funções/partes: esc, limpa, ehTexto, por, extrair, atual, pintar, mover, renomear, principal, resolver, refsDe, relatorio, b64, dataUrl, embutir, abrirPagina, juntar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 35 — `js/98-42.js` (era `42.html`, 297 linhas)

```text
Crie js/98-42.js. Ele faz: Monta Projeto — 🧩 Monta Projeto.
No app original ele tinha estas funções/partes: esc, limpa, ehTexto, por, extrair, atual, pintar, principal, resolver, refsDe, relatorio, b64, dataUrl, embutir, abrirPagina, baixar, pasta, fim.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 36 — `js/98-43.js` (era `43.html`, 190 linhas)

```text
Crie js/98-43.js. Ele faz: Gerador de Estrutura de Pastas — 📁 Gerador de Estrutura de Pastas.
No app original ele tinha estas funções/partes: init, limparNome, adicionarCustom, removerCustom, renderCustom, gerarScript, copiarScript, limparTudo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 37 — `js/98-44.js` (era `44.html`, 628 linhas)

```text
Crie js/98-44.js. Ele faz: 🔧 Juntador Pro — 🔧 Juntador Pro.
No app original ele tinha estas funções/partes: adicionarMais, processarEntrada, lerZip, adicionarArquivo, definirPrincipal, mudarPrincipal, renderArquivos, moverCima, moverBaixo, toggleSel, selecionarTodos, desmarcarTodos, verArquivo, mudarTab, renderVisual, juntar, mudarTabResult, baixarFinal.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 38 — `js/98-45.js` (era `45.html`, 1 linhas)

```text
Crie js/98-45.js. Ele faz: Mesa: Divisor-22.html + Juntador-2.html.
No app original ele tinha estas funções/partes: processarArquivo, processarZip, dividir, dividirEmSecoes, renderPartes, selecionarParte, mudarTab, atualizarVisual, baixarParte, baixarParteId, baixarTudo, baixarIndice, copiarParte, lerTexto, addLog, limparTudo, formatBytes, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 39 — `js/98-46.js` (era `46.html`, 414 linhas)

```text
Crie js/98-46.js. Ele faz: 🔍 Explorador de ZIP — 🔍 Explorador de ZIP — abre um arquivo por vez, sem travar.
No app original ele tinha estas funções/partes: lerZip, processarEntrada, tipoDeExt, atualizarContadores, filtrarTipo, renderLista, selecionarArq, mostrarArquivo, trocarAba, mostrarCodigo, mostrarVisual, mostrarVazio, baixarArquivo, escH, escAttr, formatBytes, contarLinhas.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 40 — `js/98-47.js` (era `47.html`, 188 linhas)

```text
Crie js/98-47.js. Ele faz: Sem Chiclete — tira o esticar sem travar — 🫧 Sem Chiclete.
No app original ele tinha estas funções/partes: rola, esc, analisar, consertar, pintar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 41 — `js/98-48.js` (era `48.html`, 259 linhas)

```text
Crie js/98-48.js. Ele faz: Cofre SK — 🔐 Cofre SK.
No app original ele tinha estas funções/partes: ler, gravar, semBarra, cfg, configurado, salvarCfg, erroLegivel, pedir, auth, guardarSessao, pegarJwt, jwt, criarConta, entrar, sair, usuario, api, fazer.
Ele chamava estes endereços: tabelas.sql. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 42 — `js/98-49.js` (era `49.html`, 1482 linhas)

```text
Crie js/98-49.js. Ele faz: Analisador Local de Projetos — V2 — Analisador Local de Projetos — V2.
No app original ele tinha estas funções/partes: extension, normalize, setStatus, formatBytes, importFiles, renderFileList, openFile, updateEditorInfo, scheduleSave, saveProject, restoreProject, pasteCode, newFile, downloadCurrent, downloadBlob, createElement, heading, card.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 43 — `js/98-5.js` (era `5.html`, 1482 linhas)

```text
Crie js/98-5.js. Ele faz: Analisador Local de Projetos — V2 — Analisador Local de Projetos — V2.
No app original ele tinha estas funções/partes: extension, normalize, setStatus, formatBytes, importFiles, renderFileList, openFile, updateEditorInfo, scheduleSave, saveProject, restoreProject, pasteCode, newFile, downloadCurrent, downloadBlob, createElement, heading, card.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 44 — `js/98-50.js` (era `50.html`, 476 linhas)

```text
Crie js/98-50.js. Ele faz: Conversor de Imagem Econômico — 🖼️ Conversor de Imagem Econômico.
No app original ele tinha estas funções/partes: carregarImagem, setModo, processar, fazerOCR, fazerComprimir, setProgresso, copiarTexto, baixarImagem, limpar, formatBytes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 45 — `js/98-51.js` (era `51.html`, 626 linhas)

```text
Crie js/98-51.js. Ele faz: Restaurador Universal — ♻️ Restaurador Universal v21/11-A.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 46 — `js/98-52.js` (era `52.html`, 659 linhas)

```text
Crie js/98-52.js. Ele faz: Detector e Corretor de API — 🔍 Detector de Problemas de API.
No app original ele tinha estas funções/partes: analisarCodigo, mostrarResultados, corrigirUm, corrigirTudo, copiarResultado, analisarNovamente, limparTudo, escapeRegex, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 47 — `js/98-53.js` (era `53.html`, 303 linhas)

```text
Crie js/98-53.js. Ele faz: 🔬 Dissecador de Código — 🔬 Dissecador de Código.
No app original ele tinha estas funções/partes: aviso, baixar, tamanho, tipoDe, topoJ, abrirArquivo, abrirZip, carregar, gerarIndice, palavra, rastrear, dissecar, analisar, pintar, irPara, cabecalho, copiar, seguro.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 48 — `js/98-54.js` (era `54.html`, 259 linhas)

```text
Crie js/98-54.js. Ele faz: Cofre SK — 🔐 Cofre SK.
No app original ele tinha estas funções/partes: ler, gravar, semBarra, cfg, configurado, salvarCfg, erroLegivel, pedir, auth, guardarSessao, pegarJwt, jwt, criarConta, entrar, sair, usuario, api, fazer.
Ele chamava estes endereços: tabelas.sql. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 49 — `js/98-55.js` (era `55.html`, 405 linhas)

```text
Crie js/98-55.js. Ele faz: Arrumador de Backups — 🗃 Arrumador de Backups.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 50 — `js/98-56.js` (era `56.html`, 390 linhas)

```text
Crie js/98-56.js. Ele faz: Comparador de Versões — ⚖️ Comparador de Versões.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 51 — `js/98-57.js` (era `57.html`, 635 linhas)

```text
Crie js/98-57.js. Ele faz: Restaurador Universal — ♻️ Restaurador Universal v21/11-A.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 52 — `js/98-58.js` (era `58.html`, 357 linhas)

```text
Crie js/98-58.js. Ele faz: Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar.
No app original ele tinha estas funções/partes: esc, texto, frasesJS, pulaTexto, fecha, usaNome, analisar, abrirArquivos, pintarLista, cam, escolherCodigo, renderVista, guardarPasso, mudou, elAtual, lerValores, elDoCaminho, descreve.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 53 — `js/98-59.js` (era `59.html`, 319 linhas)

```text
Crie js/98-59.js. Ele faz: 🔬 Dissecador de Código — 🔬 Dissecador de Código.
No app original ele tinha estas funções/partes: aviso, baixar, tamanho, tipoDe, quemConversa, topoJ, abrirArquivo, abrirZip, carregar, gerarIndice, palavra, rastrear, dissecar, analisar, pintar, irPara, cabecalho, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 54 — `js/98-6.js` (era `6.html`, 476 linhas)

```text
Crie js/98-6.js. Ele faz: Conversor de Imagem Econômico — 🖼️ Conversor de Imagem Econômico.
No app original ele tinha estas funções/partes: carregarImagem, setModo, processar, fazerOCR, fazerComprimir, setProgresso, copiarTexto, baixarImagem, limpar, formatBytes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 55 — `js/98-60.js` (era `60.html`, 184 linhas)

```text
Crie js/98-60.js. Ele faz: Faxina de Projetos — 🧹 Faxina de Projetos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 56 — `js/98-61.js` (era `61.html`, 471 linhas)

```text
Crie js/98-61.js. Ele faz: 🧹 Faxina de Repetidos — 🧹 Faxina de Repetidos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 57 — `js/98-62.js` (era `62.html`, 242 linhas)

```text
Crie js/98-62.js. Ele faz: Numerador de Códigos — 🔢 Numerador de Códigos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 58 — `js/98-63.js` (era `63.html`, 44 linhas)

```text
Crie js/98-63.js. Ele faz: Faxina SK — Celular — 🧹 Faxina SK — celular.
No app original ele tinha estas funções/partes: bytes, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 59 — `js/98-64.js` (era `64.html`, 44 linhas)

```text
Crie js/98-64.js. Ele faz: Liberar Espaço no Celular — 🧹 Liberar espaço no celular.
No app original ele tinha estas funções/partes: bytes, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 60 — `js/98-65.js` (era `65.html`, 178 linhas)

```text
Crie js/98-65.js. Ele faz: Regras do Jurídico — Regras do Jurídico.
No app original ele tinha estas funções/partes: guardar, ler, blocoEmentas, montar, render, avisar, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 61 — `js/98-66.js` (era `66.html`, 1971 linhas)

```text
Crie js/98-66.js. Ele faz: AI Studio PC — Título.
No app original ele tinha estas funções/partes: __consoleHook, box, est, uid, isMobile, escapeHtml, copyText, AMBIENTE, activeConv, MODULE_Storage, pacote, idb, salvarIdb, lerIdb, marcarSalvo, save, carregarIdb, saveSoon.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 62 — `js/98-67.js` (era `67.html`, 879 linhas)

```text
Crie js/98-67.js. Ele faz: catalogo-codigos-2026-12-04.md — catalogo-codigos-2026-12-04.md.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 63 — `js/98-68.js` (era `68.html`, 205 linhas)

```text
Crie js/98-68.js. Ele faz: Extrator de Regras — 🧩 Extrator de Regras.
No app original ele tinha estas funções/partes: nota, tipoSugerido, deCodigo, deJSON, anda, deTexto, ehTitulo, deDocx, lerUm, processar, visiveis, pintar, pega, resumir, levar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 64 — `js/98-69.js` (era `69.html`, 202 linhas)

```text
Crie js/98-69.js. Ele faz: Gerador de Arquivo .env — Gerador de Arquivo .env.
No app original ele tinha estas funções/partes: addEntry.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 65 — `js/98-7.js` (era `7.html`, 195 linhas)

```text
Crie js/98-7.js. Ele faz: 🔓 Destravar HTML — 🔓 Destravar HTML.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 66 — `js/98-70.js` (era `70.html`, 218 linhas)

```text
Crie js/98-70.js. Ele faz: Manual 1 — Manual Básico: Variáveis de Ambiente e Chaves Secretas.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 67 — `js/98-71.js` (era `71.html`, 920 linhas)

```text
Crie js/98-71.js. Ele faz: Extrator Jurídico — Maikon Caldeira OAB/MG 183712.
No app original ele tinha estas funções/partes: qsa, esc, copyText, dlBlob, toast, loadKeyFromStorage, detectKeyProvider, detectProvider, saveKey, updateKeyHint, callAI, toggleAI, clearAI, openKeyModal, closeKeyModal, addMsg, sendAI, sendWithScripts.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models/${model||, ${base}/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 68 — `js/98-8.js` (era `8.html`, 659 linhas)

```text
Crie js/98-8.js. Ele faz: Detector e Corretor de API — 🔍 Detector de Problemas de API.
No app original ele tinha estas funções/partes: analisarCodigo, mostrarResultados, corrigirUm, corrigirTudo, copiarResultado, analisarNovamente, limparTudo, escapeRegex, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 69 — `js/98-9.js` (era `9.html`, 335 linhas)

```text
Crie js/98-9.js. Ele faz: Juntador de Projetos — Plus — 🔧 Juntador de Projetos — Plus.
No app original ele tinha estas funções/partes: esc, fmt, ICO, por, adicionar, render, log, pega, resolver, acha, b64, rola, opcoesCor, corrigir, semChiclete, diagnosticar, embutirPagina, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 70 — `js/98-hub.js` (era `hub.html`, 81 linhas)

```text
Crie js/98-hub.js. Ele faz: codigos-numerados-2026-12-23 — codigos-numerados-2026-12-23.
No app original ele tinha estas funções/partes: rec, esc, card, show.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 71 — `js/98-inicio.js` (era `index.html`, 148 linhas)

```text
Crie js/98-inicio.js. Ele faz: Maikon Caldeira — Aplicativos — MAIKON CALDEIRA.
No app original ele tinha estas funções/partes: lerInfo, procurar, pintar, abrir, fechar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 72 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-1.js, js/15-10.js, js/20-11.js, js/25-12.js, js/30-13.js, js/35-14.js, js/40-15.js, js/45-16.js, js/50-17.js, js/55-18.js, js/60-19.js, js/65-2.js, js/70-20.js, js/75-21.js, js/80-22.js, js/85-23.js, js/90-24.js, js/91-25.js, js/92-26.js, js/93-27.js, js/94-28.js, js/95-29.js, js/96-3.js, js/97-31.js, js/98-32.js, js/98-33.js, js/98-35.js, js/98-36.js, js/98-37.js, js/98-38.js, js/98-39.js, js/98-4.js, js/98-40.js, js/98-41.js, js/98-42.js, js/98-43.js, js/98-44.js, js/98-45.js, js/98-46.js, js/98-47.js, js/98-48.js, js/98-49.js, js/98-5.js, js/98-50.js, js/98-51.js, js/98-52.js, js/98-53.js, js/98-54.js, js/98-55.js, js/98-56.js, js/98-57.js, js/98-58.js, js/98-59.js, js/98-6.js, js/98-60.js, js/98-61.js, js/98-62.js, js/98-63.js, js/98-64.js, js/98-65.js, js/98-66.js, js/98-67.js, js/98-68.js, js/98-69.js, js/98-7.js, js/98-70.js, js/98-71.js, js/98-8.js, js/98-9.js, js/98-hub.js, js/98-inicio.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
