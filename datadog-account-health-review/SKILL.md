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

Guia autocontido para auditar contas Datadog e publicar Grafana Page HTML individual por MCP Server. Placeholders usam `{nome}` (nunca colchetes angulares).

## Princípios fixos
1. **Só dados atuais (sem histórico na Page):** audite a conta inteira (BP-01 a BP-30, inventário, hosts, APM, investigações, consumo). A Page nunca cita `'execução anterior'`, `'recoleta'`, `'mudou desde'` nem datas antigas; achado não repetido não entra. Comparativo anterior vai só no chat.
2. **Coleta única:** todos os dados de `data.js` vêm da mesma coleta; ao refazer parte, recalcule textos, hipóteses e score dependentes.
3. **Um achado em UMA seção** (ver Não duplicidade).
4. **Score explicado:** maturidade traz critérios, fórmula, ponderação + média simples, exemplo real e plano cumulativo gravados prontos em `data.js`.
5. **Boas práticas compactas:** acordeão recolhido por padrão com contagem de achados por BP.
6. **Template fixo:** apenas `data.js` muda entre auditorias; template canônico mantém `index.html`, `styles.css`, `app.js`, `gerador/static.json` e `gerador/validate.txt`.
7. **Recursos em tabela:** somente em `'Recursos relacionados'` da ficha, nunca chips.
8. **Auditoria vs. Manutenção:** em auditorias normais esta skill e o template são **somente-leitura** (não altere layout/código nem chame `skills update`). Alterações de regra/layout só sob pedido explícito do usuário, sincronizando template e skill na mesma sessão.
9. **Zero dado de execução no código:** `index.html` e `app.js` não contêm números, IDs (`[A-Z]{3}-0[0-9][0-9]`), datas `aaaammdd`, versões de Agent ou nomes de hosts/serviços (validado via `grep`).

## Regras globais
- **Sem IA nativa da Datadog:** NUNCA chame ferramentas contendo `bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `root_cause`, `summary`, `insights` ou Watchdog RCA/Explains. Stories do Watchdog são só sinal de entrada; nunca adote causa sugerida.
- **Somente leitura** no Datadog e GitHub. PT-BR; datas no fuso do usuário (`dd/mm/aaaa HH:mm`); números pt-BR (`25.116`; `2,4%`).
- **Fontes:** `'Datadog MCP ({mcpName}) · {ferramenta}'`, `'GitHub · {repo}'` ou `'Cálculo'`.
- **Sem invenção/estimativa:** ausente = `'Não verificável via MCP: {item}: {motivo}'`. Pagine até o fim; contagens sempre calculadas com `jq`/Node. Coleta com falha = `Erro` e `NV` (nunca reuso antigo). Registre TODA verificação (`OK`, `Achado`, `NV`, `Erro`) em `verificacoes`, incluindo testes de hipótese. Não use checklist/tarefas.
- **Mascaramento obrigatório** (`data.js`, CSVs, Page, chat): BP-19 nunca grava valor sensível; nunca exibir chaves API/App; e-mails pessoais só antes do `@`; IP de cliente terminado em `.x`; IP de servidores só se necessário; nunca URL pública de dashboard.

---

## Passo 0 · Escolha do MCP Server (antes de qualquer coleta)
1. Liste servidores Datadog via `mcp search` (`'Datadog'`). Sem servidor: pare e informe.
2. **SEMPRE** pergunte qual MCP Server usar por **pergunta interativa estruturada** (seleção nativa do Grafana Assistant) com todos os servidores, mesmo se houver só 1 (reutilize se já respondido nesta conversa).
3. Não colete nada antes da resposta; use somente o servidor escolhido.
4. Guarde `{mcpName}` (exato) e `{mcpSlug}` (minúsculas, NFD sem acentos, espaços/símbolos→`-`; ex.: `'Datadog - Producao'`→`'datadog-producao'`).
5. Liste ferramentas do servidor; verificação sem ferramenta vira `NV` (`'não há ferramenta no MCP'`).

## Passo 1 · Page individual e snapshot anterior
Cada MCP Server tem Page própria (nunca misture servidores).
- **Metadados:** título `'Domy · Datadog Account Health Review · {mcpName}'`; descrição `'Revisão de saúde da conta Datadog ({mcpName}), com fichas detalhadas por achado, severidade, evidências e passos de correção.'`; diretório `{pageDir}` padrão `/workspace/pages/domy-dd-review-{mcpSlug}` (preserve diretório existente se já criado); `page.json` com `metadata.name`=título, `metadata.labels.mcpServer='{mcpName}'`, `runtime:'html'`.
- **Localização:** `pages list` (`search='{mcpName}'`, seguir `nextCursor`) conferindo sufixo `'· {mcpName}'`.
  - **Existente:** reutilize `pageId`, `{pageDir}` e publicação (`pages edit`; erro do `pnpm` `'No package.json'` em HTML Page é esperado). **Antes de sobrescrever `data.js`**, leia em memória um resumo do `{pageDir}/data.js` anterior (data, score/nível, totais por severidade, IDs/títulos de achados) **só para o comparativo no item 5 do chat** — nunca grave no novo `data.js`. Na 1ª execução, omita o delta.
  - **Nova:** `pages create --html` e localize o template canônico via `pages list`: 1º label `template: "true"` ou título terminando em `'· Template'`; fallback: qualquer Page com prefixo `'Domy · Datadog Account Health Review · '`. Copie via `pages add_reference` `index.html`, `styles.css`, `app.js` (e `gerador/static.json`, `gerador/validate.txt` se presentes) sem alterar código/layout; sem nenhuma Page prévia, crie conforme Passo 4.
- `{mcpName}` aparece em `#meta`, rodapé, fontes, CSVs e chat.

