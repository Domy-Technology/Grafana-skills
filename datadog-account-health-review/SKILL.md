---
name: datadog-account-health-review
description: >-
  Revisão completa de saúde e boas práticas de contas Datadog pela Domy via
  Datadog MCP e GitHub MCP (sem Bits AI nem IA nativa da Datadog), com
  auditoria das 30 boas práticas (BP-01 a BP-30), investigação profunda de
  erros e latência por hipóteses com traces reais e score de maturidade por
  serviço, entregue em Grafana Page HTML individual por MCP Server (abas
  Relatório e Verificações) usando o template canônico aprovado. Use para
  auditoria, health check, Agents/CVEs, unified tags, hosts, monitores, SLOs,
  Synthetics, RUM, Kubernetes, Watchdog, scanners/AAP, consumo, cardinalidade,
  retenção de traces e logs, correlação trace/log/DBM/código, segurança da
  conta, dashboards ou Software Catalog.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura), GitHub MCP
  Server (para CVEs do Agent e leitura de código), Grafana Pages (runtime HTML)
  e Node.js para geração e validação do data.js.
metadata:
  author: Domy
  version: "2.2"
  language: pt-BR
---

# Domy · Datadog Account Health Review

Esta skill é o guia COMPLETO de auditoria de contas Datadog e geração da Grafana Page (`index.html`, `styles.css`, `app.js` e `data.js`) com visual Light consultivo clássico padronizado (embutido no Passo 4.3). Placeholders usam chaves simples (`{nome}`), exceto a tag nativa `<assistant_question type='single'>` no Passo 0.

---

## Modo Execução Completa em 1 Passada (OBRIGATÓRIO — ZERO SIMPLIFICAÇÃO)

1. **Autonomia total após o Passo 0:** assim que o usuário escolher o MCP Server no Passo 0, execute **TODAS** as fases (Passo 1 ao Passo 6) até a entrega completa da Page validada, **sem parar para pedir confirmações intermediárias** (exceto publicação final quando não solicitada).
2. **Proibido simplificar ou cortar escopo:** nunca abrevie, resuma ou pule verificações para "economizar tempo" ou "caber na resposta". Todas as **30 BPs (BP-01 a BP-30)**, todas as **investigações (`INV`)** cujos gatilhos forem atingidos e **todos os achados** com fichas completas devem ser entregues na mesma execução.
3. **NUNCA improvise CSS ou layout:** se já existir alguma Page com prefixo `'Domy · Datadog Account Health Review · '` no Grafana, copie `index.html`, `styles.css` e `app.js` dela via `pages add_reference` sem alterar estilos; se for a **1ª Page** (nenhuma prévia), **copie literalmente o `index.html` e o `styles.css` do Passo 4.3** sem inventar estilos e concentre o esforço na coleta profunda, nas investigações reais e em um `data.js` rico e completo.
4. **Proibido usar `NV` por preguiça:** só marque uma verificação como `NV` quando a ferramenta realmente não existir no MCP (comprovado listando ferramentas ou via `search_datadog_sdk`) ou quando a API retornar erro/ausência de permissão, sempre registrando a chamada testada e o motivo exato.
5. **Gate de profundidade antes de entregar:** o relatório **não pode ser entregue** se qualquer ficha tiver campos rasos, menos de 2 evidências reais, `comoCorrigir` genérico sem passos/comandos, ou se houver serviço que bateu gatilho de `INV` sem investigação completa com 3–5 traces e 3–6 hipóteses testadas.

---

## Princípios fixos (valem para TODA execução)

1. **Saneamento completo e só dados atuais.** Cada execução revisa a conta inteira (todas as categorias, BP-01 a BP-30, inventário, hosts, APM, investigações e consumo) e monta a Page só com os dados desta coleta. A Page NÃO guarda histórico: nada de `'execução anterior'`, `'recoleta'`, `'mudou desde'` ou datas de coletas antigas. Um achado que não se repete nesta coleta não aparece. A comparação com a execução anterior vai só no chat.
2. **Uma só coleta por Page.** Todos os dados do `data.js` (fichas, hipóteses, score, hosts, uso, resumo executivo) vêm da MESMA coleta. Se parte da coleta for refeita, refaça os textos, hipóteses e score que dependem dela. Nunca misture números de dias diferentes.
3. **Um achado aparece em UMA seção** (ver *Regra de não duplicidade*).
4. **Score explicado.** A seção de maturidade mostra como a pontuação é calculada (com tabela de critérios `CRIT`), o exemplo real da coleta e o plano simulado para o próximo nível.
5. **Boas práticas compactas.** A lista de BPs vem recolhida em acordeão e mostra a quantidade de achados de cada BP.
6. **Padrão de Page fixo (Template Canônico).** A Page segue integralmente o `index.html`, `styles.css` e contrato de `app.js` do Passo 4 (reutilizados entre Pages via `pages add_reference`). Só o `data.js` muda entre execuções.
7. **Recursos em tabela.** Os recursos de cada achado aparecem só no bloco `'Recursos relacionados'` da ficha, em tabela, nunca como chips.
8. **Separação de modos (Auditoria vs. Manutenção).** Em auditorias normais, o template e esta skill são **somente-leitura**: se a Page já existe com o template padrão, não altere `index.html`, `styles.css` ou `app.js` nem chame `skills update`. Alterações no template só ocorrem quando pedidas explicitamente pelo usuário.
9. **Nenhum texto de execução no código.** `index.html` e `app.js` não têm números, IDs de achados (`[A-Z]{3}-0[0-9][0-9]`), datas `aaaammdd`, versões do Agent ou nomes de hosts/serviços de uma coleta.

---

## Regras globais obrigatórias

- **Sem Bits AI / IA nativa da Datadog:** NUNCA use ferramentas com `bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `root_cause`, `summary`, `insights` ou Watchdog RCA/Explains. Stories do Watchdog são só **sinal de entrada**; nunca use a causa sugerida.
- **Somente leitura** no Datadog e no GitHub.
- **Idioma e formatação:** PT-BR; datas no fuso do usuário (`dd/mm/aaaa HH:mm`); números no formato brasileiro (`25.116`; `2,4%`).
- **Fonte obrigatória:** `'Datadog MCP ({mcpName}) · {ferramenta}'`, `'GitHub · {repo}'` ou `'Cálculo'`.
- **Sem invenção nem estimativa:** faltou ferramenta ou dado: `'Não verificável via MCP: {item}: {motivo}'`. Pagine até o fim; extraia só os campos necessários. Contagens citadas em textos são calculadas via `jq`/Node sobre a resposta real, nunca estimadas. Se uma coleta falhar, registre `Erro` e `NV` sem reusar números anteriores.
- **Registro completo:** grave CADA verificação (`OK`, `Achado`, `NV`, `Erro`) em `verificacoes`, incluindo cada teste de hipótese. Não use sistema de tarefas/checklist.
- **Mascaramento obrigatório** (`data.js`, CSVs, Page e chat): BP-19 nunca grava o valor sensível; nunca exibir valores de chaves API/App; e-mails de pessoas apenas pela parte antes do `@`; IP de cliente com último octeto `.x`; IP dos próprios servidores só quando necessário; nunca URL pública de dashboard.

---

## Passo 0 · Escolha do MCP Server (obrigatório, antes de qualquer coleta)

1. Liste os MCP Servers da Datadog configurados (`mcp search` com intenção `'Datadog'`). Sem servidor: pare e informe.
2. **SEMPRE** pergunte qual MCP Server usar com um `<assistant_question type='single'>` listando o nome de cada servidor, mesmo quando houver só um. Se o usuário já respondeu nesta conversa, reutilize a resposta.
3. Não colete nada antes da resposta. Use **somente** o servidor escolhido.
4. Guarde `{mcpName}` (nome exato) e `{mcpSlug}` (minúsculas, sem acentos NFD; espaços e símbolos viram `-`; ex.: `'Datadog - Producao'` → `'datadog-producao'`).
5. Liste as ferramentas do servidor escolhido. Verificação sem ferramenta correspondente vira `NV` (`'não há ferramenta no MCP'`).

---

## Passo 1 · Page individual por MCP Server e snapshot anterior (obrigatório)

Cada MCP Server tem a SUA PRÓPRIA Page. Nunca misture servidores.

- **Identidade da Page:**
  - Título: `'Domy · Datadog Account Health Review · {mcpName}'`
  - Descrição: `'Revisão de saúde da conta Datadog ({mcpName}), com fichas detalhadas por achado, severidade, evidências e passos de correção.'`
  - Diretório padrão (`{pageDir}`): `/workspace/pages/domy-dd-review-{mcpSlug}` (se a Page existente já usar outro diretório, preserve-o).
  - `page.json`: `metadata.name` = título, `metadata.labels.mcpServer = '{mcpSlug}'` e `runtime: 'html'`.
- **Descoberta da Page:** procure com `pages list` (`search = '{mcpName}'`, siga `nextCursor`) e confira se o título termina em `'· {mcpName}'`.
  - **Se existir:** reutilize `pageId`, `{pageDir}` e publicação (`pages edit` com o `pageId` para manter o link; o erro do `pnpm` `'No package.json'` em HTML Page é esperado e os arquivos ficam no diretório). **Antes de sobrescrever `data.js`**, leia em memória um resumo do `{pageDir}/data.js` anterior (data, score/nível, totais por severidade e lista de IDs/títulos de achados) **exclusivamente para o comparativo no item 5 do chat** — nunca grave no novo `data.js`. Na 1ª execução, omita o delta.
  - **Se não existir:** crie com `pages create --html` e procure via `pages list` uma Page existente de referência (label `template: "true"`, título terminando em `'· Template'`, ou qualquer Page cujo título comece com `'Domy · Datadog Account Health Review · '`):
    - **Se encontrar Page de referência:** use `pages add_reference` e copie literalmente `index.html`, `styles.css` e `app.js` (e `gerador/static.json` se presente) sem alterar estilos ou estrutura.
    - **Se não existir nenhuma Page prévia:** crie `index.html` e `styles.css` **copiando literalmente o código do Passo 4.3** (sem improvisar CSS) e implemente `app.js` seguindo exatamente o Passo 4.1. Essa 1ª Page passa a servir de referência para as próximas.
- `{mcpName}` aparece no cabeçalho (`#meta`), rodapé, fontes, nomes dos CSVs e no chat.

