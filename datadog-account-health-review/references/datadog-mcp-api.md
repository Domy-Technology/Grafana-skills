# Datadog MCP · APIs, Ferramentas e Safeguards

Referência de execução para o **Passo 2 (Coleta de dados)** de `datadog-account-health-review`.

## 1. Uso preferencial do `execute_code` e safeguards obrigatórios

- **`execute_code` é a ferramenta preferida para coleta de configuração.** Um único script chama várias APIs do SDK `@datadog/datadog-api-client`, com `try/catch` por bloco, devolvendo apenas os campos necessários.
- **Verificação dinâmica de SDK:** use `search_datadog_sdk` para conferir operações novas ou opcionais no servidor escolhido. Nunca presuma que uma operação existe ou está indisponível sem conferir.
- **Somente leitura estrita:** nunca gere nem invoque métodos mutáveis (`create*`, `update*`, `delete*`, `mute*`, `unmute*`, `edit*`, `post*`, `put*`, `patch*`). Utilize exclusivamente operações `list*`, `get*`, `query*` e `aggregate*`.
- **Rate limit e paginação:** trate respostas HTTP `429 Too Many Requests` respeitando `X-RateLimit-Reset` (ou backoff curto com no máximo 3 tentativas) e defina um teto seguro de páginas por endpoint para evitar timeout em contas grandes; se atingir o teto, registre no resumo da verificação.

---

## 2. Chamadas do SDK `@datadog/datadog-api-client` que funcionam

- **Monitores (BP-01, 02, 03, 20, 21, 22):** `v1.MonitorsApi.listMonitors({pageSize:1000})` — traz `options.notifyNoData`, `options.noDataTimeframe`, `options.silenced`, `overallState` e `overallStateModified`. `search_datadog_monitors` **não** retorna esses campos; use-a apenas para busca por texto e tags (`include_tags:['*']`).
- **SLOs (BP-04):** `v1.ServiceLevelObjectivesApi.listSLOs({limit:1000})`.
- **Índices de logs (BP-11):** `v1.LogsIndexesApi.listLogIndexes()`.
- **Synthetics (BP-12):** `v1.SyntheticsApi.listTests()`.
- **RUM (BP-14):** `v2.RUMApi.getRUMApplications()`.
- **Usuários e roles (BP-13):** `v2.UsersApi.listUsers({pageSize:100, filter:'@'})` (`filter` é obrigatório); roles vêm em `included` (`type: 'roles'`), ligadas por `relationships.roles.data`; status em `attributes.status` e `attributes.disabled`.
- **Chaves API/App (BP-13), Downtimes (BP-20, `v2.DowntimesApi.listDowntimes`) e Dashboards (BP-28, `v1.DashboardsApi.listDashboards`):** confira disponibilidade via `search_datadog_sdk`; sem operação disponível no MCP, registre `NV`.
- **Hosts (BP-08):** `v1.HostsApi.listHosts` (`lastReportedTime`, `up`, `meta.agentVersion`, `tagsBySource`); alternativa: `get_datadog_metric` com `system.cpu.idle` agrupado por `host` (1 h).
- **Spans (APM):** `v2.SpansApi.aggregateSpans` e `listSpansGet` (cobrem apenas spans indexados; para taxa de erro use `trace.*.hits` e `trace.*.errors` via `v1.MetricsApi.queryMetrics`). Respeite o limite de 10.000 grupos usando `limit` baixo e no máximo 2 dimensões.
- **Logs:** `v2.LogsApi.aggregateLogs`.
- **Eventos e Watchdog:** `v2.EventsApi.listEvents`.
- **Software Catalog (BP-29):** `v2.SoftwareCatalogApi.listCatalogEntity`.

---

## 3. Particularidades das ferramentas MCP nativas

- **`aggregate_events`:** agrupe eventos de monitor por `@monitor.id` (`monitor_id`, `monitor` e `title` voltam vazios). Para listar fontes de eventos, agrupe `*` por `source`.
- **`aggregate_spans`:** atributos exigem prefixo `@`; valores contendo espaço, `:` ou `/` devem ficar entre aspas; não use regex nem colchetes em wildcard.
- **`get_datadog_metric`:** `datadog.estimated_usage.metrics.custom.by_metric` costuma voltar nulo; use o total `datadog.estimated_usage.metrics.custom` (máximo em 30 d): `< 1.000` séries = BP-10 `OK`; acima disso sem quebra por métrica, registre `NV` para a quebra.
- **`search_datadog_hosts` (SQL):** retorna `hostname`, `os`, `agent_version`, `tags->'env'` e `modification_detected_at` (atenção: `modification_detected_at` **não** é o último report do host).
- **`analyze_datadog_logs`:** `SELECT status, count(*) FROM logs GROUP BY status` com `from: now-7d`; resultado vazio significa 0 logs no período.

---

## 4. Restrições de IA e mascaramento de dados

- **Proibição de IA nativa da Datadog:** nunca chame ferramentas com `bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `root_cause`, `summary`, `insights` ou Watchdog RCA/Explains.
- **Mascaramento obrigatório em qualquer saída (`data.js`, CSVs, Page e chat):**
  - **BP-19:** nunca grave nem exiba o valor do token, senha, CPF, e-mail ou segredo encontrado em spans.
  - **BP-13:** nunca exiba valores de API Keys ou Application Keys.
  - **Pessoas:** e-mails de pessoas sempre truncados para a parte antes do `@`.
  - **IPs:** IP de cliente sempre com último octeto `.x` (ex.: `203.0.113.x`); IP dos próprios servidores apenas quando estritamente necessário.
  - **Dashboards:** nunca incluir URL pública de dashboard.
