# Ollo Design System

**Versão:** 1.0 — Maio 2026  
**Arquivos:** `ollo_design-system.css` · `index.html` (preview)

---

## Sumário

1. [Identidade Visual](#1-identidade-visual)
2. [Cores](#2-cores)
3. [Tipografia](#3-tipografia)
4. [Espaçamento](#4-espaçamento)
5. [Border Radius](#5-border-radius)
6. [Sombras](#6-sombras)
7. [Componentes](#7-componentes)
8. [Aliases Semânticos](#8-aliases-semânticos)
9. [Convenções de Uso](#9-convenções-de-uso)

---

## 1. Identidade Visual

### Logo

O logo Ollo é formado por **dois círculos + dois traços** (`o//o`):

- **Círculo esquerdo** — base alinhada à base dos traços
- **Traço esquerdo `/`** — diagonal, inclinado para a direita
- **Traço direito `|`** — quase vertical, inclinação mínima
- **Círculo direito** — mesma proporção e alinhamento do esquerdo

> Os círculos têm ~65% da altura dos traços e são bottom-aligned (base no mesmo nível).

**SVG canônico (fundo escuro — branco):**

```svg
<svg viewBox="0 0 134 70" fill="none" xmlns="http://www.w3.org/2000/svg">
  <circle cx="24" cy="46" r="20" fill="white"/>
  <polygon points="49,66 61,66 72,4 60,4" fill="white"/>
  <polygon points="73,66 85,66 87,4 76,4" fill="white"/>
  <circle cx="110" cy="46" r="20" fill="white"/>
</svg>
```

**SVG canônico (fundo claro — cor da marca):**

```svg
<svg viewBox="0 0 134 70" fill="none" xmlns="http://www.w3.org/2000/svg">
  <circle cx="24" cy="46" r="20" fill="#6B70F5"/>
  <polygon points="49,66 61,66 72,4 60,4" fill="#6B70F5"/>
  <polygon points="73,66 85,66 87,4 76,4" fill="#6B70F5"/>
  <circle cx="110" cy="46" r="20" fill="#6B70F5"/>
</svg>
```

### Usos do logo

| Contexto | Cor do logo | Fundo |
|---|---|---|
| Sidebar (dark) | Branco | `#0F0B1E` |
| Tela de login (aside dark) | Branco | `#0F0B1E` |
| Header claro | `#6B70F5` | Branco / cinza claro |
| Apresentação de candidato | Branco | `#FF00C8` (magenta) |

---

## 2. Cores

### Paleta da Marca (Brand Palette)

Extraída das apresentações comerciais da Ollo. Usada em materiais de marketing, capas, slides e componentes decorativos.

| Token | Hex | Uso |
|---|---|---|
| `--color-brand-blue-500` | `#0080FF` | Cor de marca principal |
| `--color-brand-cyan-400` | `#00E5D4` | Decorativa secundária |
| `--color-brand-magenta-500` | `#FF00C8` | Acento, tela de candidato |
| `--color-brand-yellow-500` | `#FFD43B` | Destaques, labels em fundo magenta |

**Escala completa:**

```
Brand Blue:    100 #D6EEFF  200 #A8D8FF  400 #4DAAFF  500 #0080FF  600 #006ACC  700 #0055A3
Brand Cyan:    100 #CCFDF8  300 #66F5EC  400 #00E5D4  500 #00C4B4
Brand Magenta: 100 #FFD6F6  300 #FF80E8  500 #FF00C8  600 #CC00A0
Brand Yellow:  100 #FFF8D6  300 #FFE980  500 #FFD43B  600 #E6BC00
```

### Paleta da Plataforma (UI Palette)

Usada em toda a interface do produto (botões, links, estados ativos, foco).

| Token | Hex | Uso |
|---|---|---|
| `--color-primary-500` | `#6B70F5` | ★ Cor principal — botões, links, ativo |
| `--color-primary-400` | `#8589F7` | Hover states |
| `--color-primary-600` | `#5156D9` | Pressed states |
| `--color-primary-100` | `#E1E2FD` | Backgrounds leves, badges |
| `--color-primary-50` | `#F0F0FE` | Superfícies muito sutis |

**Escala completa:**

```
50  #F0F0FE   100 #E1E2FD   200 #C3C5FB   300 #A5A8F9
400 #8589F7   500 #6B70F5   600 #5156D9   700 #3C41BC
800 #2A2E9E   900 #1A1E80
```

### Superfícies Escuras (Sidebar)

```
950 #09071A   (deepest)
900 #0F0B1E   (sidebar background)
800 #1A1633   (sidebar hover)
700 #251E47   (subtle dark)
```

### Neutros (Grays)

```
0   #FFFFFF   50  #F8F8FB   100 #F1F0F7   200 #E4E3EE
300 #D1CFE0   400 #A8A4BE   500 #6B6880   600 #4A4760
700 #32304A   800 #1E1C30   900 #0D0C1A
```

> `--color-gray-50` (`#F8F8FB`) é o background padrão das páginas da plataforma.

### Status

| Estado | Token | Hex |
|---|---|---|
| Sucesso / Em Andamento | `--color-success-500` | `#10B981` |
| Alerta / Pendente | `--color-warning-500` | `#F59E0B` |
| Erro / Cancelado | `--color-danger-500` | `#EF4444` |
| Info | `--color-info-500` | `#3B82F6` |

---

## 3. Tipografia

**Fonte principal:** Inter (fallback: Segoe UI → Helvetica Neue → Arial)  
**Fonte mono:** JetBrains Mono (fallback: Fira Code → Courier New)

### Escala de Tamanhos

| Token | rem | px |
|---|---|---|
| `--text-xs` | 0.75rem | 12px |
| `--text-sm` | 0.875rem | 14px |
| `--text-base` | 1rem | 16px |
| `--text-lg` | 1.125rem | 18px |
| `--text-xl` | 1.25rem | 20px |
| `--text-2xl` | 1.5rem | 24px |
| `--text-3xl` | 1.875rem | 30px |
| `--text-4xl` | 2.25rem | 36px |
| `--text-5xl` | 3rem | 48px |

### Pesos

| Token | Valor |
|---|---|
| `--font-regular` | 400 |
| `--font-medium` | 500 |
| `--font-semibold` | 600 |
| `--font-bold` | 700 |
| `--font-extrabold` | 800 |

### Line Heights

```
--leading-none:    1
--leading-tight:   1.25
--leading-snug:    1.375
--leading-normal:  1.5
--leading-relaxed: 1.625
--leading-loose:   2
```

---

## 4. Espaçamento

Grid base de **4px**. Usar sempre os tokens — nunca valores arbitrários.

| Token | rem | px |
|---|---|---|
| `--space-1` | 0.25rem | 4px |
| `--space-2` | 0.5rem | 8px |
| `--space-3` | 0.75rem | 12px |
| `--space-4` | 1rem | 16px |
| `--space-5` | 1.25rem | 20px |
| `--space-6` | 1.5rem | 24px |
| `--space-8` | 2rem | 32px |
| `--space-10` | 2.5rem | 40px |
| `--space-12` | 3rem | 48px |
| `--space-16` | 4rem | 64px |
| `--space-20` | 5rem | 80px |
| `--space-24` | 6rem | 96px |

### Sizing Global

```
--sidebar-width:     200px
--sidebar-collapsed: 64px
--header-height:     64px
--content-max-width: 1280px
```

---

## 5. Border Radius

| Token | Valor | Uso típico |
|---|---|---|
| `--radius-none` | 0 | Botões de candidato (sem radius) |
| `--radius-sm` | 4px | Inputs, tooltips |
| `--radius-md` | 8px | Cards, dropdowns |
| `--radius-lg` | 12px | Modais |
| `--radius-xl` | 16px | Cards grandes |
| `--radius-2xl` | 24px | Candidate card, auth aside |
| `--radius-full` | 9999px | Badges, pills, avatares |

---

## 6. Sombras

```
--shadow-xs:   0 1px 2px 0 rgba(0,0,0,.05)
--shadow-sm:   0 1px 3px 0 rgba(0,0,0,.08), 0 1px 2px -1px rgba(0,0,0,.05)
--shadow-md:   0 4px 6px -1px rgba(0,0,0,.08), 0 2px 4px -2px rgba(0,0,0,.05)
--shadow-lg:   0 10px 15px -3px rgba(0,0,0,.08), 0 4px 6px -4px rgba(0,0,0,.05)
--shadow-xl:   0 20px 25px -5px rgba(0,0,0,.10), 0 8px 10px -6px rgba(0,0,0,.05)
--shadow-card: 0 2px 8px 0 rgba(107,112,245,.06), 0 1px 3px 0 rgba(0,0,0,.06)
```

> `--shadow-card` tem um leve tint da cor primária — reforça a identidade em cards.

---

## 7. Componentes

### Botões

| Classe | Descrição |
|---|---|
| `.btn` | Base — aplicar junto com variante |
| `.btn-primary` | Fundo `#6B70F5`, texto branco |
| `.btn-secondary` | Borda primária, texto primário |
| `.btn-ghost` | Sem borda, hover sutil |
| `.btn-danger` | Fundo danger, para ações destrutivas |
| `.btn-sm` / `.btn-lg` | Tamanhos alternativos |
| `.btn-icon` | Quadrado, somente ícone |

### Formulários

| Classe | Descrição |
|---|---|
| `.form-label` | Label de campo |
| `.form-input` | Input padrão |
| `.form-select` | Select estilizado |
| `.input-with-icon` | Wrapper para input com ícone |
| `.form-hint` | Texto auxiliar abaixo do campo |
| `.form-error` | Mensagem de erro (vermelho) |
| `.input-search` | Input de busca com ícone de lupa |

### Badges & Status

| Classe | Cor | Uso |
|---|---|---|
| `.badge-success` | Verde | Em Andamento, Ativo |
| `.badge-warning` | Âmbar | Pendente, Aguardando |
| `.badge-danger` | Vermelho | Cancelado, Erro |
| `.badge-info` | Azul | Informativo |
| `.badge-neutral` | Cinza | Inativo, Draft |
| `.status-em-andamento` | Verde | Status de projeto |
| `.status-ativo` | Verde | Status de talento |
| `.status-pausado` | Âmbar | Projeto pausado |
| `.status-cancelado` | Vermelho | Projeto cancelado |
| `.skill-tag` | Cinza claro | Tag de habilidade |

### Cards

| Classe | Descrição |
|---|---|
| `.card` | Card base — fundo branco, shadow-card |
| `.stat-card` | Card de métrica com ícone |
| `.stat-card-icon-primary` | Ícone em roxo |
| `.stat-card-icon-success` | Ícone em verde |
| `.stat-card-icon-warning` | Ícone em âmbar |
| `.stat-card-icon-blue` | Ícone em azul da marca |

### Sidebar

| Classe | Descrição |
|---|---|
| `.sidebar` | Container — fundo `#0F0B1E` |
| `.sidebar-logo` | Área do logo no topo |
| `.sidebar-nav` | Container dos links |
| `.sidebar-nav-item` | Link de navegação |
| `.sidebar-nav-item.active` | Item ativo — fundo primário + seta |
| `.sidebar-nav-icon` | Ícone SVG do item |
| `.sidebar-user` | Área do usuário no rodapé |
| `.sidebar-logout` | Link de logout |

### Tabela

| Classe | Descrição |
|---|---|
| `.table-container` | Wrapper com scroll horizontal |
| `.table` | `<table>` estilizada |
| `.table-actions` | Célula com ações (ícones) |
| `.table-sort` | Cabeçalho ordenável |

### Progress Bar

| Classe | Descrição |
|---|---|
| `.progress` | Barra base |
| `.progress-bar` | Fill da barra |
| `.progress-bar--success` | Verde |
| `.progress-bar--primary` | Primário |
| `.progress-bar--warning` | Âmbar |
| `.progress-bar--danger` | Vermelho |

### Avatares

| Classe | Descrição |
|---|---|
| `.avatar-xs` `.avatar-sm` `.avatar-md` `.avatar-lg` `.avatar-xl` `.avatar-2xl` | Tamanhos |
| `.avatar-group` | Stack de avatares sobrepostos |
| `.avatar-online` | Indicador verde de online |

### Modal

| Classe | Descrição |
|---|---|
| `.modal-overlay` | Fundo escurecido |
| `.modal` | Container do modal |
| `.modal-sm` / `.modal-lg` | Tamanhos alternativos |
| `.modal-header` / `.modal-body` / `.modal-footer` | Estrutura interna |

### Toast / Notificações

| Classe | Descrição |
|---|---|
| `.toast` | Base — borda esquerda colorida |
| `.toast-success` | Borda verde |
| `.toast-warning` | Borda âmbar |
| `.toast-error` | Borda vermelha |
| `.toast-info` | Borda azul |

### Layout

| Classe | Descrição |
|---|---|
| `.app-shell` | Shell principal (sidebar + conteúdo) |
| `.app-content` | Área de conteúdo |
| `.page-header` | Cabeçalho de página com título + CTA |
| `.stats-grid` | Grid 4 colunas para stat cards |
| `.toolbar` | Barra de busca + filtros + toggle |

### Empty State

| Classe | Descrição |
|---|---|
| `.empty-state` | Container centralizado |
| `.empty-state-icon` | Ícone grande |
| `.empty-state-title` | Título do estado vazio |
| `.empty-state-desc` | Descrição auxiliar |

### Skeleton Loader

| Classe | Descrição |
|---|---|
| `.skeleton` | Bloco cinza com animação shimmer |
| `.skeleton-text` | Linha de texto |
| `.skeleton-avatar` | Avatar circular |

### Tela de Login

| Classe | Descrição |
|---|---|
| `.auth-layout` | Layout split — aside escuro + formulário |
| `.auth-aside` | Painel esquerdo dark (`#0F0B1E`) |
| `.auth-aside-logo` | Logo no aside |
| `.auth-aside-headline` | Headline grande |
| `.auth-form-section` | Painel direito com o formulário |

### Tela de Apresentação de Candidato

| Classe | Descrição |
|---|---|
| `.candidate-card` | Container principal — fundo magenta `#FF00C8` |
| `.candidate-card-burst` | Bursts decorativos amarelos nos cantos |
| `.candidate-card-burst--tl/tr/bl/br` | Posição de cada burst |
| `.candidate-card-left` | Coluna esquerda — foto + botões |
| `.candidate-card-photo` | Foto circular 240×240px |
| `.candidate-card-links` | Linha de botões (LinkedIn, Portfólio) |
| `.candidate-card-link-btn` | Botão amarelo, bold, itálico, sublinhado |
| `.candidate-card-right` | Coluna direita — textos |
| `.candidate-card-location` | `@País/Cidade` — branco, pequeno |
| `.candidate-card-name` | Nome — amarelo, extrabold, ~48px |
| `.candidate-card-bio` | Biografia — branco, semibold |
| `.candidate-card-meta` | Container dos metadados |
| `.candidate-card-meta-item` | Label amarelo + valor branco |

**Exemplo de uso:**

```html
<div class="candidate-card">
  <!-- Bursts decorativos -->
  <svg class="candidate-card-burst candidate-card-burst--tl" width="160" height="160" ...></svg>
  <svg class="candidate-card-burst candidate-card-burst--tr" width="130" height="130" ...></svg>

  <!-- Coluna esquerda -->
  <div class="candidate-card-left">
    <img class="candidate-card-photo" src="foto.jpg" alt="Nome">
    <div class="candidate-card-links">
      <button class="candidate-card-link-btn">Linkedin</button>
      <button class="candidate-card-link-btn">Portfólio</button>
    </div>
  </div>

  <!-- Coluna direita -->
  <div class="candidate-card-right">
    <p class="candidate-card-location">@Brasil/São Paulo</p>
    <h2 class="candidate-card-name">Nome do Talento</h2>
    <p class="candidate-card-bio">Descrição do profissional...</p>
    <div class="candidate-card-meta">
      <p class="candidate-card-meta-item">Remuneração: <span>R$ 8.000/mês</span></p>
      <p class="candidate-card-meta-item">Disponibilidade: <span>Imediata</span></p>
      <p class="candidate-card-meta-item">Modelo de trabalho: <span>Remoto</span></p>
    </div>
  </div>
</div>
```

---

## 8. Aliases Semânticos

Prefira os aliases semânticos aos tokens brutos em componentes:

```css
/* Backgrounds */
--bg-page           → var(--color-gray-50)
--bg-surface        → var(--color-gray-0)
--bg-sidebar        → var(--color-surface-dark-900)
--bg-sidebar-hover  → var(--color-surface-dark-800)
--bg-nav-active     → var(--color-primary-500)
--bg-overlay        → rgba(9, 7, 26, 0.5)

/* Texto */
--text-primary      → var(--color-gray-800)
--text-secondary    → var(--color-gray-500)
--text-disabled     → var(--color-gray-400)
--text-inverse      → var(--color-gray-0)
--text-link         → var(--color-primary-500)

/* Bordas */
--border-default    → var(--color-gray-200)
--border-strong     → var(--color-gray-300)
--border-focus      → var(--color-primary-500)
```

---

## 9. Convenções de Uso

### Hierarquia de tokens

```
Tokens brutos (--color-primary-500)
    ↓
Aliases semânticos (--text-link)
    ↓
Classes de componente (.btn-primary)
```

Componentes devem referenciar aliases, não tokens brutos. Tokens brutos ficam apenas na definição dos aliases.

### Responsividade

Breakpoints definidos no CSS:

| Breakpoint | Largura |
|---|---|
| Desktop (padrão) | > 1024px |
| Tablet | ≤ 1024px |
| Mobile | ≤ 768px |
| Mobile pequeno | ≤ 480px |

### Tematização

Para criar um tema alternativo, sobrescreva apenas as variáveis semânticas no `:root` ou em um seletor de tema:

```css
[data-theme="dark"] {
  --bg-page:     var(--color-surface-dark-950);
  --bg-surface:  var(--color-surface-dark-900);
  --text-primary: var(--color-gray-0);
  /* ... */
}
```

### Nomenclatura de classes

```
.{componente}                  → base
.{componente}-{elemento}       → sub-elemento
.{componente}--{modificador}   → variante
.{componente}.{estado}         → estado (active, disabled)
```

Exemplos: `.btn`, `.btn-primary`, `.progress-bar--success`, `.sidebar-nav-item.active`
