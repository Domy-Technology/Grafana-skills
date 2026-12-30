---
name: domy-health-report-page
description: >-
  Skill agnóstica de fornecedor para gerar Grafana Pages nativas de relatórios
  de saúde da Domy (reutilizável para Datadog, AWS, Kubernetes ou Grafana).
  Executa o motor determinístico de Score, roda o Gate de validação unificado
  em Node (fragmentos de área e consolidado), aplica o guia CSS --grafana-page-*
  zero hex com 6 abas e Mermaid por luminância, faz pages build e valida
  capturas desktop, 400px e tema claro.
compatibility: >-
  Requer Grafana Assistant com Grafana Pages (@grafana/pages) e Node.js para o
  Gate determinístico de validação.
metadata:
  author: Domy
  version: "5.1"
  language: pt-BR
  role: report-page
---

# Domy · Health Report Page (Grafana Pages, Score & QA)

Skill **agnóstica de fornecedor** para compilar relatórios de saúde em **Grafana Page React nativa** (`@grafana/pages`), calcular o Score determinístico de maturidade, rodar o **Gate unificado em Node** e validar o visual em desktop, `400px` e tema claro.

---

## 1. Contrato de Entrada (`/tmp/{auditDir}/report-input.json`)

Esta skill recebe um JSON consolidado independente de provedor (por exemplo, `/tmp/dd-audit/{mcpSlug}/report-input.json`):
- **Identidade:** `provider`, `client`, `sourceName`, `sourceSlug`, `pageId?`, `pageTitle`, `pageDescription`, `pageLabel`, `collectedAt` (`America/Sao_Paulo`), `window`.
- **Narrativa e inventário:** `headline`, `bpTotal`, `doneP1`, `doneP2`, `keyFindings` (4 pares `[negrito, texto]`), `impact` (2 parágrafos), `quickWins` (`[[ação, fichaId, Sev, esforço]]`).
- **Dados auditados:** `bps[]`, `findings[]`, `extra{}`, `investigations[]`, `services[]`, `hosts[]`.
- **Matriz de Score (`scoring`, opcional):** `{ pillars: [{name, maxWeight}], criteria: [{id, pillar, name, weight, rule}], entities: [{name, trafficWeight, results: { [critId]: 'pass'|'fail'|'na'|'nv' }}] }`.

---

## 2. Motor Determinístico de Score (Agnóstico)

Quando `scoring` for fornecido (nunca invente nem use estimativa qualitativa):
- **Por entidade com tráfego (`0–100`):** `Math.round(100 × soma dos pesos pass ÷ soma dos pesos aplicáveis)`. Critérios `nv` ou `na` saem do denominador.
- **Agregação oficial (`meta.score.value`):** média ponderada por `trafficWeight` (ex.: hits em 7 dias). Use `"Não calculado"` **apenas** quando não houver entidades com tráfego ou faltarem os dados base.
- **Pilares (`meta.pillars`):** calcule cada pilar com a **mesma fórmula determinística** (nunca estimativa subjetiva).
- **Indicadores complementares:** calcule `mediaSimples` (média aritmética das entidades) e `concentracaoHits` (`{servico, pct, alerta: pct > 70}`).
- **Régua de 4 níveis:** `0–39` Risco alto · `40–59` Em evolução · `60–79` Estável · `80–100` Maduro.
- **Transparência na Page:** preencha `meta.score.note` (fórmula, ponderação, média simples e alerta se > 70%), `meta.score.levelNote` (exemplo real: `'{entidade}: X de Y pontos aplicáveis = Z'`) e `meta.score.criteria`.

---

## 3. Gate Determinístico Unificado em Node (Obrigatório)

Execute o Gate consolidado via Node **uma única vez antes do `pages build`** (bloqueia entrega se qualquer checagem falhar). A checagem de fragmento (Seção 3.1) só se aplica quando houver arquivos `area-*.json` combinados separadamente.

