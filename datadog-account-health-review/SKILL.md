---
name: datadog-account-health-review
description: >-
  Revisão completa de saúde e boas práticas de contas Datadog pela Domy via
  Datadog MCP e GitHub MCP (sem Bits AI nem IA nativa da Datadog), cobrindo
  todas as 30 boas práticas (BP-01 a BP-30), investigações aprofundadas com
  diagramas Mermaid completos (fluxo e árvore de hipóteses) para achados
  Críticos, Altos e anomalias de APM, e score de maturidade por serviço,
  entregue em Grafana Page nativa (React/TypeScript com tema e componentes
  nativos do Grafana em 6 abas dedicadas: Resumo Executivo, Score & Maturidade,
  Investigações, Achados, Cobertura & Infra e Verificações). Use para auditoria
  completa de contas Datadog, Agents/CVEs, segurança, scanners/AAP, monitores,
  SLOs, Watchdog, APM, hosts, consumo, logs, Synthetics, RUM, Kubernetes,
  dashboards ou Software Catalog.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura), GitHub MCP
  Server (para CVEs do Agent e leitura de código), Grafana Pages (runtime
  nativo React/TypeScript) e Node.js para validação automatizada.
metadata:
  author: Domy
  version: "3.1"
  language: pt-BR
---

# Domy · Datadog Account Health Review

Guia completo para auditar contas Datadog em **uma única execução integral** e entregar uma **Grafana Page nativa** (React/TypeScript com componentes e tema nativos do Grafana) individual por MCP Server. Placeholders usam `{nome}`, exceto a tag nativa `<assistant_question type='single'>` no Passo 0.

---

## Regras de Ouro (Execução Completa e Zero Simplificação)

