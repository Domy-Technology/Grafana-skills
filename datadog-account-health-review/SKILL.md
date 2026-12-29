---
name: datadog-account-health-review
description: >-
  Revisão completa de saúde e boas práticas de contas Datadog pela Domy via
  Datadog MCP e GitHub MCP (sem Bits AI nem IA nativa da Datadog), cobrindo
  todas as 30 boas práticas (BP-01 a BP-30), investigações aprofundadas com
  diagramas Mermaid (fluxo e hipóteses) e score determinístico por serviço,
  entregue em Grafana Page React nativa (@grafana/pages, variáveis
  --grafana-page-*, CSS escopado em .dd, 6 abas: Resumo Executivo, Score &
  Maturidade, Investigações, Achados, Cobertura & Infra e Verificações). Use
  para auditoria completa de contas Datadog, Agents/CVEs, segurança,
  scanners/AAP, monitores, SLOs, Watchdog, APM, hosts, consumo, logs,
  Synthetics, RUM, Kubernetes, dashboards ou Software Catalog.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura), GitHub MCP
  Server (para CVEs do Agent e leitura de código), Grafana Pages React nativo
  (@grafana/pages) e Node.js para validação.
metadata:
  author: Domy
  version: "4.0"
  language: pt-BR
---

# Domy · Datadog Account Health Review

Guia completo para auditar contas Datadog em **uma única execução integral** e entregar uma **Grafana Page React nativa** (`pages create`, sem `--html`, `@grafana/pages`, variáveis `--grafana-page-*`) fiel ao template visual aprovado. Placeholders usam `{nome}`, exceto a tag nativa `<assistant_question type='single'>` no Passo 0.

---

## Regras de Ouro (Execução Completa e Zero Simplificação)