---

## Passo 2 · Coleta de dados

### 2.1 `execute_code`, safeguards e APIs MCP
- **Prefira `execute_code`** com `@datadog/datadog-api-client` (múltiplas chamadas com `try/catch` por bloco, retornando só campos necessários). Confira operações opcionais via `search_datadog_sdk` (nunca presuma disponibilidade).
- **Safeguards obrigatórios:** (a) **Somente leitura estrita** — proibido `create*`, `update*`, `delete*`, `mute*`, `unmute*`, `edit*`, `post*`, `put*`, `patch*`; só `list*`/`get*`/`query*`/`aggregate*`; (b) **Rate limit/paginação** — trate HTTP `429` (`X-RateLimit-Reset` ou backoff curto, máx. 3 tentativas) e defina teto seguro de páginas (se atingir, registre no resumo).
- **Mapa testado:**
  - Monitores (BP-01,02,03,20,21,22): `v1.MonitorsApi.listMonitors({pageSize:1000})` (traz `options.notifyNoData`, `noDataTimeframe`, `silenced`, `overallState`, `overallStateModified`; `search_datadog_monitors` NÃO traz — use-a só para texto/tags `include_tags:['*']`).
  - SLOs (BP-04): `v1.ServiceLevelObjectivesApi.listSLOs({limit:1000})`. Índices logs (BP-11): `v1.LogsIndexesApi.listLogIndexes()`. Synthetics (BP-12): `v1.SyntheticsApi.listTests()`. RUM (BP-14): `v2.RUMApi.getRUMApplications()`.
  - Usuários (BP-13): `v2.UsersApi.listUsers({pageSize:100, filter:'@'})` (`filter` obrigatório; roles em `included` type `roles` via `relationships.roles.data`; status em `attributes.status`/`disabled`).
  - Chaves API/App (BP-13), Downtimes (BP-20, `v2.DowntimesApi.listDowntimes`), Dashboards (BP-28, `v1.DashboardsApi.listDashboards`): validar via `search_datadog_sdk`; ausente = `NV`.
  - Hosts (BP-08): `v1.HostsApi.listHosts` (`lastReportedTime`, `up`, `meta.agentVersion`, `tagsBySource`); alternativa `get_datadog_metric` `system.cpu.idle` by `host` (1 h).
  - Spans: `v2.SpansApi.aggregateSpans`/`listSpansGet` (só indexados; taxa de erro via `v1.MetricsApi.queryMetrics` com `trace.*.hits`/`trace.*.errors`; máx. 10.000 grupos → `limit` baixo e ≤ 2 dimensões).
  - Logs: `v2.LogsApi.aggregateLogs`. Eventos/Watchdog: `v2.EventsApi.listEvents`. Catálogo: `v2.SoftwareCatalogApi.listCatalogEntity`.
  - `aggregate_events`: agrupar alertas por `@monitor.id` (`monitor_id`/`monitor`/`title` voltam vazios); fontes: `*` por `source`.
  - `aggregate_spans`: atributos `@`; valores com espaço/`:`/`/` entre aspas; sem regex nem colchetes em wildcard.
  - `get_datadog_metric`: `datadog.estimated_usage.metrics.custom.by_metric` costuma retornar nulo; fallback total `datadog.estimated_usage.metrics.custom` (máx. 30 d): `<1.000` = BP-10 OK, senão `NV` para quebra.
  - `search_datadog_hosts` (SQL): `hostname`, `os`, `agent_version`, `tags->'env'`, `modification_detected_at` (não é último report).
  - `analyze_datadog_logs`: `SELECT status, count(*) FROM logs GROUP BY status` (`from: now-7d`); vazio = 0 logs.

### 2.2 Tabela Mestra das 30 Boas Práticas (≥ 1 verificação cada)