---

## Passo 2 · Coleta de dados (completa — todas as 10 categorias e 30 BPs)

### 2.1 Ferramentas, `execute_code` e safeguards

- **`execute_code` é a ferramenta preferida para coleta de configuração.** Um script chama várias APIs do SDK `@datadog/datadog-api-client` (só `GET`/`list`), com `try/catch` por bloco, devolvendo só os campos necessários. Use `search_datadog_sdk` para conferir disponibilidade de operações opcionais no servidor escolhido (nunca presuma disponibilidade sem testar).
- **Safeguards obrigatórios no `execute_code`:**
  - **Somente leitura estrita:** nunca invoque métodos mutáveis (`create*`, `update*`, `delete*`, `mute*`, `unmute*`, `edit*`, `post*`, `put*`, `patch*`).
  - **Rate limit e paginação:** trate HTTP `429 Too Many Requests` (`X-RateLimit-Reset` ou backoff curto, máx. 3 tentativas) e pagine até o fim com teto seguro para evitar timeout (se atingir o teto, registre no resumo da verificação).
- **Chamadas testadas e particularidades:**
  - Monitores (BP-01, 02, 03, 20, 21, 22): `v1.MonitorsApi.listMonitors({pageSize:1000})` (traz `options.notifyNoData`, `options.noDataTimeframe`, `options.silenced`, `overallState`, `overallStateModified`). `search_datadog_monitors` NÃO traz esses campos; use-a só para busca por texto e tags (`include_tags:['*']`).
  - SLOs (BP-04): `v1.ServiceLevelObjectivesApi.listSLOs({limit:1000})`.
  - Índices de logs (BP-11): `v1.LogsIndexesApi.listLogIndexes()`.
  - Synthetics (BP-12): `v1.SyntheticsApi.listTests()`.
  - RUM (BP-14): `v2.RUMApi.getRUMApplications()`.
  - Usuários (BP-13): `v2.UsersApi.listUsers({pageSize:100, filter:'@'})` (`filter` é obrigatório); roles em `included` (type `roles`), ligadas por `relationships.roles.data`; status em `attributes.status` e `attributes.disabled`.
  - Chaves de API/App (BP-13), Downtimes (BP-20, `v2.DowntimesApi.listDowntimes`), Dashboards (BP-28, `v1.DashboardsApi.listDashboards`): confira existência via `search_datadog_sdk`; se não existir no SDK do MCP, registre `NV`.
  - Hosts (BP-08): `v1.HostsApi.listHosts` (`lastReportedTime`, `up`, `meta.agentVersion`, `tagsBySource`); alternativa: `get_datadog_metric` `system.cpu.idle` by `host` (1 h).
  - Spans: `v2.SpansApi.aggregateSpans` e `listSpansGet` (só spans indexados; para taxa de erro use `trace.*.hits`/`trace.*.errors` via `v1.MetricsApi.queryMetrics`). Limite de 10.000 grupos: use `limit` baixo e no máximo 2 dimensões.
  - Logs: `v2.LogsApi.aggregateLogs`. Eventos/Watchdog: `v2.EventsApi.listEvents`. Catálogo: `v2.SoftwareCatalogApi.listCatalogEntity`.
  - `aggregate_events`: eventos de monitor agrupados por `@monitor.id` (`monitor_id`, `monitor` e `title` voltam vazios). Fontes: agrupe `*` por `source`.
  - `aggregate_spans`: atributos com `@`; valores com espaço, `:` ou `/` entre aspas; sem regex nem colchetes em wildcard.
  - `get_datadog_metric`: `datadog.estimated_usage.metrics.custom.by_metric` costuma voltar nulo; use o total `datadog.estimated_usage.metrics.custom` (máximo 30 d): `< 1.000` séries = BP-10 OK; senão, `NV` para a quebra.
  - `search_datadog_hosts` (SQL): `hostname`, `os`, `agent_version`, `tags->'env'`, `modification_detected_at` (não é o último report).
  - `analyze_datadog_logs`: `SELECT status, count(*) FROM logs GROUP BY status` com `from: now-7d`; vazio = 0 logs.

### 2.2 Coleta detalhada por categoria (executar TODAS — 1 a 10)

1. **SEC · Segurança e Agents**
   - Hosts: `agent_version`, SO e método de instalação.
   - GitHub `DataDog/datadog-agent`: `get_latest_release` e release notes entre a versão instalada e a última. Para cada CVE das `'Security Notes'`: release que corrige, componente, CVSS (ou `'—'`) e aplicabilidade (`Aplica` / `Condicional` / `Não aplica`, com motivo). Leia os `'Upgrade Notes'`. Se as releases intermediárias não forem lidas, registre `NV` e não classifique como Crítico. Agent com CVE aplicável corrigido em release posterior = **Crítico**.
   - **BP-13 Segurança da conta:** chaves sem uso > 90 d ou criadas há > 1 ano (**Média**), Admins (> 3 ou > 10% dos ativos = **Média**), usuários inativos com role Admin (**Alta**), demais usuários inativos (**Baixa**), SSO/SAML ou 2FA (sem SSO = **Info**). Nunca mostre valores de chaves.
   - **BP-26 Scanners e bots:** `aggregate_spans` (7 d, top-level HTTP público) COUNT por `service`, `@http.client_ip`/`@network.client.ip`, `@http.useragent`, `@http.status_code`, `@http.url_details.port`. Varredura: IPs com > 100 respostas 404/403, user-agents de scanner (`sqlmap`, `nikto`, `nuclei`, `zgrab`, `masscan`, `curl`, `python-requests`, `Go-http-client`, `wpscan`) ou falsos, rotas típicas (`/.env`, `/wp-admin`, `/.git`, `/phpmyadmin`, `/actuator`, `/cgi-bin`) e POST multipart na raiz com boundary fixo. AAP/ASM: `@appsec.*`, `_dd.appsec.enabled`, `source:appsec`, `search_datadog_security_signals`. **Média:** serviço público com scanner relevante sem AAP; **Alta:** scanner acha rota com 200/5xx, entra por porta interna exposta ou distorce a taxa de erro; **Baixa:** AAP ativo sem bloqueio. Correção: `DD_APPSEC_ENABLED=true`, bloqueio no AAP/WAF/firewall, fechar portas internas, rate limit, excluir IPs dos monitores. Tabela na evidência: `Serviço | IP/User-agent | Requisições 7d | Status | Rotas`.

