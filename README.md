# ~ startpage

> 🇧🇷 [Português](#português) · 🇺🇸 [English](#english)

---

## Português

Startpage pessoal para navegador, no estilo "rice" de terminal. Feita com HTML, CSS e JS puro, num único arquivo `index.html`: sem frameworks, sem build e sem dependências.

### Funcionalidades

**Tiles e layout**
- Os links ficam em **tiles** lado a lado, em colunas, num bloco centralizado. Se não couberem, passam para a linha de baixo, e no celular ficam empilhadas.
- Dois estilos de layout:
  - **1 · janelas:** cada tile numa caixa, com o nome na borda
  - **2 · cartão** (padrão): as tiles num cartão só, com o fetch solto e tudo no centro da tela
- Cada tile mostra `~/nome › ls` e tem links soltos e **tags**
- Dentro da tile, as tags se dividem em colunas conforme a largura, e cada tag vai para a coluna mais curta
- As tags são fitas no estilo powerline, com contador de links, e recolhem ou expandem com um clique
- Cada tag pode usar uma de 24 cores (as 8 do tema, 8 mais claras e 8 mais escuras) ou a cor automática

**Busca**
- Digitar qualquer tecla (ou `/`) abre uma caixa de busca no centro
- Mostra até 8 links encontrados (ignora acentos) e, por último, a busca na web (Google ou DuckDuckGo)
- Se o texto parecer um endereço, a última opção vira "abrir"
- Navegação por ↑ ↓, Enter abre e Esc fecha

**Barra superior e fetch**
- Hora com segundos no centro; data e botão ⚙ à direita
- Painel "fetch", embaixo ou em cima (logo abaixo da barra), com um octaedro em ASCII girando (técnica do donut.c), usuário@host, saudação, dia do ano (ex.: 338 de 365), tema, contagem de tiles, links e tags, barra de progresso do ano e mini calendário do mês

**Aparência**
- 9 temas escuros: kanagawa dragon (padrão), gruvbox material, gruvbox soft, everforest, everblush, nord, melange, ayu mirage e one dark
- 5 fontes monoespaçadas do Google Fonts (JetBrains Mono, Fira Code, IBM Plex Mono, Geist Mono e Space Mono), carregadas só quando escolhidas
- Ajustes: estilo do layout, tamanho da barra superior, tamanho do texto, espaçamento entre links, posição do fetch e velocidade do octaedro
- **Imagem de fundo:** envie uma imagem pelo painel e ajuste a opacidade. Ela é reduzida para no máximo 1920px e salva no navegador.
- Todas as mudanças aparecem como prévia na hora, mas só ficam se você clicar em **salvar**. Esc ou fechar descarta.

**Edição**
- Editor com as tiles numa barra lateral
- Links podem ser arrastados pela alça ⠿ entre tags, ou para outra tile soltando na lista lateral

**Sincronização**
- Exporte tudo (tiles, tags, links, tema, preferências e imagem de fundo) para um arquivo `.json`
- Importe um `.json` exportado antes. O formato da versão antiga também é aceito.
- **Importar favoritos do navegador:** carregue o arquivo HTML exportado pelo Zen, Firefox ou Chrome. Cada pasta vira uma tag e você escolhe o destino de cada uma (tile existente, nova tile ou pular). URLs repetidas são ignoradas.

### Como usar

Abra o `index.html` direto no navegador, ou use a versão hospedada no GitHub Pages como nova aba com a extensão **New Tab Override**.

**Configurar como nova aba (Firefox / Zen Browser)**

1. Instale o [New Tab Override](https://addons.mozilla.org/en-US/firefox/addon/new-tab-override/)
2. Abra as configurações da extensão
3. Insira a URL do GitHub Pages:
   ```
   https://sirfortes.github.io/Startpage_links
   ```

**Sincronizar entre dispositivos**

1. Abra as configurações (ícone ⚙ no canto superior direito)
2. Vá até a aba **sincronizar**
3. No primeiro dispositivo, clique em **exportar JSON**
4. No segundo dispositivo, clique em **importar JSON** e escolha o arquivo baixado

**Importar favoritos**

1. No Zen ou Firefox: `Ctrl+Shift+O` → **Importar e backup** → **Exportar favoritos para HTML…**
2. Na startpage: ⚙ → **sincronizar** → **carregar favoritos (.html)**
3. Escolha o destino de cada pasta, clique em **adicionar**, confira e clique em **salvar**

### Tecnologias

- HTML / CSS / JS puro, sem build e sem dependências
- Fontes via [Google Fonts](https://fonts.google.com) (padrão: JetBrains Mono)
- Persistência no `localStorage`: `sp3_state` (configurações) e `sp3_css` (cores aplicadas antes da página aparecer, para não piscar)

---

## English

Personal browser startpage with a terminal "rice" look. Built with vanilla HTML, CSS and JS in a single `index.html` file: no frameworks, no build step, no dependencies.

### Features

**Tiles and layout**
- Links live in **tiles** placed side by side as columns in a centered block. They wrap to the next line when they don't fit, and stack on phones.
- Two layout styles:
  - **1 · janelas (windows):** each tile in its own box, with its name on the border
  - **2 · cartão (card)** (default): all tiles in a single card, with the fetch panel floating above or below and everything centered on screen
- Each tile shows `~/name › ls` and holds loose links and **tags**
- Inside a tile, tags split into columns depending on its width, each tag going to the shortest column
- Tags are powerline-style ribbons with a link counter, and collapse or expand with one click
- Each tag can use one of 24 colors (the theme's 8, 8 lighter and 8 darker) or an automatic color

**Search**
- Typing any key (or `/`) opens a search box in the center
- Shows up to 8 matching links (accent-insensitive) and, last, a web search (Google or DuckDuckGo)
- If the text looks like an address, the last option becomes "open"
- Navigate with ↑ ↓, Enter opens, Esc closes

**Top bar and fetch**
- Clock with seconds in the center; date and ⚙ button on the right
- A "fetch" panel, at the bottom or at the top (right below the bar), with a spinning ASCII octahedron (donut.c technique), user@host, greeting, day of the year (e.g. 338 of 365), theme, tile/link/tag counts, a year progress bar and a mini calendar

**Appearance**
- 9 dark themes: kanagawa dragon (default), gruvbox material, gruvbox soft, everforest, everblush, nord, melange, ayu mirage and one dark
- 5 monospace Google Fonts (JetBrains Mono, Fira Code, IBM Plex Mono, Geist Mono and Space Mono), loaded only when chosen
- Settings for layout style, top bar size, text size, link spacing, fetch position and octahedron speed
- **Background image:** upload an image from the panel and adjust its opacity. It is scaled down to at most 1920px and stored in the browser.
- Every change previews instantly but only sticks when you click **salvar** (save). Esc or closing discards it.

**Editing**
- Editor with tiles in a sidebar
- Drag links by the ⠿ handle between tags, or onto another tile in the sidebar

**Sync**
- Export everything (tiles, tags, links, theme, preferences and background image) to a `.json` file
- Import a previously exported `.json`. The old version's format is also accepted.
- **Import browser bookmarks:** load the HTML file exported by Zen, Firefox or Chrome. Each folder becomes a tag and you pick where each one goes (existing tile, new tile or skip). Duplicate URLs are ignored.

### Usage

Open `index.html` directly in a browser, or use the GitHub Pages version as your new tab with the **New Tab Override** extension.

**Setting as new tab (Firefox / Zen Browser)**

1. Install [New Tab Override](https://addons.mozilla.org/en-US/firefox/addon/new-tab-override/)
2. Open the extension settings
3. Set the URL to the GitHub Pages address:
   ```
   https://sirfortes.github.io/Startpage_links
   ```

**Syncing between devices**

1. Open settings (⚙ icon, top-right corner)
2. Go to the **sincronizar** tab
3. On the first device, click **exportar JSON**
4. On the second device, click **importar JSON** and pick the downloaded file

### Stack

- Vanilla HTML / CSS / JS, no build step, no dependencies
- Fonts via [Google Fonts](https://fonts.google.com) (default: JetBrains Mono)
- Storage in `localStorage`: `sp3_state` (settings) and `sp3_css` (colors applied before first paint, to avoid flashing)