| BP | Cat | Nome | Peso | Critérios de severidade e N/A |
|---|---|---|---|---|
| BP-01 | MON | No Data | 5* | Média: monitor prod com `notifyNoData` falso/ausente (*c/ BP-20) |
| BP-02 | MON | Monitores ruidosos/presos | — | Média: >20 transições 7 d ou Alert/Warn `overallStateModified` >7 d |
| BP-03 | MON | Higiene de monitores | — | Baixa: sem `service`/`team`/`env`, sem @-handle, sem runbook/dashboard ou sem variáveis |
| BP-04 | MON | SLOs | 5 | Alta: budget <0%; Média: prod sem SLO; Baixa: sem burn rate |
| BP-05 | APM | Unified tags | 5 | Média: grafias distintas `env`, hosts/containers APM sem `service`/`env`, `version` divergente APM×logs |
| BP-06 | APM | Cardinalidade recursos | 5 | Média: >500 `resource_name` ou rotas c/ IDs (rotas scanner vão em BP-26) |
| BP-07 | APM | Retenção de traces | — | Média: <0,1% c/ erro relevante, >50% ou sem retention filter de erros; sem dado=NV |
| BP-08 | INF | Hosts sem reportar | — | Alta: prod >1 h; Média: outros; Baixa: >30 d |
| BP-09 | INF | Kubernetes | — | Se K8s: Cluster Agent, kube-state-metrics, tags `kube_namespace`/`kube_deployment`, `datadog.orchestrator.*`; sem K8s=OK |
| BP-10 | USO | Custom metrics | — | Média: >1.000 séries ou alta cardinalidade (fallback total <1.000=OK; senão NV quebra) |
| BP-11 | USO | Higiene de logs | — | Média: debug/health >30% ou índice sem quota/exclusão |
| BP-12 | SYN | Synthetics | 5 | (Só público) Alta: público sem teste ativo; Média: pausado/falhando >24 h; Baixa: 1 location ou sem destinatário |
| BP-13 | SEC | Segurança da conta | — | Alta: inativo Admin; Média: chaves sem uso >90 d ou >1 ano, Admins >3 ou >10% ativos; Baixa: demais inativos; Info: sem SSO/2FA |
| BP-14 | RUM | RUM | 5 | (Só frontend) Média: sem spans correlacionadas ou Session Replay `allow`; Baixa: sem `version`/`env` |
| BP-15 | APM | Propagação contexto | 5 | Média: trace quebrado, >80% traces 1 serviço c/ chamadas a jusante, estilos diferentes |
| BP-16 | APM | Runtime metrics | 5 | Média: c/ latência ou INV; Baixa: demais sem runtime metrics |
| BP-17 | APM | Continuous Profiler | 5 | Média: c/ latência Inconclusiva; Baixa: demais sem profiler; sem atribuição=NV |
| BP-18 | APM | Erros HTTP | 5 | (Só HTTP) Média: 5xx `status:ok`, 4xx (exceto 429) error >1% ou >100 spans, erro sem `@error.type`/`@error.message` |
| BP-19 | APM | Dados sensíveis | 5 | Alta: credencial/dado pessoal em claro; Média: query strings não ofuscadas (scanner 404 não é achado) |
| BP-20 | MON | Downtimes e mutes | 5* | Alta: prod/amplo sem fim; Média: >30 d; Baixa: recorrente sem dono (*c/ BP-01) |
| BP-21 | MON | Destinatário único | 5 | Alta: crítico c/ pessoa >50% monitores ou todos destinatários desativados; Média: prod só 1 pessoa; Baixa: crítico sem on-call |
| BP-22 | MON | Forecast capacidade | — | Alta: disco >85% sem monitor; Média: prod sem monitor disco; Baixa: só limite fixo (sem `forecast(`) |
| BP-23 | MON | Deploys | 5 | Média: c/ hipótese deploy Inconclusiva; Baixa: sem versões/eventos deploy |
| BP-24 | INF | Checks do Agent | — | Alta: check crítico erro prod >1 h; Média: >5 falhas 7 d ou >3 reinícios; Baixa: integração sem métricas 24 h; sem dado=NV |
| BP-25 | INF | NTP / relógio | — | Alta: >60 s prod; Média: 1–60 s; Baixa: sem métrica; OK: <1 s |
| BP-26 | SEC | Scanners e bots | — | Alta: scanner acha 200/5xx, porta interna exposta ou distorce taxa erro; Média: público c/ scanner relevante sem AAP; Baixa: AAP sem bloqueio |
| BP-27 | INF | Tags de nuvem | — | Média: bancos/balanceadores prod sem `env`/`service`; Baixa: >20% sem `env`; sem nuvem=OK |
| BP-28 | GOV | Dashboards | — | Média: público c/ dados internos; Baixa: abandonados, duplicados, sem tags, autor inexistente, widgets sem dado (até 20), prod sem dashboard |
| BP-29 | GOV | Software Catalog | 5 | Média: prod sem entidade ou sem `tier`; Baixa: completude <60% |
| BP-30 | GOV | Maturidade | — | Info: resumo score da conta c/ link `#mat-sec` |