2. **APM · Aplicações e APM**
   - Serviços (`apm`): hits, erros, taxa de erro (7 d), p50/p95/p99 das spans top-level, tags `env`/`service`/`version`. Sinalize serviços sem `version`, nome genérico, erro relevante ou latência elevada.
   - **BP-05 Unified tags:** `env` em spans, hosts, containers, logs e Synthetics. **Média:** grafias diferentes, hosts/containers de APM sem `service`/`env`, `version` diferente entre APM e logs. Tabela: `Fonte | Valores de env | Sem tag`.
   - **BP-06 Cardinalidade de recursos:** `CARDINALITY` `resource_name` por `service` (7 d). **Média:** > 500 ou rotas com IDs. Rotas de scanner são contexto de BP-26.
   - **BP-07 Retenção de traces:** `datadog.estimated_usage.apm.ingested_spans` e `indexed_spans` (`sum`, 7 d e mês). **Média:** < 0,1% com erro relevante, > 50% ou sem retention filter para erros. Sem dado: `NV`.
   - **BP-15 Propagação:** spans `client`/`producer` com `@peer.service`/`@out.host`; inspecione 3 a 5 traces. **Média:** trace quebrado, > 80% de traces com 1 serviço apesar de chamadas a jusante, estilos diferentes. Correção: `DD_TRACE_PROPAGATION_STYLE=datadog,tracecontext`.
   - **BP-16 Runtime metrics:** `runtime.*`, `jvm.*`, `runtime.node.*`, `runtime.python.*`, `runtime.dotnet.*`, `runtime.go.*`, `runtime.ruby.*` por `service` (24 h). **Baixa** (**Média** com latência ou investigação). Correção: `DD_RUNTIME_METRICS_ENABLED=true`.
   - **BP-17 Profiler:** `datadog.estimated_usage.profiling.hosts`/`.containers` e spans `@_dd.profiling.enabled:1` por `service`. **Baixa** (**Média** com latência Inconclusiva). Sem atribuição: `NV`. Correção: `DD_PROFILING_ENABLED=true`.
   - **BP-18 Erros HTTP:** top-level HTTP por `service`, `@http.status_code`, `status`. **Média:** 5xx com `status:ok`, 4xx (exceto 429) como error > 1% ou > 100 spans, erro sem `@error.type`/`@error.message`. Correção: `DD_TRACE_HTTP_SERVER_ERROR_STATUSES=500-599`.
   - **BP-19 Dados sensíveis:** `@http.url` (top 100) e buscas por `*token=*`, `*password=*`, `*senha=*`, `*api_key=*`, `*apikey=*`, `*authorization*`, `*secret*`, e-mails e CPF em `@http.url`, `@http.url_details.queryString`, `@db.statement`, `@error.message`. **Alta:** credencial ou dado pessoal em claro; **Média:** query strings não ofuscadas. Rotas de scanner com 404 não são achado. NUNCA grave nem mostre o valor.
   - **Watchdog (30 d):** `search_datadog_events` `source:watchdog` (pagine; contagens com `aggregate_events`). Deduplique por `story_key`. Extraia `service`, `env`, `story_type`, `story_category`, `story_status`, `resource_name`, título, primeiro e último timestamp, eventos e link `/watchdog/story/{storyKey}`. Um achado por serviço; as stories vão no campo `watchdog` da ficha. **Alta:** ongoing em `env:prod` ou ≥ 3 stories; **Média:** demais.

3. **INF · Infraestrutura e Tags**
   - Hosts sem `env`; `datadog.estimated_usage.hosts` (máximo no mês) × inventário.
   - **Saúde dos hosts (`hosts`):** um item por host do inventário com `host`, `env`, versão do Agent (`agent`), checks com erro (`checks`, BP-24), offset NTP (`ntp`, BP-25), disco máximo de todos os volumes em 7 d (`disco`, `system.disk.in_use`) e monitor de disco (`monDisco`, BP-22: `'✓'` ou `'✗ {id}'`).
   - **BP-08 Hosts sem reportar:** **Alta** produção > 1 h; **Média** outros; **Baixa** > 30 dias.
   - **BP-09 Kubernetes:** `kubernetes.*`/`kubernetes_state.*`/`kube_cluster_name`. Se existir: Cluster Agent, kube-state-metrics, tags `kube_namespace`/`kube_deployment`, `datadog.orchestrator.*`. Sem Kubernetes: `OK`.
   - **BP-24 Checks do Agent:** `datadog.agent.running`, `datadog.agent.check_status`/`datadog.agent.checks.*` por `host` e `check_name` (24 h), eventos `source:datadog`/`source:agent` (7 d). **Alta:** check crítico em erro em produção > 1 h; **Média:** > 5 falhas em 7 d ou > 3 reinícios; **Baixa:** integração sem métricas em 24 h. Sem dado: `NV`.
   - **BP-25 NTP:** `ntp.offset` por `host` (máximo absoluto 24 h). **Alta** > 60 s em produção; **Média** 1–60 s; **OK** < 1 s; **Baixa** sem métrica.
   - **BP-27 Tags de nuvem:** `aws.*`, `gcp.*`, `azure.*` e `cloud_provider`. `%` sem `env`, `team`, `service` (24 h). **Baixa** > 20% sem `env`; **Média** bancos/balanceadores de produção sem `env`/`service`. Sem nuvem: `OK`.

4. **INT · Integrações:** coletores parados pelo No Data dos monitores (CDN/WAF, Private Locations); correlacione com BP-24.

5. **MON · Monitores e Alertas**
   - `MonitorsApi.listMonitors` (todos). Sinalize monitores em Alert sem destinatário e monitores que notificam só usuários desativados (cruze `@`-handles com `listUsers`).
   - **Cobertura por serviço:** monitor cobre o serviço quando query, tags ou escopo o citam. Erro: `trace.*.errors`, razão com `trace.*.hits` ou APM error rate. Latência: `trace.*.duration`, p95/p99 ou APM latency. UM achado com a tabela `Serviço | Erro | Latência | Monitores` (campo `cobertura`). **Alta:** produção com tráfego sem monitor de erro; **Média:** só sem latência; **Baixa:** sem tráfego relevante. Monitores em No Data, sem destinatário ou silenciados não contam.
   - **BP-01 No Data:** monitor de produção com `notifyNoData` falso/ausente (**Média**).
   - **BP-02 Ruidosos/presos:** `aggregate_events` `source:alert` (7 d) por `@monitor.id`. **Média:** > 20 transições em 7 d ou Alert/Warn com `overallStateModified` > 7 dias.
   - **BP-03 Higiene:** sem tags `service`/`team`/`env`, sem `@`-handle, sem link de runbook/dashboard, sem variáveis (**Baixa**).
   - **BP-04 SLOs:** alvo, janela, status, budget. **Alta:** budget < 0%; **Média:** produção sem SLO; **Baixa:** sem burn rate.
   - **BP-20 Downtimes e mutes:** `options.silenced`, downtimes ou eventos `source:downtime` (90 d). **Alta:** produção/escopo amplo sem fim; **Média:** > 30 dias; **Baixa:** recorrente sem dono.
   - **BP-21 Destinatário único:** diferencie pessoa, canal de equipe (`@slack-*`, `@teams-*`, `@webhook-*`, e-mail de grupo) e on-call (`@pagerduty-*`, `@opsgenie-*`, `@oncall-*`, `@incident-*`). **Alta:** serviço crítico e pessoa recebe > 50% dos monitores, ou destinatários todos desativados; **Média:** produção só para uma pessoa; **Baixa:** crítico sem on-call.
   - **BP-22 Forecast de capacidade:** monitores `forecast(` ou de `system.disk.*`, `system.mem.pct_usable`; `system.disk.in_use` máximo (7 d). **Alta:** > 85% sem monitor; **Média:** produção sem monitor de disco; **Baixa:** só limite fixo.
   - **BP-23 Deploys:** versões por `service` (30 d) e eventos `source:deployment`/`github`/`jenkins`/`gitlab`/`argocd`/`kubernetes`. **Baixa** (**Média** com hipótese de deploy Inconclusiva). Correção: `DD_VERSION` e `datadog-ci`.