### 3.1 Validação opcional de fragmento de área (`area-*.json`)
1. JSON válido contendo `area`, `bps[]`, `findings[]`, `extra{}` e `nv[]`.
2. Toda ficha (exceto `NV-001` Info) cumpre profundidade mínima: `evidence`/`impact`/`fix >= 80`, `ev.length >= 2`, `why >= 100`, `steps.length >= 3`, `done >= 60`, `conf` preenchido e `resources[]` sem `"etc."`.
3. Em `area-rca.json`, toda `INV` cumpre:
   - `summary >= 100`, `mermaidFlow` e `mermaidHyps` não vazios, `steps.length >= 3`, `hyps.length >= 3`;
   - `rootCause.headline`, `analysis >= 100` (`evidence >= 2` se `Conclusiva`; `gaps >= 1` e `unblock` se `Inconclusiva`), `impact.summary >= 80`, `affected >= 1` e `actions >= 2` (com `verify` se sem `findingId`).

### 3.2 Validação consolidada final (`src/data.ts` e `src/App.tsx`, antes de `pages build`)
1. **Contagens exatas:** totais em `meta` (`doneP1`, `doneP2`, resumo) batem com `findings`, `bps` (`bps.length === meta.bpTotal`), `hosts`, `services` e `investigations`, com IDs únicos e ordenação por severidade (`Crítico → Alta → Média → Baixa → Info`).
2. **Profundidade total:** todas as fichas e todas as `INVs` passam pelas regras da Seção 3.1.
3. **Recálculo independente do Score:** `meta.score.value`, `meta.pillars`, `mediaSimples` e `levelNote` conferem por recálculo independente em Node.
4. **Privacidade e ausência de histórico na Page:** `grep` negativo em `src/data.ts` e `src/App.tsx` para `'execução anterior'`, `'recoleta'`, `'mudou desde'`, tokens, senhas, CPFs, e-mails pessoais completos, IPs completos de clientes e URLs públicas de dashboard.
5. **Conformidade CSS (zero cores fixas):** `grep` negativo em `src/App.tsx` garantindo ausência de códigos hexadecimais (`#[0-9a-fA-F]{3,8}`, incluindo `#fff`) fora das variáveis `--grafana-page-*`.

---

## 4. Guia de Estilo Visual (`src/App.tsx`)

### 4.1 Princípios, Tokens (`--grafana-page-*`) e Escala
- **Estilização nativa e isolamento:** use `@grafana/pages` (`useUrlState` para `tab`, `sev`, `bp`) com todo o CSS sob `.dd`. Use apenas variáveis `--grafana-page-*` (**proibido qualquer hex ou `#fff`**, sem pack externo, `pages.design.json` nem tema customizado de fornecedor).
- **Variável local de severidade (`--c`) e degradês suaves:** passe a cor via `--c` no `style` do elemento (o CSS lê `var(--c)`); degradês suaves (4–14%) com `color-mix(in srgb, ...)` funcionam nos temas claro e escuro.
- **Destaque azul no tema claro:** nunca use `--grafana-page-primary` como destaque (no tema claro ela é preta); para azul (`h1`, aba ativa e `Baixa`), use `--grafana-page-link`.
- **Números, mobile-first e acessibilidade:** `font-variant-numeric: tabular-nums` em KPIs e tabelas; em telas estreitas, tabelas e diagramas rolam na horizontal sem quebrar palavras; respeite `prefers-reduced-motion` e foco visível.

| Uso | Variável | Uso | Variável |
|---|---|---|---|
| Texto principal | `--grafana-page-text` | Borda forte / hover | `--grafana-page-border-strong` |
| Texto secundário | `--grafana-page-text-secondary` | Foco, filtro ativo | `--grafana-page-primary` |
| Texto desabilitado / `NV` | `--grafana-page-text-disabled` | Destaque azul (título, aba, `Baixa`) | `--grafana-page-link` |
| Fundo da página | `--grafana-page-background` | `OK` | `--grafana-page-success` |
| Fundo de card | `--grafana-page-surface` | `Média` | `--grafana-page-warning` |
| Bloco interno, `th`, barra | `--grafana-page-surface-secondary` | `Crítico` / `Alta` | `--grafana-page-error` |
| Borda | `--grafana-page-border` | Sombra (ambos os temas) | `color-mix(in srgb, var(--grafana-page-text) 8%, transparent)` |