### 2.3 Roteiro de coleta por categoria
- **SEC:** hosts (`agent_version`, SO, instalação); GitHub `DataDog/datadog-agent` (`get_latest_release`, Security Notes entre instalada e última: CVE, release correção, componente, CVSS/`'—'`, aplicabilidade `Aplica`/`Condicional`/`Não aplica` + motivo; ler Upgrade Notes; sem ler intermediárias = NV e não Crítico; CVE aplicável corrigido = **Crítico**). **BP-13:** chaves >90 d/>1 ano, Admins, inativos×roles, SSO/2FA (nunca valores). **BP-26:** `aggregate_spans` 7 d top-level HTTP público por `service`, `@http.client_ip`/`@network.client.ip`, `@http.useragent`, `@http.status_code`, `@http.url_details.port`; IPs >100 404/403, UAs (`sqlmap`, `nikto`, `nuclei`, `zgrab`, `masscan`, `curl`, `python-requests`, `Go-http-client`, `wpscan`) ou falsos, rotas (`/.env`, `/wp-admin`, `/.git`, `/phpmyadmin`, `/actuator`, `/cgi-bin`), POST multipart raiz boundary fixo; AAP `@appsec.*`, `_dd.appsec.enabled`, `source:appsec`, `search_datadog_security_signals`; correção `DD_APPSEC_ENABLED=true`, WAF/firewall, fechar portas, rate limit, excluir IPs de monitores; tabela `Serviço | IP/User-agent | Requisições 7d | Status | Rotas`.
- **APM:** hits, erros, taxa erro 7 d, p50/p95/p99 top-level, `env`/`service`/`version` (sinalizar sem `version`, nome genérico, erro/latência). **BP-05:** tabela `Fonte | Valores de env | Sem tag`. **BP-06:** `CARDINALITY` `resource_name` por `service` 7 d. **BP-07:** `datadog.estimated_usage.apm.ingested_spans` e `indexed_spans` (`sum`, 7 d e mês). **BP-15:** `client`/`producer` `@peer.service`/`@out.host`, 3–5 traces; `DD_TRACE_PROPAGATION_STYLE=datadog,tracecontext`. **BP-16:** `runtime.*`, `jvm.*`, `runtime.{node,python,dotnet,go,ruby}.*` 24 h; `DD_RUNTIME_METRICS_ENABLED=true`. **BP-17:** `datadog.estimated_usage.profiling.{hosts,containers}`, `@_dd.profiling.enabled:1`; `DD_PROFILING_ENABLED=true`. **BP-18:** top-level HTTP `service`/`@http.status_code`/`status`; `DD_TRACE_HTTP_SERVER_ERROR_STATUSES=500-599`. **BP-19:** `@http.url` top 100 + buscas `*token=*`, `*password=*`, `*senha=*`, `*api_key=*`, `*apikey=*`, `*authorization*`, `*secret*`, e-mails, CPF em `@http.url`, `@http.url_details.queryString`, `@db.statement`, `@error.message`. **Watchdog 30 d:** `search_datadog_events` `source:watchdog` (paginar; contagens `aggregate_events`), deduplicar `story_key`, extrair `service`/`env`/`story_type`/`story_category`/`story_status`/`resource_name`/título/1º e último timestamp/eventos/link `/watchdog/story/{storyKey}`; 1 achado/serviço (campo `watchdog`); Alta: ongoing `env:prod` ou ≥3 stories; Média: demais.
- **INF:** hosts sem `env`; `datadog.estimated_usage.hosts` (máx. mês) × inventário; `hosts[]` por host (`host`, `env`, `agent`, `checks` BP-24, `ntp` BP-25, `disco` + `discoPct` 0–100 máx. 7 d `system.disk.in_use`, `monDisco` BP-22 `'✓'`/`'✗ {id}'`); **BP-08**; **BP-09** (`kubernetes.*`, `kubernetes_state.*`, `kube_cluster_name`); **BP-24** (`datadog.agent.running`, `datadog.agent.check_status`/`checks.*` 24 h, eventos `source:datadog`/`agent` 7 d); **BP-25** (`ntp.offset` máx. abs. 24 h); **BP-27** (`aws.*`/`gcp.*`/`azure.*`/`cloud_provider`, `%` sem `env`/`team`/`service` 24 h).
- **INT:** coletores parados via No Data de monitores (CDN/WAF, Private Locations); ligar a BP-24.
- **MON:** `listMonitors` (todos); sinalizar Alert sem destinatário e monitores só para usuários desativados (cruzar `@`-handles×`listUsers`). **Cobertura por serviço:** query/tags/escopo citam serviço; Erro (`trace.*.errors`, razão `trace.*.hits`, APM error rate), Latência (`trace.*.duration`, p95/p99, APM latency); UM achado com tabela `Serviço | Erro | Latência | Monitores`; Alta: prod c/ tráfego sem erro; Média: só sem latência; Baixa: sem tráfego relevante (No Data, sem destinatário ou silenciados não contam). **BP-01,02** (`aggregate_events` `source:alert` 7 d por `@monitor.id`), **03,04,20** (`options.silenced`/downtimes/`source:downtime` 90 d), **21** (pessoa vs `@slack-*`/`@teams-*`/`@webhook-*`/grupo vs on-call `@pagerduty-*`/`@opsgenie-*`/`@oncall-*`/`@incident-*`), **22** (`forecast(`, `system.disk.*`, `system.mem.pct_usable`, `system.disk.in_use` máx. 7 d), **23** (versões 30 d + eventos `deployment`/`github`/`jenkins`/`gitlab`/`argocd`/`kubernetes`; `DD_VERSION`, `datadog-ci`).
- **COR:** **Trace↔Logs:** `analyze_datadog_logs` 7 d; 0 logs = UM achado `'APM sem logs no Datadog'` (Média); c/ logs = `%` `@dd.trace_id:*`/serviço. **Trace↔DBM:** SEMPRE `NV` (`'não há ferramenta de DBM no MCP'`) com tabela `Serviço | Banco | Host | Spans 7d` em `naoVerificavel`; recomendar `DD_DBM_PROPAGATION_MODE=full`; sem achado. **APM↔Código:** `@git.repository_url:*`/`@git.repository.id:*`/serviço; UM achado todos sem repo (Baixa; Média c/ erro alto); `DD_GIT_REPOSITORY_URL`, `DD_GIT_COMMIT_SHA`.
- **SYN (BP-12):** `listTests` (tipo, host, locations, status) × domínios públicos das spans.
- **RUM (BP-14):** aplicações, `datadog.estimated_usage.rum.sessions`, spans `@_dd.origin:rum`/serviço.
- **USO:** Estimated Usage (hosts máx. 30 d, inventário, custom metrics, spans ingeridos/indexados 7 d, logs 30 d, RUM, Synthetics); sem contrato = Info `'excedente não avaliado'`; **BP-10** (top 10 `metric_name` ou fallback); **BP-11** (COUNT `status`/`service`, health checks, índices).
- **GOV:** **BP-28** (dashboards); **BP-29** (`owner`/`team`, `tier`, `lifecycle`, `languages`, `links`, `contacts`, `integrations`, `dependsOn`, `%`, `entity.datadog.yaml` v3); **BP-30**.

