# Grafana Page · Contrato `data.js`, Design System, Layout e Validação

Referência completa para os **Passos 4 e 5** de `datadog-account-health-review`.

---

## 1. Geração do `data.js`

- Escrito do zero por um único script Node que grava `{pageDir}/data.js` como **UM** literal `window.REPORT = {...};`. Nunca use IIFE que sobrescreve dados, nunca crie `data2.js`, nunca use `sed` para alterar valores.
- Salve o gerador em `{pageDir}/gerador/build-data.txt` e execute passando o diretório da Page explicitamente (nunca fixe o caminho de outra conta no código):
  `cp {pageDir}/gerador/build-data.txt /tmp/b.js && PAGE_DIR={pageDir} node /tmp/b.js`
- Textos fixos de categorias e severidades ficam em `{pageDir}/gerador/static.json` (`{categorias, severidades}`). Pastas iniciadas com ponto (`.build/`) não são persistidas quando o sandbox reinicia; `index.html` não carrega arquivos `.txt`.

---

## 2. Contrato de dados (`window.REPORT`)

Chaves exatas de `window.REPORT`:
- `conta`, `mcp` (`{mcpName}`), `dataColeta` (`dd/mm/aaaa HH:mm BRT`), `inicioMes`
- `categorias`: `[{id, nome, desc}]`
- `severidades`: `[{id, cor, quando, prazo}]`
- `apm`: `[{servico, hits, erros}]`
- `usage`: `[{p, v, cat, pct, detalhe}]` (`cat` = categoria/produto, `pct` = percentual numérico `0–100` para barra visual como retenção APM Ingeridos→Indexados, `detalhe` = subtítulo curto; `cat`, `pct` e `detalhe` são opcionais e retrocompatíveis com `{p, v}`).
- `matriz`: `[{s, score, erro, lat, slo, syn, wd, inv, logs, dbm, repo, prop, rt, prof, dep, aap, cat, dash}]` — códigos: `ok` (`✓`), `-` (não se aplica), `nv` (`NV`), `x:{id}` (`✗` com link para a ficha), `inv:{id}` (link para a INV).
- `hosts`: `[{host, env, agent, checks, ntp, disco, discoPct, monDisco}]` (`discoPct`: número `0–100` opcional para barra de uso de disco, com fallback no `app.js` caso ausente; `monDisco`: `'✓'` ou `'✗ {id}'`).
- `findings`: fichas de achados com os campos obrigatórios:
  - `id` (`{CAT}-{NNN}`, numerado nesta execução por categoria em ordem de severidade), `categoria`, `severidade`, `bp` (opcional), `titulo` (fato + número).
  - `recursos` (≥ 1, `{tipo, nome, detalhe}`), `oQueE`, `porQueImporta`, `oQueEncontramos` (com números), `evidencias` (`[{rotulo, valor, fonte}]`, ≥ 1 linha), `impacto`, `justificativaSeveridade`, `comoCorrigir` (passos com comandos em tag `code`), `comoValidar`, `referencias` (`[{titulo, url}]`, `docs.datadoghq.com` ou GitHub `DataDog/datadog-agent`).
  - Opcionais: `grafico` (`'apm'`), `cves` (`[{cve, release, componente, cvss, aplic}]`), `watchdog` (`[{story, tipo, recurso, primeira, ultima, eventos, status, url}]`), `cobertura` (`[{s, erro, lat, mons}]`), `investigacao` (ID da INV).
  - Achado sem campos obrigatórios não entra. O prazo vem da tabela de severidade.
- `naoVerificavel`: array de strings ou `{texto, tabela:{cab, linhas}}`.
- `investigacoes`: `[{id, servico, titulo, origem, status, confianca, sintoma, causa, falta, acoes, fluxo:{titulo, url, nos:[{n, d, t, root}]}, hipoteses:[{id, titulo, resultado, pergunta, teste, evidencia, fonte}]}]`
  - Em `fluxo.nos`: `n` = operação ou grupo (`'12× mongodb.query'`), `d` = duração/detalhe, `t` = `'entrada'` | `'erro'` | `'lento'` | `'ok'` | `'fim'` (desfecho); `root: true` no root span; o último nó é o desfecho.
