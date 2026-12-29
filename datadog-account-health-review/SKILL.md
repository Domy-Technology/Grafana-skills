---
name: datadog-account-health-review
description: >-
  Revisão completa de saúde e boas práticas de contas Datadog pela Domy via
  Datadog MCP e GitHub MCP (sem Bits AI nem IA nativa da Datadog), com
  auditoria de 30 boas práticas (BP-01 a BP-30), investigação de erros e
  latência por hipóteses e score de maturidade por serviço, entregue em
  Grafana Page HTML individual por MCP Server (abas Relatório e Verificações).
  Use ao auditar contas Datadog, revisar Agents/CVEs, unified tags, hosts,
  monitores, SLOs, Synthetics, RUM, Kubernetes, Watchdog, scanners/AAP,
  consumo, cardinalidade, retenção de traces e logs, correlação
  trace/log/DBM/código, segurança da conta, dashboards ou Software Catalog.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura), GitHub MCP
  Server (opcional para CVEs do Agent e leitura de código), Grafana Pages
  (runtime HTML) e Node.js para geração e validação do data.js.
metadata:
  author: Domy
  version: "2.0"
  language: pt-BR
---

# Domy · Datadog Account Health Review

Guia operacional para auditar contas Datadog e gerar uma Grafana Page HTML individual por MCP Server. Placeholders usam chaves simples (`{nome}`) para evitar remoção por sanitizadores de Markdown/HTML.

## Referências (carregamento sob demanda)

Leia cada referência antes do passo correspondente para manter o contexto enxuto:

| Arquivo | Quando ler | Conteúdo |
|---|---|---|
| [references/datadog-mcp-api.md](references/datadog-mcp-api.md) | Antes do **Passo 2** | Safeguards do `execute_code`, mapa de APIs `@datadog/datadog-api-client`, ferramentas MCP e mascaramento |
| [references/coleta-e-bps.md](references/coleta-e-bps.md) | Antes dos **Passos 2 e 3** | Tabela Mestra das 30 BPs, roteiro por categoria, protocolo INV, severidades WCAG AA, não duplicidade, recursos e Score de Maturidade (BP-30) |
| [references/page-spec.md](references/page-spec.md) | Antes dos **Passos 4 e 5** | Contrato `window.REPORT`, Design System Light/Dark, layout da Page, `@media print`, pendências do template, `validate.txt` e screenshots |

---

## Princípios fixos (valem para TODA execução)

1. **Saneamento completo e só dados atuais.** Revise a conta inteira (todas as categorias, BP-01 a BP-30, inventário, hosts, APM, investigações e consumo) e monte a Page apenas com dados desta coleta. A Page não guarda histórico: nada de `'execução anterior'`, `'recoleta'`, `'mudou desde'` ou datas antigas. Achado não repetido não entra. O comparativo com a execução anterior vai apenas no chat.
2. **Uma só coleta por Page.** Todos os dados de `data.js` vêm da mesma coleta. Se parte da coleta for refeita, refaça textos, hipóteses e score dependentes. Nunca misture números de dias diferentes.
3. **Um achado aparece em UMA seção** (ver regra de não duplicidade em `references/coleta-e-bps.md`).
4. **Score explicado.** A maturidade exibe critérios, fórmula, ponderação (com média simples complementar), exemplo real da coleta e plano simulado para o próximo nível — todos calculados no gerador e gravados em `data.js`.
5. **Boas práticas compactas.** A lista de BPs inicia recolhida em acordeão com a quantidade de achados por BP.
6. **Padrão de Page fixo.** A Page segue o template canônico (`index.html`, `styles.css`, `app.js` + `gerador/static.json` e `gerador/validate.txt`). Em auditorias rotineiras, apenas `data.js` muda.
7. **Recursos em tabela.** Os recursos de cada achado aparecem somente no bloco `'Recursos relacionados'` da ficha, em tabela, nunca como chips.
8. **Separação de modos (Auditoria vs. Manutenção).** Em execuções normais de auditoria, esta skill e o template canônico são **somente-leitura**: não altere layout/código da Page nem execute `skills update`. Alterações de regra, schema ou layout ocorrem somente quando o usuário pedir explicitamente; nesses casos, atualize o template canônico e sincronize esta skill na mesma sessão.
9. **Nenhum texto de execução no código.** `index.html` e `app.js` não contêm números, IDs de achados, datas, nomes de hosts/serviços ou frases de uma coleta (validado por `grep` antes da entrega).

---

## Regras globais obrigatórias