---

## Passo 3 · Análise, Investigações, Severidade e Maturidade

### 3.1 INV · Investigação de aplicação (obrigatória)
- **Gatilho:** 1 INV por serviço+sintoma se: taxa erro ≥5% (ou ≥1% c/ >100 erros), p95/p99 +50% vs semana anterior ou p95 >1 s HTTP, story Watchdog erro/latência, ou hipótese revelando novo problema. Sem duplicar serviço+causa; numerar `INV-001` por severidade; nunca carregar antigas.
- **Ferramentas (sem IA):** `aggregate_spans`, `search_datadog_spans`, `get_datadog_trace`, `get_datadog_metric`, `search_datadog_events`, `search_datadog_monitors`, `search_datadog_hosts`, métricas host, logs, `search_datadog_entities`, GitHub; cruzar BP-16,23,24,25.
- **6 passos:** (1) sintoma + timeline (`aggregate_spans` `interval`); (2) recorte (`resource_name`, `@http.status_code`, `@error.type`, `@error.message`, `env`, `host`, `version`, `@http.url_details.{path,port}`, `@http.client_ip`, `@http.useragent`, `@appsec.*`); (3) 3–5 traces (root, caminho crítico, erro, maior duração, chamadas a jusante); (4) 3–6 hipóteses (pergunta, teste, evidência desta coleta, **Confirmada/Descartada/Inconclusiva**); (5) código via GitHub MCP no commit de `git.repository_url`/`id` (sem acesso = `NV` + motivo); (6) `status`: **Conclusiva** (1 confirmada c/ evidência direta e concorrentes descartadas) ou **Inconclusiva**, confiança, causa, falta, próximas ações. No chat: diagrama Mermaid do fluxo do trace.

### 3.2 Não duplicidade e `recursos`
- **Não duplicidade:** 1 ficha `{CAT}-{NNN}` por problema na categoria da causa (scanner=`SEC`, monitor=`MON`, logs=`COR`); 1 BP gera ≤1 achado/problema (múltiplos serviços = linhas de `recursos`). INVs só em `'Investigações'`; ficha de origem referencia `investigacao: 'INV-NNN'`; INV cita achado se causa já tiver ficha. Resumo/matriz/hosts/maturidade/BPs usam `✓`/`✗` e links `#{id}`.
- **`recursos`:** array de `{tipo, nome, detalhe}` (nunca strings). `tipo`: `Serviço` · `Host` · `Monitor` · `Teste Synthetics` · `Dashboard` · `Aplicação RUM` · `IP / endpoint` · `Rota` · `Componente` · `Conta`. `nome` completo sem ID entre parênteses (IP cliente `.x`). `detalhe`: ID público/env/porta/versão/estado ou `'—'`. Tabela `.recs-blk`/`.recs-t` (`# | Tipo | Nome | Detalhe`, `word-break:break-word`, `overflow-x:auto`); índice exibe `'N recurso(s)'`; CSV `'Tipo: Nome (detalhe); ...'`; `app.js` mantém `REC(r)` por compatibilidade.

### 3.3 Severidade (WCAG AA)

| Sev. | Acento | Light (bg / txt) | Dark (bg / txt) | Uso principal | Prazo |
|---|---|---|---|---|---|
| Crítico | `#DC2626` | `#FEF2F2` / `#991B1B` | `#450A0A` / `#FCA5A5` | Segurança explorável, Agent c/ CVE aplicável corrigido, perda visibilidade prod | Imediato (≤7 d) |
| Alta | `#EA580C` | `#FFF7ED` / `#9A3412` | `#431407` / `#FDBA74` | Disponibilidade, alertas sem entrega, erro alto prod, prod sem monitor erro, Watchdog ongoing prod, host prod parado, SLO <0%, público sem Synthetics, credencial/PII em claro, inativo Admin, mute sem fim, SPOF, disco >85% sem monitor, check crítico erro, NTP >60 s, scanner rota sensível/porta interna | ≤30 d |
| Média | `#D97706` | `#FFFBEB` / `#92400E` | `#451A03` / `#FCD34D` | Reduz análise/gera ruído ou custo, correlação ausente, trace quebrado, HTTP mal classificado, mute antigo, alerta 1 pessoa, sem monitor disco, checks intermitentes, NTP 1–60 s, scanner sem AAP, nuvem sem tags, dashboard público, fora catálogo, chaves >90 d/>1 ano, Admins excesso | ≤90 d |
| Baixa | `#2563EB` | `#EFF6FF` / `#1E40AF` | `#172554` / `#93C5FD` | Higiene, instrumentação complementar, deploys sem evento, disco sem forecast, integração sem métricas, NTP off, AAP sem bloqueio, dashboards abandonados, catálogo <60%, Synthetics 1 location, inativos comuns | Próximo ciclo |
| Info | `#64748B` | `#F1F5F9` / `#334155` | `#1E293B` / `#CBD5E1` | Contexto (score, excedente sem contrato, sem SSO) | — |

Obrigatório: `justificativaSeveridade` em 1 frase por achado.