- `verificacoes`: `[{id, categoria, bp, verificacao, ferramenta, parametros, resultado, resumo, achados}]` (`id`: `VER-001…`; `bp`: `''` quando não houver; `resultado`: `OK` / `Achado` / `NV` / `Erro`).
- `boasPraticas`: 30 itens `[{id, nome, cat, resultado, achados, verificacoes, qtdAchados}]`.
- `maturidade`: `{conta, nivel, mediaSimples, concentracaoHits:{servico, pct, alerta}, pilares, criterios:[{pilar, nome, origem, peso, regraNA}], plano:[{passo, acao, achado, scoreConta, nivel}], servicos:[{servico, score, nivel, hits, pilares, acoes:[{acao, ganho, achado}]}], exemplo}`.
- `exec`: array de 4 a 6 strings HTML, uma por tema: `'Tema: fato com números desta coleta ({id})'`; todo ID citado deve existir em `findings` ou `investigacoes`.

---

## 3. Design System, Layout e Regras Técnicas do Template Canônico

### 3.1 Identidade visual, tema e tokens CSS
- **Tema padrão Light consultivo moderno + toggle Light/Dark (`#btn-theme`):** controlado por atributo `data-theme='light'` / `data-theme='dark'` no elemento raiz (`html`), com preferência opcional em `localStorage` e **tema Light sempre forçado no `@media print`**.
- **Paleta explícita Datadog + neutros Slate/Zinc (via CSS custom properties):**
  - Destaque primário (`--brand`): `#632CA6` (Light) / `#A78BFA` (Dark); destaque suave (`--brand-soft`): `#F3E8FF` (Light) / `#2E1065` (Dark).
  - Light: fundo `--bg: #F8FAFC`, superfície `--surface: #FFFFFF`, superfície secundária `--surface-alt: #F1F5F9`, borda `--border: #E2E8F0`, texto `--text: #0F172A`, secundário `--muted: #475569`.
  - Dark: fundo `--bg: #0F172A`, superfície `--surface: #1E293B`, superfície secundária `--surface-alt: #0B1220`, borda `--border: #334155`, texto `--text: #F8FAFC`, secundário `--muted: #94A3B8`.
  - Severidades e níveis de maturidade usam sempre os pares de badge suave WCAG AA definidos em `references/coleta-e-bps.md` (nunca texto amarelo puro sobre branco).

### 3.2 Cabeçalho e navegação
- **Cabeçalho:** logo `'domy'`, selo `'Parceiro Datadog'`, título `'Datadog Account Health Review · {mcpName}'`, metadados em `#meta` (conta, MCP Server, data da coleta, `'Elaborado pela Domy'`), botão Light/Dark (`#btn-theme`) e atalho `'Guia de leitura'` (link para abrir `#guia-acc`).
- **Abas (`role='tab'`, `aria-selected`):** `#tab-relatorio` e `#tab-verificacoes`; estado em `#tab=relatorio|verificacoes`; qualquer link `#{id}` ativa o Relatório e expande a ficha correspondente.
- **Barra sticky horizontal de âncoras (`#sec-nav`):** visível na Aba 1, fixa no topo ao rolar, com links rápidos (`Resumo`, `Gráficos`, `Maturidade`, `Cobertura`, `Hosts`, `Boas Práticas`, `Investigações`, `Achados`, `Consumo`, `NV`, `Guia`), destaque automático da seção ativa (`IntersectionObserver`) e botão `'Voltar ao topo'` (`#btn-top`).

### 3.3 Aba 1 · Relatório (`#painel-relatorio`) — ordem e IDs fixos
1. **Hero Executivo (`#hero-sec` — 1ª dobra):** abre imediatamente com o resumo executivo sem texto burocrático acima:
   - KPIs clicáveis (`#kpis`): Score de Maturidade com nível e `mediaSimples`, total de achados, contagem por severidade (clicar rola suavemente até `#findings` e aplica o filtro automaticamente) e INVs Conclusivas/Inconclusivas.
   - Principais pontos (`#exec`): parágrafo `'Foram identificados N achados em N categorias. Os principais riscos:'` seguido de lista `ul` com um `li` por item de `R.exec` (nenhum item fixo no código).