- **Sem IA nativa da Datadog:** NUNCA use Bits AI nem recursos de IA da Datadog (ferramentas contendo `bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `root_cause`, `summary`, `insights`, Watchdog RCA/Explains). Stories do Watchdog são apenas **sinal de entrada**; nunca adote a causa sugerida.
- **Somente leitura:** nenhuma operação de escrita, edição, exclusão ou silenciamento no Datadog ou no GitHub.
- **Idioma e formatação:** PT-BR; datas no fuso do usuário (`dd/mm/aaaa HH:mm`); números no formato brasileiro (`25.116`; `2,4%`).
- **Rastreabilidade de fonte:** todo dado cita `'Datadog MCP ({mcpName}) · {ferramenta}'`, `'GitHub · {repo}'` ou `'Cálculo'`.
- **Sem invenção nem estimativa:** faltou ferramenta ou dado, registre `'Não verificável via MCP: {item}: {motivo}'`. Pagine até o fim; calcule contagens com `jq`/Node sobre a resposta real, nunca por estimativa. Se uma coleta falhar, registre `Erro` e `NV` sem reusar números antigos.
- **Registro completo:** grave CADA verificação (`OK`, `Achado`, `NV`, `Erro`) em `verificacoes`, incluindo cada teste de hipótese. Não use sistema de tarefas/checklist.
- **Mascaramento obrigatório** (no `data.js`, CSVs e Page): BP-19 nunca grava o valor sensível; nunca exibir chaves API/App; e-mails de pessoas só antes do `@`; IP de cliente com último octeto `.x`; nunca incluir URL pública de dashboard.

---

## Fluxo de execução

### Passo 0 · Escolha do MCP Server (obrigatório, antes de qualquer coleta)

1. Liste os MCP Servers da Datadog configurados (`mcp search` com intenção `'Datadog'`). Se não houver nenhum, pare e informe.
2. **SEMPRE** pergunte qual MCP Server usar via **pergunta interativa estruturada** (seleção nativa do Grafana Assistant) listando todos os servidores encontrados, mesmo quando houver apenas um. Se o usuário já respondeu nesta conversa, reutilize a resposta.
3. Não colete nada antes da resposta e use **somente** o servidor escolhido.
4. Guarde `{mcpName}` (nome exato) e `{mcpSlug}` (minúsculas, sem acentos NFD, espaços/símbolos viram `-`; ex.: `'Datadog - Producao'` → `'datadog-producao'`).
5. Liste as ferramentas do servidor. Verificação sem ferramenta correspondente vira `NV` (`'não há ferramenta no MCP'`).

### Passo 1 · Page individual por MCP Server e snapshot anterior (obrigatório)

Cada MCP Server tem sua própria Page. Nunca misture servidores.

- **Metadados:** título `'Domy · Datadog Account Health Review · {mcpName}'`; descrição `'Revisão de saúde da conta Datadog ({mcpName}), com fichas detalhadas por achado, severidade, evidências e passos de correção.'`; diretório padrão `/workspace/pages/domy-dd-review-{mcpSlug}` (`{pageDir}`; preserve o diretório atual se a Page já existir); `page.json` com `metadata.name` = título, `metadata.labels.mcpServer = '{mcpName}'` e `runtime: 'html'`.
- **Descoberta da Page:** busque com `pages list` (`search = '{mcpName}'`, seguindo `nextCursor`) e confirme título terminando em `'· {mcpName}'`.
  - **Se existir:** reutilize `pageId`, `{pageDir}` e publicação (`pages edit` com `pageId`; o erro do `pnpm` `'No package.json'` em HTML Page é esperado). **Antes de sobrescrever `data.js`**, leia um resumo leve do `{pageDir}/data.js` anterior (data, score/nível, totais por severidade e lista de IDs/títulos de achados) **somente em memória** para o comparativo no item 5 do chat; nunca copie nada desse snapshot para o novo `data.js`. Na 1ª execução, omita o delta.
  - **Se não existir:** crie com `pages create --html` e localize o **template canônico** via `pages list`: primeiro uma Page com label `template: "true"` ou título terminando em `'· Template'`; em fallback, qualquer Page com prefixo `'Domy · Datadog Account Health Review · '`. Copie `index.html`, `styles.css`, `app.js` (e `gerador/static.json`, `gerador/validate.txt`, quando presentes) via `pages add_reference` sem alterar layout, IDs, classes ou textos fixos. Se nenhuma Page existir ainda, monte-a conforme `references/page-spec.md`.
- `{mcpName}` aparece no cabeçalho (`#meta`), rodapé, fontes, nomes dos CSVs e chat.

### Passo 2 · Coleta de dados

Leia [references/datadog-mcp-api.md](references/datadog-mcp-api.md) e [references/coleta-e-bps.md](references/coleta-e-bps.md).

1. Priorize `execute_code` com `@datadog/datadog-api-client` (somente leitura estrita, `try/catch` por bloco, tratamento de `429` e limite seguro de paginação), conferindo operações opcionais via `search_datadog_sdk`.
2. Execute a coleta de todas as 10 categorias (`SEC`, `APM`, `INF`, `INT`, `MON`, `COR`, `SYN`, `RUM`, `USO`, `GOV`) cobrindo **BP-01 a BP-30**, inventário de hosts, spans/métricas APM, Watchdog 30 d, GitHub releases do Agent e Estimated Usage.
3. Registre toda verificação (`OK`, `Achado`, `NV`, `Erro`) e cada item não verificável.

### Passo 3 · Análise, Investigações, Severidade e Score de Maturidade

Siga as regras detalhadas em [references/coleta-e-bps.md](references/coleta-e-bps.md):

1. **Investigações (`INV-001…`):** dispare uma investigação por serviço e sintoma elegível (erro ≥ 5% ou ≥ 1% com > 100 erros, p95/p99 +50% ou p95 > 1 s HTTP, story Watchdog de erro/latência, ou achado derivado de hipótese), seguindo o procedimento de 6 passos sem IA e gerando o diagrama Mermaid do fluxo do trace para o chat.
2. **Consolidação sem duplicidade:** uma ficha `{CAT}-{NNN}` por problema, recursos padronizados em `{tipo, nome, detalhe}`, severidades WCAG AA com `justificativaSeveridade` em uma frase.
3. **Score de maturidade (BP-30):** calcule no gerador por serviço e para a conta (ponderado por hits 7 d + `mediaSimples` + alerta `concentracaoHits` > 70% + tabela `criterios` + simulação cumulativa `plano` + `exemplo` real da coleta + achado `Info` BP-30).

### Passo 4 · Geração do `data.js` e conformidade com o Template Canônico

Leia [references/page-spec.md](references/page-spec.md).

1. Grave o gerador em `{pageDir}/gerador/build-data.txt` (usando `{pageDir}/gerador/static.json` para categorias/severidades fixas) e execute passando o diretório da Page explicitamente:
   `cp {pageDir}/gerador/build-data.txt /tmp/b.js && PAGE_DIR={pageDir} node /tmp/b.js`
2. O script grava `{pageDir}/data.js` do zero como um único literal `window.REPORT = {...};` seguindo exatamente o contrato em `references/page-spec.md`.

### Passo 5 · Validação antes de entregar

Siga o contrato completo em [references/page-spec.md](references/page-spec.md):

1. **Validação automatizada:** execute `cp {pageDir}/gerador/validate.txt /tmp/v.js && PAGE_DIR={pageDir} node /tmp/v.js` (ou rode o mesmo checklist inline via Node/`grep` se `validate.txt` ainda não existir na Page): sintaxe JS, schema exato, integridade/não duplicidade, padrão de recursos, recálculo independente do score, ausência de histórico/vazamentos no código, mascaramento de PII e `diff` contra o template canônico.
2. **Validação visual:** capture screenshots com `pageId` (Hero/topo, `#mat-sec`, `#matriz-sec`, `#hosts-sec` se presente, `#bp-sec` recolhida/expandida, `#findings` + primeira ficha dinâmica via `findings[0].id`, `#card-INV-001` se houver INV, `#tab-verificacoes`, `#nv-sec`/`#guia-acc`/rodapé e Dark Mode se `#btn-theme` existir). Em caso de build antigo (`releaseId` antigo ou seletor válido retornando `'matched 0'`), chame `start_sandbox`, salve novamente um arquivo e recapture sem cliques; se persistir, informe o usuário e não publique.

### Passo 6 · Publicação e resposta no chat

- **Publicação:** publique **somente** quando o usuário pedir. Na primeira publicação, pergunte o público (pasta ou link não listado). Se já publicada, use `pages get` e `pages publish` com `pageId`, `releaseId` aceito e `expectedVersion`, preservando o público. Cada servidor tem seu próprio link.
- **Resposta no chat** (breve, em PT-BR, nesta ordem fixa):
  1. MCP Server (`{mcpName}`) e link da Page (publicada ou rascunho, e versão).
  2. Score da conta (ponderado por hits + nível, 4 pilares, média simples e alerta de concentração > 70% se aplicável) e a ação de maior ganho.
  3. Achados por severidade e os 3 mais urgentes.
  4. Investigações: serviço, Conclusiva/Inconclusiva, causa e diagrama Mermaid do fluxo do trace.
  5. Resumo dos 30 BPs em uma linha e, **somente no chat** (quando houver snapshot anterior), o que mudou desde a execução anterior.
  6. Itens não verificáveis relevantes e o próximo passo recomendado.
  7. Somente se o usuário tiver solicitado mudança de layout/regra nesta sessão: confirme que o template canônico e esta skill foram sincronizados.
