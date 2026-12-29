---
name: datadog-account-health-review
description: Domy Datadog Account Health Review. Revisão de saúde e boas práticas de contas Datadog via Datadog MCP e GitHub MCP (sem Bits AI e sem recursos de IA nativos da Datadog), com investigação de problemas de aplicação (taxa de erro, latência) por hipóteses e score de maturidade de observabilidade por serviço, entregue como uma Grafana Page (HTML) INDIVIDUAL por MCP Server escolhido, com 2 abas (Relatório e Verificações) e achados compactos expansíveis. Use para auditoria, health check, unified tags, hosts sem env, Agents desatualizados e CVEs, checks do Agent com falha, NTP/relógio, scanners e bots sem App and API Protection, tags nas integrações de nuvem, consumo, cardinalidade, retenção de traces e logs, monitores (cobertura, No Data, ruído, tags, runbooks, downtimes e mutes esquecidos, destinatário único, forecast de capacidade), SLOs, Synthetics, RUM, Kubernetes, Watchdog, rastreio de deploys, propagação de contexto, runtime metrics, Continuous Profiler, mapeamento de erros HTTP, dados sensíveis em spans, investigação de erros/latência, correlação trace/log/DBM/código, integrações paradas, segurança da conta, higiene de dashboards, completude do Software Catalog e maturidade de observabilidade.
---

# Domy · Datadog Account Health Review

Guia completo para auditar contas Datadog e gerar uma Grafana Page HTML individual por MCP Server: coleta, análise, investigações, score de maturidade, geração de `data.js`, validação e publicação. Placeholders nesta skill usam chaves simples (`{nome}`) para evitar remoção por sanitizadores de Markdown/HTML.

---

## Princípios fixos (valem para TODA execução)

1. **Saneamento completo e só dados atuais.** Cada execução revisa a conta inteira (todas as categorias, BP-01 a BP-30, inventário, hosts, APM, investigações e consumo) e monta a Page apenas com dados desta coleta. A Page NÃO guarda histórico: nada de `'execução anterior'`, `'recoleta'`, `'mudou desde'` ou datas de coletas antigas. Um achado que não se repete nesta coleta não aparece. O comparativo com a execução anterior vai apenas no chat.
2. **Uma só coleta por Page.** Todos os dados de `data.js` (fichas, hipóteses, score, hosts, uso e resumo executivo) vêm da MESMA coleta. Se parte da coleta for refeita, refaça os textos, hipóteses e score dependentes. Nunca misture números de dias diferentes.
3. **Um achado aparece em UMA seção** (ver seção *Regra de não duplicidade*).
4. **Score explicado.** A seção de maturidade exibe critérios, fórmula, ponderação (com média simples complementar), exemplo real da coleta e plano simulado para o próximo nível — todos calculados no gerador e gravados em `data.js`.
5. **Boas práticas compactas.** A lista de BPs inicia recolhida em acordeão e mostra a quantidade de achados de cada BP.
6. **Padrão de Page fixo.** A Page segue o template canônico (`index.html`, `styles.css`, `app.js` + `gerador/static.json` e `gerador/validate.txt`). Em auditorias rotineiras, apenas `data.js` muda entre execuções.
7. **Recursos em tabela.** Os recursos de cada achado aparecem somente no bloco `'Recursos relacionados'` da ficha, em tabela, nunca como chips.
8. **Separação de modos (Auditoria vs. Manutenção).** Em execuções normais de auditoria, esta skill e o template canônico são **somente-leitura**: não altere layout/código da Page nem execute `skills update`. Alterações de regra, schema ou layout ocorrem somente quando o usuário pedir explicitamente; nesses casos, aplique a mudança no template canônico e sincronize esta skill via `skills update` na mesma sessão para mantê-los idênticos.
9. **Nenhum texto de execução no código.** `index.html` e `app.js` não contêm números, IDs de achados, datas, nomes de hosts/serviços ou frases de uma coleta. Antes de entregar, valide via `grep` por IDs (`[A-Z]{3}-0[0-9][0-9]`), datas `aaaammdd` e versões do Agent em `app.js` e `index.html`; o resultado deve ser vazio.

---

## Regras globais obrigatórias

