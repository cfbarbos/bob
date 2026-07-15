# Plan: Central de Acessos — IBM Carbon Layout + Bob Avatar

## Overview

Reestilizar a página `central-de-acessos.html` para adotar a identidade visual oficial da IBM (Carbon Design System),
substituindo a paleta âmbar/mel do Beecamp por tokens Carbon, tipografia IBM Plex Sans, barra de topo azul IBM,
logotipo IBM no header, e avatar do Bob (imagem de `bob.ibm.com`) em destaque no header.

**Escopo:** apenas o arquivo `central-de-acessos.html`. Nenhum arquivo externo será criado.

**Fora do escopo:** alterar os dados (`DATA`), lógica de busca, mural de avisos ou estrutura do grid de cards.

---

## Sub-Tasks

---

### ST-1 — Trocar paleta de cores e tipografia para Carbon / IBM

**Intent**
Substituir as variáveis CSS `--honey-*`, `--amber-*`, `--cloud-*`, `--ink-900` etc. pelos tokens Carbon equivalentes
e carregar a fonte IBM Plex Sans via Google Fonts.

**Expected Outcomes**
- `body` usa `font-family: 'IBM Plex Sans'`.
- Fundo da página: `#f4f4f4` (Carbon Gray 10).
- Cor de texto principal: `#161616` (Carbon Gray 100).
- Cor de destaque primária: `#0f62fe` (IBM Blue 60).
- Bordas e separadores: `#e0e0e0` (Carbon Gray 20).
- Cards: fundo branco `#ffffff`.

**Todo List**
1. Adicionar `<link>` para IBM Plex Sans no `<head>` (via fonts.googleapis.com).
2. Reescrever o bloco `:root { ... }` com os novos tokens Carbon.
3. Ajustar todas as referências às variáveis antigas para as novas.

**Relevant Context**
- Variáveis CSS: [`central-de-acessos.html` `:root` block](central-de-acessos.html:8)
- Fonte usada hoje: `font-family` na regra `body` linha 31.

**Status:** [ ] pending

---

### ST-2 — Novo header IBM: top-bar + avatar do Bob

**Intent**
Substituir o header atual (fundo mel + hexágonos SVG decorativos) por um header com:
- Uma **top-bar** fina (48 px) azul `#0f62fe` com logotipo IBM (SVG inline) à esquerda e o nome "Central de Acessos" à direita.
- Um **hero-strip** branco/cinza claro com o avatar do Bob (`https://bob.ibm.com/assets/BobAnimationPlaceholder-BWZj7W25.svg`) à direita, e o título + subtítulo + barra de busca à esquerda — layout side-by-side em desktop, empilhado em mobile.

**Expected Outcomes**
- Top-bar azul IBM visível com logotipo IBM (SVG 8-bar ou "IBM" em tipografia Plex).
- Avatar do Bob visível no header, com tamanho ~200 px, carregado como `<img src="https://bob.ibm.com/assets/BobAnimationPlaceholder-BWZj7W25.svg">`.
- Hexágono SVG de fundo removido.
- Título em IBM Plex Sans (sem serif Georgia).
- Eyebrow badge "Turma Beecamp" mantido mas reestilizado com cores Carbon.

**Todo List**
1. Remover o SVG `.hexbg` do HTML.
2. Adicionar a `<div class="top-bar">` com logotipo IBM inline SVG e label.
3. Reestruturar o `.header-inner` para flex row: coluna esquerda (eyebrow + h1 + p.sub + searchbar) e coluna direita (img Bob).
4. Escrever CSS para `.top-bar`, `.header-hero`, `.bob-avatar`.
5. Remover estilos antigos do header que não se aplicam mais (`.hexbg`).

**Relevant Context**
- HTML do header atual: [`central-de-acessos.html` header](central-de-acessos.html:485)
- Imagem do Bob disponível em: `https://bob.ibm.com/assets/BobAnimationPlaceholder-BWZj7W25.svg`
- Ícone do Bob (menor): `https://bob.ibm.com/icon.svg`
- OG image (Bob completo): `https://bob.ibm.com/bob-og.png`