- **Escala tipográfica:** `h1` 22px, `h2` 16px/600, corpo 14px, tabela 13px (12px no mobile), `.muted` 12px, `th` 11px maiúsculas e KPI `.big` 34px/600 (`letter-spacing: -.02em`).
- **Raios e espaçamento:** card 10px, bloco interno 8px, pílula 999px; padding do card 18px, gap 16px, página 20px (10px no mobile), `max-width: 1240px` centralizado e faixa lateral de **4px**.

### 4.2 Severidade (`--c`), Componentes e Regras para Degradês
```ts
const col = (s: string) => ({
  'Crítico': 'var(--grafana-page-error)',
  Alta: 'var(--grafana-page-error)',
  'Média': 'var(--grafana-page-warning)',
  Baixa: 'var(--grafana-page-link)',
  Info: 'var(--grafana-page-text-secondary)',
  OK: 'var(--grafana-page-success)',
  NV: 'var(--grafana-page-text-disabled)',
} as { [k: string]: string })[s] || 'var(--grafana-page-text-secondary)';
const V = (s: string) => ({ ['--c' as any]: col(s) });
// uso no JSX: className="card sev" com style={V('Alta')}
```

- **Regra da severidade:** use faixa lateral de 4px (`.sev` em cards; `.srow` em linhas de tabela). Não use `.pill` de severidade nas tabelas de Cobertura, Verificações e Score (reserve `.pill` para cabeçalho de investigação, hipótese e pilares).
- **Regras para degradês:** degradê sempre no fundo (texto acima usa `text` ou `text-secondary`), intensidade 4–14% em fundos grandes (cor cheia só em selos/barras), máximo 1 degradê por card; `border-image` só no sublinhado da aba ativa e `background-clip:text` só no `h1`.

| Classe | Uso | Degradê |
|---|---|---|
| `h1` | Título da Page | Texto: `text` → `link` (`background-clip:text`) |
| `.card` | Contêiner principal | Brilho `primary` 4% no topo |
| `.card.sev` | Card com faixa `--c` (4px) | `--c` 12% → fundo, da esquerda |
| `.tabs` / `.tab` | Abas fixas no topo | Aba ativa: brilho 14% de baixo para cima + sublinhado `link` → `success` |
| `table`, `th`, `.srow` | Tabela com faixa `--c` (4px) | `th`: escurece de cima para baixo |
| `.pill` / `.chip` | Selo de severidade / Rótulo neutro | `.pill`: `--c` → `--c` + 30% texto, 135° |
| `.bar > i` | Barra de progresso | `--c` 55% → `--c`, da esquerda |
| `.filt button[aria-pressed]` | Filtro ativo | `primary` → `primary` + 40% `success`, 135° |
| `.step.ok` / `.warn` / `.err` | Etapas da investigação | Cor do status 10% no topo |
| `.hyp` | Hipótese | `--c` 10% → fundo, da esquerda |
| `.mm` / `.fh` / `.grid2` | Mermaid rolável / Cabeçalho expansível / 2 colunas responsivas | — |

### 4.3 CSS de Referência (Base, Degradês e Responsivo)
Coloque as regras de degradês **depois** da base e **antes** dos blocos `@media`:

```css
/* Base */
.dd{font-family:var(--grafana-page-font-family,inherit);color:var(--grafana-page-text);background:var(--grafana-page-background);padding:20px;min-height:100vh;max-width:1240px;margin:0 auto;line-height:1.5;font-variant-numeric:tabular-nums}
.dd h1{font-size:22px;margin:0 0 4px;letter-spacing:-.01em}
.dd h2{font-size:16px;font-weight:600;margin:18px 0 8px}
.dd .sub,.dd .muted{color:var(--grafana-page-text-secondary)}.dd .sub{font-size:13px;margin-top:4px}.dd .muted{font-size:12px}
/* Abas */
.dd .tabs{display:flex;gap:2px;flex-wrap:wrap;margin:16px 0;padding-top:4px;position:sticky;top:0;z-index:2;background:var(--grafana-page-background)}
.dd .tab{background:none;border:0;border-bottom:2px solid transparent;border-radius:6px 6px 0 0;color:var(--grafana-page-text-secondary);padding:8px 12px;font-size:14px;font-weight:500;cursor:pointer;transition:color .15s,background .15s}
.dd .tab:hover{color:var(--grafana-page-text);background:var(--grafana-page-surface-secondary)}
.dd .tab[aria-selected=true]{color:var(--grafana-page-text)}
.dd .tab:focus-visible,.dd [role=button]:focus-visible{outline:2px solid var(--grafana-page-primary);outline-offset:2px}
/* Cards e KPIs */
.dd .card{border:1px solid var(--grafana-page-border);border-radius:10px;padding:18px;margin-bottom:16px;position:relative;box-shadow:0 1px 2px color-mix(in srgb,var(--grafana-page-text) 8%,transparent);transition:border-color .15s,box-shadow .15s}
.dd .card:hover{border-color:var(--grafana-page-border-strong);box-shadow:0 4px 14px color-mix(in srgb,var(--grafana-page-text) 10%,transparent)}
.dd .sev{border-left:4px solid var(--c)}
.dd .grid{display:grid;gap:16px;grid-template-columns:repeat(auto-fit,minmax(170px,1fr))}
.dd .grid2{display:grid;gap:16px;grid-template-columns:repeat(auto-fit,minmax(280px,1fr))}
.dd .big{font-size:34px;font-weight:600;letter-spacing:-.02em}
/* Tabelas */
.dd table{width:100%;border-collapse:collapse;font-size:13px}
.dd td,.dd th{padding:6px 8px;border-bottom:1px solid var(--grafana-page-border);text-align:left;vertical-align:top}
.dd th{font-size:11px;text-transform:uppercase;letter-spacing:.04em;font-weight:600;color:var(--grafana-page-text-secondary)}
.dd td{overflow-wrap:anywhere;word-break:normal}
.dd tbody tr:hover td{background:color-mix(in srgb,var(--grafana-page-primary) 6%,transparent)}
.dd .srow td:first-child{border-left:4px solid var(--c)}
/* Selos, chips, barras, filtros */
.dd .pill{display:inline-block;padding:2px 9px;border-radius:999px;font-size:12px;font-weight:600;color:var(--grafana-page-background)}
.dd .chip{display:inline-block;padding:2px 8px;margin:2px;border-radius:999px;font-size:12px;background:var(--grafana-page-surface-secondary);border:1px solid var(--grafana-page-border)}
.dd .bar{height:8px;border-radius:999px;overflow:hidden;background:var(--grafana-page-surface-secondary)}
.dd .bar>i{display:block;height:100%;border-radius:999px;transition:width .4s}
.dd .filt button{margin:2px;padding:4px 10px;border-radius:12px;border:1px solid var(--grafana-page-border-strong);background:none;color:inherit;cursor:pointer;transition:background .15s,border-color .15s}
.dd .filt button:hover{border-color:var(--grafana-page-primary)}
.dd .filt button[aria-pressed=true]{color:var(--grafana-page-background)}
/* Investigações */
.dd .steps{display:flex;gap:8px;flex-wrap:wrap}
.dd .step{flex:1;min-width:140px;padding:8px;font-size:13px;border-radius:8px;background:var(--grafana-page-surface-secondary);border-top:4px solid var(--grafana-page-border-strong)}
.dd .step.ok{border-top-color:var(--grafana-page-success)}.dd .step.warn{border-top-color:var(--grafana-page-warning)}.dd .step.err{border-top-color:var(--grafana-page-error)}
.dd .hyp{border-left:4px solid var(--c);padding:6px 10px;margin:6px 0;border-radius:8px;font-size:13px}
.dd .mm{overflow-x:auto;padding:12px;margin:8px 0;border-radius:8px;border:1px solid var(--grafana-page-border);background:var(--grafana-page-surface-secondary)}
.dd .mm svg{min-width:560px;height:auto}
.dd code{white-space:pre-wrap;word-break:break-word}
.dd .fh{cursor:pointer;display:flex;justify-content:space-between;align-items:flex-start;gap:8px}
```