2. **Gráficos (`#charts-sec`):** grid responsivo lado a lado com `'Achados por severidade'` (donut `#donut`) e `'Categoria × severidade'` (barras empilhadas `#stacked`).
3. **Maturidade de observabilidade (`#mat-sec`, `#mat`):**
   - Topo em **2 colunas**: esquerda com gauge SVG do score oficial da conta + `mediaSimples` + banner de alerta visual quando `concentracaoHits.alerta === true` (> 70% dos hits em um serviço); direita com barras horizontais dos 4 pilares.
   - **Gráfico SVG de evolução cumulativa** (escada/barras: `Score atual → passo 1 → passo 2 → Próximo nível`) imediatamente acima da tabela `'Plano para o próximo nível'` (`maturidade.plano`: `# | Ação | Achado | Score da conta | Nível`).
   - Bloco `'Como calculamos a pontuação'` compacto e estruturado (fórmula, tabela `maturidade.criterios`, níveis, regra de `NV`/`'—'`, ponderação por hits, `'Exemplo: {maturidade.exemplo}.'`).
   - Tabela por serviço ordenada do menor para o maior (`Serviço | Score | Nível | 4 pilares | Top 3 ações`) e botão `'Exportar maturidade (CSV)'` (`#matCsv`).
4. **Matriz de cobertura por serviço (`#matriz-sec`, `#matriz`):**
   - Controles rápidos acima da tabela: toggle `'Só falhas (✗)'` e filtro por pilar (`Todos` | `Alertas` | `Sinais & Correlação` | `Qualidade & Gov.`).
   - Tabela em `overflow-x:auto` com colunas `Serviço` e `Score` fixas à esquerda (`position: sticky`), cabeçalho agrupado em **2 níveis por pilar** (`Alertas`: Erro, Latência, SLO, Synthetics, Watchdog 30d, Investigação | `Sinais & Correlação`: Logs↔Trace, DBM, Repositório, Propagação, Runtime, Profiler, Deploys | `Qualidade & Gov.`: AAP, Catálogo, Dashboard) e células em formato **heatmap compacto** com tooltip (`title`/aria-label) exibindo motivo e ID da ficha.
5. **Saúde dos hosts (`#hosts-sec`, `#hosts`):**
   - Resumo no topo (`'N hosts · X com alerta'`) + toggle `'Só hosts com alerta'`.
   - Tabela em `overflow-x:auto` (`Host | Env | Agent | Checks BP-24 | NTP BP-25 | Disco máx. 7d | Monitor de disco BP-22`) com **barra de progresso visual de disco** (`< 70%` verde, `70–85%` âmbar, `> 85%` vermelho usando `discoPct` com fallback para `disco`) e badges de status para Agent, Checks, NTP e Monitor de disco.
6. **Boas práticas (`#bp-sec`):** acordeão `.acc` `#bp-acc`, RECOLHIDO por padrão (`aria-expanded='false'`). Cabeçalho `.acc-h` com `#bp-sum` (`'N OK · N com achado · N NV · N Erro'`). Corpo `.acc-b` com `#bps`: tabela `.bpl` (`BP | Nome | Cat. | Resultado | Achados | Verificações`).
7. **Investigações (`#inv-sec`, `#invs`):** cartão por INV (`#card-INV-NNN`, `.acc-h`) com selo, status, confiança, origem (link) e causa; ao expandir:
   - Diagrama SVG do fluxo do trace com **legenda de cores** (entrada, ok, lento, erro, desfecho).
   - **Grid compacto de cards de hipóteses** exibindo já visíveis o ID, título, badge colorido (`Confirmada`/`Descartada`/`Inconclusiva`) e resumo da evidência; clicar em um card expande/exibe a pergunta, teste/query completa e fonte.
8. **Achados (`#findings-sec`, `#findings`):**
   - Barra de filtros com **pills clicáveis de severidade** (com contagens sincronizadas aos KPIs do Hero), busca `#q` (inclui tipo e nome dos recursos), selects `#fCat` e `#fBp`, e botões `#expAll`, `#colAll`, `#csv`, `#btn-print`.
   - Lista `#findings` agrupada por categoria com contagem; cada linha de ficha (`id` = ID da ficha, `.acc-h`: ID, badge suave de severidade, BP, título, `'N recurso(s)'`, prazo; clique ou Enter/Espaço expande com `aria-expanded`) tem **borda lateral esquerda colorida pela severidade**.
   - **Layout interno e ordem fixa da ficha aberta:** Recursos relacionados (tabela `.recs-t`) → **callout destacado em 2 colunas** para `'O que encontramos'` + `'Impacto'` → **caixa diferenciada** para `'Como corrigir'` com **botão `'Copiar'`** em cada bloco de comando `code` (feedback visual `'Copiado!'` via `navigator.clipboard`) → Evidências (com gráfico, CVEs, Watchdog, cobertura, link da INV) → O que é → Por que importa → Por que esta severidade / Prazo → Como validar → Referências.