**Status:** [ ] pending

---

### ST-3 — Reestilizar cards, campos e botões no padrão Carbon

**Intent**
Atualizar a aparência dos cards de acesso, campos de valor, botões de copiar e o "Copiar tudo"
para seguir os padrões visuais Carbon: bordas retas (border-radius menor), sombras sutis Carbon,
botão primário azul IBM, ícone de copiar em estilo Carbon.

**Expected Outcomes**
- Cards com `border-radius: 4px` (Carbon tile), borda `1px solid #e0e0e0`, sem sombra excessiva.
- Botão de copiar hexagonal **substituído** por botão quadrado/neutro Carbon (`background: #e0e0e0`, hover `#c6c6c6`).
- Botão "Copiar tudo" em azul primário Carbon (`#0f62fe`, texto branco).
- Estado "copied" usa verde Carbon `#24a148`.
- Label dos campos em `#6f6f6f` (Carbon Gray 50).
- `.badge-herdado` reestilizado com tag Carbon (azul claro, `#d0e2ff` fundo, `#0043ce` texto).

**Todo List**
1. Atualizar regras `.card`, `.card-head`, `.field`, `.field-label`, `.field-value`.
2. Atualizar `.copy-btn`: remover `clip-path` hexagonal, aplicar estilo Carbon square button.
3. Atualizar `.copy-all` para botão primário Carbon azul.
4. Atualizar `.badge-herdado` para tag Carbon.
5. Atualizar estados `.copied` (verde Carbon).

**Relevant Context**
- Estilos dos cards: [`central-de-acessos.html`](central-de-acessos.html:329)
- `.copy-btn` com clip-path hexagonal: linha 429.
- `.copy-all`: linha 436.

**Status:** [ ] pending

---

### ST-4 — Reestilizar Mural de Avisos e Quick Links no padrão Carbon

**Intent**
Atualizar a seção de quick links e o mural de avisos para seguir os mesmos tokens Carbon
das outras seções (bordas, cores, tipografia, botões).

**Expected Outcomes**
- Quick links com ícone azul IBM, hover com `background: #e8f0fe`.
- Mural de avisos com borda Carbon, botão "Adicionar" azul IBM primário.
- Input fields com `border-bottom: 2px solid #0f62fe` no foco (estilo Carbon text input).

**Todo List**
1. Atualizar `.quicklink`, `.ql-icon`, `.ql-label`, `.ql-url`.
2. Atualizar `.notice-card`, `.notice-input-row input`, `.notice-add-btn`.
3. Garantir consistência de `border-radius` (4px Carbon tiles).

**Relevant Context**
- Estilos de quick links: [`central-de-acessos.html`](central-de-acessos.html:136)
- Estilos do mural: [`central-de-acessos.html`](central-de-acessos.html:186)

**Status:** [ ] pending

---

### ST-5 — Footer e responsividade Carbon

**Intent**
Atualizar footer e media queries para manter responsividade com o novo layout de duas colunas no header.

**Expected Outcomes**
- Footer em estilo Carbon: texto `#6f6f6f`, separador `border-top: 1px solid #e0e0e0`.
- Em mobile (`max-width: 672px`), o avatar do Bob fica acima do título (empilhado).
- Top-bar mantém logo IBM visível em todos os breakpoints.

**Todo List**
1. Atualizar estilos do `footer`.
2. Revisar e atualizar `@media (max-width:480px)` para cobrir o novo layout de duas colunas.
3. Adicionar breakpoint para `.header-hero` (flex row → column em mobile).

**Relevant Context**
- Footer: [`central-de-acessos.html`](central-de-acessos.html:466)
- Media query atual: [`central-de-acessos.html`](central-de-acessos.html:476)

**Status:** [ ] pending