6. **COR · Correlação**
   - **Trace ↔ Logs:** `analyze_datadog_logs` (7 d). Zero logs: UM achado `'APM sem logs no Datadog'` (**Média**). Com logs: `%` com `@dd.trace_id:*` por serviço.
   - **Trace ↔ DBM:** SEMPRE `NV` (`'não há ferramenta de DBM no MCP'`) com tabela `Serviço | Banco | Host | Spans 7d` em `naoVerificavel`; recomende `DD_DBM_PROPAGATION_MODE=full`. Sem achado.
   - **APM ↔ Código:** `@git.repository_url:*` e `@git.repository.id:*` por `service`. UM achado com todos os serviços sem repositório (**Baixa**; **Média** com erro alto). Correção: `DD_GIT_REPOSITORY_URL`, `DD_GIT_COMMIT_SHA`.

7. **SYN · BP-12 Synthetics:** `SyntheticsApi.listTests`: tipo, host, locations, status. Cruze com domínios públicos das spans. **Alta:** serviço público sem teste ativo; **Média:** pausado ou falhando > 24 h; **Baixa:** 1 só location ou sem destinatário.

8. **RUM · BP-14:** aplicações e `datadog.estimated_usage.rum.sessions`; spans `@_dd.origin:rum` por `service`. **Média:** RUM sem spans correlacionadas ou Session Replay `allow`; **Baixa:** sem `version`/`env`.

9. **USO · Consumo (`usage`):** Estimated Usage por produto (hosts máx. 30 d, hosts no inventário, custom metrics, spans ingeridos e indexados 7 d, logs 30 d, sessões RUM, Synthetics). Sem contrato: Info `'excedente não avaliado'`. **BP-10 Custom metrics:** top 10 por `metric_name`; **Média** > 1.000 séries ou alta cardinalidade; fallback do total. **BP-11 Higiene de logs:** COUNT por `status`/`service`, health checks e índices; **Média** debug/health > 30% ou índice sem quota/exclusão.

10. **GOV · Governança:** **BP-28 Dashboards:** abandonados, duplicados, sem tags, autor inexistente, widgets sem dado (até 20), públicos (**Média:** público com dados internos; **Baixa:** demais e produção sem dashboard). **BP-29 Software Catalog:** `owner`/`team`, `tier`, `lifecycle`, `languages`, `links`, `contacts`, `integrations`, `dependsOn`, `%` completude (**Média:** produção sem entidade ou sem `tier`; **Baixa:** < 60%; correção `entity.datadog.yaml` v3). **BP-30 Score de maturidade (Info):** ver Passo 3.4.

### 2.3 Mapa obrigatório das 30 BPs (TODAS devem gerar verificação)
`BP-01` No Data (MON) · `BP-02` Monitores ruidosos/presos (MON) · `BP-03` Higiene dos monitores (MON) · `BP-04` SLOs (MON) · `BP-05` Unified tags (APM) · `BP-06` Cardinalidade de recursos (APM) · `BP-07` Retenção de traces (APM) · `BP-08` Hosts sem reportar (INF) · `BP-09` Kubernetes (INF) · `BP-10` Custom metrics (USO) · `BP-11` Higiene de logs (USO) · `BP-12` Synthetics (SYN) · `BP-13` Segurança da conta (SEC) · `BP-14` RUM (RUM) · `BP-15` Propagação de contexto (APM) · `BP-16` Runtime metrics (APM) · `BP-17` Profiler (APM) · `BP-18` Erros HTTP (APM) · `BP-19` Dados sensíveis (APM) · `BP-20` Downtimes e mutes (MON) · `BP-21` Destinatário único (MON) · `BP-22` Forecast de capacidade (MON) · `BP-23` Deploys (MON) · `BP-24` Checks do Agent (INF) · `BP-25` NTP (INF) · `BP-26` Scanners e bots (SEC) · `BP-27` Tags de nuvem (INF) · `BP-28` Dashboards (GOV) · `BP-29` Software Catalog (GOV) · `BP-30` Maturidade (GOV).

---

## Passo 3 · Investigações, Profundidade das Fichas, Severidade e Maturidade

### 3.1 INV · Investigação de problemas de aplicação (OBRIGATÓRIA — NUNCA PULAR)

- **Gatilho obrigatório:** para **CADA** serviço APM e sintoma que atender qualquer condição abaixo, é obrigatório executar a investigação completa na mesma execução:
  - taxa de erro ≥ 5% (ou ≥ 1% com > 100 erros em 7 d);
  - p95/p99 +50% frente à semana anterior ou p95 > 1 s em endpoint HTTP;
  - story de Watchdog de latência ou erro (30 d);
  - hipótese de outra investigação que aponte um problema novo.
- **Sem duplicar:** mesmo serviço e mesma causa provável = UMA investigação. Numere a partir de `INV-001` em ordem de severidade. Nunca carregue INVs antigas.
- **Ferramentas (sem IA):** `aggregate_spans`, `search_datadog_spans`, `get_datadog_trace`, `get_datadog_metric`, `search_datadog_events`, `search_datadog_monitors`, `search_datadog_hosts`, métricas de host, logs, `search_datadog_entities` e GitHub; cruzar com BP-16, 23, 24 e 25.
- **Procedimento completo (6 etapas obrigatórias por INV):**
  1. **Sintoma quantificado e linha do tempo:** execute `aggregate_spans` com `interval` para identificar início, picos e padrão temporal.
  2. **Recorte multidimensional:** agrupe por `resource_name`, `@http.status_code`, `@error.type`, `@error.message`, `env`, `host`, `version`, `@http.url_details.path`, `@http.url_details.port`, `@http.client_ip`, `@http.useragent` e `@appsec.*`.
  3. **Amostragem real de traces:** recupere **3 a 5 traces reais** via `get_datadog_trace`; analise root span, caminho crítico, spans com erro, maior duração e chamadas repetidas a jusante (ex.: `'12× mongodb.query'`). Monte `fluxo.nos` com ≥ 4 nós reais e durações reais.
  4. **Teste real de 3 a 6 hipóteses:** cada hipótese DEVE ser efetivamente testada com ferramenta/query real (nunca especulação), contendo `pergunta`, `teste` (ferramenta + query + período), `evidencia` (números exatos DESTA coleta), `fonte` e `resultado` (**Confirmada** / **Descartada** / **Inconclusiva**). Registre cada teste em `verificacoes`.
  5. **Código:** havendo `git.repository_url`/`git.repository.id` nas spans, tente ler o repositório via GitHub MCP no commit das spans. Sem acesso: `NV` com motivo.
  6. **Conclusão:** `status` = **Conclusiva** (uma confirmada com evidência direta e concorrentes descartadas) ou **Inconclusiva**; preencha `confianca`, `causa`, `falta` e `acoes` concretas e acionáveis.
- No chat, inclua o diagrama Mermaid do fluxo do trace para cada INV (root span, caminho crítico, erro, maior latência, chamadas repetidas agrupadas e desfecho).

### 3.2 Regra de não duplicidade e padrão de recursos relacionados

- **Não duplicidade:**
  - Cada problema tem UMA ficha (`{CAT}-{NNN}`), em UMA categoria escolhida pela causa (scanner = `SEC`; falta de monitor = `MON`; falta de logs = `COR`).
  - Uma BP gera no máximo UM achado por problema; múltiplos serviços/recursos afetados entram como linhas de `'Recursos relacionados'` da mesma ficha.
  - Investigações aparecem SÓ em `'Investigações'`. A ficha que originou a INV referencia `investigacao: 'INV-NNN'` (`'Ver investigação INV-NNN'`). Se a causa de uma INV já for um achado, a INV cita o ID.
  - Resumo executivo, matriz, saúde dos hosts, maturidade e boas práticas não criam fichas próprias: exibem `✓`/`✗`/números e links `#{id}`.
- **Padrão de `recursos`:**
  - Array de `{tipo, nome, detalhe}` (nunca strings soltas).
  - `tipo`: `Serviço` · `Host` · `Monitor` · `Teste Synthetics` · `Dashboard` · `Aplicação RUM` · `IP / endpoint` · `Rota` · `Componente` · `Conta`.
  - `nome`: completo, sem cortar (IP de cliente termina em `.x`); nunca ID entre parênteses no `nome`.
  - `detalhe`: ID público, `env`, porta, versão ou estado (`cy8-ra6-e2s`, `env:prod`, `Monitor #123 · Alert`); `'—'` quando não houver.
  - Liste **todos** os recursos afetados encontrados (nunca abrevie com `"etc."`; se > 50, liste os principais por impacto + linha resumo com o total exato).
  - Renderização: `.recs-blk` com tabela `.recs-t` (`# | Tipo | Nome | Detalhe`), sem chips. Índice mostra só `'N recurso(s)'`. CSV: `'Tipo: Nome (detalhe); Tipo: Nome'`.