```css
/* Degradês (inserir após a base e antes dos @media) */
.dd h1{background:linear-gradient(90deg,var(--grafana-page-text),var(--grafana-page-link));-webkit-background-clip:text;background-clip:text;color:transparent}
.dd .card{background:linear-gradient(180deg,color-mix(in srgb,var(--grafana-page-primary) 4%,var(--grafana-page-surface)) 0%,var(--grafana-page-surface) 60%)}
.dd .card.sev{background:linear-gradient(100deg,color-mix(in srgb,var(--c) 12%,var(--grafana-page-surface)) 0%,var(--grafana-page-surface) 45%)}
.dd .tabs{border-bottom:0;box-shadow:inset 0 -1px 0 var(--grafana-page-border)}
.dd .tab[aria-selected=true]{border-bottom-color:transparent;background:linear-gradient(0deg,color-mix(in srgb,var(--grafana-page-primary) 14%,transparent),transparent);border-image:linear-gradient(90deg,var(--grafana-page-link),var(--grafana-page-success)) 0 0 1 0}
.dd th{background:linear-gradient(180deg,var(--grafana-page-surface-secondary),color-mix(in srgb,var(--grafana-page-surface-secondary) 50%,var(--grafana-page-surface)))}
.dd .bar>i{background:linear-gradient(90deg,color-mix(in srgb,var(--c) 55%,var(--grafana-page-surface)),var(--c))}
.dd .pill{background:linear-gradient(135deg,var(--c),color-mix(in srgb,var(--c) 70%,var(--grafana-page-text)))}
.dd .filt button[aria-pressed=true]{background:linear-gradient(135deg,var(--grafana-page-primary),color-mix(in srgb,var(--grafana-page-primary) 60%,var(--grafana-page-success)))}
.dd .hyp{background:linear-gradient(90deg,color-mix(in srgb,var(--c) 10%,var(--grafana-page-surface-secondary)),var(--grafana-page-surface-secondary) 70%)}
.dd .step.ok{background:linear-gradient(180deg,color-mix(in srgb,var(--grafana-page-success) 10%,var(--grafana-page-surface-secondary)),var(--grafana-page-surface-secondary))}
.dd .step.warn{background:linear-gradient(180deg,color-mix(in srgb,var(--grafana-page-warning) 10%,var(--grafana-page-surface-secondary)),var(--grafana-page-surface-secondary))}
.dd .step.err{background:linear-gradient(180deg,color-mix(in srgb,var(--grafana-page-error) 10%,var(--grafana-page-surface-secondary)),var(--grafana-page-surface-secondary))}
```

```css
/* Responsivo e acessibilidade */
@media (max-width:720px){
  .dd{padding:10px}.dd .grid{grid-template-columns:1fr 1fr}.dd .grid2{grid-template-columns:1fr}
  .dd table{font-size:12px;display:block;overflow-x:auto;white-space:nowrap}
  .dd td:last-child{white-space:normal;min-width:180px}
}
@media (prefers-reduced-motion:reduce){.dd *{transition:none!important}}
```

### 4.4 Mermaid e Detecção de Tema
Escolha o tema do Mermaid pela luminância do fundo (nunca por `prefers-color-scheme`), com fallback limpo sem texto cru se o pacote falhar:

```ts
const bg = getComputedStyle(document.body).backgroundColor.match(/\d+/g)?.map(Number) || [0,0,0];
const dark = bg[0] + bg[1] + bg[2] < 384;
mermaid.initialize({ startOnLoad: false, theme: dark ? 'dark' : 'default', securityLevel: 'strict' });
```

Se `document.body` retornar fundo transparente (`rgba(0,0,0,0)`), leia o `backgroundColor` do elemento `.dd`.