### 3.4 Score de maturidade (BP-30)
- **Fórmula:** `0–100` por serviço APM c/ tráfego: `Math.round(100 × soma pesos ✓ ÷ soma pesos aplicáveis)` (`NV`/`'—'` fora do denominador).
- **18 critérios (`CRIT`, 100 pts):** **Sinais (35):** Unified tags 5 (BP-05), Logs↔Trace 10 (COR), Runtime 5 (BP-16), Profiler 5 (BP-17), Propagação 5 (BP-15), RUM↔APM 5 (BP-14, só frontend). **Alertas (35):** Monitor erro 10 + latência 5 (MON), SLO 5 (BP-04), On-call/equipe 5 (BP-21), No Data/mutes 5 (BP-01+20), Synthetics 5 (BP-12, só público). **Qualidade (15):** Erros HTTP 5 (BP-18, só HTTP), Cardinalidade 5 (BP-06), Sem dados sensíveis 5 (BP-19). **Governança (15):** Catálogo 5 (BP-29), Repositório 5 (COR), Deploys 5 (BP-23).
- **Casos de borda:** 0 monitores = `✗` em No Data/mutes; serviço não-HTTP = `'—'` (N/A) em Erros HTTP; 0 logs no Datadog = `✗` em Logs↔Trace.
- **Conta:** `conta` = média ponderada pelos hits 7 d (oficial); `mediaSimples` = média aritmética dos serviços; `concentracaoHits`: `{servico, pct, alerta}` (`alerta: true` se 1 serviço >70% dos hits).
- **Níveis (badges WCAG AA):** `0–39` Inicial (`#DC2626`) · `40–59` Básico (`#EA580C`) · `60–79` Intermediário (`#D97706`) · `80–100` Avançado (`#16A34A`).
- **Gerados em `data.js`:** `servicos[].acoes` (top 3 `✗` c/ ganho e achado), `criterios` (`[{pilar, nome, origem, peso, regraNA}]`), `plano` (simulação cumulativa ponderada `[{passo, acao, achado, scoreConta, nivel}]`), `exemplo` (serviço real da coleta, ex.: `'checkout-api: 15 de 90 pontos aplicáveis = 17 (Inicial)'`).
- **Achado Info em GOV:** `'Maturidade de observabilidade: {score}/100 ({nivel})'`, `bp:'BP-30'`, `ferramenta:'Cálculo'`, link `#mat-sec`.

---

## Passo 4 · `data.js` e Template Canônico da Grafana Page

### 4.1 Geração e contrato `window.REPORT`
- Script único em `{pageDir}/gerador/build-data.txt` grava `{pageDir}/data.js` do zero como UM literal `window.REPORT = {...};` (nunca IIFE, `data2.js` ou `sed`). Rodar com diretório explícito: `cp {pageDir}/gerador/build-data.txt /tmp/b.js && PAGE_DIR={pageDir} node /tmp/b.js`. Textos fixos em `{pageDir}/gerador/static.json` (`{categorias, severidades}`); não usar pastas `.ponto/`.
- **Chaves exatas de `window.REPORT`:**
  - `conta`, `mcp` (`{mcpName}`), `dataColeta` (`dd/mm/aaaa HH:mm BRT`), `inicioMes`, `categorias` `[{id, nome, desc}]`, `severidades` `[{id, cor, quando, prazo}]`, `apm` `[{servico, hits, erros}]`.
  - `usage`: `[{p, v, cat, pct, detalhe}]` (`cat`, `pct` 0–100 para barra APM, `detalhe` opcionais e retrocompatíveis).
  - `matriz`: `[{s, score, erro, lat, slo, syn, wd, inv, logs, dbm, repo, prop, rt, prof, dep, aap, cat, dash}]` (`ok`, `-`, `nv`, `x:{id}`, `inv:{id}`).
  - `hosts`: `[{host, env, agent, checks, ntp, disco, discoPct, monDisco}]` (`discoPct` 0–100 opcional c/ fallback; `monDisco` `'✓'`/`'✗ {id}'`).
  - `findings`: obrigatórios `id` (`{CAT}-{NNN}`), `categoria`, `severidade`, `bp` (opc.), `titulo`, `recursos` (≥1), `oQueE`, `porQueImporta`, `oQueEncontramos`, `evidencias` (`[{rotulo, valor, fonte}]`, ≥1), `impacto`, `justificativaSeveridade`, `comoCorrigir` (comandos em `code`), `comoValidar`, `referencias` (`[{titulo, url}]`, `docs.datadoghq.com` ou GitHub `DataDog/datadog-agent`); opcionais `grafico:'apm'`, `cves`, `watchdog`, `cobertura`, `investigacao`.
  - `naoVerificavel`: strings ou `{texto, tabela:{cab, linhas}}`.
  - `investigacoes`: `[{id, servico, titulo, origem, status, confianca, sintoma, causa, falta, acoes, fluxo:{titulo, url, nos:[{n, d, t, root}]}, hipoteses:[{id, titulo, resultado, pergunta, teste, evidencia, fonte}]}]` (`t`: `'entrada'|'erro'|'lento'|'ok'|'fim'`, `root:true` no root span, último nó = desfecho).
  - `verificacoes`: `[{id, categoria, bp, verificacao, ferramenta, parametros, resultado, resumo, achados}]` (`VER-001…`).
  - `boasPraticas`: 30 itens `[{id, nome, cat, resultado, achados, verificacoes, qtdAchados}]`.
  - `maturidade`: `{conta, nivel, mediaSimples, concentracaoHits:{servico, pct, alerta}, pilares, criterios, plano, servicos:[{servico, score, nivel, hits, pilares, acoes}], exemplo}`.
  - `exec`: 4–6 strings HTML (`'Tema: fato com números ({id})'`, todo ID existente).