### 3.3 Padrão mínimo de profundidade por ficha (`findings[]`)

Um achado raso ou incompleto **reprova a validação**. Cada ficha em `findings[]` DEVE conter TODOS os campos abaixo bem elaborados (em PT-BR consultivo, nunca frases telegráficas de 1 linha):
- `id`: `{CAT}-{NNN}` (numerado nesta execução, por categoria, em ordem de severidade).
- `categoria`, `severidade`, `bp` (quando houver), `titulo` (fato objetivo + número real).
- `recursos`: ≥ 1 item `{tipo, nome, detalhe}` completo.
- `oQueE`: explicação clara do conceito técnico e da boa prática para gestores e engenheiros (**2–3 frases, ≥ 100 caracteres**).
- `porQueImporta`: risco operacional, de disponibilidade, segurança ou custo (**2–3 frases, ≥ 100 caracteres**).
- `oQueEncontramos`: diagnóstico específico DESTA conta com **números exatos calculados**, nomes dos serviços/hosts/monitores e janela analisada (**≥ 2 frases, ≥ 100 caracteres**).
- `evidencias`: **mínimo 2 linhas** `[{rotulo, valor, fonte}]` com dados reais desta coleta (além dos campos opcionais `grafico:'apm'`, `cves`, `watchdog`, `cobertura`, `investigacao` sempre que aplicável).
- `impacto`: consequência concreta na operação/negócio caso não seja corrigido (**≥ 60 caracteres**).
- `justificativaSeveridade`: 1 frase objetiva ligando o critério da tabela de severidade aos números reais encontrados.
- `comoCorrigir`: **mínimo 3 passos numerados e práticos**, com comandos, variáveis (`DD_*`), YAML ou queries reais em `<code>` prontos para copiar e aplicar (**≥ 150 caracteres**; proibido texto genérico como `'Ajuste a configuração'`).
- `comoValidar`: passos objetivos para confirmar na Datadog (tela, métrica, query ou estado esperado) que a correção surtiu efeito (**≥ 60 caracteres**).
- `referencias`: **mínimo 1 link oficial** `[{titulo, url}]` (`https://docs.datadoghq.com/...` ou `https://github.com/DataDog/datadog-agent/...`).

### 3.4 Classificação de severidade (cores exatas do template canônico)

| Severidade | Cor | Quando usar | Prazo |
|---|---|---|---|
| Crítico | `#D32F2F` | Risco de segurança explorável, Agent com CVE aplicável corrigido em release posterior ou perda de visibilidade em produção | Imediato (até 7 dias) |
| Alta | `#F57C00` | Impacto em disponibilidade, alertas sem entrega, erro alto em produção, produção sem monitor de erro, Watchdog ongoing em produção, host de produção sem reportar, SLO esgotado, site público sem Synthetics, credencial/dado pessoal em claro, usuário inativo Admin, monitor silenciado sem fim, ponto único de falha na notificação, disco > 85% sem monitor, check crítico em erro, relógio > 60 s, scanner que acha rota sensível ou porta interna | Até 30 dias |
| Média | `#FBC02D` | Reduz análise ou gera ruído/custo, correlação ausente, traces quebrados, erros HTTP mal classificados, mutes antigos, alerta para uma só pessoa, sem monitor de disco, checks intermitentes, NTP 1–60 s, scanners sem AAP, nuvem sem tags, dashboard público, fora do catálogo, chaves > 90 d/> 1 ano, Admins em excesso | Até 90 dias |
| Baixa | `#1976D2` | Higiene, instrumentação complementar ausente, deploys sem evento, disco sem forecast, integração sem métricas, NTP desligado, AAP sem bloqueio, dashboards abandonados, catálogo < 60%, Synthetics em 1 location, usuários inativos comuns | Próximo ciclo |
| Info | `#757575` | Contexto sem ação obrigatória (score, excedente sem contrato, ausência de SSO) | — |

### 3.5 Score de maturidade (BP-30)

- **Fórmula:** score `0–100` por serviço APM com tráfego: `Math.round(100 × soma dos pesos ✓ ÷ soma dos pesos aplicáveis)` (`NV` ou `'—'` sai do denominador).
- **Critérios (`CRIT`, 100 pontos — cada um vem de uma verificação desta execução):**
  - **Sinais (35):** Unified tags 5 (BP-05) · Logs↔Trace 10 (COR) · Runtime metrics 5 (BP-16) · Profiler 5 (BP-17) · Propagação 5 (BP-15) · RUM↔APM 5 (BP-14, só frontend).
  - **Alertas (35):** Monitor de erro 10 e Monitor de latência 5 (MON) · SLO 5 (BP-04) · On-call/equipe 5 (BP-21) · No Data e mutes 5 (BP-01 e BP-20) · Synthetics 5 (BP-12, só serviço público).
  - **Qualidade (15):** Erros HTTP 5 (BP-18, só serviços com spans HTTP) · Cardinalidade 5 (BP-06) · Sem dados sensíveis 5 (BP-19).
  - **Governança (15):** Catálogo 5 (BP-29) · Repositório 5 (COR) · Deploys 5 (BP-23).
- **Casos de borda obrigatórios:**
  - Serviço com **0 monitores**: `No Data e mutes (5)` = `✗` (0 pontos, nunca `✓` por vacuidade).
  - Serviço **não-HTTP** (workers, filas, gRPC, batch): `Erros HTTP (5)` = `'—'` (N/A).
  - Conta com **0 logs no Datadog**: `Logs↔Trace (10)` = `✗`.
- **Agregação:** score por pilar = mesma fórmula; `conta` = média ponderada pelos hits de 7 d (oficial); calcule também `mediaSimples` (média aritmética dos serviços) e `concentracaoHits` (`{servico, pct, alerta}` com `alerta: true` se 1 serviço > 70% dos hits, para sinalizar no chat).
- **Níveis:** `0–39` **Inicial** (`#D32F2F`) · `40–59` **Básico** (`#F57C00`) · `60–79` **Intermediário** (`#FBC02D`) · `80–100` **Avançado** (`#388E3C`).
- **Ações, exemplo e achado Info:** top 3 ações (`servicos[].acoes`) com ganho e ID da ficha; simulação cumulativa `'Plano para o próximo nível'` em `plano`; `maturidade.exemplo` com um serviço real desta coleta (`'{servico}: X de Y pontos aplicáveis = Z ({nivel})'`); UM achado Info em GOV `'Maturidade de observabilidade: {score}/100 ({nivel})'` (`bp: 'BP-30'`, `ferramenta: 'Cálculo'`, link `#mat-sec`).

---

## Passo 4 · Grafana Page (Template Clássico Polido e `data.js`)