9. **Panorama de consumo do mês (`#usage-sec`, `#usage`):** grid de cards de `usage` exibindo rótulo de categoria (`cat`), valor (`v`), detalhe opcional (`detalhe`) e **barra visual de retenção APM** (`Ingeridos → Indexados %` quando `pct` estiver presente), com a nota `'Valores estimados pelas Estimated Usage Metrics (margem típica de 10–20% em relação ao faturado)'`.
10. **Não verificável via MCP (`#nv-sec`, `#nv`):** itens com motivo; DBM com tabela de bancos.
11. **Sobre e como ler este relatório (`#guia-sec`, `#guia-acc`):** acordeão **recolhido por padrão** (`aria-expanded='false'`, acessível também pelo atalho no cabeçalho) reunindo `#intro` (objetivo, escopo e janelas), tabela de severidades (`#sevTable`), legenda das categorias (`#catLegend`) e legenda dos níveis de maturidade.

### 3.4 Aba 2, Rodapé, CSVs e Regras Técnicas
- **Aba 2 · Verificações realizadas (`#painel-verificacoes`):** KPIs por resultado (`#vkpis`), busca `#vq`, filtros `#vCat`, `#vBp`, `#vRes`, botão `#vcsv` e tabela `#vlist` (`ID | Categoria | BP | Verificação | Ferramenta | Resultado | Achados`, expandindo parâmetros e resumo).
- **Rodapé:** `'Relatório elaborado pela Domy · suporte.datadog@domy.tec.br · Gerado por Grafana Assistant · Fontes: Datadog MCP ({mcpName}) / GitHub DataDog/datadog-agent · Sem uso de Bits AI'`.
- **CSVs (`grafana.downloadCsv({filename, headers, rows})`):** nome gerado por `FN(prefixo)` = `'{prefixo}-{mcpSlug}-{aaaammdd}.csv'` (`FN('achados')`, `FN('verificacoes')`, `FN('maturidade')`). Nunca fixe nome ou data no código.
- **Regras técnicas do `app.js` / `styles.css`:**
  - `app.js` lê apenas `window.REPORT`, em único IIFE, com auxiliares (`$`, `FN`, `esc`, `REC`) no mesmo escopo.
  - Sem handlers inline (CSP `script-src-attr`); use `addEventListener` com delegação (toggle de tema, pills de filtro, botão `'Copiar'`, filtros da matriz/hosts).
  - SVGs com largura fixa em `px` e `style='max-width:100%'`; nunca `width='100%'`; diagramas largos em `overflow-x:auto`.
  - **Impressão/PDF (`@media print` — botão único `#btn-print`):** força tema Light, oculta controles interativos (`#sec-nav`, `#btn-top`, `#btn-theme`, barras de busca/filtro, pills interativas e botões `'Copiar'`), exibe as 2 abas e expande todos os acordeões (`#bp-acc`, `#guia-acc`, fichas, investigações e tabelas de recursos), aplicando `break-inside: avoid` em cards, gráficos e tabelas.
- **Pendências conhecidas do template canônico:** o template publicado ainda precisa ser atualizado (em sessão de manutenção) para implementar o pacote visual/estrutural acima: tema Light/Dark com paleta Datadog + Slate e badges WCAG AA, Hero Executivo na 1ª dobra + `#guia-acc` recolhido, barra sticky `#sec-nav` + `#btn-top`, Maturidade 2 colunas + gráfico cumulativo do `plano` + `criterios`/`mediaSimples`/`concentracaoHits`, Matriz com colunas sticky/cabeçalho agrupado/heatmap/filtros, `#hosts-sec` com barra de disco e badges, Investigações com legenda SVG e grid de cards de hipóteses, Achados com pills/borda lateral/callout 2 colunas/botão Copiar, Consumo com categoria/barra APM e `@media print` refinado. O gerador já grava esses campos em `data.js`. Ao implementar no template canônico, remova os itens concluídos desta lista.

---

## 4. Validação antes de entregar