### 4.5 Estrutura Fixa das 6 Abas e Template Congelado
Slugs e ordem fixa (`useUrlState`: `tab`, `sev`, `bp`): `resumo`, `score`, `investigacoes`, `achados`, `cobertura`, `verificacoes`. Informe no subtítulo que os dados são estáticos desta coleta (sem consultas ao vivo nem histórico na Page).

1. **Resumo Executivo (`resumo`):**
   - Hero (`meta.headline` + contagens) e narrativa `.card` em 3 blocos (*O que foi feito*, *Principais achados*, *Impacto na observabilidade*) + nota `.muted`.
   - 5 cards clicáveis `.card.sev` em `.grid`, distribuição (donut SVG + barras empilhadas) e 4 cards de Principais riscos.
2. **Score & Maturidade (`score`):** Score `.big` (ou `"Não calculado"`), régua 4 níveis, pilares com `.bar > i`, bloco `.card` `"Como funciona o sistema de pontuação"` (fórmula, critérios por pilar e exemplo real) e tabela `"Plano de ganho rápido"` (`.srow`).
3. **Investigações (`investigacoes`):**
   - 1 card colapsável por `INV` via `.fh` (`role="button"`, Enter/Espaço) com `INV-xxx`, alvo, pills de severidade/status e `rootCause.headline`; **1ª INV aberta por padrão** e demais fechadas.
   - Aberta, exibe na ordem: (1) **Explicação do ocorrido** (`summary`) + `mermaidFlow` em `.mm` + `.steps` + `.note`; (2) **Mapa em árvore das hipóteses investigadas** (`mermaidHyps` em `.mm` + `.hyp`).
   - Em seguida: (3) **Análise da causa raiz** (ou `"Análise atual (Inconclusiva)"`) e (4) **Impacto** lado a lado em `.grid2` (empilhados em `400px`); (5) **Ações recomendadas** com `.chip` (`Imediata`/`Estrutural`), passo, `findingId` e `verify`.
4. **Achados (`achados`):** filtros `.filt` + `FindingCard` colapsável via `.fh` (sem botões `"Expandir"`/`"Copiar"`), exibindo Evidência, Por que importa, Como corrigir (`ol`), Critério de conclusão, Recursos (`.chip`) e nota de confiança/prazo (sinalizando que `extra[id]` contém análise do autor).
5. **Cobertura & Infra (`cobertura`):** matriz de serviços (`.srow`, pico + cobertura `✔ Sim`/`✘ Não`) e grid de hosts (status, apps, disco > 85% vermelho / > 70% amarelo / verde, NTP > 1 s amarelo, `NV` se `null`).
6. **Verificações (`verificacoes`):** barra proporcional a `meta.bpTotal`, filtros `.filt` + busca e tabela (`ID`, `Verificação`, `Nota`) com faixa `.srow` (sem coluna de resultado).

- **Reuso de template:** copie `src/App.tsx` de uma Page template existente via `pages add_reference` (atualizando-o uma única vez se ainda não possuir esta Seção 4) e troque apenas `src/data.ts`.

---

## 5. Build, Capturas Obrigatórias e Entrega

1. Execute `pages build` sem erros após o Gate da Seção 3.2.
2. **Checklist de validação visual (seletores únicos, ex.: `#root .tab:nth-child(N)`):**
   - Capture as **6 abas** em **desktop**, **`400px`** e **tema claro**.
   - **Tema claro:** confirme `Baixa`, `h1` e sublinhado da aba ativa em azul (`--grafana-page-link`), nunca em preto.
   - **Achados:** filtro ativo + 1 card aberto; `code` não vaza do card.
   - **Investigações:** 1ª `INV` aberta exibindo as 5 seções (Mermaid `.mm`, `.steps`, `.hyp`, `.grid2` lado a lado em desktop e empilhado em `400px`) e demais colapsadas com `.fh` limpo.
   - **Tabelas em `400px`:** sem palavras quebradas no meio e com rolagem horizontal.
   - **Zero hex:** confirme pelo `grep` do Gate que não há hex nem `#fff`.
3. **Entrega:** salve sempre como **rascunho**; publique somente se o usuário pedir (perguntando antes pasta ou link não listado).