1. **Uma execução avalia TUDO:** após a escolha do MCP Server no Passo 0, execute **todas as fases (Fases 1 a 5)** até a entrega validada, sem pausar para confirmações intermediárias (exceto publicação final se não solicitada).
2. **Proibido pular validações ou simplificar:** todas as **10 categorias**, todas as **30 BPs (BP-01 a BP-30)**, todas as **investigações (`INV`)** elegíveis e **todos os checks de validação (coleta, profundidade, build e screenshots)** devem rodar antes de responder ao usuário.
3. **Proibido `NV` por atalho:** só marque `NV` quando a ferramenta/operação comprovadamente não existir no MCP (`search_datadog_sdk`/lista de ferramentas) ou retornar erro de permissão, registrando a chamada testada e o motivo exato.
4. **Estilização 100% nativa do Grafana Pages:** use o runtime nativo (React/TypeScript com `@grafana/ui` e `GrafanaTheme2`), adaptando-se automaticamente ao tema da instância. **Não** crie `--html` nem customizações de tema/cores da marca Datadog.
5. **Só dados atuais na Page (sem histórico):** cada execução revisa a conta inteira com dados da MESMA coleta. A Page nunca contém `'execução anterior'`, `'recoleta'`, `'mudou desde'` nem datas antigas; o comparativo anterior vai apenas no chat.
6. **Sem IA nativa da Datadog e somente leitura:** NUNCA chame ferramentas contendo `bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `root_cause`, `summary`, `insights` ou Watchdog RCA/Explains (stories do Watchdog são só sinal de entrada). Nenhuma operação de escrita no Datadog ou GitHub.
7. **Rastreabilidade, PT-BR e mascaramento:** PT-BR; datas no fuso do usuário (`dd/mm/aaaa HH:mm`); números pt-BR (`25.116`; `2,4%`). Toda evidência cita `'Datadog MCP ({mcpName}) · {ferramenta}'`, `'GitHub · {repo}'` ou `'Cálculo'`. Contagens são calculadas via Node/`jq`, nunca estimadas. **Mascaramento obrigatório** em qualquer saída: BP-19 nunca grava valor sensível; nunca exibir chaves API/App; e-mails de pessoas apenas antes do `@`; IP de cliente terminado em `.x`; nunca URL pública de dashboard.
8. **Separação de modos:** em auditorias normais esta skill é somente-leitura (não chame `skills update`). Não use sistema de tarefas/checklist.

---

## Passo 0 · Escolha do MCP Server (antes de qualquer coleta)

1. Liste os MCP Servers da Datadog configurados (`mcp search` com intenção `'Datadog'`). Sem servidor: pare e informe.
2. **SEMPRE** pergunte qual MCP Server usar com `<assistant_question type='single'>` listando cada servidor, mesmo se houver apenas um (reutilize se o usuário já respondeu nesta conversa).
3. Não colete nada antes da resposta; use **somente** o servidor escolhido.
4. Guarde `{mcpName}` (nome exato) e `{mcpSlug}` (minúsculas, NFD sem acentos, espaços/símbolos→`-`; ex.: `'Datadog - Producao'` → `'datadog-producao'`).
5. Liste todas as ferramentas do servidor escolhido. Verificação sem ferramenta disponível vira `NV` (`'não há ferramenta no MCP'`).

---

## Passo 1 · Page individual por MCP Server e snapshot em memória

Cada MCP Server tem sua própria Page. Nunca misture servidores.

- **Metadados:** título `'Domy · Datadog Account Health Review · {mcpName}'`; descrição `'Revisão de saúde da conta Datadog ({mcpName}), com fichas detalhadas, investigações com diagramas de hipóteses, score de maturidade e passos de correção.'`; label `mcpServer: '{mcpSlug}'`.
- **Descoberta:** procure via `pages list` (`search = '{mcpName}'`, seguindo `nextCursor`) conferindo o sufixo `'· {mcpName}'`.
  - **Se existir:** reutilize `pageId` e publicação (`pages edit` para manter o link). **Antes de sobrescrever os dados**, leia em memória um resumo leve da execução anterior (data, score/nível, totais por severidade e lista de achados) **exclusivamente para o comparativo no chat**; nunca grave na Page nova. Na 1ª execução, omita o delta.
  - **Se não existir:** crie uma Page nativa com `pages create` (runtime padrão React/TypeScript — **não** use `--html`).
- `{mcpName}` aparece no cabeçalho, rodapé, fontes, nomes dos CSVs e chat.

---

## Fase 1 · Coleta integral em lote (salvar em `/tmp/dd-audit/`)

Antes de iniciar qualquer análise ou montar a Page, colete **todos** os dados brutos da conta e salve em `/tmp/dd-audit/`:
- `/tmp/dd-audit/config.json`: monitores, SLOs, índices de logs, Synthetics, RUM, usuários/roles, chaves API/App, hosts, downtimes, dashboards e Software Catalog.
- `/tmp/dd-audit/apm.json`: serviços APM 7 d (hits, erros, p50/p95/p99 atual vs semana anterior), unified tags, cardinalidade, retenção, propagação, runtime metrics, profiler, erros HTTP, busca de dados sensíveis, scanners/bots/AAP, Watchdog 30 d, logs 7 d, checks/NTP/disco/nuvem/K8s e Estimated Usage.
- `/tmp/dd-audit/github.json`: releases e CVEs de `DataDog/datadog-agent` entre a versão instalada e a última (Security Notes + Upgrade Notes) e leitura de código de repositórios referenciados nas spans.

### Ferramentas, `execute_code` e safeguards obrigatórios
- **Prefira `execute_code`** com `@datadog/datadog-api-client` (múltiplas APIs com `try/catch` por bloco, retornando só campos necessários). Confira operações opcionais com `search_datadog_sdk` no servidor escolhido.
- **Safeguards:** (a) **Somente leitura estrita** — proibido `create*`, `update*`, `delete*`, `mute*`, `unmute*`, `edit*`, `post*`, `put*`, `patch*`; (b) **Rate limit/paginação** — trate HTTP `429` (`X-RateLimit-Reset` ou backoff curto, máx. 3 tentativas) e pagine até o fim com teto seguro (se atingir, registre na verificação).
- **Chamadas testadas e particularidades:**
  - Monitores (BP-01, 02, 03, 20, 21, 22): `v1.MonitorsApi.listMonitors({pageSize:1000})` (traz `options.notifyNoData`, `noDataTimeframe`, `silenced`, `overallState`, `overallStateModified`; `search_datadog_monitors` NÃO traz — use-a só para texto/tags `include_tags:['*']`).
  - SLOs (BP-04): `v1.ServiceLevelObjectivesApi.listSLOs({limit:1000})`. Índices logs (BP-11): `v1.LogsIndexesApi.listLogIndexes()`. Synthetics (BP-12): `v1.SyntheticsApi.listTests()`. RUM (BP-14): `v2.RUMApi.getRUMApplications()`.
  - Usuários (BP-13): `v2.UsersApi.listUsers({pageSize:100, filter:'@'})` (`filter` obrigatório; roles em `included` type `roles` via `relationships.roles.data`; status em `attributes.status`/`disabled`).
  - Chaves API/App (BP-13), Downtimes (BP-20, `v2.DowntimesApi.listDowntimes`), Dashboards (BP-28, `v1.DashboardsApi.listDashboards`): confira via `search_datadog_sdk`; sem operação = `NV`.
  - Hosts (BP-08): `v1.HostsApi.listHosts` (`lastReportedTime`, `up`, `meta.agentVersion`, `tagsBySource`); alternativa: `get_datadog_metric` `system.cpu.idle` by `host` (1 h).
  - Spans: `v2.SpansApi.aggregateSpans`/`listSpansGet` (só indexados; taxa de erro via `v1.MetricsApi.queryMetrics` com `trace.*.hits`/`trace.*.errors`; máx. 10.000 grupos → `limit` baixo e ≤ 2 dimensões).
  - Logs: `v2.LogsApi.aggregateLogs`. Eventos/Watchdog: `v2.EventsApi.listEvents`. Catálogo: `v2.SoftwareCatalogApi.listCatalogEntity`.
  - `aggregate_events`: alertas agrupados por `@monitor.id` (`monitor_id`/`monitor`/`title` voltam vazios); fontes: `*` por `source`.
  - `aggregate_spans`: atributos `@`; valores com espaço/`:`/`/` entre aspas; sem regex nem colchetes em wildcard.
  - `get_datadog_metric`: `datadog.estimated_usage.metrics.custom.by_metric` costuma voltar nulo; fallback total `datadog.estimated_usage.metrics.custom` (máx. 30 d): `< 1.000` = BP-10 OK, senão `NV` para a quebra.
  - `search_datadog_hosts` (SQL): `hostname`, `os`, `agent_version`, `tags->'env'`, `modification_detected_at` (não é o último report).
  - `analyze_datadog_logs`: `SELECT status, count(*) FROM logs GROUP BY status` (`from: now-7d`); vazio = 0 logs.

---

## Fase 2 · Auditoria obrigatória 30/30 BPs e 3 Frentes Prioritárias

Confira **1 a 1** todas as 10 categorias e todas as **30 BPs** antes de prosseguir. Cada BP gera ao menos uma entrada em `verificacoes` (`OK` / `Achado` / `NV` / `Erro`).

### Frentes Prioritárias (profundidade máxima obrigatória)
1. **Segurança (CVEs do Agent, BP-13, BP-19, BP-26):**
   - **CVEs:** ler `get_latest_release`, Security Notes e Upgrade Notes entre a versão instalada e a última em `DataDog/datadog-agent`. Para cada CVE: release que corrige, componente, CVSS/`'—'` e **aplicabilidade real** cruzada com o SO e os checks/componentes ativos nos hosts (`Aplica` / `Condicional` / `Não aplica` + motivo). Sem ler intermediárias = `NV` e não Crítico; CVE aplicável corrigido = **Crítico**.
   - **BP-13:** auditar chaves sem uso > 90 d ou criadas há > 1 ano (**Média**), Admins (> 3 ou > 10% ativos = **Média**), usuários inativos com role Admin (**Alta**), demais inativos (**Baixa**) e SSO/2FA (sem SSO = **Info**). Nunca mostrar valores de chaves.
   - **BP-19:** `@http.url` top 100 e buscas por `*token=*`, `*password=*`, `*senha=*`, `*api_key=*`, `*apikey=*`, `*authorization*`, `*secret*`, e-mails e CPF em `@http.url`, `@http.url_details.queryString`, `@db.statement`, `@error.message`. Classificar tipo de credencial/PII exposta sem jamais gravar o valor (**Alta**: credencial/PII em claro; **Média**: query strings não ofuscadas; 404 de scanner não é achado).
   - **BP-26:** `aggregate_spans` (7 d, top-level HTTP público) por `service`, `@http.client_ip`/`@network.client.ip`, `@http.useragent`, `@http.status_code`, `@http.url_details.port`. IPs > 100 404/403, UAs (`sqlmap`, `nikto`, `nuclei`, `zgrab`, `masscan`, `curl`, `python-requests`, `Go-http-client`, `wpscan`) ou falsos, rotas (`/.env`, `/wp-admin`, `/.git`, `/phpmyadmin`, `/actuator`, `/cgi-bin`), POST multipart raiz boundary fixo; verificar AAP (`@appsec.*`, `_dd.appsec.enabled`, `source:appsec`, `search_datadog_security_signals`). Montar matriz completa `Serviço | IP/User-agent | Requisições 7d | Status | Rotas` (**Alta**: acha 200/5xx, porta interna exposta ou distorce erro; **Média**: público c/ scanner relevante sem AAP; **Baixa**: AAP sem bloqueio; correção `DD_APPSEC_ENABLED=true`, WAF/firewall, fechar portas, rate limit).

2. **Confiabilidade e Alertas (MON, Watchdog, INF, INT):**
   - **Alertas perdidos (obrigatório):** cruzar `MonitorsApi.listMonitors` com `listUsers` e com `aggregate_events` `source:alert` (7 d) para **quantificar exatamente quantos alertas dispararam nos últimos 7 d** em monitores sem destinatário ou que notificam apenas usuários desativados (**Alta**).
   - **Cobertura por serviço:** listar **100%** dos serviços de produção com tráfego e verificar cobertura de erro (`trace.*.errors`, razão `trace.*.hits`, APM error rate) e latência (`trace.*.duration`, p95/p99, APM latency). Monitores em No Data, sem destinatário ou silenciados não contam. UM achado com tabela `Serviço | Erro | Latência | Monitores` (**Alta**: prod sem erro; **Média**: só sem latência; **Baixa**: sem tráfego relevante).
   - **Disco > 85% (BP-22):** além do máximo 7 d (`system.disk.in_use`), coletar série 7 d/30 d para **projetar tendência de crescimento e risco de saturação** quando disco > 85% (**Alta**: > 85% sem monitor; **Média**: prod sem monitor de disco; **Baixa**: só limite fixo sem `forecast(`).
   - **Watchdog (30 d):** `search_datadog_events` `source:watchdog` deduplicado por `story_key` (link `/watchdog/story/{storyKey}`); um achado por serviço (**Alta**: ongoing `env:prod` ou ≥ 3 stories; **Média**: demais).
   - **BP-01** (`notifyNoData` falso/ausente em prod = **Média**), **BP-02** (> 20 transições 7 d ou Alert/Warn `overallStateModified` > 7 d = **Média**), **BP-03** (sem tags `service`/`team`/`env`, @-handle, runbook ou variáveis = **Baixa**), **BP-04** (SLOs: budget < 0% = **Alta**; prod sem SLO = **Média**; sem burn rate = **Baixa**), **BP-08** (hosts sem reportar: prod > 1 h = **Alta**; outros = **Média**; > 30 d = **Baixa**), **BP-20** (mutes/downtimes 90 d: prod/amplo sem fim = **Alta**; > 30 d = **Média**; recorrente sem dono = **Baixa**), **BP-21** (SPOF: crítico c/ pessoa > 50% ou todos desativados = **Alta**; prod só 1 pessoa = **Média**; crítico sem on-call = **Baixa**), **BP-24** (Agent checks 24 h / eventos 7 d: check crítico erro prod > 1 h = **Alta**; > 5 falhas 7 d ou > 3 reinícios = **Média**; integração sem métricas 24 h = **Baixa**; sem dado = `NV`), **BP-25** (`ntp.offset` 24 h: > 60 s prod = **Alta**; 1–60 s = **Média**; < 1 s = `OK`; sem métrica = **Baixa**), **INT** (coletores parados via No Data ligados a BP-24).

3. **Performance e Erros APM:**
   - Coletar por serviço: hits, erros, taxa de erro (7 d), **p50/p95/p99 atual comparado à semana anterior**, top endpoints ofensores, tags `env`/`service`/`version`. Sinalizar sem `version`, nome genérico, erro relevante ou regressão de latência.
   - **BP-05** (Unified tags: `env` em spans/hosts/containers/logs/Synthetics; **Média**; tabela `Fonte | Valores de env | Sem tag`), **BP-06** (`CARDINALITY` `resource_name` 7 d > 500 ou rotas c/ IDs = **Média**), **BP-07** (`ingested_spans` vs `indexed_spans`: < 0,1% c/ erro, > 50% ou sem retention filter de erros = **Média**; sem dado = `NV`), **BP-15** (propagação `client`/`producer`, 3–5 traces: quebrado/>80% 1 serviço/estilos distintos = **Média**; `DD_TRACE_PROPAGATION_STYLE=datadog,tracecontext`), **BP-16** (runtime metrics 24 h = **Baixa** ou **Média** c/ latência/INV; `DD_RUNTIME_METRICS_ENABLED=true`), **BP-17** (profiler = **Baixa** ou **Média** c/ latência Inconclusiva; sem atribuição = `NV`; `DD_PROFILING_ENABLED=true`), **BP-18** (5xx `status:ok`, 4xx exceto 429 como error > 1% ou > 100 spans, erro sem `@error.type`/`@error.message` = **Média**; `DD_TRACE_HTTP_SERVER_ERROR_STATUSES=500-599`), **BP-23** (deploys 30 d = **Baixa** ou **Média** c/ hipótese Inconclusiva; `DD_VERSION` e `datadog-ci`).

### Demais categorias (também obrigatórias em toda execução)
- **INF adicional:** hosts sem `env`; `datadog.estimated_usage.hosts` (máx. mês) × inventário; tabela `hosts[]` completa (`host`, `env`, `agent`, `checks`, `ntp`, `disco`, `discoPct`, `monDisco`); **BP-09** (Kubernetes: Cluster Agent, kube-state-metrics, tags, `datadog.orchestrator.*`; sem K8s = `OK`); **BP-27** (Tags de nuvem `aws.*`/`gcp.*`/`azure.*`: bancos/balanceadores prod sem `env`/`service` = **Média**; > 20% sem `env` = **Baixa**; sem nuvem = `OK`).
- **COR:** **Trace↔Logs** (`analyze_datadog_logs` 7 d; 0 logs = UM achado `'APM sem logs no Datadog'` **Média**; c/ logs = `%` `@dd.trace_id:*`/serviço); **Trace↔DBM** (SEMPRE `NV` `'não há ferramenta de DBM no MCP'` com tabela `Serviço | Banco | Host | Spans 7d` em `naoVerificavel`, recomendar `DD_DBM_PROPAGATION_MODE=full`, sem achado); **APM↔Código** (`@git.repository_url:*`/`@git.repository.id:*`/serviço; UM achado **Baixa** ou **Média** c/ erro alto; `DD_GIT_REPOSITORY_URL`, `DD_GIT_COMMIT_SHA`).
- **SYN (BP-12):** `listTests` × domínios públicos das spans (**Alta**: público sem teste ativo; **Média**: pausado/falhando > 24 h; **Baixa**: 1 location ou sem destinatário).
- **RUM (BP-14):** aplicações, `datadog.estimated_usage.rum.sessions`, `@_dd.origin:rum` (**Média**: sem spans correlacionadas ou Session Replay `allow`; **Baixa**: sem `version`/`env`).
- **USO:** Estimated Usage por produto (sem contrato = **Info** `'excedente não avaliado'`); **BP-10** (custom metrics > 1.000 séries/alta cardinalidade = **Média**, fallback total); **BP-11** (logs debug/health > 30% ou índice sem quota/exclusão = **Média**).
- **GOV:** **BP-28** (dashboards: público c/ dados internos = **Média**; abandonados/duplicados/sem tags/autor inexistente/widgets sem dado até 20/prod sem dashboard = **Baixa**); **BP-29** (Software Catalog: prod sem entidade ou sem `tier` = **Média**; completude < 60% = **Baixa**; `entity.datadog.yaml` v3); **BP-30** (Score de maturidade **Info**).

### Conferência 30/30 BPs (obrigatório verificar TODAS)
`BP-01` (MON) · `BP-02` (MON) · `BP-03` (MON) · `BP-04` (MON) · `BP-05` (APM) · `BP-06` (APM) · `BP-07` (APM) · `BP-08` (INF) · `BP-09` (INF) · `BP-10` (USO) · `BP-11` (USO) · `BP-12` (SYN) · `BP-13` (SEC) · `BP-14` (RUM) · `BP-15` (APM) · `BP-16` (APM) · `BP-17` (APM) · `BP-18` (APM) · `BP-19` (APM) · `BP-20` (MON) · `BP-21` (MON) · `BP-22` (MON) · `BP-23` (MON) · `BP-24` (INF) · `BP-25` (INF) · `BP-26` (SEC) · `BP-27` (INF) · `BP-28` (GOV) · `BP-29` (GOV) · `BP-30` (GOV).

---

## Fase 3 · Investigações Aprofundadas (`INV`) e Diagramas de Hipóteses

**SEMPRE realize investigação aprofundada dos itens encontrados.**

### Gatilho expandido e priorização (teto de 8 INVs)
- Dispare `INV` obrigatoriamente para:
  1. **Todos os achados Críticos**;
  2. **Todo serviço APM** com taxa de erro ≥ 5% (ou ≥ 1% c/ > 100 erros em 7 d), p95/p99 +50% vs semana anterior ou p95 > 1 s HTTP, ou story Watchdog de erro/latência;
  3. **Todos os achados Altos** (Segurança, Confiabilidade/Alertas, Infra, Synthetics);
  4. Qualquer problema novo descoberto por hipótese de outra INV.
- **Teto e priorização:** para manter profundidade máxima, execute até **8 INVs** priorizando nesta ordem: `1º Críticos → 2º APM prod (erro/latência/Watchdog) → 3º Segurança Altos → 4º Confiabilidade/Alertas Altos`. Achados Altos excedentes mantêm ficha completa com análise de causa raiz embutida. Nunca duplique recurso/serviço + mesma causa; numere `INV-001` em diante por severidade.

### Duas trilhas de investigação (sem IA da Datadog)
1. **Trilha APM (serviços/erro/latência/Watchdog):**
   - (1) Sintoma quantificado + linha do tempo (`aggregate_spans` `interval`) + comparação com semana anterior;
   - (2) Recorte por `resource_name`, `@http.status_code`, `@error.type`, `@error.message`, `env`, `host`, `version`, `@http.url_details.{path,port}`, `@http.client_ip`, `@http.useragent`, `@appsec.*`;
   - (3) **3 a 5 traces reais** via `get_datadog_trace`: identificar root span, caminho crítico, spans com erro, maior duração e padrões **N+1 / chamadas repetidas agrupadas** (ex.: `'12× mongodb.query'`), gerando `fluxo.nos` (≥ 4 nós reais);
   - (4) **3 a 6 hipóteses efetivamente testadas** (pergunta, teste com ferramenta/query/janela, evidência numérica DESTA coleta, fonte e resultado **Confirmada / Descartada / Inconclusiva**), registrando cada teste em `verificacoes`;
   - (5) Inspeção de código via GitHub MCP no commit de `git.repository_url`/`git.repository.id` (sem acesso = `NV` + motivo);
   - (6) Conclusão: **Conclusiva** (1 confirmada com evidência direta e concorrentes descartadas) ou **Inconclusiva**, confiança, causa raiz, o que falta e ações.
2. **Trilha Infra / Segurança / Alertas (CVEs, BP-13, BP-19, BP-26, SPOF/Alertas, Disco > 85%, Checks, NTP, SLOs, Hosts, Synthetics):**
   - (1) Quantificação do risco + linha do tempo/frequência (quando iniciou, recorrência, ativos impactados);
   - (2) **Cruzamento aprofundado de evidências** conforme o tema: aplicabilidade real de CVE nos checks/SO dos hosts; contagem real de disparos perdidos em `source:alert` (7 d) para monitores sem destinatário/desativados; curva de crescimento de disco 7 d/30 d e estimativa de saturação; IPs, rotas 200/5xx e impacto real de scanners na taxa de erro;
   - (3) **3 a 5 hipóteses efetivamente testadas** com queries/ferramentas reais desta coleta (mesmo rigor da Trilha APM), registrando cada teste em `verificacoes`;
   - (4) Conclusão (**Conclusiva** / **Inconclusiva**), confiança, causa raiz, o que falta e plano de ação priorizado.

### Diagramas Mermaid obrigatórios em TODA investigação
- **Renderização na Page:** utilize a biblioteca `mermaid` (`mermaid.initialize` sincronizada ao tema Light/Dark ativo de `GrafanaTheme2` e `mermaid.render()` em container limpo com scroll horizontal e botão `'Copiar Mermaid'`). **Fallback seguro:** somente se o sandbox impedir instalar `mermaid`, renderize um diagrama SVG estruturado equivalente (mesmos nós, setas e cores semânticas) + botão `'Copiar código Mermaid'` — **nunca** exiba texto cru de Mermaid ou mensagem de erro na Page.
- **Dois diagramas Mermaid completos por INV (tanto na Page quanto no chat):**
  1. **Fluxo Completo da Investigação / Trace (`flowchart LR` ou `sequenceDiagram`):** na Trilha APM, mostre cliente → root span → serviços/bancos a jusante, chamadas repetidas N+1 agrupadas (`12× mongodb.query`), latência/status em cada nó, destaque semântico para erros e gargalos até o desfecho; na Trilha Infra/Segurança/Alertas, mostre a cadeia causal completa (`Origem/Evento → Componentes/Ativos afetados → Barreira ausente/falha → Impacto operacional`).
  2. **Árvore Completa de Hipóteses (`flowchart TD`):** `Sintoma/Achado Quantificado → H1..Hn` (nós com ID, título, status colorido `Confirmada` / `Descartada` / `Inconclusiva` e evidência numérica curta) `→ Causa Raiz → Ações`. Logo abaixo dos diagramas, exiba os **cards detalhados de cada hipótese** (pergunta, ferramenta/query completa em bloco monospace, evidência numérica, fonte e veredito).

---

## Fase 4 · Consolidação, Qualidade das Fichas, Score BP-30 e Gate Node

### 4.1 Não duplicidade, recursos e severidades
- **Não duplicidade:** cada problema gera UMA ficha `{CAT}-{NNN}` na categoria da causa (scanner=`SEC`, falta de monitor=`MON`, falta de logs=`COR`). Uma BP gera ≤ 1 achado por problema; múltiplos recursos viram linhas da tabela de `'Recursos relacionados'`. INVs vivem na seção `'Investigações'`; a ficha de origem referencia `investigacao: 'INV-NNN'` e a INV cita o achado se já existir ficha.
- **Recursos relacionados (`recursos[]`):** sempre array de `{tipo, nome, detalhe}` exibido em **tabela** (nunca chips). `tipo`: `Serviço` · `Host` · `Monitor` · `Teste Synthetics` · `Dashboard` · `Aplicação RUM` · `IP / endpoint` · `Rota` · `Componente` · `Conta`. `nome` completo (IP cliente `.x`, nunca ID entre parênteses). `detalhe`: ID público/env/porta/versão/estado ou `'—'`. Liste todos os afetados (se > 50, principais por impacto + linha resumo com total exato).
- **Severidades (prazos e critérios):**
  - **Crítico (≤ 7 d):** segurança explorável, Agent com CVE aplicável corrigido em release posterior ou perda de visibilidade em produção.
  - **Alta (≤ 30 d):** impacto em disponibilidade, alertas sem entrega/perdidos, erro alto em produção, prod sem monitor de erro, Watchdog ongoing em prod, host prod sem reportar, SLO < 0%, site público sem Synthetics, credencial/PII em claro, usuário inativo Admin, mute sem fim em prod, SPOF crítico, disco > 85% sem monitor, check crítico em erro, NTP > 60 s, scanner achando 200/5xx ou porta interna.
  - **Média (≤ 90 d):** reduz análise ou gera ruído/custo, correlação ausente, traces quebrados, erros HTTP mal classificados, mutes > 30 d, alerta para 1 pessoa, prod sem monitor de disco, checks intermitentes, NTP 1–60 s, scanner sem AAP, nuvem sem tags, dashboard público interno, fora do catálogo, chaves > 90 d/> 1 ano, Admins em excesso.
  - **Baixa (Próximo ciclo):** higiene, instrumentação complementar, deploys sem evento, disco sem forecast, integração sem métricas, NTP off, AAP sem bloqueio, dashboards abandonados, catálogo < 60%, Synthetics 1 location, inativos comuns.
  - **Info (—):** contexto (score BP-30, excedente sem contrato, ausência de SSO).

### 4.2 Profundidade mínima obrigatória por ficha (`findings[]`)
Cada ficha DEVE ser redigida em PT-BR consultivo completo (proibido resumo de 1 linha):
- `id` (`{CAT}-{NNN}`), `categoria`, `severidade`, `bp` (quando houver), `titulo` (fato objetivo + número real), `justificativaSeveridade` (1 frase ligando critério e números).
- `recursos`: ≥ 1 objeto `{tipo, nome, detalhe}` completo.
- `oQueE`: conceito e boa prática para gestores e engenheiros (**2–3 frases, ≥ 100 chars**).
- `porQueImporta`: risco operacional, de segurança, disponibilidade ou custo (**2–3 frases, ≥ 100 chars**).
- `oQueEncontramos`: diagnóstico desta conta com **números exatos**, nomes de recursos e janela (**≥ 2 frases, ≥ 100 chars**).
- `evidencias`: **≥ 2 linhas** `[{rotulo, valor, fonte}]` com dados reais desta coleta (+ blocos ricos `cves`, `watchdog`, `cobertura`, `grafico:'apm'`, `investigacao` sempre que aplicável).
- `impacto`: consequência prática concreta (**≥ 60 chars**).
- `comoCorrigir`: **≥ 3 passos numerados e acionáveis**, com comandos, variáveis `DD_*`, YAML ou queries prontos em código (**≥ 150 chars**).
- `comoValidar`: verificação objetiva na Datadog para confirmar a correção (**≥ 60 chars**).
- `referencias`: **≥ 1 link oficial** (`docs.datadoghq.com` ou `github.com/DataDog/datadog-agent`).

### 4.3 Score de maturidade (BP-30)
- **Fórmula:** `0–100` por serviço APM com tráfego: `Math.round(100 × soma pesos ✓ ÷ soma pesos aplicáveis)` (`NV`/`'—'` fora do denominador).
- **18 critérios (`CRIT`, 100 pts):** **Sinais (35):** Unified tags 5 (BP-05), Logs↔Trace 10 (COR), Runtime 5 (BP-16), Profiler 5 (BP-17), Propagação 5 (BP-15), RUM↔APM 5 (BP-14, só frontend). **Alertas (35):** Monitor erro 10 + latência 5 (MON), SLO 5 (BP-04), On-call/equipe 5 (BP-21), No Data/mutes 5 (BP-01+20), Synthetics 5 (BP-12, só público). **Qualidade (15):** Erros HTTP 5 (BP-18, só HTTP), Cardinalidade 5 (BP-06), Sem dados sensíveis 5 (BP-19). **Governança (15):** Catálogo 5 (BP-29), Repositório 5 (COR), Deploys 5 (BP-23).
- **Casos de borda:** 0 monitores = `✗` em No Data/mutes; serviço não-HTTP = `'—'` em Erros HTTP; 0 logs no Datadog = `✗` em Logs↔Trace.
- **Conta e transparência:** `conta` = média ponderada pelos hits 7 d (oficial); `mediaSimples` = média aritmética dos serviços; `concentracaoHits` = `{servico, pct, alerta}` (`alerta: true` se 1 serviço > 70% dos hits).
- **Níveis:** `0–39` Inicial · `40–59` Básico · `60–79` Intermediário · `80–100` Avançado.
- **Dados gerados:** `servicos[].acoes` (top 3 `✗` c/ ganho e achado), `criterios` (tabela `CRIT` completa), `plano` (simulação cumulativa ponderada `[{passo, acao, achado, scoreConta, nivel}]`), `exemplo` real da coleta (`'{servico}: X de Y pontos aplicáveis = Z ({nivel})'`), e UM achado Info em GOV `'Maturidade de observabilidade: {score}/100 ({nivel})'` (`bp:'BP-30'`, `ferramenta:'Cálculo'`).

### 4.4 Gate determinístico em Node (BLOQUEIA entrega se falhar!)
Consolide os dados da auditoria em `/tmp/dd-audit/report.json` e rode um script Node validando **100% dos critérios abaixo**. Se qualquer verificação falhar, **corrija, re-colete o que faltou e reexecute o Gate antes de avançar para a Page**:
1. **Cobertura 30/30:** `boasPraticas.length === 30`; todas as 30 BPs (`BP-01`..`BP-30`) presentes em `verificacoes`; `qtdAchados` exato por BP; todo `NV` possui justificativa real e consta em `naoVerificavel`.
2. **Profundidade das fichas:** toda ficha em `findings` cumpre todos os mínimos de 4.2 (`oQueE >= 100`, `porQueImporta >= 100`, `oQueEncontramos >= 100`, `impacto >= 60`, `comoCorrigir >= 150`, `comoValidar >= 60`, `evidencias.length >= 2`, `referencias.length >= 1`, `recursos.length >= 1` no formato `{tipo, nome, detalhe}`).
3. **Investigações e diagramas Mermaid:** todo achado Crítico e todo serviço APM elegível (mais Altos priorizados até o teto de 8) possui `INV` correspondente; toda `INV` tem `hipoteses.length >= 3` (todas com `pergunta`, `teste`, `evidencia`, `fonte`, `resultado`), código Mermaid válido para o **fluxo completo da investigação** (`mermaidFluxo`) e para a **árvore de hipóteses** (`mermaidHipoteses`); toda `INV` de Trilha APM tem `fluxo.nos.length >= 4` (3–5 traces reais analisados).
4. **Integridade, não duplicidade e score:** IDs únicos em `findings`; sem `INV-*` em `findings`; sem duplicação `bp`+`recursos` nem INV `servico/alvo`+causa; totais=KPIs=`findings.length`; todo ID citado em `exec` e `matriz` existe; Watchdog = `story_key` distintos; recálculo independente do score confirma igualdade com achado BP-30, `exemplo` e `plano`.
5. **Higiene e privacidade:** `grep` negativo para `'execução anterior'`, `'recoleta'`, `'mudou desde'`, datas antigas, tokens, senhas, CPFs, e-mails completos de pessoas, IPs completos de clientes e URLs públicas de dashboard.

---

## Fase 5 · Construção da Grafana Page Nativa (6 Abas), QA Visual e Entrega

### 5.1 Padrão visual editorial nativo (`@grafana/ui` + `GrafanaTheme2`, sem tema Datadog)
A Page deve ter acabamento de relatório executivo limpo usando **exclusivamente** componentes e tokens de `GrafanaTheme2` (adaptando-se perfeitamente a Light e Dark Mode do Grafana, sem cores de marca Datadog):
- **Layout e respiro:** container centralizado (`max-width: 1320px; margin: 0 auto; padding: 24px`), cards com `padding: 20px 24px`, `border-radius: theme.shape.radius.default`, borda `1px solid theme.colors.border.weak`, superfícies em camadas (`background.canvas` → `background.primary` → `background.secondary`) e `gap: 16–24px` entre blocos (nunca amontoe seções sem espaçamento).
- **Tipografia e números:** hierarquia nítida (`h1` 24px bold, `h2` 18px bold, rótulos de bloco 12px uppercase semibold em `text.secondary`); aplique `font-variant-numeric: tabular-nums` em **todos** os KPIs, badges numéricos, scores e colunas numéricas de tabela; use fonte monospace para IDs (`SEC-001`, `INV-001`), comandos e queries.
- **Cores semânticas e contraste:** use apenas tokens semânticos do `GrafanaTheme2` (`error`, `warning`, `info`, `success`, `secondary`) em **badges suaves de alto contraste** (fundo tintado com opacidade baixa + borda sutil + texto escuro no Light / claro no Dark — nunca texto amarelo puro ilegível).
- **Tabelas e controles:** tabelas com cabeçalho em `background.secondary` uppercase discreto, hover sutil na linha, alinhamento de números à direita, `word-break: break-word` seguro e `overflow-x: auto`. Todos os botões, filtros e campos devem usar `@grafana/ui` (`Button` com variantes `primary`/`secondary` e ícones, `Input`, `Select`, `TabsBar`/`Tab`, `Collapse`) — **proibido `button` ou `select` HTML cru sem estilização**.
- **Gráficos:** use **Recharts** (instalando se disponível, com fallback para SVG nativo limpo se o sandbox restringir rede), sempre com cores semânticas do `GrafanaTheme2`, tooltips interativos, legendas claras e rótulos sem corte.
- **Cabeçalho global + 6 Abas com contadores + Navegação cruzada:**
  - Cabeçalho: `'Domy · Datadog Account Health Review · {mcpName}'`, metadados (conta, MCP Server, data da coleta, `'Elaborado pela Domy'`) e botão `'Imprimir / PDF'` (`@grafana/ui Button`).
  - `TabsBar` nativa com **6 abas dedicadas e contadores**: `Resumo Executivo` | `Score & Maturidade` | `Investigações (N)` | `Achados (N)` | `Cobertura & Infra` | `Verificações (N)`.
  - **Navegação cruzada obrigatória:** clicar em um KPI de severidade na Aba 1, em um risco executivo, em uma ação do Plano na Aba 2, em uma falha `✗` da Matriz ou em um BP troca automaticamente para a aba alvo, aplica o filtro correspondente e rola/expande o item.
  - **Impressão/PDF (`@media print`):** exibe todas as 6 abas em sequência, expande todos os acordeões/fichas/INVs, oculta barra de abas/filtros/botões e aplica `break-inside: avoid` em cards, gráficos e tabelas.

### 5.2 Composição detalhada das 6 Abas dedicadas

1. **Aba 1 · Resumo Executivo (seção dedicada):**
   - **Banner de Classificação Geral:** Score Oficial da conta + Nível, classificação de risco geral, cobertura das BPs (`30/30`), total de achados e contagem de INVs (`Conclusivas` / `Inconclusivas`).
   - **Faixa de 5 Cards KPI de Severidade clicáveis** (`Crítico`, `Alta`, `Média`, `Baixa`, `Info`): contagem grande em `tabular-nums`, percentual do total, prazo SLA (`≤ 7 d`, `≤ 30 d`, `≤ 90 d`, `Próximo ciclo`, `—`) e barra visual de proporção; clicar abre a Aba `Achados` já filtrada pela severidade.
   - **Grid 2 colunas de Gráficos:** (esq.) Donut `'Distribuição de Achados por Severidade'` com total central + legenda com contagem e `%`; (dir.) Barras horizontais empilhadas `'Achados por Categoria × Severidade'` ordenadas por criticidade.
   - **Principais Riscos Executivos:** 4 a 6 cards numerados com badge suave de severidade, números reais da coleta e link clicável que abre a ficha/INV correspondente.
   - **Rodapé da aba (`Collapse` recolhido por padrão):** `'Sobre, Metodologia e Classificação de Severidades (SLA)'` contendo objetivo, escopo, janelas, tabela completa de severidades/prazos e legenda das categorias.

2. **Aba 2 · Score & Maturidade (seção dedicada):**
   - **Painel Principal 2 colunas:** (esq.) Gauge/Radial grande do Score Oficial (ponderado por hits 7 d) + badge do Nível + card complementar `'Média Simples dos Serviços'` + banner de alerta visual quando `concentracaoHits.alerta === true` (> 70% dos hits em um único serviço); (dir.) **4 Cards/Barras de Pilares** (`Sinais 35%`, `Alertas 35%`, `Qualidade 15%`, `Governança 15%`).
   - **Bloco `"Como funciona o sistema de pontuação"` (SEMPRE visível):**
     - Fórmula clara (`score = 100 × pesos ✓ ÷ pesos aplicáveis`; `NV`/`'—'` fora do denominador; ponderação por hits 7 d);
     - **Régua horizontal visual dos 4 níveis** (`0–39 Inicial` · `40–59 Básico` · `60–79 Intermediário` · `80–100 Avançado`) destacando o nível atual da conta;
     - **Tabela estruturada dos 18 critérios (`CRIT`) agrupada por pilar** (`Critério | Origem (BP) | Peso | Regra de N/A`);
     - **Card de Exemplo Real desta coleta** (`maturidade.exemplo`, passo a passo do cálculo de um serviço real).
   - **Bloco `"Plano para o próximo nível"`:** gráfico visual de progressão cumulativa (`Score atual → +ação 1 → +ação 2 → Próximo nível`) + tabela de simulação (`# | Ação | Achado | Score da conta | Nível`) com links clicáveis para cada ficha.
   - **Ranking de Maturidade por Serviço:** tabela ordenada do menor para o maior (`Serviço | Score | Nível | 4 Pilares | Top 3 Ações com ganho`) + botão `'Exportar maturidade (CSV)'`.

3. **Aba 3 · Investigações (`INV` com diagramas Mermaid completos):**
   - Faixa de resumo no topo (`X INVs · Y Conclusivas · Z Inconclusivas`).
   - Cards expansíveis por `INV`, com a **1ª INV (mais crítica) já aberta por padrão**.
   - Cabeçalho do card: ID monospace (`INV-001`), badge da trilha (`Trilha APM` / `Trilha Infra-Sec`), badge `Conclusiva`/`Inconclusiva`, confiança, alvo/serviço e causa raiz destacada.
   - Corpo da INV aberta:
     - **2 Diagramas Mermaid completos** renderizados via `mermaid` (ou fallback SVG estruturado equivalente) com scroll horizontal limpo e botão `'Copiar Mermaid'`: **(a) Fluxo Completo da Investigação / Trace** e **(b) Árvore Completa de Hipóteses**;
     - **Grid de cards detalhados das hipóteses** (`H1..Hn`) com badge semântico (`Confirmada`/`Descartada`/`Inconclusiva`), pergunta, ferramenta e query completa em bloco monospace, evidência numérica desta coleta e fonte;
     - **Caixa destacada `'Conclusão, O que falta e Próximas Ações'`** + link para a ficha de origem.

4. **Aba 4 · Achados (Fichas com layout em 5 zonas visuais):**
   - **Barra de controles polida:** **pills clicáveis de severidade** com contadores, **toggle de agrupamento** (`Por Severidade` | `Por Categoria`), busca com ícone (título/ID/BP/recursos), selects `@grafana/ui` de Categoria e BP, e botões `@grafana/ui` (`Expandir tudo`, `Recolher tudo`, `Exportar achados (CSV)`).
   - **Cabeçalho da ficha:** faixa lateral esquerda (`4px`) na cor semântica da severidade, ID monospace (`SEC-001`), badge suave de severidade, tag BP (`BP-26`), título em negrito, metadados à direita (`N recurso(s)`, prazo SLA) e chevron.
   - **Anatomia interna da ficha expandida (5 zonas visuais claras — proibido bloco corrido de texto):**
     1. **Zona 1 · Diagnóstico & Impacto (callout 2 colunas):** card esquerdo `'O que encontramos'` (números destacados) + card direito `'Impacto'` (fundo suavemente tintado pela severidade) + faixa discreta `'Justificativa da severidade e prazo'`;
     2. **Zona 2 · Recursos relacionados:** tabela limpa (`# | Tipo | Nome | Detalhe`, badge de tipo, nunca chips);
     3. **Zona 3 · Plano de Correção & Validação:** caixa destacada `'Como corrigir'` com passos numerados e blocos de comando monospace com **botão `'Copiar'`** (feedback `'Copiado!'`) + bloco objetivo `'Como validar'`;
     4. **Zona 4 · Evidências & Dados Técnicos:** tabela limpa `Evidência | Valor | Fonte` + sub-tabelas ricas quando aplicável (`CVEs`, `Watchdog`, `Cobertura`, gráfico comparativo APM, botão link direto para a `INV` correspondente);
     5. **Zona 5 · Contexto & Referências (rodapé discreto da ficha):** `'O que é'` + `'Por que importa'` em 2 colunas com tipografia secundária + links externos clicáveis (`docs.datadoghq.com` / GitHub).

5. **Aba 5 · Cobertura & Infra:**
   - **Matriz de cobertura por serviço (18 colunas):** cabeçalho agrupado em 2 níveis por pilar, coluna `Serviço` sticky à esquerda, células compactas com tooltip e filtro rápido `'Só falhas (✗)'`.
   - **Saúde dos hosts:** resumo no topo (`'N hosts · X com alerta'`) + toggle `'Só hosts com alerta'`, tabela com barra visual de uso de disco (`< 70%` verde, `70–85%` âmbar, `> 85%` vermelho) e status de Agent/Checks/NTP/Monitor.
   - **Boas práticas (30/30):** `Collapse` recolhido por padrão com resumo `'N OK · N com achado · N NV · N Erro'` e tabela linkando para `Verificações` filtradas por BP.
   - **Panorama de consumo do mês (estimado):** grid de cards de Estimated Usage com nota de margem (10–20%).
   - **Não verificável via MCP:** lista com motivo + tabela DBM.

6. **Aba 6 · Verificações realizadas:** KPIs por resultado (`OK`/`Achado`/`NV`/`Erro`), busca, filtros `@grafana/ui` (Categoria, BP, Resultado), botão `'Exportar verificações (CSV)'` e tabela expansível (`ID | Categoria | BP | Verificação | Ferramenta | Resultado | Achados` + parâmetros e resumo).

- **Rodapé global:** `'Relatório elaborado pela Domy · suporte.datadog@domy.tec.br · Gerado por Grafana Assistant · Fontes: Datadog MCP ({mcpName}) / GitHub DataDog/datadog-agent · Sem uso de Bits AI'`.
- **CSVs:** `achados-{mcpSlug}-{aaaammdd}.csv`, `verificacoes-{mcpSlug}-{aaaammdd}.csv`, `maturidade-{mcpSlug}-{aaaammdd}.csv`.

### 5.3 Build e QA visual obrigatório nas 6 Abas (screenshots com `pageId`)
1. **Build limpo:** compile e confirme zero erros de TypeScript/bundler antes de capturar telas.
2. **Screenshots obrigatórios de TODAS as 6 abas com `pageId`:**
   - **Aba 1 (`Resumo Executivo`):** banner de classificação, 5 KPIs clicáveis, Donut + Barras empilhadas e Principais Riscos;
   - **Aba 2 (`Score & Maturidade`):** Gauge + 4 pilares, bloco `'Como funciona o sistema de pontuação'` (régua + tabela `CRIT` + exemplo), gráfico/tabela do Plano e ranking por serviço;
   - **Aba 3 (`Investigações`):** 1ª INV aberta confirmando **ambos os diagramas Mermaid renderizados** (sem texto cru ou erro) e cards das hipóteses;
   - **Aba 4 (`Achados`):** pills de severidade, agrupamento e **1ª ficha expandida dinamicamente** confirmando as 5 zonas visuais, tabela de recursos e botão `'Copiar'`;
   - **Aba 5 (`Cobertura & Infra`):** Matriz sticky, Saúde dos hosts com barras de disco e Boas práticas;
   - **Aba 6 (`Verificações`):** KPIs, filtros, tabela e rodapé.
3. **Correção antes de entregar:** se qualquer screenshot mostrar texto cortado, tabela estourando largura, badge ilegível, botão sem estilo, excesso de espaço morto ou diagrama Mermaid quebrado/vazio, **corrija o código React/estilo e recapture antes de responder**. Em caso de build antigo (`releaseId` antigo ou seletor válido não encontrado), reinicie o sandbox (`start_sandbox`), salve novamente e recapture; persistindo, informe o usuário e não publique.

### 5.4 Publicação e resposta no chat
- **Publicação:** somente quando o usuário pedir. 1ª vez: pergunte o público (pasta ou link não listado). Já publicada: `pages get` + `pages publish` (`pageId`, `releaseId` aceito, `expectedVersion`), mantendo o público.
- **Resposta no chat** (breve, em PT-BR, nesta ordem fixa):
  1. MCP Server (`{mcpName}`) e link da Page (publicada ou rascunho, com versão).
  2. **Comprovação do Gate:** `'30/30 BPs verificadas · {qtdInv}/{gatilhos} INVs executadas · {qtdFindings} fichas validadas · build + QA visual nas 6 abas OK'`.
  3. Score da conta (ponderado por hits + nível, 4 pilares, média simples, alerta de concentração > 70% se aplicável) e ação de maior ganho.
  4. Achados por severidade e os 3 mais urgentes.
  5. Investigações: para cada INV, alvo/serviço, Conclusiva/Inconclusiva, causa raiz e **ambos os diagramas Mermaid completos** (fluxo completo da investigação/trace + árvore de hipóteses).
  6. Resultado dos 30 BPs em 1 linha e, **somente no chat** (se houver snapshot anterior), o que mudou desde a execução anterior.
  7. Itens não verificáveis relevantes e próximo passo recomendado.