### 4.2 Design System, Layout e Regras Técnicas
- **Tema e Paleta (CSS custom properties):** padrão **Light consultivo moderno** + toggle **Light/Dark** (`#btn-theme`, `data-theme='light|dark'` no `html`, Light forçado no `@media print`). Destaque Datadog `--brand: #632CA6` (Light) / `#A78BFA` (Dark), `--brand-soft: #F3E8FF` / `#2E1065`. Light: `--bg:#F8FAFC`, `--surface:#FFFFFF`, `--surface-alt:#F1F5F9`, `--border:#E2E8F0`, `--text:#0F172A`, `--muted:#475569`. Dark: `--bg:#0F172A`, `--surface:#1E293B`, `--surface-alt:#0B1220`, `--border:#334155`, `--text:#F8FAFC`, `--muted:#94A3B8`. Badges WCAG AA da tabela 3.3.
- **Cabeçalho e Navegação:** logo `'domy'`, selo `'Parceiro Datadog'`, título `'Datadog Account Health Review · {mcpName}'`, `#meta`, `#btn-theme`, atalho `'Guia de leitura'`→`#guia-acc`. Abas `role='tab'`: `#tab-relatorio` / `#tab-verificacoes` (`#tab=relatorio|verificacoes`; link `#{id}` abre Relatório e expande ficha). **Barra sticky `#sec-nav`** na Aba 1 (âncoras rápidas + destaque ativo via `IntersectionObserver`) + botão `'Voltar ao topo'` (`#btn-top`).
- **Aba 1 (`#painel-relatorio`) — ordem e IDs fixos:**
  1. **Hero Executivo (`#hero-sec`):** 1ª dobra sem texto burocrático; KPIs clicáveis (`#kpis`: Score+nível+`mediaSimples`, total, por severidade filtrando `#findings`, INVs) + `#exec` (`'Foram identificados N achados em N categorias. Os principais riscos:'` + lista `ul`/`li` de `R.exec`).
  2. **Gráficos (`#charts-sec`):** grid lado a lado donut `#donut` + barras empilhadas `#stacked`.
  3. **Maturidade (`#mat-sec`, `#mat`):** topo 2 colunas (Gauge SVG + `mediaSimples` + banner se `concentracaoHits.alerta` | barras 4 pilares); gráfico SVG cumulativo do `'Plano para o próximo nível'` acima da tabela `maturidade.plano`; bloco compacto `'Como calculamos'` (fórmula, tabela `maturidade.criterios`, níveis, NV/N/A, ponderação, `'Exemplo: {maturidade.exemplo}.'`); tabela por serviço (menor→maior) + `#matCsv`.
  4. **Matriz de cobertura (`#matriz-sec`, `#matriz`):** toggle `'Só falhas (✗)'` + filtro pilar (`Todos|Alertas|Sinais & Correlação|Qualidade & Gov.`); `overflow-x:auto` com `Serviço` e `Score` sticky à esquerda, cabeçalho 2 níveis agrupado por pilar, células heatmap c/ tooltip motivo/ID.
  5. **Saúde dos hosts (`#hosts-sec`, `#hosts`):** resumo `'N hosts · X com alerta'` + toggle `'Só hosts com alerta'`; tabela com barra de progresso de disco (`<70%` verde, `70–85%` âmbar, `>85%` vermelho via `discoPct`/fallback) e badges de status (Agent, Checks, NTP, Monitor disco).
  6. **Boas práticas (`#bp-sec`):** acordeão `#bp-acc` recolhido (`aria-expanded='false'`), `#bp-sum`, tabela `.bpl` em `#bps`.
  7. **Investigações (`#inv-sec`, `#invs`):** `#card-INV-NNN`; ao expandir, SVG fluxo c/ **legenda de cores** + **grid compacto de cards de hipóteses** (badge colorido + resumo visível; clique exibe pergunta/query completa/fonte).
  8. **Achados (`#findings-sec`, `#findings`):** **pills clicáveis de severidade** sincronizadas ao Hero, busca `#q` (inclui recursos), `#fCat`, `#fBp`, `#expAll`, `#colAll`, `#csv`, `#btn-print`. Ficha com **borda lateral colorida** por severidade. Ordem interna aberta: Recursos `.recs-t` → **callout 2 colunas** (`O que encontramos` + `Impacto`) → **caixa destacada** `Como corrigir` com **botão `'Copiar'`** nos blocos `code` (`'Copiado!'`) → Evidências → O que é → Por que importa → Severidade/Prazo → Como validar → Referências.
  9. **Consumo (`#usage-sec`, `#usage`):** grid de cards c/ categoria (`cat`), `v`, `detalhe` e **barra visual de retenção APM** (`pct`), mais nota Estimated Usage (10–20%).
  10. **Não verificável (`#nv-sec`, `#nv`):** itens + tabela DBM.
  11. **Sobre e como ler (`#guia-sec`, `#guia-acc`):** acordeão recolhido por padrão com `#intro`, `#sevTable`, `#catLegend` e legenda de maturidade.