### 4.1 Estrutura clássica da Page e contrato do `app.js`
- **Ordem clássica fixa (Aba 1 `#painel-relatorio` e Aba 2 `#painel-verificacoes`):**
  - Cabeçalho: `.logo` (`domy`), `.partner` (`Parceiro Datadog`), `h1` (`Datadog Account Health Review · {mcpName}`), `#meta` (conta, MCP Server, data da coleta, `Elaborado pela Domy`) e barra de abas (`#tab-relatorio`, `#tab-verificacoes`; estado `#tab=relatorio|verificacoes`; link `#{id}` abre o Relatório e expande a ficha).
  - **Aba 1 (`#painel-relatorio`) — 12 seções na ordem clássica:**
    1. **Sobre este relatório (`#intro`):** objetivo, escopo e janelas.
    2. **Como ler este relatório:** tabela de severidades (`#sevTable`), legenda das categorias (`#catLegend`) e legenda dos níveis de maturidade.
    3. **Resumo executivo:** KPIs em grid (`#kpis`: total, por severidade, INVs Conclusivas/Inconclusivas, score com nível e `mediaSimples`) e principais pontos (`#exec`: parágrafo `'Foram identificados N achados em N categorias. Os principais riscos:'` + lista `<ul>`/`<li>` de `R.exec`, nenhum item fixo no código).
    4. **Gráficos:** grid 2 colunas com `'Achados por severidade'` (donut SVG `#donut`) e `'Categoria × severidade'` (barras horizontais empilhadas SVG `#stacked`).
    5. **Maturidade de observabilidade (`#mat-sec`, `#mat`):** topo 2 colunas (gauge SVG da conta + `mediaSimples` + aviso se `concentracaoHits.alerta` | barras horizontais dos 4 pilares); bloco `'Como calculamos a pontuação'` SEMPRE visível (fórmula, tabela `maturidade.criterios` com pesos, níveis, regra de `NV`/`'—'`, ponderação por hits, `'Exemplo: {maturidade.exemplo}.'`); tabela `'Plano para o próximo nível'` (`maturidade.plano`: `# | Ação | Achado | Score da conta | Nível`); tabela por serviço ordenada do menor para o maior (`Serviço | Score | Nível | 4 pilares | Top 3 ações`); botão `#matCsv` (`Exportar maturidade (CSV)`).
    6. **Matriz de cobertura por serviço (`#matriz-sec`, `#matriz`):** 18 colunas (`Serviço | Score | Monitor de erro | Monitor de latência | SLO | Synthetics | Watchdog 30d | Investigação | Logs↔Trace | DBM | Repositório | Propagação | Runtime | Profiler | Deploys | AAP | Catálogo | Dashboard`) em `.tbl-wrap` com `Serviço` fixo à esquerda (`.sticky-col`).
    7. **Saúde dos hosts (`#hosts-sec`, `#hosts`):** tabela em `.tbl-wrap` (`Host | Env | Agent | Checks BP-24 | NTP BP-25 | Disco máx. 7d | Monitor de disco BP-22`) com barra visual de uso de disco (`.bar-bg`/`.bar-fill`: `<70%` verde, `70–85%` âmbar, `>85%` vermelho).
    8. **Boas práticas (`#bp-sec`):** acordeão `.acc` `#bp-acc`, RECOLHIDO por padrão (`aria-expanded='false'`), resumo `#bp-sum` (`'N OK · N com achado · N NV · N Erro'`) e tabela `.bpl` em `#bps` (`BP | Nome | Cat. | Resultado | Achados | Verificações`).
    9. **Investigações (`#inv-sec`, `#invs`):** cartão `.acc` por INV (`#card-INV-NNN`, selo, status, confiança, origem e causa); ao expandir: diagrama SVG do fluxo (root, caminho crítico, erro vermelho, lento laranja, grupos repetidos, desfecho) e grid de hipóteses `.hgrid` (nós `.hnode` verde/cinza/amarelo com painel `.hdetail` ao clicar).
    10. **Achados (`#findings-sec`, `#findings`):** barra `.controls` com busca `#q` (inclui tipo e nome dos recursos), `#fSev`, `#fCat`, `#fBp`, `#expAll`, `#colAll`, `#csv`, `#btn-print`; fichas agrupadas por categoria com contagem; cada ficha tem classe `.finding-row.sev-{slug}` (borda lateral colorida), cabeçalho `.acc-h` (ID, badge suave `.sev`, BP, título, `'N recurso(s)'`, prazo; clique ou Enter/Espaço alterna `aria-expanded`). **Ordem fixa da ficha aberta:** Recursos relacionados (`.recs-blk`/`.recs-t`) → `.callout-grid` (`O que encontramos` + `Impacto`) → `.fix-box` (`Como corrigir` com `<code>`) → Evidências (com gráfico, CVEs, Watchdog, cobertura, link da INV) → O que é → Por que importa → Por que esta severidade / Prazo → Como validar → Referências.
    11. **Panorama de consumo do mês (`#usage-sec`, `#usage`):** grid `.usage-grid` de cards + nota `'Valores estimados pelas Estimated Usage Metrics (margem típica de 10–20% em relação ao faturado)'`.
    12. **Não verificável via MCP (`#nv-sec`, `#nv`):** itens com motivo; DBM com tabela de bancos.
  - **Aba 2 (`#painel-verificacoes`):** `#vkpis`, `.controls` (`#vq`, `#vCat`, `#vBp`, `#vRes`, `#vcsv`) e tabela `#vlist` (`ID | Categoria | BP | Verificação | Ferramenta | Resultado | Achados`, expandindo parâmetros e resumo).
  - **Rodapé:** `'Relatório elaborado pela Domy · suporte.datadog@domy.tec.br · Gerado por Grafana Assistant · Fontes: Datadog MCP ({mcpName}) / GitHub DataDog/datadog-agent · Sem uso de Bits AI'`.
- **Regras técnicas do `app.js`:** único IIFE lendo só `window.REPORT`, com auxiliares (`$`, `FN`, `esc`, `REC`); `FN(prefixo)` = `'{prefixo}-{mcpSlug}-{aaaammdd}.csv'` (CSVs via `grafana.downloadCsv({filename, headers, rows})`); **zero handlers inline** (CSP `script-src-attr`, use `addEventListener` com delegação); SVGs sempre com largura fixa em `px` e `style='max-width:100%'` (nunca `width='100%'`).

### 4.2 Geração e contrato exato do `data.js`
- Escrito do zero por um único script Node salvo em `{pageDir}/gerador/build-data.txt` que grava `{pageDir}/data.js` como **UM** literal `window.REPORT = {...};` (nunca IIFE sobrescrevendo, nunca `data2.js`, nunca `sed`). Execute passando o diretório da Page explicitamente:
  `cp {pageDir}/gerador/build-data.txt /tmp/b.js && PAGE_DIR={pageDir} node /tmp/b.js`
- Textos fixos de categorias e severidades ficam em `{pageDir}/gerador/static.json` (`{categorias, severidades}`). Não use pastas iniciadas com ponto (`.build/`).
- **Chaves exatas de `window.REPORT`:** `conta`, `mcp` (`{mcpName}`), `dataColeta` (`dd/mm/aaaa HH:mm BRT`), `inicioMes`, `categorias` `[{id, nome, desc}]`, `severidades` `[{id, cor, quando, prazo}]`, `apm` `[{servico, hits, erros}]`, `usage` `[{p, v}]`, `matriz` `[{s, score, erro, lat, slo, syn, wd, inv, logs, dbm, repo, prop, rt, prof, dep, aap, cat, dash}]` (`ok`, `-`, `nv`, `x:{id}`, `inv:{id}`), `hosts` `[{host, env, agent, checks, ntp, disco, discoPct, monDisco}]` (`discoPct` 0–100 opcional; `monDisco` `'✓'` ou `'✗ {id}'`), `findings`, `naoVerificavel` (strings ou `{texto, tabela:{cab, linhas}}`), `investigacoes` (`id`, `servico`, `titulo`, `origem`, `status`, `confianca`, `sintoma`, `causa`, `falta`, `acoes`, `fluxo:{titulo, url, nos:[{n, d, t, root}]}`, `hipoteses:[{id, titulo, resultado, pergunta, teste, evidencia, fonte}]`), `verificacoes` (`VER-001…`: `id`, `categoria`, `bp`, `verificacao`, `ferramenta`, `parametros`, `resultado`, `resumo`, `achados`), `boasPraticas` (30 itens: `id`, `nome`, `cat`, `resultado`, `achados`, `verificacoes`, `qtdAchados`), `maturidade` (`conta`, `nivel`, `mediaSimples`, `concentracaoHits`, `pilares`, `criterios`, `plano`, `servicos:[{servico, score, nivel, hits, pilares, acoes:[{acao, ganho, achado}]}]`, `exemplo`) e `exec` (4–6 strings HTML `'Tema: fato com números desta coleta ({id})'`, todo ID existente).

### 4.3 Código canônico de `index.html` e `styles.css` (copiar literalmente na 1ª Page)