### 4.1 Validação automatizada (`gerador/validate.txt` + fallback inline)
Se `{pageDir}/gerador/validate.txt` existir, rode:
`cp {pageDir}/gerador/validate.txt /tmp/v.js && PAGE_DIR={pageDir} node /tmp/v.js`
Caso o template ainda não possua `gerador/validate.txt`, execute os mesmos checks via comando Node/`grep` inline:

1. **Sintaxe:** `node --check {pageDir}/data.js {pageDir}/app.js`.
2. **Schema:** carregar `data.js` (`global.window={}; require('{pageDir}/data.js')`) e validar todas as chaves exatas de `window.REPORT` (incluindo `exec`, `hosts`, `maturidade.criterios`, `maturidade.plano`, `maturidade.mediaSimples`, `maturidade.concentracaoHits`).
3. **Integridade e não duplicidade:**
   - IDs únicos em `findings`; nenhum ID `INV-*` dentro de `findings`.
   - Nenhum par de fichas com o mesmo `bp` e o mesmo conjunto de `recursos` (`tipo` + `nome`); nenhum par de INVs com mesmo `servico` e mesma causa.
   - Total do índice = total de fichas; soma dos KPIs = total; todo achado e toda INV constam em `verificacoes`; todas as 30 BPs têm ao menos uma verificação; `qtdAchados` = fichas com aquele `bp`.
   - Cada `x:{id}` e `inv:{id}` da matriz e cada ID citado em `exec` existe em `findings`/`investigacoes`.
   - Cada `NV` aparece em `naoVerificavel`; stories Watchdog correspondem a `story_key` distintos.
4. **Recursos:** todos os itens de `recursos` seguem `{tipo, nome, detalhe}`, com `tipo` válido e sem ID entre parênteses em `nome`.
5. **Recálculo independente do score:** recalcular em Node e confirmar igualdade entre `maturidade.conta`, achado Info BP-30, `maturidade.exemplo`, `maturidade.plano` e dados exportados para o CSV.
6. **Ausência de histórico e de dados fixos no código:** `grep` por `'execução anterior'`, `'recoleta'`, `'mudou desde'` e datas diferentes da coleta atual em `data.js`, `index.html` e `app.js`, além do `grep` do Princípio 9 (`[A-Z]{3}-0[0-9][0-9]`, `aaaammdd`, versões do Agent) em `index.html` e `app.js`.
7. **Privacidade/mascaramento:** `grep` por tokens, senhas, CPFs, e-mails completos de pessoas, IPs completos de clientes e URLs públicas de dashboard em `data.js`.
8. **Paridade do template:** `diff` de `index.html`, `styles.css` e `app.js` contra o template canônico (em auditorias normais, o diff deve ser vazio).

### 4.2 Validação visual (screenshots com `pageId`)
Capture e inspecione (procurando texto cortado, contraste, sobreposição ou data incorreta):
- Topo / Hero Executivo (confirmar data da coleta atual, `{mcpName}`, KPIs, `#exec` e barra sticky `#sec-nav` quando implementada).
- `scrollTo: '#mat-sec'` (2 colunas + gráfico cumulativo do plano), `scrollTo: '#matriz-sec'` (colunas sticky e heatmap) e `scrollTo: '#hosts-sec'` (barra de disco e badges, quando renderizado no template).
- `scrollTo: '#bp-sec'` recolhida e `clicks: ['#bp-acc .acc-h']` expandida.
- `#findings` (pills de severidade e borda lateral) e primeira ficha expandida dinamicamente usando `findings[0].id` (ex.: `clicks: ["[id='{primeiroAchadoId}'] .acc-h"]` — nunca fixe IDs como `SYN-001`), verificando callout em 2 colunas e botão `'Copiar'`.
- Somente quando `investigacoes.length > 0`: `clicks: ['#card-INV-001 .acc-h']` com `scrollTo: '#inv-sec'`.
- `clicks: ['#tab-verificacoes']`.
- `scrollTo: '#nv-sec'`, `#guia-acc` recolhido e rodapé; quando `#btn-theme` estiver implementado, capture também uma tela em Dark Mode para checar contraste.
- **Build antigo:** se a captura mostrar um `releaseId` antigo ou um seletor comprovadamente existente no DOM retornar `'matched 0'`, chame `start_sandbox`, salve novamente um arquivo e capture sem cliques. Se persistir, informe o usuário e não publique.