- **Aba 2 (`#painel-verificacoes`):** `#vkpis`, `#vq`, `#vCat`, `#vBp`, `#vRes`, `#vcsv`, `#vlist`.
- **Rodapé:** `'Relatório elaborado pela Domy · suporte.datadog@domy.tec.br · Gerado por Grafana Assistant · Fontes: Datadog MCP ({mcpName}) / GitHub DataDog/datadog-agent · Sem uso de Bits AI'`.
- **CSVs:** `grafana.downloadCsv` usando `FN(prefixo)` = `'{prefixo}-{mcpSlug}-{aaaammdd}.csv'` (`achados`, `verificacoes`, `maturidade`).
- **Técnico:** `app.js` em único IIFE (`$`, `FN`, `esc`, `REC`); sem inline handlers (CSP `script-src-attr`, delegação via `addEventListener`); SVGs largura fixa `px` + `max-width:100%` (nunca `width='100%'`); **`@media print` (`#btn-print` único):** força Light, oculta controles (`#sec-nav`, `#btn-top`, `#btn-theme`, filtros, pills, botões Copiar), expande 2 abas e acordeões (`#bp-acc`, `#guia-acc`, fichas, INVs), `break-inside: avoid` em cards/gráficos/tabelas.
- **Pendências do template canônico:** implementar na próxima sessão de manutenção tema Light/Dark Datadog+Slate e badges WCAG AA, Hero 1ª dobra + `#guia-acc`, `#sec-nav` + `#btn-top`, Maturidade 2 colunas + gráfico cumulativo + `criterios`/`mediaSimples`/`concentracaoHits`, Matriz sticky/agrupada/heatmap/filtros, `#hosts-sec`, Investigações legenda+grid hipóteses, Achados pills/borda/callout/Copiar, Consumo barra APM e `@media print` refinado (`data.js` já grava os campos).

---

## Passo 5 · Validação antes de entregar

### 5.1 Validação automatizada (`gerador/validate.txt` + fallback inline)
Rode `cp {pageDir}/gerador/validate.txt /tmp/v.js && PAGE_DIR={pageDir} node /tmp/v.js` (ou execute os mesmos checks inline via Node/`grep` se ausente):
1. `node --check {pageDir}/data.js {pageDir}/app.js`.
2. Schema exato de `window.REPORT` (`exec`, `hosts`, `maturidade.{criterios,plano,mediaSimples,concentracaoHits}`).
3. Integridade/não duplicidade: IDs únicos em `findings`; sem `INV-*` em `findings`; sem duplicação `bp`+`recursos` nem INV `servico`+causa; totais=KPIs=fichas; todo achado/INV em `verificacoes`; 30 BPs com verificação; `qtdAchados` exato; cada `x:{id}`/`inv:{id}` e ID em `exec` existe; cada `NV` em `naoVerificavel`; Watchdog = `story_key` distintos.
4. `recursos` no padrão `{tipo, nome, detalhe}` sem ID entre parênteses em `nome`.
5. Recálculo independente do score confirmando igualdade entre `maturidade.conta`, achado BP-30, `exemplo`, `plano` e CSV.
6. Zero histórico (`'execução anterior'`, `'recoleta'`, `'mudou desde'`, datas antigas) e `grep` do Princípio 9 em `index.html`/`app.js`.
7. `grep` PII/segredos (tokens, senhas, CPFs, e-mails completos, IPs completos de clientes, URLs públicas de dashboard).
8. `diff` de `index.html`/`styles.css`/`app.js` contra o template canônico (vazio em auditorias normais).

### 5.2 Validação visual (screenshots com `pageId`)
Capturar e revisar (sem corte, sobreposição, erro de contraste ou data errada):
- Topo/Hero (data atual, `{mcpName}`, KPIs, `#exec`, `#sec-nav` se implementado); `#mat-sec`, `#matriz-sec`, `#hosts-sec` (se renderizado).
- `#bp-sec` recolhida e `clicks: ['#bp-acc .acc-h']` expandida.
- `#findings` e primeira ficha dinâmica (`clicks: ["[id='{findings[0].id}'] .acc-h"]` — nunca ID fixo).
- Se `investigacoes.length > 0`: `clicks: ['#card-INV-001 .acc-h']` + `scrollTo: '#inv-sec'`.
- `clicks: ['#tab-verificacoes']`; `#nv-sec`, `#guia-acc` e rodapé; 1 tela Dark Mode se `#btn-theme` existir.
- **Build antigo:** `releaseId` antigo ou seletor existente dando `'matched 0'` → `start_sandbox`, salve um arquivo e recapture sem cliques; persistindo, informe o usuário e não publique.

---

## Passo 6 · Publicação e resposta no chat
- **Publicação:** somente sob pedido. 1ª vez: perguntar público (pasta ou link não listado). Já publicada: `pages get` + `pages publish` (`pageId`, `releaseId` aceito, `expectedVersion`), mantendo o público.
- **Chat (breve, PT-BR, ordem fixa):** (1) `{mcpName}` + link/versão da Page; (2) Score oficial + nível, 4 pilares, média simples, alerta de concentração >70% se aplicável e ação de maior ganho; (3) Achados por severidade + top 3 urgentes; (4) Investigações (serviço, status, causa + diagrama Mermaid do trace); (5) Resumo 30 BPs em 1 linha + delta desde a execução anterior **só no chat** (se houver snapshot); (6) NVs relevantes + próximo passo; (7) Confirmação de sincronização template+skill só se houve pedido de mudança nesta sessão.