1. **Uma execução avalia TUDO:** após o Passo 0 (escolha do MCP Server), execute **todas as fases (Fases 1 a 5)** até a entrega validada sem pausar para confirmações intermediárias (exceto publicação final, se não solicitada).
2. **Proibido simplificar ou cortar BPs:** todas as **30 BPs (BP-01 a BP-30)**, todas as **investigações (`INV`)** elegíveis e **todos os checks de validação (Node + `pages build` + capturas desktop/400 px/tema claro)** devem rodar antes de encerrar.
3. **Proibido `NV` por atalho:** marque `NV` (e registre na ficha `NV-001`) **somente** quando a operação não existir no SDK do MCP (confirmado via `search_datadog_sdk` ou lista de ferramentas) ou quando a chamada retornar erro/sem permissão. Nunca deixe blocos inteiros sem coletar por conveniência.
4. **Somente leitura e sem IA da Datadog:** NUNCA use `execute_code_write` nem ferramentas de IA nativa da Datadog (`bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `root_cause`, `summary`, `insights`, Watchdog RCA/Explains). Stories do Watchdog são só sinal de entrada.
5. **Template visual congelado em `src/App.tsx`:** use exclusivamente variáveis `--grafana-page-*` (sem pack externo, sem `pages.design.json`, sem tema Datadog). Em contas novas, copie `src/App.tsx` da Page template existente via `pages add_reference` e troque **apenas `src/data.ts`** (só aplique em `src/App.tsx` as duas extensões pontuais descritas na Fase 5.1 se o template ainda não as tiver).
6. **Dados estáticos e atuais (sem histórico na Page):** a Page guarda um instantâneo estático da coleta atual (declare isso no subtítulo) e não faz consultas ao vivo nem compara com execuções anteriores (o delta anterior vai só no chat).
7. **Fatos reais, PT-BR e mascaramento:** PT-BR em frases curtas e claras; fuso do usuário (`America/Sao_Paulo`, explicitado em `meta.collectedAt`); números pt-BR com `tabular-nums`. Todo número vem de chamada real (nunca estime; série vazia de APM = `"sem dado"`, nunca zero confirmado). **Mascaramento obrigatório** em qualquer saída: BP-19 nunca grava valor sensível; nunca exibir chaves API/App; e-mails pessoais só antes do `@`; IP de cliente com `.x`; nunca URL pública de dashboard.
8. **Rascunho por padrão e somente-leitura na skill:** só publique a Page se o usuário pedir (perguntando antes pasta ou link não listado). Em auditorias normais não chame `skills update` e não use sistema de tarefas/checklist.

---

## Passo 0 · Escolha do MCP Server (antes de qualquer coleta)

1. Liste os MCP Servers da Datadog configurados (`mcp search` com intenção `'Datadog'`). Sem servidor: pare e informe.
2. **SEMPRE** pergunte qual MCP Server usar com `<assistant_question type='single'>` listando cada servidor, mesmo quando houver só um (reutilize se já respondido nesta conversa).
3. Não colete nada antes da resposta; use **somente** o servidor escolhido.
4. Guarde `{mcpName}` (exato) e `{mcpSlug}` (minúsculas, NFD sem acentos, espaços/símbolos→`-`).
5. Liste todas as ferramentas do servidor. Verificação sem ferramenta disponível vira `NV` (`'não há ferramenta no MCP'`).

---

## Passo 1 · Page individual, descoberta do template e snapshot em memória

Cada MCP Server tem sua própria Page. Nunca misture servidores.

- **Identidade:** título `'Domy · Datadog Account Health Review · {mcpName}'`; descrição `'Revisão de saúde da conta Datadog ({mcpName}), com fichas detalhadas, investigações com diagramas Mermaid, score de maturidade e passos de correção.'`; label `mcpServer: '{mcpSlug}'`.
- **Arquivos obrigatórios em `src/`** (apenas `src/` é salvo com a Page):
  - `src/App.tsx`: UI e CSS (string `css` em `style`, tudo escopado em `.dd`).
  - `src/data.ts`: único arquivo que muda por conta/execução.
  - `src/TEMPLATE.md`: instruções curtas do template.
- **Descoberta:** busque via `pages list` (`search = '{mcpName}'`, seguindo `nextCursor`) conferindo o sufixo `'· {mcpName}'`.
  - **Se a Page da conta já existir:** reutilize `pageId` e publicação (`pages edit`). **Antes de sobrescrever `src/data.ts`**, leia em memória um resumo leve do `src/data.ts` anterior (data, score, totais por severidade e achados) **só para o comparativo no chat**; nunca grave na Page nova. Na 1ª execução, omita o delta.
  - **Se não existir:** crie com `pages create` (runtime React nativo, **sem `--html`**) e procure via `pages list` a Page template de referência (título terminando em `'· Template'` ou começando com `'Domy · Datadog Account Health Review'`):
    - Encontrando Page template: copie `src/App.tsx` (e `src/TEMPLATE.md`) via `pages add_reference` sem alterar layout/CSS (exceto para incorporar 1 única vez as duas extensões da Fase 5.1 caso ausentes).
    - Sem nenhuma Page prévia: gere `src/App.tsx` fielmente a partir da spec completa da Fase 5.

---

## Fase 1 · Coleta integral via MCP (salvar brutos em `/tmp/dd-audit/`)

Antes de montar `src/data.ts`, colete **todos** os blocos da conta (janela padrão: **7 dias**; Watchdog: **30 dias**; downtimes: **90 dias**) registrando hora de início/fim em `America/Sao_Paulo`, e salve em `/tmp/dd-audit/` (`config.json`, `apm.json`, `github.json`).

### Ferramentas MCP, `execute_code` e safeguards
| Ferramenta | Uso |
|---|---|
| `search_datadog_sdk` | **Chame antes de escrever qualquer script** para validar operações e nomes de classes disponíveis no MCP escolhido. |
| `execute_code` | Meio principal: um script JS por bloco que chama várias APIs (`try/catch` por item) e devolve só o necessário. |
| `search_datadog_monitors` | Busca complementar de monitores por texto/tags (`include_tags:['*']`); não traz `notify_no_data` nem `silenced`. |
| `search_datadog_hosts` | Inventário de hosts via SQL (`hostname`, `os`, `agent_version`, `tags->'env'`; `modification_detected_at` não é último report). |
| `search_datadog_entities` / `get_datadog_entity_schema` | Entidades do Software Catalog e dependências. |
| `search_datadog_rum_events` | Eventos RUM brutos (não usar para contagem; use `v2.RUMApi` e métricas de sessões). |

- **Safeguards obrigatórios no `execute_code`:** (a) **Somente leitura estrita** — nunca usar `execute_code_write` nem métodos `create*`/`update*`/`delete*`/`mute*`/`unmute*`/`edit*`/`post*`/`put*`/`patch*`; (b) **Rate limit/paginação** — tratar HTTP `429` (`X-RateLimit-Reset` ou backoff curto, máx. 3 tentativas) e paginar até o fim com teto seguro (registrando se atingir).
- **Chamadas SDK e ferramentas testadas:**
  - Monitores: `v1.MonitorsApi.listMonitors({pageSize:1000})` (`id`, `name`, `type`, `overall_state`, `overall_state_modified`, `message`, `query`, `tags`, `options.notify_no_data`, `options.no_data_timeframe`, `options.silenced`, `priority`).
  - SLOs: `v1.ServiceLevelObjectivesApi.listSLOs({limit:1000})`. Synthetics: `v1.SyntheticsApi.listTests()`. Logs indexes: `v1.LogsIndexesApi.listLogIndexes()`. RUM: `v2.RUMApi.getRUMApplications()`.
  - Usuários: `v2.UsersApi.listUsers({pageSize:100, filter:'@'})` (`filter` obrigatório; roles em `included` type `roles` via `relationships.roles.data`; status em `attributes.status`/`disabled`).
  - Chaves API/App, Downtimes (`v2.DowntimesApi.listDowntimes`) e Dashboards (`v1.DashboardsApi.listDashboards`): confira via `search_datadog_sdk`; sem operação no MCP = `NV` (registrar em `NV-001`).
  - Hosts: `v1.HostsApi.listHosts` (`lastReportedTime`, `up`, `apps`, `meta.agentVersion`, `tagsBySource`); alternativa `get_datadog_metric` `system.cpu.idle` by `host` (1 h).
  - Spans: `v2.SpansApi.aggregateSpans`/`listSpansGet` (só spans indexados; taxa de erro via `v1.MetricsApi.queryMetrics` com `trace.*.hits`/`trace.*.errors`; máx. 10.000 grupos → `limit` baixo e ≤ 2 dimensões).
  - Logs: `v2.LogsApi.aggregateLogs` e `analyze_datadog_logs` (`SELECT status, count(*) FROM logs GROUP BY status`, `from: now-7d`; vazio = 0 logs).
  - Eventos/Watchdog: `v2.EventsApi.listEvents` e `aggregate_events` (alertas agrupados por `@monitor.id`, pois `monitor_id`/`monitor`/`title` voltam vazios; fontes: `*` por `source`).
  - `aggregate_spans`: atributos com `@`; valores com espaço/`:`/`/` entre aspas; sem regex nem colchetes em wildcard.
  - `get_datadog_metric`: `datadog.estimated_usage.metrics.custom.by_metric` costuma voltar nulo; fallback total `datadog.estimated_usage.metrics.custom` (máx. 30 d): `< 1.000` = BP-10 OK; senão `NV` para a quebra.

---

## Fase 2 · Auditoria completa 30/30 BPs e Frentes Prioritárias

Audite **todas as 30 BPs** (nenhuma omitida). Cada BP produz exatamente 1 item em `bps[]` (`st: 'OK'|'Crítico'|'Alta'|'Média'|'Baixa'|'NV'`, `note` citando a ficha ou motivo da `NV`).

### 1. Segurança (profundidade máxima)
- **Agents & CVEs (GitHub `DataDog/datadog-agent`):** compare `agent_version` dos hosts com `get_latest_release`; leia Security Notes e Upgrade Notes entre a instalada e a última. Para cada CVE: release que corrige, componente, CVSS/`'—'` e **aplicabilidade real** cruzada com SO e apps/checks dos hosts (`Aplica`/`Condicional`/`Não aplica` + motivo). Sem ler intermediárias = `NV` e não Crítico; CVE aplicável corrigido = **Crítico**.
- **BP-13 (Segurança da conta):** usuários inativos com role Admin (**Alta**); chaves sem uso > 90 d ou criadas há > 1 ano e Admins > 3 ou > 10% ativos (**Média**); demais usuários inativos (**Baixa**); sem SSO/SAML ou MFA (**Info**). Nunca exibir valores de chaves.
- **BP-19 (Dados sensíveis em spans):** `@http.url` top 100 e buscas `*token=*`, `*password=*`, `*senha=*`, `*api_key=*`, `*apikey=*`, `*authorization*`, `*secret*`, e-mails, CPF em `@http.url`, `@http.url_details.queryString`, `@db.statement`, `@error.message`. **Alta:** credencial/PII em claro; **Média:** query strings não ofuscadas (404 de scanner não é achado). Nunca grave o valor.
- **BP-26 (Scanners, bots e AAP):** `aggregate_spans` 7 d HTTP público por `service`, `@http.client_ip`/`@network.client.ip`, `@http.useragent`, `@http.status_code`, `@http.url_details.port`. IPs > 100 404/403, UAs (`sqlmap`, `nikto`, `nuclei`, `zgrab`, `masscan`, `curl`, `python-requests`, `Go-http-client`, `wpscan`) ou falsos, rotas típicas (`/.env`, `/wp-admin`, `/.git`, `/phpmyadmin`, `/actuator`, `/cgi-bin`), POST multipart raiz boundary fixo; AAP (`@appsec.*`, `_dd.appsec.enabled`, `source:appsec`, `search_datadog_security_signals`). **Alta:** acha 200/5xx, porta interna exposta ou distorce erro; **Média:** público c/ scanner relevante sem AAP; **Baixa:** AAP sem bloqueio. Correção: `DD_APPSEC_ENABLED=true`, WAF/firewall, fechar portas, rate limit.

### 2. Confiabilidade, Alertas e Infraestrutura (profundidade máxima)
- **Monitores e alertas perdidos:** em `listMonitors`, calcule contagem por estado (Alert, No Data, OK, Warn), monitores sem `@handle` (`@[\w.\-+]+`), monitores só para usuários desativados (cruzando com `listUsers`), alertas `[TESTE]`/billing em Alert, e **cruze com `aggregate_events` `source:alert` (7 d) para quantificar alertas disparados e perdidos** (**Alta**).
- **Cobertura APM de produção (`services[]`):** liste 100% dos serviços com tráfego 7 d em `env:prod` por `trace.*.hits` (pico/h) e cruze com monitores `trace-analytics`/`query alert` `trace.*` (erro e latência; monitores em No Data, sem destinatário ou silenciados não contam). Série vazia = `"sem dado"`, nunca zero confirmado. **Alta:** prod sem erro (ou sem erro+latência); **Média:** só sem latência; **Baixa:** sem tráfego relevante.
- **Hosts (`hosts[]`):** estado ativo (`up`), `apps`, disco máximo 7 d (`system.disk.in_use`, partição de dados mais cheia **ignorando loops `snap` em 100%**) e `ntp.offset` máximo absoluto 7 d (`null` se sem métrica). Se disco > 85%, analise tendência 7 d/30 d para estimar saturação.
- **Watchdog (30 d):** `search_datadog_events` `source:watchdog` deduplicado por `story_key` (`/watchdog/story/{storyKey}`); 1 achado por serviço (**Alta:** ongoing prod ou ≥ 3 stories; **Média:** demais).
- **BP-01** (`notify_no_data` falso/ausente em prod = **Média**), **BP-02** (> 20 transições 7 d ou Alert/Warn `overall_state_modified` > 7 d = **Média**), **BP-03** (higiene: tags `service`/`team`/`env`, @-handle, runbook, variáveis = **Baixa**), **BP-04** (SLOs: budget < 0% = **Alta**; prod sem SLO = **Média**; sem burn rate = **Baixa**), **BP-08** (hosts sem reportar: prod > 1 h = **Alta**; outros = **Média**; > 30 d = **Baixa**), **BP-09** (Kubernetes: Cluster Agent, kube-state-metrics, tags, orchestrator; sem K8s = `OK`), **BP-20** (downtimes/mutes 90 d: prod/amplo sem fim = **Alta**; > 30 d = **Média**; recorrente sem dono = **Baixa**), **BP-21** (SPOF: pessoa > 50% crítico ou todos desativados = **Alta**; prod 1 pessoa = **Média**; crítico sem on-call = **Baixa**), **BP-22** (disco > 85% sem monitor = **Alta**; prod sem monitor disco = **Média**; só limite fixo sem `forecast(` = **Baixa**), **BP-24** (checks Agent 24 h / eventos 7 d: crítico erro prod > 1 h = **Alta**; > 5 falhas 7 d ou > 3 reinícios = **Média**; integração sem métricas 24 h = **Baixa**; sem dado = `NV`), **BP-25** (`ntp.offset`: > 60 s prod = **Alta**; 1–60 s = **Média**; < 1 s = `OK`; sem métrica = **Baixa**), **BP-27** (tags nuvem `aws.*`/`gcp.*`/`azure.*`: bancos/LBs prod sem `env`/`service` = **Média**; > 20% sem `env` = **Baixa**; sem nuvem = `OK`), **INT** (coletores parados via No Data / Private Locations `"stopped reporting"`).

### 3. Performance, APM, Correlação, Synthetics, RUM, Consumo e Governança
- **APM:** hits, erros, taxa de erro 7 d, **p50/p95/p99 atual vs semana anterior**, top endpoints ofensores, `env`/`service`/`version`.
- **BP-05** (Unified tags `env`/`service`/`version` em spans/hosts/containers/logs/Synthetics = **Média**), **BP-06** (`CARDINALITY` `resource_name` 7 d > 500 ou rotas c/ IDs = **Média**), **BP-07** (`ingested_spans` vs `indexed_spans`: < 0,1% c/ erro, > 50% ou sem retention filter = **Média**; sem dado = `NV`), **BP-15** (propagação 3–5 traces = **Média**; `DD_TRACE_PROPAGATION_STYLE=datadog,tracecontext`), **BP-16** (runtime metrics 24 h = **Baixa** ou **Média** c/ latência/INV; `DD_RUNTIME_METRICS_ENABLED=true`), **BP-17** (profiler = **Baixa** ou **Média** c/ latência Inconclusiva; sem atribuição = `NV`; `DD_PROFILING_ENABLED=true`), **BP-18** (5xx `status:ok`, 4xx ≠ 429 error > 1% ou > 100 spans, erro sem `@error.type`/`@error.message` = **Média**; `DD_TRACE_HTTP_SERVER_ERROR_STATUSES=500-599`), **BP-23** (deploys 30 d = **Baixa** ou **Média** c/ hipótese Inconclusiva; `DD_VERSION`, `datadog-ci`).
- **COR:** Trace↔Logs (`analyze_datadog_logs` 7 d: 0 logs = `'APM sem logs no Datadog'` **Média**; c/ logs = `%` `@dd.trace_id:*`); Trace↔DBM (SEMPRE `NV` em `NV-001`, recomendar `DD_DBM_PROPAGATION_MODE=full`); APM↔Código (`@git.repository_url:*`/`id:*`, **Baixa** ou **Média** c/ erro alto; `DD_GIT_REPOSITORY_URL`, `DD_GIT_COMMIT_SHA`).
- **BP-12 (Synthetics):** total, pausados (`status:paused`), tipos, Private Locations (`"stopped reporting"`), domínios públicos (**Alta:** público sem teste ativo; **Média:** pausado/falhando > 24 h; **Baixa:** 1 location/sem destino).
- **BP-14 (RUM):** aplicações, sessões, `@_dd.origin:rum` (**Média:** sem spans correlacionadas ou Session Replay `allow`; **Baixa:** sem `version`/`env`).
- **USO:** Estimated Usage (sem contrato = Info em nota); **BP-10** (custom metrics > 1.000/alta cardinalidade = **Média**, fallback total); **BP-11** (índices, retenção, exclusion filters, debug/health > 30% = **Média**).
- **GOV:** **BP-28** (dashboards: público c/ dados internos = **Média**; abandonados/duplicados/sem tags/prod sem dashboard = **Baixa**; sem API = `NV`); **BP-29** (Software Catalog: prod sem entidade ou `tier` = **Média**; < 60% = **Baixa**; `entity.datadog.yaml` v3); **BP-30** (Score de maturidade).

### Lista obrigatória das 30 BPs (`bps[]` tem exatamente 30 itens)
`BP-01` No Data · `BP-02` Monitores ruidosos/presos · `BP-03` Higiene de monitores · `BP-04` SLOs · `BP-05` Unified tags · `BP-06` Cardinalidade · `BP-07` Retenção de traces · `BP-08` Hosts sem reportar · `BP-09` Kubernetes · `BP-10` Custom metrics · `BP-11` Higiene de logs · `BP-12` Synthetics · `BP-13` Segurança da conta · `BP-14` RUM · `BP-15` Propagação · `BP-16` Runtime metrics · `BP-17` Profiler · `BP-18` Erros HTTP · `BP-19` Dados sensíveis · `BP-20` Downtimes e mutes · `BP-21` Destinatário único · `BP-22` Forecast de capacidade · `BP-23` Deploys · `BP-24` Checks do Agent · `BP-25` NTP · `BP-26` Scanners e bots · `BP-27` Tags de nuvem · `BP-28` Dashboards · `BP-29` Software Catalog · `BP-30` Maturidade.

---

## Fase 3 · Investigações Aprofundadas (`INV`) com Mermaid, `.steps` e `.hyp`

- **Gatilho e teto:** dispare `INV` para **todos os achados Críticos e Altos** + todo serviço APM com taxa de erro ≥ 5% (ou ≥ 1% c/ > 100 erros 7 d), p95/p99 +50% ou p95 > 1 s HTTP, ou Watchdog de erro/latência — até o teto de **8 INVs** priorizadas nesta ordem: `1º Críticos → 2º APM prod → 3º Segurança Altos → 4º Confiabilidade/Alertas Altos`. Nunca duplique alvo + mesma causa.
- **Trilha APM:** (1) sintoma + série temporal (`aggregate_spans` `interval`) vs semana anterior; (2) recorte por endpoint, status, `@error.type`/`message`, `env`, `host`, `version`, porta, IP/UA; (3) **3 a 5 traces reais** via `get_datadog_trace` (root span, caminho crítico, spans c/ erro ou maior latência, chamadas repetitivas N+1 agrupadas e desfecho); (4) **3 a 6 hipóteses testadas** com queries e números desta coleta (`Confirmada` / `Plausível` / `Possível` / `Descartada`); (5) inspeção de código via GitHub MCP no commit das spans (sem acesso = `NV` + motivo); (6) conclusão (**Conclusiva** só com 1 confirmada por evidência direta e concorrentes descartadas; senão **Inconclusiva**). Se não houve análise de trace individual, declare explicitamente em `note`.
- **Trilha Infra / Segurança / Alertas:** (1) linha do tempo e ativos impactados; (2) cruzamento real de evidências (aplicabilidade CVE por SO/checks, contagem de alertas perdidos em 7 d, curva de disco > 85%, rotas 200/5xx de scanners); (3) **3 a 5 hipóteses testadas** com evidências numéricas desta coleta; (4) conclusão e ações.
- **Representação visual obrigatória em TODA INV (na Page e no chat):**
  - `mermaidFlow`: diagrama Mermaid completo do fluxo de requisições/trace (root span, caminho crítico, erros em vermelho, gargalos em amarelo, chamadas repetitivas agrupadas e desfecho) ou cadeia causal (Trilha Infra/Segurança/Alertas).
  - `mermaidHyps`: diagrama Mermaid (`flowchart TD`) da árvore de hipóteses (`Sintoma → H1..Hn` com status + evidência curta `→ Causa Raiz → Ações`).
  - `steps[]`: passos estruturados para `.steps` com variantes `ok` (saudável/verde), `warn` (atenção/amarelo), `err` (erro/vermelho) ou padrão.
  - `hyps[]`: hipóteses estruturadas para `.hyp` (`{t, label, sev, text}` com rótulo `Confirmada` / `Plausível` / `Possível` / `Descartada` e evidência).

---

## Fase 4 · Score Determinístico (BP-30), Contrato `src/data.ts` e Gate Node

### 4.1 Score de Maturidade Real (nunca inventado nem qualitativo)
- **Fórmula determinística (`0–100` por serviço APM com tráfego):** `Math.round(100 × soma pesos ✓ ÷ soma pesos aplicáveis)` (`NV` ou `'—'` fora do denominador).
- **18 critérios (`CRIT`, 100 pts):**
  - **Sinais (35):** Unified tags 5 (BP-05), Logs↔Trace 10 (COR), Runtime 5 (BP-16), Profiler 5 (BP-17), Propagação 5 (BP-15), RUM↔APM 5 (BP-14, só frontend).
  - **Alertas (35):** Monitor erro 10 + latência 5 (MON), SLO 5 (BP-04), On-call/equipe 5 (BP-21), No Data/mutes 5 (BP-01+20), Synthetics 5 (BP-12, só público).
  - **Qualidade (15):** Erros HTTP 5 (BP-18, só HTTP), Cardinalidade 5 (BP-06), Sem dados sensíveis 5 (BP-19).
  - **Governança (15):** Catálogo 5 (BP-29), Repositório 5 (COR), Deploys 5 (BP-23).
- **Casos de borda:** 0 monitores = `✗` em No Data/mutes; serviço não-HTTP = `'—'` em Erros HTTP; 0 logs no Datadog = `✗` em Logs↔Trace.
- **Agregação:** `meta.score.value` = média ponderada pelos hits 7 d (oficial); calcule `mediaSimples` (média aritmética dos serviços) e `concentracaoHits` (`{servico, pct, alerta: pct > 70}`). **Use `"Não calculado"` apenas se não houver serviços APM com tráfego ou faltarem os dados base** — nunca invente score nem use estimativa qualitativa para `meta.pillars` (os 4 pilares usam a mesma fórmula por pilar).
- **Faixas (régua de 4 cores):** `0–39` Risco alto · `40–59` Em evolução · `60–79` Estável · `80–100` Maduro.
- Preencha `meta.score.note` com a fórmula + ponderação/média simples (+ alerta se 1 serviço > 70% dos hits), `meta.score.levelNote` com o exemplo real calculado desta coleta (`'{servico}: X de Y pts aplicáveis = Z'`) e `meta.score.criteria` com os 18 critérios `CRIT` para renderização no bloco `"Como funciona o sistema de pontuação"`.

### 4.2 Severidade, profundidade de fichas e contrato exato de `src/data.ts`
| Severidade | Critério | Prazo SLA |
|---|---|---|
| Crítico | Perda total de detecção em prod, CVE aplicável corrigido ou exposição ativa | ≤ 7 d |
| Alta | Alerta sem destinatário/perdido, prod sem monitor erro/latência, erro alto prod, Watchdog ongoing prod, host prod parado, SLO < 0%, público sem Synthetics, PII em claro, inativo Admin, mute sem fim, SPOF, disco > 85% sem monitor, check crítico erro, NTP > 60 s, scanner 200/5xx ou porta interna | ≤ 30 d |
| Média | Ruído, `notifyNoData` ausente, falta de SLO, Synthetics pausado, correlação ausente, trace quebrado, HTTP mal classificado, mute > 30 d, 1 pessoa, prod sem monitor disco, NTP 1–60 s, scanner sem AAP, nuvem sem tags, dashboard público, fora catálogo, chaves > 90 d/> 1 ano, Admins excesso | ≤ 90 d |
| Baixa | Higiene (nomes, tags, retenção, dashboards abandonados, catálogo < 60%, 1 location, inativos comuns, instrumentação complementar) | Próximo ciclo |
| Info | Limite da revisão (`NV-001`) e contexto sem ação obrigatória | — |

- **Profundidade mínima por ficha (`findings[]` + `extra[id]`):** ordene `findings[]` por severidade (`Crítico → Alta → Média → Baixa → Info`); IDs por categoria (`SEC-`, `APM-`, `MON-`, `SLO-`, `LOG-`, `INF-`, `SYN-`, `RUM-`, `USO-`, `GOV-`, `NV-001` para cobertura/NVs). Cada ficha DEVE ser completa e acionável (zero frase vaga de 1 linha):
  - `findings[]`: `{id, sev, cat, title, evidence, impact, fix, resources[]}` (`title` com fato + número; `evidence`, `impact`, `fix` ≥ 80 chars reais; `resources[]` completo sem `"etc."`).
  - `extra[id]`: `{ev[], why, steps[], done, conf}` — **`ev[]` com ≥ 2 fatos coletados com números e fontes**, `why` (≥ 100 chars), **`steps[]` com ≥ 3 passos práticos** incluindo comandos/variáveis `DD_*`/YAML reais, `done` (critério verificável na Datadog ≥ 60 chars) e `conf` (`"Alta/Média/Baixa · fonte"`). Deixe claro na UI/chat que `extra[id]` traz interpretação e recomendações do autor baseadas nos fatos coletados.
- **Demais chaves exatas de `src/data.ts`:**
  - `meta`: `{client, mcp, collectedAt, window, headline, bpTotal: 30, doneP1, doneP2, keyFindings, impact, score: {label, value, note, levelNote, mediaSimples?, concentracaoHits?, criteria?}, pillars: [[nome, Sev|'OK', 0-100]], quickWins: [[ação, fichaId, Sev, esforço]]}`. (`doneP2` usa `{verified}`; `keyFindings` = 4 pares `[negrito, texto]` das 4 maiores severidades; `impact` = 2 parágrafos; `headline` começa com `"Risco crítico"` ou `"Risco alto"` se houver ficha Crítico/Alta).
  - `hosts[]`: `{name, up, apps, disk|null, ntp|null}` (ignorando loops `snap` em 100%).
  - `services[]`: `{name, env, peak, err, lat}` (`peak` = hits/h 7 d em prod).
  - `bps[]`: exatamente 30 itens `{id, name, st: 'OK'|'Crítico'|'Alta'|'Média'|'Baixa'|'NV', note}`.
  - `investigations[]`: `{id, title, targetLabel, target, sev, status, mermaidFlow, mermaidHyps, steps[{cls, t, s}], note, hyps[{t, label, sev, text}]}`.

### 4.3 Gate determinístico em Node (BLOQUEIA entrega se falhar!)
Valide `src/data.ts` via Node antes do `pages build`. Se qualquer item falhar, corrija e reexecute:
1. Contagens de `meta` (`doneP1`, `doneP2`, totais) batem exatamente com `findings`, `bps` (`bps.length === 30`), `hosts`, `services` e `investigations`.
2. Todo achado (exceto `NV-001` Info) possui `extra[id]` cumprindo profundidade mínima (`ev.length >= 2`, `why >= 100`, `steps.length >= 3`, `done >= 60`, `conf` preenchido) e IDs únicos sem duplicidade.
3. Todo Crítico e serviço APM elegível (mais Altos priorizados até 8) tem `INV` com `hyps.length >= 3`, `steps.length >= 3`, `mermaidFlow` e `mermaidHyps` não vazios.
4. Score oficial, 4 pilares, `mediaSimples` e `levelNote` conferem por recálculo independente em Node.
5. `grep` negativo em `src/data.ts` e `src/App.tsx` para `'execução anterior'`, `'recoleta'`, `'mudou desde'`, tokens, senhas, CPFs, e-mails completos de pessoas, IPs completos de clientes e URLs públicas de dashboard.

---

## Fase 5 · Spec Visual Exata (`src/App.tsx`), Build e QA

### 5.1 Tokens, tipografia, componentes e regra central da severidade
- **Stack:** React nativo (`@grafana/pages`, `useUrlState` para `tab`, `sev`, `bp`); CSS inteiro em uma string `css` dentro de `style`, 100% escopado em `.dd`; **apenas variáveis `--grafana-page-*`** (sem pack externo, sem `pages.design.json`).
- **Tokens de cor:** Crítico e Alta = `var(--grafana-page-error)` · Média = `var(--grafana-page-warning)` · Baixa = `#3274D9` (azul fixo para não confundir com OK) · Info = `var(--grafana-page-text-secondary)` · OK = `var(--grafana-page-success)` · NV = `var(--grafana-page-text-disabled)`. Superfícies: `surface`, `surface-secondary`, `background`; bordas: `border`, `border-strong`; `primary`/`primary-text`; `var(--grafana-page-radius)`; `font-monospace`. Textos secundários (`.lbl`, `th`, `.note`, `.fprev`, `.rl`, `.meterlbl`): `color-mix(in srgb, var(--grafana-page-text) 68%, transparent)` (68–70%) para garantir contraste.
- **Tipografia e espaçamento:** `.dd` (`max-width:1240px`, `padding:32px 28px 56px`, `14px/1.5`, `font-variant-numeric:tabular-nums`); `h1` 26px (`line-height:1.2`, `letter-spacing:-.01em`); `h2` 17px (`margin:32px 0 14px`); `.sub` 13.5px (`max-width:900px`, secundária); `.lbl` 11px uppercase (`letter-spacing:.06em`, 600); `.big` 36px (`line-height:1.1`); `th` 11px uppercase (`letter-spacing:.05em`); `.mono` 12px monoespaçada.
- **Componentes base:** `.card` (`surface`, borda `border-strong`, raio 12px, padding `20px 24px`, sombra `0 1px 3px rgba(0,0,0,.1)`; `button.card:hover` borda `primary` + `translateY(-2px)`); grids (`gap:20px`): `.g2` (`minmax(340px,1fr)`), `.g5` (`minmax(170px,1fr)`), `.g3` (`minmax(300px,1fr)`), `.hostgrid` (`minmax(300px,1fr)`, gap 16px), `.hyp` (`minmax(260px,1fr)`, gap 14px); `.tabs` sticky pílula no topo (`surface`, borda, raio 12px, `width:fit-content`, padding 6px, gap 4px; aba raio 8px, `8px 14px`, 13px/500; ativa `primary` 18% + 600 + `inset 0 -2px 0` primária; foco `outline:2px solid primary`); `.pill` (12px/600, `2px 10px`, 999px, `currentColor` 14% fundo / 40% borda); `.sevtxt` (12px uppercase/700, `letter-spacing:.06em`, colorido sem pill); `.bar` 8px (`border`, preenchimento `i` `transition:width .3s`), `.sbar` 14px, `.stack` 20px, `.ruler` 12px; `.btn` (raio 8px, `6px 14px`, `aria-pressed=true` fundo primário); `.search` (`min-width:220px`); `.note` 12px (`margin-top:8px`); `.chip` (mono 11px, raio 6px, `surface-secondary`, borda).
- **Regra central da severidade:** severidade aparece como **faixa lateral colorida (6px)**, não como pill:
  - `.sev`: `position:relative; overflow:hidden; padding-left:30px` com `::before` 6px altura total usando `background:var(--sc)` (`style={{"--sc": sevColor[sev]}}`) em fichas, cards de severidade, Principais riscos e hipóteses.
  - `.srow`: `td:first-child { box-shadow: inset 6px 0 0 var(--sc); padding-left: 18px }`.
  - Rótulo em texto colorido (`SevTxt`). **Não** mostrar pill de severidade nas tabelas de Cobertura, Verificações e Score (Score mostra só o prazo). Pill aparece apenas em cabeçalho de investigação, hipótese e pilares.
- **Duas extensões pontuais no template (aplicar 1 vez em `src/App.tsx` e depois congelar):**
  1. **Mermaid nas Investigações:** renderizar `mermaidFlow` e `mermaidHyps` via biblioteca `mermaid` sincronizada ao tema `--grafana-page-*` em container com scroll horizontal, mantendo `.steps` e `.hyp` logo abaixo (fallback limpo sem texto cru/erro se o pacote não carregar).
  2. **Bloco `"Como funciona o sistema de pontuação"` na aba `Score & Maturidade`:** card limpo (`.card`) mostrando fórmula, tabela dos 18 critérios `meta.score.criteria` agrupada por pilar e o exemplo real da coleta.

### 5.2 Estrutura fixa das 6 abas (`useUrlState`: `tab`, `sev`, `bp`)
Ordem e slugs: `resumo` (**Resumo Executivo**) · `score` (**Score & Maturidade**) · `investigacoes` (**Investigações**) · `achados` (**Achados**) · `cobertura` (**Cobertura & Infra**) · `verificacoes` (**Verificações**).

1. **Resumo Executivo (`resumo`):**
   - **Hero:** card com gradiente `135deg` de `error` 14% → `surface`, ícone circular 44px `"!"`, `.lbl` `"Classificação geral"`, título 20px/700 (`meta.headline`) e linha de contagem (`N fichas · c Crítico · a Alta · … · y de 30 BPs com resultado · k investigações conclusivas`).
   - **"Resumo da revisão":** um único `.card.narr` com 3 blocos empilhados separados por `border-top:1px solid rgba(204,204,220,.12)` (margem 18px, padding 16px): *O que foi feito* (2 parágrafos), *Principais achados* (4 itens com início em negrito) e *Impacto na observabilidade* (2 parágrafos) + `.note` de instantâneo estático.
   - **"Achados por severidade":** 5 cards `.g5` (`button.card.sev`) clicáveis (rótulo, `.big` colorido, `% · prazo`, `.bar`), filtrando e abrindo `achados`.
   - **"Distribuição":** `.g2` — esquerda: donut SVG 150px (`r=52`, `stroke-width=18`, total + `"achados"` no centro, `role="img"` e `aria-label`, legenda `Sev: n (x%)`); direita: barras empilhadas categoria × severidade (`minmax(90px,150px) 1fr 28px`).
   - **"Principais riscos":** 4 cards `.g2` com `.sev`, número, `SevTxt`, título peso 600 e `.note` com evidência.
2. **Score & Maturidade (`score`):** `.g2` — esquerda: rótulo, `.big` (score real ou `"Não calculado"`), `.note` (fórmula + média simples + alerta > 70%), `.ruler` 4 cores (`Risco alto`, `Em evolução`, `Estável`, `Maduro`), `levelNote` (exemplo real); direita: 4 pilares (nome, pill, barra 8px). Abaixo: bloco `"Como funciona o sistema de pontuação"` (tabela dos 18 critérios `CRIT`) + `"Plano de ganho rápido"` (tabela `#`, Ação, Ficha, Prazo SLA, Esforço `.eff`, `.srow`).
3. **Investigações (`investigacoes`):** 1 card por INV (`INV-xxx · …`), `.fhead` (`Alvo/Causa raiz` à esquerda, pill severidade + status à direita), diagramas **Mermaid (`mermaidFlow` + `mermaidHyps`)**, fluxo `.steps` (`.step` numerado por CSS counter em círculo 20px; variantes `ok`/`warn`/`err` fundo 12% + borda), `.note` de limites e hipóteses `.hyp`.
4. **Achados (`achados`):** filtros de severidade (botões `.btn` com bolinha de cor + contagem) + `"x de N fichas · ordenadas por severidade"`; `FindingCard` colapsável pelo cabeçalho inteiro (`role="button"`, `tabIndex={0}`, Enter/Espaço, sufixo `"Prazo ≤ 30 d ▾/▴"`). Fechada: ID `.mono`, `SevTxt`, categoria, título 16px/600, prévia `.fprev` (impacto). Aberta (`.zones`, gap 14px, linha divisória): Evidência (lista), Por que importa, Como corrigir (`ol.steps2`), Critério de conclusão, Recursos afetados (`.chip`) e `.note` (`"Confiança: … · Prazo sugerido: …"`). **Sem botões `"Expandir"` nem `"Copiar"`**.
5. **Cobertura & Infra (`cobertura`):** Matriz de serviços prod (`Serviço`, `Env`, pico hits/h c/ mini barra 120px, Monitor erro e Monitor latência `✔ Sim`/`✘ Não` em verde/vermelho, `.srow`); Grid `.hostgrid` de hosts (nome `.mono`, pill Ativo/Parado, apps, disco >85% vermelho / >70% amarelo / verde, NTP >1 s amarelo, `NV` se `null`) + `.note` de limites (disco 85%, NTP 1 s, loops snap ignorados).
6. **Verificações (`verificacoes`):** Card resumo `.stack` proporcional a 30 (OK, Crítico, Alta, Média, Baixa, NV) + legenda; filtros por resultado + `.search`; tabela `ID`, `Verificação`, `Nota` (sem coluna de resultado, só `.srow`); `.note` explicando `NV`.
- **Responsivo (`@media (max-width:720px)`):** padding `16px 12px 40px`; `h1` 21px, `h2` 16px; `.tabs` faixa rolável (`flex-wrap:nowrap`, `overflow-x:auto`, sem barra, `margin:0 -12px`, sem raio); `.g5` 2 cols; `.g2`/`.hostgrid`/`.hyp` 1 col; `.step` `flex-basis:100%`; `.card` `14px 16px`; `.big` 28px; `.row` `90px 1fr 24px`; `.search` `100%`. Incluir `@media (prefers-reduced-motion:reduce){.dd *{transition:none!important}}`.

### 5.3 Build, capturas obrigatórias e resposta no chat
1. Execute `pages build`, aguarde conclusão sem erros e capture screenshots de **TODAS as 6 abas** em **desktop**, **400 px** (mobile) e **tema claro**, usando seletores únicos (ex.: `#root .tab:nth-child(N)`): Achados com um filtro ativo e 1 ficha aberta, e Investigações exibindo Mermaid + `.steps` + `.hyp`. Corrija qualquer corte, sobreposição ou erro visual antes de responder.
2. **Publicação:** rascunho por padrão; só publique se o usuário pedir (perguntando pasta ou link não listado).
3. **Resposta no chat** (breve, PT-BR, ordem fixa):
   1. MCP Server (`{mcpName}`) e link/status da Page (rascunho ou publicada).
   2. **Comprovação do Gate:** `'30/30 BPs verificadas ({verified} com resultado, {nv} NV) · {qtdInv} INVs · {qtdFindings} fichas validadas · build + capturas desktop/400px/tema claro OK'`.
   3. Score da conta (valor real ou `"Não calculado"`, 4 pilares, média simples e alerta > 70% se aplicável) e principal ação de ganho rápido.
   4. Achados por severidade e os 3 mais urgentes (lembrando que `extra[id]` traz recomendações do autor sobre fatos coletados).
   5. Investigações: alvo, status, causa raiz e **diagramas Mermaid completos** (fluxo do trace/investigação + árvore de hipóteses).
   6. O que ficou `NV` (APIs ausentes no MCP) e, **somente no chat** (se houver snapshot anterior), o que mudou desde a execução anterior.
