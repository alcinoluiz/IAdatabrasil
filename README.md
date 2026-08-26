# Como o Brasil vê a IA — BRASIL_IA_SURVEY_2025

> Visualização interativa dos principais achados de pesquisas internacionais sobre percepção, confiança, uso e expectativas dos brasileiros em relação à Inteligência Artificial.

**Demo (GitHub Pages):** `https://alcinoluiz.github.io/IAdatabrasil/`

![Status](https://img.shields.io/badge/status-online-009739)
![Stack](https://img.shields.io/badge/stack-HTML%20%2B%20CSS%20%2B%20JS-002776)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-FFDF00)

---

## Sobre

Single-page estática que consolida e compara dados do **Brasil vs. média global** sobre IA. Design em estilo terminal/pixel-art com paleta inspirada nas cores do Brasil (`#009739` `#FFDF00` `#002776`), tipografia `Home Video` + `Space Mono`/`VT323` e animações CSS puras.

### O que a página mostra (10 seções)

| # | Seção | Destaque Brasil |
|---|-------|-----------------|
| 01 | **Benefício vs. Risco** | 58% acham que IA traz mais benefícios (linha 2022: 57% → 2025: 58%) |
| 02 | **Conhecimento** | 66% bom entendimento do que é IA / 56% sabem quais produtos usam IA |
| 03 | **Impacto na vida** | 53% mudaram profundamente (3-5 anos) / 58% esperam mudar nos próximos 3-5 anos |
| 04 | **Confiança** | 54% confiam que IA não tem viés / 47% confiam na proteção de dados |
| 05 | **Sentimento** | 57% animados / 46% nervosos (menos ansiedade que a média global) |
| 06 | **Expectativas** | Onde IA vai melhorar: tempo p/ tarefas 51%, entretenimento 50%, saúde 43% |
| 07 | **Trabalho** | 75% usam IA no trabalho (+17 p.p. vs global 58%) / 60% confiam |
| 08 | **Prioridade** | 62% priorizam avanço científico vs 38% proteger empregos via regulação |
| 09 | **Governança** | 48% confiam que governo regula IA de forma responsável; confiança em UE 26% / EUA 35% |
| 10 | **Maturidade organizacional** | ~70% percebem estratégia, alfabetização e governança de IA nas organizações |

---

## Fontes

- **Ipsos AI Monitor 2022–2025** (30 países, n=1.000 no Brasil, 16–74 anos, online)
- **Ipsos / Google 2026** — recorte Brasil vs Global
- **Univ. Melbourne & KPMG 2025** — Trust in AI at Work

> Amostra Brasil e países emergentes: mais urbana, escolarizada e conectada — reflete o segmento conectado, não a população total. Dados ponderados por gênero, idade, região e educação. Média global = média aritmética simples dos países participantes.

---

## Stack

- `index.html` único — sem build, sem dependências
- CSS puro com `custom properties`, `grid`, `backdrop-filter` e animações `@keyframes`
- JS vanilla (~30 linhas) para `IntersectionObserver` (reveal) e barras de emoção
- Fontes: [Home Video](https://www.1001fonts.com/home-video-font.html) (Regular/Bold) + Google Fonts `VT323` / `Space Mono`

## PDFs — Charts originais (Cap. 9 — Public Opinion)

Gráficos em PDF extraídos do relatório Ipsos, organizados por figura. Clique para abrir no Pages/GitHub:

### 9.1 — Atitudes gerais

| Figura | PDF | Descrição |
|--------|-----|-----------|
| 9.1.1 | [fig_9.1.1.pdf](charts/fig_9.1.1.pdf) | IA traz mais benefícios que desvantagens |
| 9.1.2 | [fig_9.1.2.pdf](charts/fig_9.1.2.pdf) | Bom entendimento do que é IA |
| 9.1.3 | [fig_9.1.3.pdf](charts/fig_9.1.3.pdf) | Sabe quais produtos/serviços usam IA |
| 9.1.4 | [fig_9.1.4.pdf](charts/fig_9.1.4.pdf) | Produtos com IA mudaram profundamente a vida (3-5 anos) |
| 9.1.5 | [fig_9.1.5.pdf](charts/fig_9.1.5.pdf) | Produtos com IA mudarão profundamente a vida (próx. 3-5 anos) |
| 9.1.6 | [fig_9.1.6.pdf](charts/fig_9.1.6.pdf) | IA não discrimina / não tem viés |
| 9.1.7 | [fig_9.1.7.pdf](charts/fig_9.1.7.pdf) | Empresas protegerão dados pessoais |
| 9.1.8 | [fig_9.1.8.pdf](charts/fig_9.1.8.pdf) | Animado(a) com produtos/serviços com IA |
| 9.1.9 | [fig_9.1.9.pdf](charts/fig_9.1.9.pdf) | Nervoso(a) com produtos/serviços com IA |
| 9.1.10 | [fig_9.1.10.pdf](charts/fig_9.1.10.pdf) | Uso e confiança em IA no trabalho |
| 9.1.11 | [fig_9.1.11.pdf](charts/fig_9.1.11.pdf) | Empolgação com IA como companhia (Ipsos/Google 2026) |

### 9.2 — Expectativas de melhora

| Figura | PDF | Descrição |
|--------|-----|-----------|
| 9.2.1 | [fig_9.2.1.pdf](charts/fig_9.2.1.pdf) | Economia do país |
| 9.2.2 | [fig_9.2.2.pdf](charts/fig_9.2.2.pdf) | Mercado de trabalho |
| 9.2.3 | [fig_9.2.3.pdf](charts/fig_9.2.3.pdf) | Meu próprio trabalho |
| 9.2.4 | [fig_9.2.4.pdf](charts/fig_9.2.4.pdf) | Tempo para realizar tarefas |
| 9.2.5 | [fig_9.2.5.pdf](charts/fig_9.2.5.pdf) | Entretenimento |
| 9.2.6 | [fig_9.2.6.pdf](charts/fig_9.2.6.pdf) | Saúde |
| 9.2.7 | [fig_9.2.7.pdf](charts/fig_9.2.7.pdf) | Reduzir desinformação |
| 9.2.8 | [fig_9.2.8.pdf](charts/fig_9.2.8.pdf) | Prioridade: inovação vs. regulação |
| 9.2.9 | [fig_9.2.9.pdf](charts/fig_9.2.9.pdf) | Governo regula IA de forma responsável |
| 9.2.10 | [fig_9.2.10.pdf](charts/fig_9.2.10.pdf) | Confiança em quem governa a IA (BR/EU/US/CN) |

### 9.3 — Maturidade organizacional

| Figura | PDF | Descrição |
|--------|-----|-----------|
| 9.3.1 | [fig_9.3.1.pdf](charts/fig_9.3.1.pdf) | Estratégia e cultura de IA |
| 9.3.2 | [fig_9.3.2.pdf](charts/fig_9.3.2.pdf) | Alfabetização em IA |
| 9.3.3 | [fig_9.3.3.pdf](charts/fig_9.3.3.pdf) | Governança responsável |
| 9.3.4 | [fig_9.3.4.pdf](charts/fig_9.3.4.pdf) | Comparativo global — atitudes |
| 9.3.5 | [fig_9.3.5.pdf](charts/fig_9.3.5.pdf) | Comparativo global — expectativas |
| 9.3.6 | [fig_9.3.6.pdf](charts/fig_9.3.6.pdf) | Comparativo global — maturidade |

> Todos em `charts/` — também acessíveis via Pages: `https://alcinoluiz.github.io/IAdatabrasil/charts/<arquivo>.pdf`

## Estrutura

```
.
├── index.html              # página completa
├── charts/                 # 27 PDFs originais do Cap. 9 (13 MB)
│   ├── fig_9.1.1.pdf … fig_9.1.11.pdf
│   ├── fig_9.2.1.pdf … fig_9.2.10.pdf
│   └── fig_9.3.1.pdf … fig_9.3.6.pdf
├── HomeVideo-Regular.ttf   # fonte pixel (fallback)
├── HomeVideo-Bold.ttf
├── HomeVideo-Regular.otf
├── HomeVideo-Bold.otf
└── README.md
```

## Rodar localmente

```bash
git clone git@github.com:alcinoluiz/IAdatabrasil.git
cd IAdatabrasil
# apenas abra o arquivo — não precisa de servidor
xdg-open index.html
# ou
python -m http.server 8000
```

## Publicar no GitHub Pages

1. Push para `main` (já configurado)
2. Em **Settings → Pages** selecione **Deploy from a branch** → `main` / `/ (root)` → Save
3. Aguarde ~1 min e acesse `https://alcinoluiz.github.io/IAdatabrasil/`

## Licença

Código da página: **MIT**.  
Fonte *Home Video* distribuída sob EULA da 1001Fonts — ver `1001fonts-home-video-eula.txt` no repositório de origem. Uso pessoal/comercial conforme licença da fonte.

---

Desenvolvido por [alce](https://github.com/alcinoluiz) · Dados: Ipsos/Google · 2025–2026