Quando não existir nenhuma Page prévia para copiar via `pages add_reference`, grave estes dois arquivos **exatamente como abaixo** (não improvise estilos):

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Domy · Datadog Account Health Review</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="hdr">
    <div class="wrap">
      <div class="brand-row"><span class="logo">domy</span><span class="partner">Parceiro Datadog</span></div>
      <h1 id="pageTitle">Datadog Account Health Review</h1>
      <div id="meta" class="meta"></div>
      <nav class="tabs" role="tablist">
        <button id="tab-relatorio" class="tab" role="tab" aria-selected="true" aria-controls="painel-relatorio">Relatório</button>
        <button id="tab-verificacoes" class="tab" role="tab" aria-selected="false" aria-controls="painel-verificacoes">Verificações realizadas</button>
      </nav>
    </div>
  </header>
  <main class="wrap">
    <div id="painel-relatorio" class="panel" role="tabpanel">
      <section id="intro" class="card"><h2>Sobre este relatório</h2><div id="introBody"></div></section>
      <section class="card"><h2>Como ler este relatório</h2><div class="tbl-wrap"><table id="sevTable"></table></div><div id="catLegend" class="legend"></div><div id="matLegend" class="legend"></div></section>
      <section class="card"><h2>Resumo executivo</h2><div id="kpis" class="kpis"></div><div id="exec" class="exec"></div></section>
      <section class="grid2"><div class="card"><h2>Achados por severidade</h2><div id="donut" class="svg-box"></div></div><div class="card"><h2>Categoria × severidade</h2><div id="stacked" class="svg-box"></div></div></section>
      <section id="mat-sec" class="card"><div class="sec-h"><h2>Maturidade de observabilidade</h2><button id="matCsv" class="btn">Exportar maturidade (CSV)</button></div><div id="mat"></div></section>
      <section id="matriz-sec" class="card"><h2>Matriz de cobertura por serviço</h2><div id="matriz" class="tbl-wrap"></div></section>
      <section id="hosts-sec" class="card"><h2>Saúde dos hosts</h2><div id="hosts" class="tbl-wrap"></div></section>
      <section id="bp-sec" class="card"><div id="bp-acc" class="acc"><button class="acc-h" aria-expanded="false"><span>Boas práticas (BP-01 a BP-30)</span><span id="bp-sum" class="muted"></span></button><div class="acc-b"><div id="bps" class="tbl-wrap"></div></div></div></section>
      <section id="inv-sec" class="card"><h2>Investigações</h2><div id="invs"></div></section>
      <section id="findings-sec" class="card"><h2>Achados</h2><div class="controls"><input id="q" type="search" placeholder="Buscar por título, ID, BP ou recurso..."><select id="fSev"></select><select id="fCat"></select><select id="fBp"></select><button id="expAll" class="btn">Expandir tudo</button><button id="colAll" class="btn">Recolher tudo</button><button id="csv" class="btn">Exportar achados (CSV)</button><button id="btn-print" class="btn primary">Imprimir / PDF</button></div><div id="findings"></div></section>
      <section id="usage-sec" class="card"><h2>Panorama de consumo do mês (estimado)</h2><div id="usage" class="usage-grid"></div><p class="note">Valores estimados pelas Estimated Usage Metrics (margem típica de 10–20% em relação ao faturado).</p></section>
      <section id="nv-sec" class="card"><h2>Não verificável via MCP</h2><div id="nv"></div></section>
    </div>
    <div id="painel-verificacoes" class="panel" role="tabpanel" hidden>
      <section class="card"><h2>Verificações realizadas</h2><div id="vkpis" class="kpis"></div><div class="controls"><input id="vq" type="search" placeholder="Buscar verificação, ferramenta ou resumo..."><select id="vCat"></select><select id="vBp"></select><select id="vRes"></select><button id="vcsv" class="btn">Exportar verificações (CSV)</button></div><div id="vlist" class="tbl-wrap"></div></section>
    </div>
  </main>
  <footer id="footer" class="ftr"></footer>
  <script src="data.js"></script>
  <script src="app.js"></script>