- **Sem IA nativa da Datadog:** NUNCA use Bits AI nem recursos de IA da Datadog (ferramentas contendo `bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `root_cause`, `summary`, `insights`, Watchdog RCA/Explains). Stories do Watchdog são apenas **sinal de entrada**; nunca adote a causa sugerida.
- **Somente leitura:** nenhuma operação de escrita, edição, exclusão ou silenciamento no Datadog ou no GitHub.
- **Idioma e formatação:** PT-BR; datas no fuso do usuário (`dd/mm/aaaa HH:mm`); números no formato brasileiro (`25.116`; `2,4%`).
- **Rastreabilidade de fonte:** todo dado cita a origem como `'Datadog MCP ({mcpName}) · {ferramenta}'`, `'GitHub · {repo}'` ou `'Cálculo'`.
- **Sem invenção nem estimativa:** faltou ferramenta ou dado, registre `'Não verificável via MCP: {item}: {motivo}'`. Pagine até o fim e extraia apenas os campos necessários. Contagens citadas em textos (monitores sem tags, sem No Data etc.) são sempre calculadas via `jq`/Node sobre a resposta da coleta, nunca estimadas.
- **Sem reuso de dados antigos:** se uma coleta falhar, registre `Erro` e `NV`; nunca copie números de execuções anteriores para a Page.
- **Cobertura de auditoria:** registre CADA verificação (`OK`, `Achado`, `NV`, `Erro`) em `verificacoes`, incluindo cada teste de hipótese. Não use sistema de tarefas/checklist.
- **Mascaramento obrigatório** (no `data.js`, CSVs e Page):
  - BP-19 nunca grava o valor sensível encontrado.
  - Nunca exiba valores de chaves API ou Application Keys.
  - E-mails de pessoas apenas pela parte antes do `@`.
  - IP de cliente sempre com o último octeto mascarado (`.x`); IP dos próprios servidores apenas quando necessário.
  - Nunca inclua URL pública de dashboard.

---

## Passo 0 · Escolha do MCP Server (obrigatório, antes de qualquer coleta)

1. Liste os MCP Servers da Datadog configurados (`mcp search` com intenção `'Datadog'`).
2. Se não houver nenhum servidor da Datadog configurado, pare e informe o usuário.
3. **SEMPRE** pergunte qual MCP Server usar por meio de uma **pergunta interativa estruturada** (componente de seleção/escolha nativo do Grafana Assistant) listando o nome de cada servidor encontrado, mesmo quando houver apenas um. Se o usuário já respondeu nesta conversa, reutilize a resposta.
4. Não colete nada antes da resposta. Use **somente** o servidor escolhido.
5. Guarde:
   - `{mcpName}`: nome exato do MCP Server escolhido.
   - `{mcpSlug}`: minúsculas, sem acentos (NFD), espaços e símbolos convertidos em `-` (ex.: `'Datadog - Producao'` → `'datadog-producao'`).
6. Liste as ferramentas disponíveis no servidor escolhido. Qualquer verificação cuja ferramenta não exista vira `NV` (`'não há ferramenta no MCP'`).

---

## Passo 1 · Page individual por MCP Server e snapshot anterior (obrigatório)

Cada MCP Server possui sua própria Page. Nunca misture dados de servidores diferentes.

- **Identidade da Page:**
  - Título: `'Domy · Datadog Account Health Review · {mcpName}'`
  - Descrição: `'Revisão de saúde da conta Datadog ({mcpName}), com fichas detalhadas por achado, severidade, evidências e passos de correção.'`
  - Diretório padrão: `/workspace/pages/domy-dd-review-{mcpSlug}` (chamado `{pageDir}`; se a Page existente já usar outro diretório, preserve o diretório existente).
  - `page.json`: `metadata.name` = título, `metadata.labels.mcpServer = '{mcpName}'` e `runtime: 'html'`.
- **Localização da Page:** procure com `pages list` (`search = '{mcpName}'`, seguindo `nextCursor`) e verifique se o título termina exatamente em `'· {mcpName}'`.
  - **Se existir:** reutilize `pageId`, `{pageDir}` e configuração de publicação (`pages edit` com o `pageId` para preservar o link; o erro do `pnpm` `'No package.json'` em HTML Page é esperado e os arquivos permanecem no diretório).
  - **Snapshot em memória para o chat (antes de sobrescrever `data.js`):** leia um resumo leve do `{pageDir}/data.js` existente (data da coleta anterior, score/nível da conta, totais por severidade e lista de IDs/títulos de achados) exclusivamente em memória para montar o comparativo no item 5 da resposta no chat. Nunca copie dados desse snapshot para o novo `data.js`. Na 1ª execução, omita o delta no chat.
  - **Se não existir:** crie com `pages create --html` e localize o **template canônico** via `pages list`:
    1. Procure uma Page com label `template: "true"` ou título terminando em `'· Template'` (`'Domy · Datadog Account Health Review · Template'`).
    2. Fallback: caso não exista Page dedicada de template, use qualquer Page existente cujo título comece com `'Domy · Datadog Account Health Review · '`.
    3. Use `pages add_reference` com o `pageId` encontrado e copie `index.html`, `styles.css`, `app.js` (além de `gerador/static.json` e `gerador/validate.txt`, quando presentes) sem alterar layout, IDs, classes, cores, textos fixos ou ordem. Se nenhuma Page existir ainda, monte os arquivos conforme a especificação do Passo 4.
- `{mcpName}` aparece no cabeçalho (`#meta`), no rodapé, nas fontes, nos nomes dos CSVs e no chat.

---

## Passo 2 · Coleta de dados

### 2.1 Ferramentas, `execute_code` e safeguards

- **`execute_code` é a ferramenta preferida para coleta de configuração.** Um único script chama várias APIs do SDK `@datadog/datadog-api-client`, com `try/catch` por bloco, devolvendo apenas os campos necessários. Sempre confira disponibilidade de operações novas ou opcionais com `search_datadog_sdk` no servidor escolhido (nunca presuma que uma API existe ou não existe sem testar).
- **Safeguards obrigatórios no `execute_code`:**
  - **Somente leitura estrita:** nunca invoque métodos mutáveis (`create*`, `update*`, `delete*`, `mute*`, `unmute*`, `edit*`, `post*`, `put*`, `patch*`). Use exclusivamente operações `list*` / `get*` / `query*` / `aggregate*`.
  - **Rate limit e paginação:** trate respostas `429 Too Many Requests` (respeitando `X-RateLimit-Reset` ou backoff curto com no máximo 3 tentativas) e defina limite seguro de páginas por endpoint para evitar timeout em contas grandes; se atingir o teto, registre no resumo da verificação.
- **Referência de chamadas e comportamentos conhecidos:**
  - Monitores (BP-01, 02, 03, 20, 21, 22): `v1.MonitorsApi.listMonitors({pageSize:1000})` (traz `options.notifyNoData`, `options.noDataTimeframe`, `options.silenced`, `overallState`, `overallStateModified`). `search_datadog_monitors` NÃO traz esses campos; use-a só para busca por texto e tags (`include_tags:['*']`).
  - SLOs (BP-04): `v1.ServiceLevelObjectivesApi.listSLOs({limit:1000})`.
  - Índices de logs (BP-11): `v1.LogsIndexesApi.listLogIndexes()`.
  - Synthetics (BP-12): `v1.SyntheticsApi.listTests()`.
  - RUM (BP-14): `v2.RUMApi.getRUMApplications()`.
  - Usuários (BP-13): `v2.UsersApi.listUsers({pageSize:100, filter:'@'})` (`filter` é obrigatório); roles vêm em `included` (type `roles`), ligadas por `relationships.roles.data`; status em `attributes.status` e `attributes.disabled`.
  - Chaves de API/App (BP-13), Downtimes (BP-20, `v2.DowntimesApi.listDowntimes`) e Dashboards (BP-28, `v1.DashboardsApi.listDashboards`): confira no SDK via `search_datadog_sdk`; sem operação disponível, registre `NV`.
  - Hosts (BP-08): `v1.HostsApi.listHosts` (`lastReportedTime`, `up`, `meta.agentVersion`, `tagsBySource`); alternativa: `get_datadog_metric` `system.cpu.idle` by `host` (1 h).
  - Spans: `v2.SpansApi.aggregateSpans` e `listSpansGet` (apenas spans indexados; para taxa de erro use `trace.*.hits`/`trace.*.errors` via `v1.MetricsApi.queryMetrics`). Limite de 10.000 grupos: use `limit` baixo e no máximo 2 dimensões.
  - Logs: `v2.LogsApi.aggregateLogs`. Eventos/Watchdog: `v2.EventsApi.listEvents`. Catálogo: `v2.SoftwareCatalogApi.listCatalogEntity`.
  - `aggregate_events`: agrupe eventos de monitor por `@monitor.id` (`monitor_id`, `monitor` e `title` voltam vazios). Para fontes, agrupe `*` por `source`.
  - `aggregate_spans`: atributos usam `@`; valores com espaço, `:` ou `/` entre aspas; sem regex nem colchetes em wildcard.
  - `get_datadog_metric`: `datadog.estimated_usage.metrics.custom.by_metric` costuma voltar nulo; use o total `datadog.estimated_usage.metrics.custom` (máximo 30 d): `< 1.000` séries = BP-10 OK; senão, `NV` para a quebra por métrica.
  - `search_datadog_hosts` (SQL): `hostname`, `os`, `agent_version`, `tags->'env'`, `modification_detected_at` (não representa o último report).
  - `analyze_datadog_logs`: `SELECT status, count(*) FROM logs GROUP BY status` com `from: now-7d`; resultado vazio = 0 logs.

### 2.2 Tabela Mestra das 30 Boas Práticas

Cada BP abaixo gera ao menos uma verificação em `verificacoes`.

| BP | Cat. | Nome | Peso Score | Critérios de Severidade e N/A |
|---|---|---|---|---|
| BP-01 | MON | No Data | 5 (c/ BP-20) | Média: monitor de produção com `notifyNoData` falso/ausente |
| BP-02 | MON | Monitores ruidosos/presos | — | Média: > 20 transições em 7 d ou Alert/Warn com `overallStateModified` > 7 d |
| BP-03 | MON | Higiene dos monitores | — | Baixa: sem tags `service`/`team`/`env`, sem @-handle, sem link de runbook/dashboard ou sem variáveis |
| BP-04 | MON | SLOs | 5 | Alta: budget < 0%; Média: produção sem SLO; Baixa: sem burn rate |
| BP-05 | APM | Unified tags | 5 | Média: grafias diferentes de `env`, hosts/containers APM sem `service`/`env`, `version` diferente entre APM e logs |
| BP-06 | APM | Cardinalidade de recursos | 5 | Média: > 500 `resource_name` ou rotas com IDs (rotas de scanner são contexto de BP-26) |
| BP-07 | APM | Retenção de traces | — | Média: < 0,1% com erro relevante, > 50% ou sem retention filter para erros; sem dado = NV |
| BP-08 | INF | Hosts sem reportar | — | Alta: produção > 1 h; Média: demais ambientes; Baixa: > 30 dias |
| BP-09 | INF | Kubernetes | — | Avaliar Cluster Agent, kube-state-metrics, tags e `datadog.orchestrator.*`; sem Kubernetes = OK |
| BP-10 | USO | Custom metrics | — | Média: > 1.000 séries ou tags de alta cardinalidade (fallback total < 1.000 = OK; senão NV para quebra) |
| BP-11 | USO | Higiene de logs | — | Média: debug/health > 30% ou índice sem quota/exclusão |
| BP-12 | SYN | Synthetics | 5 (só público) | Alta: serviço público sem teste ativo; Média: pausado ou falhando > 24 h; Baixa: 1 só location ou sem destinatário |
| BP-13 | SEC | Segurança da conta | — | Alta: usuário inativo com role Admin; Média: chaves sem uso > 90 d ou criadas há > 1 ano, Admins > 3 ou > 10% dos ativos; Baixa: demais usuários inativos; Info: sem SSO/SAML ou 2FA |
| BP-14 | RUM | RUM | 5 (só frontend) | Média: RUM sem spans correlacionadas ou Session Replay `allow`; Baixa: sem `version`/`env` |
| BP-15 | APM | Propagação de contexto | 5 | Média: trace quebrado, > 80% de traces com 1 serviço apesar de chamadas a jusante, estilos diferentes |
| BP-16 | APM | Runtime metrics | 5 | Média: serviço com latência ou em investigação; Baixa: demais serviços sem runtime metrics |
| BP-17 | APM | Continuous Profiler | 5 | Média: serviço com latência Inconclusiva; Baixa: demais sem profiler; sem atribuição = NV |
| BP-18 | APM | Erros HTTP | 5 (só HTTP) | Média: 5xx com `status:ok`, 4xx (exceto 429) como error > 1% ou > 100 spans, erro sem `@error.type`/`@error.message` |
| BP-19 | APM | Dados sensíveis | 5 | Alta: credencial ou dado pessoal em claro; Média: query strings não ofuscadas (rotas de scanner com 404 não são achado) |
| BP-20 | MON | Downtimes e mutes | 5 (c/ BP-01) | Alta: produção/escopo amplo sem fim; Média: > 30 dias; Baixa: recorrente sem dono |
| BP-21 | MON | Destinatário único | 5 | Alta: serviço crítico com pessoa recebendo > 50% dos monitores ou destinatários todos desativados; Média: produção só para uma pessoa; Baixa: crítico sem on-call |
| BP-22 | MON | Forecast de capacidade | — | Alta: disco > 85% sem monitor; Média: produção sem monitor de disco; Baixa: só limite fixo (sem `forecast(`) |
| BP-23 | MON | Deploys | 5 | Média: com hipótese de deploy Inconclusiva; Baixa: sem rastreio de versões/eventos |
| BP-24 | INF | Checks do Agent | — | Alta: check crítico em erro em produção > 1 h; Média: > 5 falhas em 7 d ou > 3 reinícios; Baixa: integração sem métricas em 24 h; sem dado = NV |
| BP-25 | INF | NTP / relógio | — | Alta: > 60 s em produção; Média: 1–60 s; Baixa: sem métrica; OK: < 1 s |
| BP-26 | SEC | Scanners e bots | — | Alta: scanner acha rota com 200/5xx, entra por porta interna exposta ou distorce taxa de erro; Média: serviço público com scanner relevante sem AAP; Baixa: AAP ativo sem bloqueio |
| BP-27 | INF | Tags de nuvem | — | Média: bancos/balanceadores de produção sem `env`/`service`; Baixa: > 20% sem `env`; sem nuvem = OK |
| BP-28 | GOV | Dashboards | — | Média: público com dados internos; Baixa: abandonados, duplicados, sem tags, autor inexistente, widgets sem dado (até 20), serviço de produção sem dashboard |
| BP-29 | GOV | Software Catalog | 5 | Média: produção sem entidade ou sem `tier`; Baixa: completude < 60% |
| BP-30 | GOV | Maturidade | — | Info: resumo do score da conta com link `#mat-sec` |

### 2.3 Roteiro de coleta por categoria

1. **SEC · Segurança e Agents**
   - Hosts: `agent_version`, SO e método de instalação.
   - GitHub `DataDog/datadog-agent`: `get_latest_release` e release notes entre a versão instalada e a mais recente. Para cada CVE das `'Security Notes'`: release que corrige, componente, CVSS (ou `'—'`) e aplicabilidade (`Aplica` / `Condicional` / `Não aplica`, com motivo). Leia os `'Upgrade Notes'`. Se as releases intermediárias não puderem ser lidas, registre `NV` e não classifique como Crítico. Agent com CVE aplicável corrigido em release posterior = **Crítico**.
   - **BP-13:** chaves sem uso > 90 d ou criadas há > 1 ano, contagem de Admins, usuários inativos (cruzando com roles Admin), SSO/SAML e 2FA. Nunca exiba valores de chaves.
   - **BP-26:** `aggregate_spans` (7 d, top-level HTTP público) COUNT por `service`, `@http.client_ip`/`@network.client.ip`, `@http.useragent`, `@http.status_code`, `@http.url_details.port`. Varredura: IPs com > 100 respostas 404/403, user-agents de scanner (`sqlmap`, `nikto`, `nuclei`, `zgrab`, `masscan`, `curl`, `python-requests`, `Go-http-client`, `wpscan`) ou falsos, rotas típicas (`/.env`, `/wp-admin`, `/.git`, `/phpmyadmin`, `/actuator`, `/cgi-bin`) e POST multipart na raiz com boundary fixo. AAP/ASM: `@appsec.*`, `_dd.appsec.enabled`, `source:appsec`, `search_datadog_security_signals`. Correção: `DD_APPSEC_ENABLED=true`, bloqueio no AAP/WAF/firewall, fechar portas internas, rate limit, excluir os IPs dos monitores. Tabela na evidência: `Serviço | IP/User-agent | Requisições 7d | Status | Rotas`.

2. **APM · Aplicações e APM**
   - Serviços (`apm`): hits, erros, taxa de erro (7 d), p50/p95/p99 das spans top-level, tags `env`/`service`/`version`. Sinalize serviços sem `version`, nome genérico, erro relevante ou latência elevada.
   - **BP-05:** `env` em spans, hosts, containers, logs e Synthetics. Tabela: `Fonte | Valores de env | Sem tag`.
   - **BP-06:** `CARDINALITY` de `resource_name` por `service` (7 d).
   - **BP-07:** `datadog.estimated_usage.apm.ingested_spans` e `indexed_spans` (`sum`, 7 d e mês).
   - **BP-15:** spans `client`/`producer` com `@peer.service`/`@out.host`; inspecione 3 a 5 traces. Correção: `DD_TRACE_PROPAGATION_STYLE=datadog,tracecontext`.
   - **BP-16:** `runtime.*`, `jvm.*`, `runtime.node.*`, `runtime.python.*`, `runtime.dotnet.*`, `runtime.go.*`, `runtime.ruby.*` por `service` (24 h). Correção: `DD_RUNTIME_METRICS_ENABLED=true`.
   - **BP-17:** `datadog.estimated_usage.profiling.hosts`/`.containers` e spans `@_dd.profiling.enabled:1` por `service`. Correção: `DD_PROFILING_ENABLED=true`.
   - **BP-18:** top-level HTTP por `service`, `@http.status_code`, `status`. Correção: `DD_TRACE_HTTP_SERVER_ERROR_STATUSES=500-599`.
   - **BP-19:** `@http.url` (top 100) e buscas por `*token=*`, `*password=*`, `*senha=*`, `*api_key=*`, `*apikey=*`, `*authorization*`, `*secret*`, e-mails e CPF em `@http.url`, `@http.url_details.queryString`, `@db.statement`, `@error.message`. NUNCA grave nem exiba o valor.
   - **Watchdog (30 d):** `search_datadog_events` `source:watchdog` (pagine; contagens via `aggregate_events`). Deduplique por `story_key`. Extraia `service`, `env`, `story_type`, `story_category`, `story_status`, `resource_name`, título, primeiro e último timestamp, eventos e link `/watchdog/story/{storyKey}`. Um achado por serviço; as stories vão no campo `watchdog` da ficha. **Alta:** ongoing em `env:prod` ou ≥ 3 stories; **Média:** demais.

3. **INF · Infraestrutura e Tags**
   - Hosts sem `env`; `datadog.estimated_usage.hosts` (máximo no mês) × inventário.
   - **Saúde dos hosts (`hosts`):** um item por host do inventário com `host`, `env`, versão do Agent (`agent`), checks com erro (`checks`, BP-24), offset NTP (`ntp`, BP-25), disco máximo de todos os volumes em 7 d (`disco` formatado e `discoPct` numérico `0–100`, `system.disk.in_use`) e monitor de disco (`monDisco`, BP-22: `'✓'` ou `'✗ {id}'`).
   - **BP-08:** hosts sem reportar (`lastReportedTime`/`up`).
   - **BP-09:** `kubernetes.*`, `kubernetes_state.*`, `kube_cluster_name`. Se existir: Cluster Agent, kube-state-metrics, tags `kube_namespace`/`kube_deployment`, `datadog.orchestrator.*`.
   - **BP-24:** `datadog.agent.running`, `datadog.agent.check_status`/`datadog.agent.checks.*` por `host` e `check_name` (24 h), eventos `source:datadog`/`source:agent` (7 d).
   - **BP-25:** `ntp.offset` por `host` (máximo absoluto em 24 h).
   - **BP-27:** `aws.*`, `gcp.*`, `azure.*` e `cloud_provider`; `%` sem `env`, `team`, `service` (24 h).

4. **INT · Integrações**
   - Coletores parados identificados pelo estado `No Data` dos monitores (CDN/WAF, Private Locations etc.); correlacione com BP-24.

5. **MON · Monitores e Alertas**
   - `MonitorsApi.listMonitors` (todos). Sinalize monitores em Alert sem destinatário e monitores que notificam somente usuários desativados (cruze os `@`-handles com `listUsers`).
   - **Cobertura por serviço:** um monitor cobre o serviço quando a query, tags ou escopo o citam. Erro: `trace.*.errors`, razão com `trace.*.hits` ou APM error rate. Latência: `trace.*.duration`, p95/p99 ou APM latency. Gere **UM** achado com tabela `Serviço | Erro | Latência | Monitores`. **Alta:** produção com tráfego sem monitor de erro; **Média:** só sem latência; **Baixa:** sem tráfego relevante. Monitores em No Data, sem destinatário ou silenciados não contam como cobertura.
   - **BP-01, BP-02** (`aggregate_events` `source:alert` 7 d por `@monitor.id`), **BP-03, BP-04**.
   - **BP-20:** `options.silenced`, downtimes ou eventos `source:downtime` (90 d).
   - **BP-21:** diferencie pessoa, canal de equipe (`@slack-*`, `@teams-*`, `@webhook-*`, e-mail de grupo) e on-call (`@pagerduty-*`, `@opsgenie-*`, `@oncall-*`, `@incident-*`).
   - **BP-22:** monitores com `forecast(` ou sobre `system.disk.*`, `system.mem.pct_usable`; `system.disk.in_use` máximo (7 d).
   - **BP-23:** versões por `service` (30 d) e eventos `source:deployment`/`github`/`jenkins`/`gitlab`/`argocd`/`kubernetes`. Correção: `DD_VERSION` e `datadog-ci`.

6. **COR · Correlação**
   - **Trace ↔ Logs:** `analyze_datadog_logs` (7 d). Zero logs: UM achado `'APM sem logs no Datadog'` (**Média**). Com logs: `%` com `@dd.trace_id:*` por serviço.
   - **Trace ↔ DBM:** SEMPRE `NV` (`'não há ferramenta de DBM no MCP'`) com tabela `Serviço | Banco | Host | Spans 7d` em `naoVerificavel`; recomende `DD_DBM_PROPAGATION_MODE=full`. Não gera achado.
   - **APM ↔ Código:** `@git.repository_url:*` e `@git.repository.id:*` por `service`. UM achado reunindo todos os serviços sem repositório (**Baixa**; **Média** com erro alto). Correção: `DD_GIT_REPOSITORY_URL`, `DD_GIT_COMMIT_SHA`.

7. **SYN · BP-12 Synthetics:** `SyntheticsApi.listTests` (tipo, host, locations, status); cruze com domínios públicos das spans.

8. **RUM · BP-14:** aplicações e `datadog.estimated_usage.rum.sessions`; spans `@_dd.origin:rum` por `service`.

9. **USO · Consumo (`usage`):** Estimated Usage por produto (hosts máx. 30 d, hosts no inventário, custom metrics, spans ingeridos e indexados 7 d, logs 30 d, sessões RUM, Synthetics). Sem contrato: Info `'excedente não avaliado'`. Colete **BP-10** (top 10 por `metric_name` ou fallback do total) e **BP-11** (COUNT por `status`/`service`, health checks e índices).

10. **GOV · Governança:** **BP-28** (dashboards: abandonados, duplicados, sem tags, autor inexistente, widgets sem dado até 20, públicos); **BP-29** (`owner`/`team`, `tier`, `lifecycle`, `languages`, `links`, `contacts`, `integrations`, `dependsOn`, `%` de completude, correção `entity.datadog.yaml` v3); **BP-30** (Score de maturidade).

---

## Passo 3 · Análise, Investigações, Severidade e Score de Maturidade

### 3.1 INV · Investigação de problemas de aplicação (obrigatória)

- **Gatilho:** UMA investigação por serviço e sintoma quando houver: taxa de erro ≥ 5% (ou ≥ 1% com > 100 erros), p95/p99 +50% frente à semana anterior ou p95 > 1 s em endpoint HTTP, story de Watchdog de latência/erro, ou hipótese de outra investigação que revele um problema novo.
- **Sem duplicar:** mesmo serviço e mesma causa provável = UMA investigação. Numere a partir de `INV-001` em ordem de severidade. Nunca carregue INVs antigas.
- **Ferramentas (sem IA):** `aggregate_spans`, `search_datadog_spans`, `get_datadog_trace`, `get_datadog_metric`, `search_datadog_events`, `search_datadog_monitors`, `search_datadog_hosts`, métricas de host, logs, `search_datadog_entities` e GitHub; cruzar com BP-16, 23, 24 e 25.
- **Procedimento:**
  1. Quantifique o sintoma e a linha do tempo (`aggregate_spans` com `interval`).
  2. Recorte por `resource_name`, `@http.status_code`, `@error.type`, `@error.message`, `env`, `host`, `version`, `@http.url_details.path`, `@http.url_details.port`, `@http.client_ip`, `@http.useragent`, `@appsec.*`.
  3. Amostre 3 a 5 traces: root span, caminho crítico, spans com erro, maior duração e chamadas a jusante.
  4. Teste 3 a 6 hipóteses: pergunta, teste (ferramenta + query + período), evidência (números DESTA coleta), resultado (**Confirmada** / **Descartada** / **Inconclusiva**).
  5. Código: se houver `git.repository_url`/`git.repository.id` nas spans, tente ler o repositório via GitHub MCP no commit das spans. Sem acesso: `NV` com motivo.
  6. Conclusão (`status`): **Conclusiva** (uma hipótese confirmada com evidência direta e as concorrentes descartadas) ou **Inconclusiva**; informe confiança, causa, o que falta e próximas ações.
- No chat, inclua o diagrama do fluxo do trace em Mermaid (root span, caminho crítico, erro, maior latência, chamadas repetidas agrupadas e desfecho).

### 3.2 Regra de não duplicidade e padrão de recursos relacionados

- **Não duplicidade:**
  - Cada problema tem UMA ficha, com UM ID (`{CAT}-{NNN}`), em UMA categoria escolhida pela causa (scanner = `SEC`; falta de monitor = `MON`; falta de logs = `COR`).
  - Uma BP gera no máximo UM achado por problema; múltiplos serviços/recursos afetados entram como linhas da tabela `'Recursos relacionados'` da mesma ficha.
  - Investigações aparecem somente em `'Investigações'`. A ficha que originou a INV referencia o ID no campo `investigacao` (`'Ver investigação INV-NNN'`).
  - Duas INVs não podem ter o mesmo serviço e a mesma causa. Se a causa de uma INV já for um achado, a INV cita o ID do achado.
  - Resumo executivo, matriz, saúde dos hosts, maturidade e boas práticas não criam fichas próprias: exibem `✓`/`✗`/números e links `#{id}`.
- **Padrão de `recursos`:**
  - Sempre array de objetos `{tipo, nome, detalhe}` (nunca strings soltas).
  - `tipo` permitido: `Serviço` · `Host` · `Monitor` · `Teste Synthetics` · `Dashboard` · `Aplicação RUM` · `IP / endpoint` · `Rota` · `Componente` · `Conta`.
  - `nome`: completo, sem cortar (IP de cliente termina em `.x`); nunca coloque ID entre parênteses dentro de `nome`.
  - `detalhe`: ID público, `env`, porta, versão ou estado (`cy8-ra6-e2s`, `env:prod`, `Monitor #123 · Alert`); `'—'` quando não houver.
  - Renderização: bloco `.recs-blk` com tabela `.recs-t` (`# | Tipo | Nome | Detalhe`, `word-break:break-word`, `overflow-x:auto`), sem chips. O índice exibe apenas `'N recurso(s)'`. O CSV exporta a coluna `Recursos` como `'Tipo: Nome (detalhe); Tipo: Nome'`. `app.js` mantém `REC(r)` apenas para compatibilidade legada.

### 3.3 Classificação de severidade

| Severidade | Acento | Badge Light (fundo / texto) | Badge Dark (fundo / texto) | Quando usar | Prazo |
|---|---|---|---|---|---|
| Crítico | `#DC2626` | `#FEF2F2` / `#991B1B` | `#450A0A` / `#FCA5A5` | Risco de segurança explorável, Agent com CVE aplicável corrigido em release posterior ou perda de visibilidade em produção | Imediato (até 7 dias) |
| Alta | `#EA580C` | `#FFF7ED` / `#9A3412` | `#431407` / `#FDBA74` | Impacto em disponibilidade, alertas sem entrega, erro alto em produção, produção sem monitor de erro, Watchdog ongoing em produção, host de produção sem reportar, SLO esgotado, site público sem Synthetics, credencial/dado pessoal em claro, usuário inativo Admin, monitor silenciado sem fim, ponto único de falha na notificação, disco > 85% sem monitor, check crítico em erro, relógio > 60 s, scanner que acha rota sensível ou porta interna | Até 30 dias |
| Média | `#D97706` | `#FFFBEB` / `#92400E` | `#451A03` / `#FCD34D` | Reduz análise ou gera ruído/custo, correlação ausente, traces quebrados, erros HTTP mal classificados, mutes antigos, alerta para uma só pessoa, sem monitor de disco, checks intermitentes, NTP 1–60 s, scanners sem AAP, nuvem sem tags, dashboard público, fora do catálogo, chaves antigas/sem uso ou Admins em excesso | Até 90 dias |
| Baixa | `#2563EB` | `#EFF6FF` / `#1E40AF` | `#172554` / `#93C5FD` | Higiene, instrumentação complementar ausente, deploys sem evento, disco sem forecast, integração sem métricas, NTP desligado, AAP sem bloqueio, dashboards abandonados, catálogo < 60%, Synthetics em 1 location, usuários inativos comuns | Próximo ciclo |
| Info | `#64748B` | `#F1F5F9` / `#334155` | `#1E293B` / `#CBD5E1` | Contexto sem ação obrigatória (score, excedente sem contrato, ausência de SSO) | — |

Cada achado traz obrigatoriamente `justificativaSeveridade` em uma frase. Os pares de badge atendem contraste WCAG AA (evitando texto amarelo puro sobre fundo branco).

### 3.4 Score de maturidade (BP-30)

- **Escopo:** score de `0` a `100` por serviço APM com tráfego. Critério `✓` soma o peso; `NV` ou `'—'` sai do denominador: `score = Math.round(100 × soma dos pesos ✓ ÷ soma dos pesos aplicáveis)`.
- **Critérios (100 pontos totais — constante `CRIT` no gerador; cada item vem de uma verificação desta execução):**
  - **Sinais (35):** Unified tags `5` (BP-05) · Logs↔Trace `10` (COR) · Runtime metrics `5` (BP-16) · Profiler `5` (BP-17) · Propagação `5` (BP-15) · RUM↔APM `5` (BP-14, só com frontend).
  - **Alertas (35):** Monitor de erro `10` e Monitor de latência `5` (MON) · SLO `5` (BP-04) · On-call/equipe `5` (BP-21) · No Data e mutes `5` (BP-01 e BP-20) · Synthetics `5` (BP-12, só serviço público).
  - **Qualidade (15):** Erros HTTP `5` (BP-18, só serviços com spans HTTP) · Cardinalidade `5` (BP-06) · Sem dados sensíveis `5` (BP-19).
  - **Governança (15):** Catálogo `5` (BP-29) · Repositório `5` (COR) · Deploys `5` (BP-23).
- **Regras obrigatórias de casos de borda:**
  - Serviço com **0 monitores**: `No Data e mutes (5)` é marcado como `✗` (0 pontos — nunca `✓` por vacuidade).
  - Serviço **não-HTTP** (workers, filas, gRPC, batch): `Erros HTTP (5)` é marcado como `'—'` (N/A, fora do denominador).
  - Conta com **0 logs no Datadog**: `Logs↔Trace (10)` é marcado como `✗` (avalia maturidade na Datadog).
- **Agregação da conta e transparência de volume:**
  - Score por pilar: mesma fórmula usando apenas os critérios do pilar.
  - **Score oficial da conta (`conta`):** média ponderada pelos hits de 7 d.
  - **Média simples (`mediaSimples`):** média aritmética simples dos scores dos serviços (arredondada), exibida junto ao score oficial.
  - **Alerta de concentração (`concentracaoHits`):** quando um único serviço concentra `> 70%` dos hits totais de 7 d, grave `{servico, pct, alerta: true}` e sinalize visualmente (na Page e no chat) que o score ponderado reflete majoritariamente esse serviço; caso contrário, `alerta: false`.
- **Níveis:** `0–39` **Inicial** (`#DC2626`) · `40–59` **Básico** (`#EA580C`) · `60–79` **Intermediário** (`#D97706`) · `80–100` **Avançado** (`#16A34A`) — usando badges suaves de alto contraste (mesmo padrão WCAG AA da tabela de severidades).
- **Ações, critérios e plano (calculados no gerador e gravados em `data.js`):**
  - `servicos[].acoes`: top 3 critérios `✗` de maior peso com ganho (`Math.round(100 × peso ÷ soma dos pesos aplicáveis)`) e ID da ficha.
  - `criterios`: array completo de `CRIT` (`[{pilar, nome, origem, peso, regraNA}]`) para renderização direta em `'Como calculamos'`.
  - `plano`: simulação cumulativa do score da conta aplicando as ações de `servicos[].acoes` em ordem de maior impacto ponderado (`[{passo, acao, achado, scoreConta, nivel}]`).
  - `exemplo`: frase calculada no gerador usando um serviço real desta coleta (ex.: `'checkout-api: 15 de 90 pontos aplicáveis = 17 (Inicial)'`).
- **Achado de resumo:** gere UM achado `Info` em `GOV` com título `'Maturidade de observabilidade: {score}/100 ({nivel})'`, `bp: 'BP-30'` e verificação `ferramenta: 'Cálculo'`; resume e linka `#mat-sec`.

---

## Passo 4 · Modelo de dados (`data.js`) e Template Canônico da Grafana Page

### 4.1 Geração do `data.js`

- Escrito do zero por um único script Node que grava `{pageDir}/data.js` como **UM** literal `window.REPORT = {...};`. Nunca use IIFE que sobrescreve dados, nunca crie `data2.js`, nunca use `sed` para alterar valores.
- Salve o gerador em `{pageDir}/gerador/build-data.txt` e execute passando o diretório da Page explicitamente (nunca fixe o caminho de outra conta no código):
  `cp {pageDir}/gerador/build-data.txt /tmp/b.js && PAGE_DIR={pageDir} node /tmp/b.js`
- Textos fixos de categorias e severidades ficam em `{pageDir}/gerador/static.json` (`{categorias, severidades}`). Pastas iniciadas com ponto (`.build/`) não são persistidas quando o sandbox reinicia; `index.html` não carrega arquivos `.txt`.

### 4.2 Contrato de dados (`window.REPORT`)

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

### 4.3 Design System, Layout e Regras Técnicas do Template Canônico

#### Identidade visual, tema e tokens CSS
- **Tema padrão Light consultivo moderno + toggle Light/Dark (`#btn-theme`):** controlado por atributo `data-theme='light'` / `data-theme='dark'` no elemento raiz (`html`), com preferência opcional em `localStorage` e **tema Light sempre forçado no `@media print`**.
- **Paleta explícita Datadog + neutros Slate/Zinc (via CSS custom properties):**
  - Destaque primário (`--brand`): `#632CA6` (Light) / `#A78BFA` (Dark); destaque suave (`--brand-soft`): `#F3E8FF` (Light) / `#2E1065` (Dark).
  - Light: fundo `--bg: #F8FAFC`, superfície `--surface: #FFFFFF`, superfície secundária `--surface-alt: #F1F5F9`, borda `--border: #E2E8F0`, texto `--text: #0F172A`, secundário `--muted: #475569`.
  - Dark: fundo `--bg: #0F172A`, superfície `--surface: #1E293B`, superfície secundária `--surface-alt: #0B1220`, borda `--border: #334155`, texto `--text: #F8FAFC`, secundário `--muted: #94A3B8`.
  - Severidades e níveis de maturidade usam sempre os pares de badge suave de alto contraste definidos em 3.3 e 3.4 (nunca texto amarelo puro sobre branco).

#### Cabeçalho e navegação
- **Cabeçalho:** logo `'domy'`, selo `'Parceiro Datadog'`, título `'Datadog Account Health Review · {mcpName}'`, metadados em `#meta` (conta, MCP Server, data da coleta, `'Elaborado pela Domy'`), botão de alternância Light/Dark (`#btn-theme`) e atalho `'Guia de leitura'` (link para abrir `#guia-acc`).
- **Abas (`role='tab'`, `aria-selected`):** `#tab-relatorio` e `#tab-verificacoes`; estado em `#tab=relatorio|verificacoes`; qualquer link `#{id}` ativa o Relatório e expande a ficha correspondente.
- **Barra sticky horizontal de âncoras (`#sec-nav`):** visível na Aba 1, fixa no topo ao rolar, com links rápidos (`Resumo`, `Gráficos`, `Maturidade`, `Cobertura`, `Hosts`, `Boas Práticas`, `Investigações`, `Achados`, `Consumo`, `NV`, `Guia`), destaque automático da seção ativa (via `IntersectionObserver`) e botão `'Voltar ao topo'` (`#btn-top`).

#### Aba 1 · Relatório (`#painel-relatorio`) — ordem e IDs fixos
1. **Hero Executivo (`#hero-sec` — 1ª dobra):** abre imediatamente com o resumo executivo sem texto burocrático acima:
   - KPIs clicáveis (`#kpis`): Score de Maturidade com nível e `mediaSimples`, total de achados, contagem por severidade (clicar em uma severidade rola suavemente até `#findings` e aplica o filtro automaticamente) e INVs Conclusivas/Inconclusivas.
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

#### Aba 2, Rodapé, CSVs e Regras Técnicas
- **Aba 2 · Verificações realizadas (`#painel-verificacoes`):** KPIs por resultado (`#vkpis`), busca `#vq`, filtros `#vCat`, `#vBp`, `#vRes`, botão `#vcsv` e tabela `#vlist` (`ID | Categoria | BP | Verificação | Ferramenta | Resultado | Achados`, expandindo parâmetros e resumo).
- **Rodapé:** `'Relatório elaborado pela Domy · suporte.datadog@domy.tec.br · Gerado por Grafana Assistant · Fontes: Datadog MCP ({mcpName}) / GitHub DataDog/datadog-agent · Sem uso de Bits AI'`.
- **CSVs (`grafana.downloadCsv({filename, headers, rows})`):** nome gerado por `FN(prefixo)` = `'{prefixo}-{mcpSlug}-{aaaammdd}.csv'` (`FN('achados')`, `FN('verificacoes')`, `FN('maturidade')`). Nunca fixe nome ou data no código.
- **Regras técnicas do `app.js` / `styles.css`:**
  - `app.js` lê apenas `window.REPORT`, em único IIFE, com auxiliares (`$`, `FN`, `esc`, `REC`) no mesmo escopo.
  - Sem handlers inline (CSP `script-src-attr`); use `addEventListener` com delegação (incluindo toggle de tema, pills de filtro, botão `'Copiar'` e filtros da matriz/hosts).
  - SVGs com largura fixa em `px` e `style='max-width:100%'`; nunca `width='100%'`; diagramas largos em `overflow-x:auto`.
  - **Impressão/PDF (`@media print` — botão único `#btn-print`):** força tema Light, oculta controles interativos (`#sec-nav`, `#btn-top`, `#btn-theme`, barras de busca/filtro, pills interativas e botões `'Copiar'`), exibe as 2 abas e expande todos os acordeões (`#bp-acc`, `#guia-acc`, fichas, investigações e tabelas de recursos), aplicando `break-inside: avoid` em cards, gráficos e tabelas para evitar cortes entre páginas.
- **Pendências conhecidas do template canônico:** o template publicado ainda precisa ser atualizado (em sessão de manutenção) para implementar o pacote visual/estrutural especificado acima: tema Light/Dark com paleta Datadog + Slate e badges WCAG AA, Hero Executivo na 1ª dobra + `#guia-acc` recolhido, barra sticky `#sec-nav` + `#btn-top`, Maturidade 2 colunas + gráfico cumulativo do `plano` + `criterios`/`mediaSimples`/`concentracaoHits`, Matriz com colunas sticky/cabeçalho agrupado/heatmap/filtros, `#hosts-sec` com barra de disco e badges, Investigações com legenda SVG e grid de cards de hipóteses, Achados com pills/borda lateral/callout 2 colunas/botão Copiar, Consumo com categoria/barra APM e `@media print` refinado. O gerador já grava os campos de dados em `data.js`. Ao implementar no template canônico, remova os itens concluídos desta lista.

---

## Passo 5 · Validação antes de entregar

### 5.1 Validação automatizada (`gerador/validate.txt` + fallback inline)

Se `{pageDir}/gerador/validate.txt` existir, rode:
`cp {pageDir}/gerador/validate.txt /tmp/v.js && PAGE_DIR={pageDir} node /tmp/v.js`
Caso o template ainda não possua `gerador/validate.txt`, execute os mesmos checks via comando Node/`grep` inline.

**Contrato obrigatório de validação (todos devem passar):**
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

### 5.2 Validação visual (screenshots com `pageId`)

Capture e inspecione (procurando texto cortado, contraste, sobreposição ou data incorreta):
- Topo / Hero Executivo (confirmar data da coleta atual, `{mcpName}`, KPIs, `#exec` e barra sticky `#sec-nav` quando implementada).
- `scrollTo: '#mat-sec'` (2 colunas + gráfico cumulativo do plano), `scrollTo: '#matriz-sec'` (colunas sticky e heatmap) e `scrollTo: '#hosts-sec'` (barra de disco e badges, quando renderizado no template).
- `scrollTo: '#bp-sec'` recolhida e `clicks: ['#bp-acc .acc-h']` expandida.
- `#findings` (pills de severidade e borda lateral) e primeira ficha expandida dinamicamente usando `findings[0].id` (ex.: `clicks: ["[id='{primeiroAchadoId}'] .acc-h"]` — nunca fixe IDs como `SYN-001`), verificando callout em 2 colunas e botão `'Copiar'`.
- Somente quando `investigacoes.length > 0`: `clicks: ['#card-INV-001 .acc-h']` com `scrollTo: '#inv-sec'`.
- `clicks: ['#tab-verificacoes']`.
- `scrollTo: '#nv-sec'`, `#guia-acc` recolhido e rodapé; quando `#btn-theme` estiver implementado, capture também uma tela em Dark Mode para checar contraste.
- **Build antigo:** se a captura mostrar um `releaseId` antigo ou um seletor comprovadamente existente no DOM retornar `'matched 0'`, chame `start_sandbox`, salve novamente um arquivo e capture sem cliques. Se persistir, informe o usuário e não publique.

---

## Passo 6 · Publicação e resposta no chat

### Publicação
- Publique **somente** quando o usuário pedir.
- **Primeira publicação:** pergunte o público desejado (pasta ou link não listado).
- **Já publicada:** use `pages get` e `pages publish` com `pageId`, `releaseId` aceito e `expectedVersion`, mantendo o público atual. Cada servidor tem seu próprio link.

### Resposta no chat
Breve, em PT-BR, seguindo esta ordem:
1. MCP Server (`{mcpName}`) e link da Page (publicada ou rascunho, com versão).
2. Score da conta (ponderado por hits + nível, 4 pilares, média simples e alerta de concentração > 70% se aplicável) e a ação de maior ganho.
3. Achados por severidade e os 3 mais urgentes.
4. Investigações: serviço, Conclusiva/Inconclusiva, causa e o diagrama Mermaid do fluxo do trace.
5. Resumo dos 30 BP em uma linha e, **somente no chat** (quando houver snapshot anterior), o que mudou desde a execução anterior.
6. Itens não verificáveis relevantes e o próximo passo recomendado.
7. Somente se o usuário tiver solicitado mudança de layout/regra nesta sessão: confirme que o template canônico e esta skill foram sincronizados.