</body>
</html>
```

```css
:root{--bg:#F8FAFC;--surf:#FFFFFF;--alt:#F1F5F9;--bd:#E2E8F0;--txt:#0F172A;--mut:#475569;--brand:#632CA6;--brand-s:#F3E8FF;--crit:#D32F2F;--alta:#F57C00;--med:#FBC02D;--baix:#1976D2;--info:#757575;--ok:#2E7D32;--r:12px}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--txt);font:14px/1.55 Inter,-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif;-webkit-font-smoothing:antialiased}
.wrap{max-width:1280px;margin:0 auto;padding:0 24px}
.hdr{background:var(--surf);border-top:4px solid var(--brand);border-bottom:1px solid var(--bd);padding:20px 0 0;margin-bottom:24px}
.brand-row{display:flex;align-items:center;gap:10px;margin-bottom:8px}
.logo{font-weight:800;font-size:20px;letter-spacing:-.03em;color:var(--brand)}
.partner{font-size:11px;font-weight:600;background:var(--brand-s);color:var(--brand);padding:3px 10px;border-radius:999px}
.hdr h1{margin:0 0 6px;font-size:22px;font-weight:700;letter-spacing:-.02em}
.meta{display:flex;flex-wrap:wrap;gap:8px 18px;font-size:12.5px;color:var(--mut);margin-bottom:16px}
.tabs{display:flex;gap:4px}
.tab{background:none;border:0;border-bottom:2px solid transparent;padding:10px 16px;font:600 13.5px/1 inherit;color:var(--mut);cursor:pointer}
.tab:hover{color:var(--txt)}
.tab[aria-selected="true"]{color:var(--brand);border-bottom-color:var(--brand)}
.card{background:var(--surf);border:1px solid var(--bd);border-radius:var(--r);padding:20px 24px;margin-bottom:20px;box-shadow:0 1px 2px rgba(15,23,42,.04)}
.card h2{margin:0 0 14px;font-size:16px;font-weight:700;color:var(--txt)}
.sec-h{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:14px}
.sec-h h2{margin:0}
.grid2{display:grid;grid-template-columns:repeat(auto-fit,minmax(360px,1fr));gap:20px;margin-bottom:20px}
.grid2 .card{margin-bottom:0}
.kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:12px;margin-bottom:16px}
.kpi{background:var(--alt);border:1px solid var(--bd);border-left:4px solid var(--brand);border-radius:10px;padding:12px 14px}
.kpi .v{font-size:24px;font-weight:800;font-variant-numeric:tabular-nums;line-height:1.15}
.kpi .l{font-size:11.5px;color:var(--mut);margin-top:4px;font-weight:600}
.exec ul{margin:8px 0 0;padding-left:20px}
.exec li{margin:6px 0}
.svg-box,.tbl-wrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:13px}
th,td{text-align:left;padding:9px 10px;border-bottom:1px solid var(--bd);vertical-align:top}
th{background:var(--alt);font-size:11.5px;font-weight:700;text-transform:uppercase;letter-spacing:.03em;color:var(--mut);white-space:nowrap}
tbody tr:hover{background:#F8FAFC}
.sticky-col{position:sticky;left:0;background:var(--surf);z-index:2;box-shadow:2px 0 4px rgba(15,23,42,.05);font-weight:600}
th.sticky-col{background:var(--alt);z-index:3}
.sev{display:inline-flex;align-items:center;padding:2px 9px;border-radius:999px;font-size:11.5px;font-weight:700;white-space:nowrap;border:1px solid transparent}
.sev-critico{background:#FEF2F2;color:#991B1B;border-color:#FECACA}
.sev-alta{background:#FFF7ED;color:#9A3412;border-color:#FED7AA}
.sev-media{background:#FFFBEB;color:#92400E;border-color:#FDE68A}
.sev-baixa{background:#EFF6FF;color:#1E40AF;border-color:#BFDBFE}
.sev-info{background:#F1F5F9;color:#334155;border-color:#CBD5E1}
.sev-ok{background:#F0FDF4;color:#166534;border-color:#BBF7D0}
.controls{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:16px;align-items:center}
.controls input,.controls select{height:36px;padding:0 11px;border:1px solid var(--bd);border-radius:8px;background:var(--surf);color:var(--txt);font:13px inherit}
.controls input{flex:1 1 240px}
.btn{height:36px;padding:0 13px;border:1px solid var(--bd);border-radius:8px;background:var(--surf);color:var(--txt);font:600 12.5px inherit;cursor:pointer}
.btn:hover{background:var(--alt)}
.btn.primary{background:var(--brand);border-color:var(--brand);color:#FFF}
.btn.primary:hover{opacity:.92}
.cat-h{font-size:13px;font-weight:700;color:var(--brand);text-transform:uppercase;letter-spacing:.04em;margin:18px 0 8px;padding-bottom:4px;border-bottom:1px solid var(--bd)}
.acc{border:1px solid var(--bd);border-radius:10px;margin-bottom:8px;overflow:hidden;background:var(--surf)}
.finding-row{border-left:4px solid var(--bd)}
.finding-row.sev-critico{border-left-color:var(--crit);background:var(--surf)}
.finding-row.sev-alta{border-left-color:var(--alta);background:var(--surf)}
.finding-row.sev-media{border-left-color:var(--med);background:var(--surf)}
.finding-row.sev-baixa{border-left-color:var(--baix);background:var(--surf)}
.finding-row.sev-info{border-left-color:var(--info);background:var(--surf)}
.acc-h{width:100%;display:flex;align-items:center;gap:10px;flex-wrap:wrap;text-align:left;background:none;border:0;padding:12px 14px;cursor:pointer;font:inherit;color:var(--txt)}
.acc-h:hover{background:var(--alt)}
.acc-h .tit{font-weight:600;flex:1 1 260px}
.acc-h .fid{font:700 12px ui-monospace,SFMono-Regular,Menlo,monospace;color:var(--mut)}
.acc-b{display:none;padding:16px 18px;border-top:1px solid var(--bd);background:#FCFDFE}
.acc-h[aria-expanded="true"]+.acc-b{display:block}
.callout-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:12px;margin:12px 0}
.callout{background:var(--alt);border:1px solid var(--bd);border-radius:8px;padding:12px 14px}
.fix-box{background:#F0FDF4;border:1px solid #BBF7D0;border-radius:8px;padding:14px 16px;margin:12px 0}
.fix-box h4,.callout h4,.f-blk h4{margin:0 0 6px;font-size:12.5px;text-transform:uppercase;letter-spacing:.03em;color:var(--mut)}
.f-blk{margin:12px 0}
code{font:12px/1.45 ui-monospace,SFMono-Regular,Menlo,monospace;background:#F1F5F9;color:#0F172A;padding:1px 5px;border-radius:4px;border:1px solid #E2E8F0}
.recs-blk{margin:0 0 12px}
.recs-t td{word-break:break-word}
.bar-bg{height:8px;background:#E2E8F0;border-radius:999px;overflow:hidden;min-width:90px;margin-top:4px}
.bar-fill{height:100%;border-radius:999px;background:var(--ok)}
.bar-fill.warn{background:var(--alta)}
.bar-fill.crit{background:var(--crit)}
.hgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:10px;margin:12px 0}
.hnode{border:1px solid var(--bd);border-radius:8px;padding:10px 12px;cursor:pointer;background:var(--surf)}
.hnode.ok{border-left:4px solid var(--ok)}
.hnode.no{border-left:4px solid var(--info)}
.hnode.inc{border-left:4px solid var(--med)}
.hdetail{background:var(--alt);border:1px solid var(--bd);border-radius:8px;padding:12px 14px;margin-top:10px;font-size:13px}
.usage-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
.usage-card{background:var(--alt);border:1px solid var(--bd);border-radius:10px;padding:12px 14px}
.usage-card .p{font-size:12px;color:var(--mut);font-weight:600}
.usage-card .v{font-size:20px;font-weight:800;margin-top:4px;font-variant-numeric:tabular-nums}
.legend{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px;font-size:12.5px}
.muted,.note{font-size:12px;color:var(--mut)}
.ftr{text-align:center;font-size:12px;color:var(--mut);padding:20px 16px 32px;border-top:1px solid var(--bd);margin-top:24px}
a{color:var(--brand);text-decoration:none}
a:hover{text-decoration:underline}
@media print{
  body{background:#FFF;font-size:12px}
  .tabs,.controls,.btn{display:none!important}
  .panel[hidden]{display:block!important}
  .acc-b{display:block!important}
  .card,.acc,tr{break-inside:avoid;box-shadow:none}
  .sticky-col{position:static;box-shadow:none}
}
```

---

## Passo 5 · Validação obrigatória antes de entregar (Gate de Qualidade)

### 5.1 Validação automatizada (Node + `grep` — REPROVA entrega rasa!)
Execute `node --check {pageDir}/data.js {pageDir}/app.js` e rode um script Node carregando `data.js` (`global.window={}; require('{pageDir}/data.js')`) validando **TODOS** os itens abaixo. Se qualquer item falhar, **corrija e rode novamente antes de entregar**:
1. **Schema e cobertura total:** todas as chaves exatas de `window.REPORT` presentes; `boasPraticas.length === 30`; todas as 30 BPs (`BP-01` a `BP-30`) com ao menos 1 entrada em `verificacoes`; `qtdAchados` igual às fichas daquele `bp`.
2. **Gate de profundidade das fichas (`findings[]`):** para CADA ficha, confirmar: `recursos.length >= 1` (objetos `{tipo, nome, detalhe}` válidos, sem ID entre parênteses em `nome`), `oQueE.length >= 100`, `porQueImporta.length >= 100`, `oQueEncontramos.length >= 100`, `impacto.length >= 60`, `comoCorrigir.length >= 150`, `comoValidar.length >= 60`, `evidencias.length >= 2`, `referencias.length >= 1` e `justificativaSeveridade` preenchida.
3. **Gate de profundidade das investigações (`investigacoes[]`):** confirmar que TODO serviço em `apm` com taxa de erro ≥ 5% (ou ≥ 1% com > 100 erros) possui uma `INV` correspondente; que CADA `INV` possui `hipoteses.length >= 3` (todas com `pergunta`, `teste`, `evidencia`, `fonte` e `resultado` preenchidos) e `fluxo.nos.length >= 4`.
4. **Não duplicidade e integridade:** IDs únicos em `findings`; nenhum `INV-*` em `findings`; nenhum par de fichas com mesmo `bp` e mesmo conjunto de `recursos` (`tipo`+`nome`); nenhum par de INVs com mesmo `servico` e mesma causa; totais = soma dos KPIs = `findings.length`; todo achado e INV listado em `verificacoes`; cada `x:{id}`/`inv:{id}` da matriz e cada ID citado em `exec` existe; cada `NV` consta em `naoVerificavel`; stories Watchdog têm `story_key` distintos.
5. **Recálculo independente do score:** recalcular o score em Node e confirmar igualdade entre `maturidade.conta`, achado Info BP-30, `maturidade.exemplo` e CSV.
6. **Ausência de histórico, vazamentos e paridade do template:** `grep` por `'execução anterior'`, `'recoleta'`, `'mudou desde'` e datas diferentes da coleta atual em `data.js`/`index.html`/`app.js`; `grep` do Princípio 9 em `index.html`/`app.js`; `grep` de PII/segredos (tokens, senhas, CPFs, e-mails completos de pessoas, IPs completos de clientes, URLs públicas de dashboard) em `data.js`; se copiado de Page prévia, `diff` de `index.html`/`styles.css`/`app.js` deve ser vazio (na 1ª Page, conferir fidelidade exata ao Passo 4.3).

### 5.2 Validação visual (screenshots com `pageId`)
Capture e inspecione (procurando texto cortado, sobreposição ou data incorreta):
- Topo (confirmar data da coleta atual e `{mcpName}`); `scrollTo: '#mat-sec'`; `scrollTo: '#matriz-sec'`; `scrollTo: '#hosts-sec'`.
- `scrollTo: '#bp-sec'` recolhida e `clicks: ['#bp-acc .acc-h']` expandida.
- `#findings` e primeira ficha expandida dinamicamente usando `findings[0].id` (`clicks: ["[id='{findings[0].id}'] .acc-h"]` — nunca fixe `SYN-001`).
- Quando `investigacoes.length > 0`: `clicks: ['#card-INV-001 .acc-h']` com `scrollTo: '#inv-sec'`.
- `clicks: ['#tab-verificacoes']`; `scrollTo: '#nv-sec'` e rodapé.
- **Build antigo:** se a captura mostrar um `releaseId` antigo ou um seletor existente no DOM der `'matched 0'`, chame `start_sandbox`, salve novamente um arquivo e capture sem cliques. Se persistir, informe o usuário e não publique.

---

## Passo 6 · Publicação e resposta no chat

### Publicação
- Publique **somente** quando o usuário pedir. Primeira publicação: pergunte o público (pasta ou link não listado). Já publicada: `pages get` e `pages publish` com `pageId`, `releaseId` aceito e `expectedVersion`, sem mudar o público. Cada servidor tem seu próprio link.

### Resposta no chat
Breve, em PT-BR, nesta ordem fixa:
1. MCP Server (`{mcpName}`) e link da Page (publicada ou rascunho, com versão).
2. Score da conta (ponderado por hits + nível, 4 pilares, média simples e alerta se 1 serviço concentra > 70% dos hits) e a ação de maior ganho.
3. Achados por severidade e os 3 mais urgentes.
4. Investigações: serviço, Conclusiva/Inconclusiva, causa e o diagrama Mermaid do fluxo do trace.
5. Resultado dos 30 BPs em uma linha e, **só no chat** (quando houver snapshot anterior), o que mudou desde a execução anterior.
6. Itens não verificáveis relevantes e o próximo passo recomendado.
7. Somente se o usuário tiver pedido alteração de template/regra nesta sessão: confirme que o template canônico e esta skill foram sincronizados.
