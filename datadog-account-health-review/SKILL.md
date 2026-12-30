---
name: datadog-account-health-review
description: >-
  Revisão completa de saúde e boas práticas de contas Datadog pela Domy via
  Datadog MCP e GitHub MCP (sem Bits AI nem IA nativa da Datadog), cobrindo
  todas as 30 boas práticas (BP-01 a BP-30), investigações aprofundadas com
  diagramas Mermaid (fluxo e hipóteses) e score determinístico por serviço,
  entregue em Grafana Page nativa em 6 abas (Resumo Executivo, Score &
  Maturidade, Investigações, Achados, Cobertura & Infra e Verificações). Use
  para auditar contas Datadog, Agents/CVEs, segurança, scanners/AAP, monitores,
  SLOs, Watchdog, APM, hosts, consumo, logs, Synthetics, RUM, Kubernetes,
  dashboards ou Software Catalog.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura), GitHub MCP
  Server (para CVEs do Agent e leitura de código), Grafana Pages e Node.js para
  validação.
metadata:
  author: Domy
  version: "4.3"
  language: pt-BR
---

# Domy · Datadog Account Health Review

Guia completo para auditar contas Datadog em uma única execução integral e entregar uma Grafana Page individual por servidor MCP.

**Sumário rápido:**
- **Parte 1 · Guia de Auditoria e Negócio:** [1. Glossário](#1-glossário-de-siglas-e-termos) · [2. Regras de Ouro](#2-regras-de-ouro) · [3. Passos 0 e 1](#3-passos-iniciais-servidor-mcp-e-page-individual) · [4. Estratégia de Coleta](#4-fase-1--estratégia-de-coleta-e-armadilhas-do-mcp) · [5. Catálogo das 30 Boas Práticas](#5-fase-2--catálogo-das-30-boas-práticas-e-verificações-por-área) · [6. Investigações](#6-fase-3--investigações-aprofundadas-inv-e-diagramas-mermaid) · [7. Score e Severidades](#7-fase-4--sistema-de-pontuação-score-bp-30-e-severidades)
- **Parte 2 · Contrato Técnico da Page e QA:** [8. Contrato `src/data.ts`](#8-contrato-de-dados-srcdatats-e-profundidade-das-fichas) · [9. Gate em Node](#9-gate-determinístico-em-node-validação-obrigatória) · [10. Contrato Visual `src/App.tsx`](#10-contrato-visual-da-page-srcapptsx) · [11. Capturas e Resposta no Chat](#11-capturas-obrigatórias-entrega-e-resposta-no-chat)

---

# PARTE 1 · Guia de Auditoria e Regras de Negócio

## 1. Glossário de Siglas e Termos

| Sigla | Significado | Contexto na revisão |
|---|---|---|
| **BP** | Boa Prática (`BP-01` a `BP-30`) | Item padronizado de auditoria avaliado em toda conta |
| **NV** | Não Verificado | Sem operação disponível no MCP ou falha de permissão (listado em `NV-001`) |
| **INV** | Investigação Aprofundada (`INV-001…`) | Análise de causa raiz com hipóteses testadas e diagramas Mermaid |
| **CRIT** | Critérios do Score | Os 18 critérios objetivos (100 pontos) do Score de Maturidade |
| **MCP** | Model Context Protocol | Conector somente leitura para Datadog e GitHub |
| **APM / RUM** | Application Performance / Real User Monitoring | Telemetria de traces/spans de backend e experiência de usuários no frontend |
| **AAP / DBM** | App and API Protection / Database Monitoring | Proteção contra scanners/bots HTTP e monitoramento profundo de bancos |
| **PII / SPOF / N+1** | Dados pessoais / Ponto único de falha / Consultas N+1 | Risco de exposição em claro / alerta para 1 só pessoa / chamadas repetidas |
| **SEC / MON / INF / INT** | Segurança / Monitores / Infraestrutura / Integrações | Categorias e prefixos de fichas (`SEC-`, `MON-`, `SLO-`, `INF-`) |
| **COR / SYN / USO / GOV** | Correlação / Synthetics / Consumo / Governança | Categorias e prefixos de fichas (`SYN-`, `RUM-`, `USO-`, `LOG-`, `GOV-`) |

---

## 2. Regras de Ouro

1. **Uma execução avalia tudo:** após o Passo 0 (escolha do servidor MCP), execute todas as fases até a entrega validada sem pausar para confirmações intermediárias.
2. **Proibido simplificar ou cortar Boas Práticas:** todas as **30 Boas Práticas (BP-01 a BP-30)**, todas as **Investigações (INV)** elegíveis e todas as validações (Node + build + capturas) devem rodar antes de encerrar.
3. **Proibido usar `NV` por atalho:** marque `NV` (e detalhe na ficha `NV-001`) somente quando a operação não existir no SDK do MCP (confirmado com `search_datadog_sdk` ou lista de ferramentas) ou quando falhar por erro ou permissão.
4. **Somente leitura e sem IA nativa da Datadog:**
   - Nunca use `execute_code_write` nem métodos mutáveis (`create*`, `update*`, `delete*`, `mute*`, `unmute*`, `edit*`, `post*`, `put*`, `patch*`).
   - Nunca use ferramentas de IA da Datadog (`bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `root_cause`, `summary`, `insights`, Watchdog RCA/Explains); stories do Watchdog são apenas sinal de entrada.
5. **Template visual congelado em `src/App.tsx`:** use exclusivamente variáveis `--grafana-page-*` (sem pack externo, sem `pages.design.json`, sem tema Datadog). Copie `src/App.tsx` da Page template existente e troque apenas `src/data.ts`.
6. **Instantâneo atual e fatos reais (PT-BR):**
   - A Page exibe dados estáticos da coleta atual (informe no subtítulo), sem consultas ao vivo e sem histórico (o comparativo anterior vai apenas no chat).
   - Escreva frases curtas em português do Brasil, fuso `America/Sao_Paulo` e números pt-BR (`tabular-nums`). Todo número vem de chamada real; série vazia de APM significa `"sem dado"`, nunca zero confirmado.
7. **Mascaramento obrigatório e skill somente leitura:**
   - Nunca grave valores sensíveis de `BP-19`, nunca exiba chaves API/App, trunque e-mails pessoais antes do `@`, mascare o último octeto de IPs de clientes (`.x`) e nunca inclua URL pública de dashboard.
   - Esta skill é somente leitura durante auditorias.

---

## 3. Passos Iniciais (Servidor MCP e Page Individual)

### Passo 0 · Escolha do Servidor MCP (antes de qualquer coleta)
1. Liste os servidores MCP da Datadog configurados (`mcp search` com intenção `'Datadog'`). Sem servidor configurado, pare e informe o usuário.
2. **Sempre** pergunte qual servidor MCP usar por meio de uma **pergunta interativa de seleção única** (componente nativo `assistant_question` tipo `single`) listando cada servidor, mesmo quando houver apenas um. Reutilize a resposta se já foi informada nesta conversa.
3. Não colete nada antes da resposta e use somente o servidor escolhido.
4. Guarde `{mcpName}` (nome exato) e `{mcpSlug}` (minúsculas, sem acentos NFD, espaços e símbolos viram `-`).
5. Liste todas as ferramentas do servidor; verificação sem ferramenta disponível vira `NV` (`'não há ferramenta no MCP'`).

### Passo 1 · Page Individual, Template e Snapshot em Memória
Cada servidor MCP possui sua própria Page (nunca misture servidores).

- **Identidade:** título `'Domy · Datadog Account Health Review · {mcpName}'`; descrição `'Revisão de saúde da conta Datadog ({mcpName}), com fichas detalhadas, investigações com diagramas Mermaid, score de maturidade e passos de correção.'`; label `mcpServer: '{mcpSlug}'`.
- **Se a Page da conta já existir** (busque via `pages list` conferindo o sufixo `'· {mcpName}'`):
  - Reutilize `pageId` (`pages edit`).
  - Antes de sobrescrever `src/data.ts`, leia em memória um resumo leve da execução anterior (data, score, totais por severidade e achados) apenas para o comparativo no chat. Na primeira execução, omita o delta.
- **Se a Page da conta não existir:**
  - Crie a Page no runtime React nativo padrão (`pages create` com `@grafana/pages`).
  - Procure via `pages list` a Page template de referência (título terminando em `'· Template'` ou começando com `'Domy · Datadog Account Health Review'`).
  - Copie `src/App.tsx` via `pages add_reference` (incorporando uma única vez as 2 extensões da Seção 10.3 apenas se ausentes). Sem Page prévia, gere `src/App.tsx` seguindo a Seção 10.

---

## 4. Fase 1 · Estratégia de Coleta e Armadilhas do MCP

Colete todos os dados brutos da conta antes de montar `src/data.ts`, registrando início e fim em `America/Sao_Paulo` (`meta.collectedAt`) e salvando os resultados intermediários em `/tmp/dd-audit/` (`config.json`, `apm.json` e `github.json`).

- **Estratégia:** prefira `execute_code` (um script JavaScript por bloco temático chamando APIs de `@datadog/datadog-api-client` com `try/catch` por item e retornando apenas os campos necessários).
- **Janelas padrão:** 7 dias para métricas, spans, logs e alertas; 30 dias para Watchdog, deploys e consumo máximo; 90 dias para downtimes.
- **Rate limit e paginação:** trate HTTP `429` (`X-RateLimit-Reset` ou backoff curto, máximo 3 tentativas) e pagine até o fim com teto seguro, registrando caso o teto seja atingido.
- **Inventário obrigatório (`meta.doneP1`):** colete as contagens exatas de **8 itens** — monitores, SLOs, usuários, testes Synthetics, aplicações RUM, índices de logs, hosts e serviços APM.

### Armadilhas reais das APIs Datadog MCP (o que o schema não avisa)
- **`search_datadog_sdk` primeiro:** sempre valide os nomes de classes e operações disponíveis antes de escrever scripts; se uma operação não existir (por exemplo, `listDashboards` ou `DowntimesApi`), marque as BPs ligadas como `NV` e registre em `NV-001`.
- **Monitores:** `search_datadog_monitors` não traz `options.notify_no_data` nem `options.silenced`; use `v1.MonitorsApi.listMonitors({pageSize:1000})`.
- **Usuários:** `v2.UsersApi.listUsers({pageSize:100, filter:'@'})` exige `filter`; roles vêm em `included` (`type: roles` ligadas por `relationships.roles.data`).
- **Hosts:** `modification_detected_at` em `search_datadog_hosts` não é o último report (use `v1.HostsApi.listHosts` ou `system.cpu.idle` por `host` em 1 hora); ao medir disco (`system.disk.in_use`), ignore partições loop `snap` em 100%.
- **RUM:** não use `search_datadog_rum_events` para contagem (use `v2.RUMApi.getRUMApplications()` e métricas de sessões).
- **Eventos de alerta:** em `aggregate_events` (`source:alert`), agrupe por `@monitor.id` (`monitor_id`, `monitor` e `title` voltam vazios); para fontes, agrupe `*` por `source`.
- **Spans e taxa de erro:**
  - `v2.SpansApi.aggregateSpans`/`listSpansGet` cobrem apenas spans indexados (limite 10.000 grupos: use `limit` baixo e até 2 dimensões; atributos com `@`; valores com espaço, `:` ou `/` entre aspas; sem regex nem colchetes).
  - Para taxa de erro, use `trace.*.hits` e `trace.*.errors` via `v1.MetricsApi.queryMetrics`.
- **Métricas customizadas e logs:**
  - `datadog.estimated_usage.metrics.custom.by_metric` costuma voltar nulo; use fallback do total `datadog.estimated_usage.metrics.custom` (máximo em 30 dias).
  - Em `analyze_datadog_logs` (`SELECT status, count(*) FROM logs GROUP BY status`, `from: now-7d`), resultado vazio significa 0 logs.

---

## 5. Fase 2 · Catálogo das 30 Boas Práticas e Verificações por Área

Esta seção é a **fonte única da verdade** do que auditar. Todas as 30 Boas Práticas (`BP-01` a `BP-30`) geram exatamente 1 entrada em `bps[]` (`st: 'OK' | 'Crítico' | 'Alta' | 'Média' | 'Baixa' | 'NV'`, com `note` citando a ficha ou o motivo da `NV`).

As verificações marcadas como `Categoria` são igualmente obrigatórias.

### 5.1 Segurança (`SEC`) — Frente Prioritária
| Código | Nome | O que verificar e como coletar | Critério de severidade | Peso no Score |
|---|---|---|---|---|
| `Categoria` | Agents desatualizados e CVEs | Comparar `agent_version` dos hosts com `DataDog/datadog-agent` (`get_latest_release`, Security Notes e Upgrade Notes). Avaliar cada CVE por release, componente, CVSS e aplicabilidade real (SO e checks ativos). | **Crítico:** CVE aplicável corrigido em release posterior. Sem ler releases intermediárias, registrar `NV` e não classificar como Crítico. | — |
| `BP-13` | Segurança da conta | Auditar usuários (`listUsers`: `attributes.status`/`disabled`, roles), inativos com role Admin, demais inativos, total de Admins, chaves API/App sem uso há mais de 90 dias ou criadas há mais de 1 ano, e SSO/SAML/MFA. | **Alta:** inativo com role Admin. **Média:** chaves antigas/sem uso ou Admins acima de 3 (ou mais de 10% dos ativos). **Baixa:** demais inativos. **Info:** sem SSO/MFA. | — |
| `BP-19` | Dados sensíveis em spans | Inspecionar `@http.url` (top 100) e buscar `*token=*`, `*password=*`, `*senha=*`, `*api_key=*`, `*apikey=*`, `*authorization*`, `*secret*`, e-mails e CPF em URL, queryString, `@db.statement` e `@error.message`. | **Alta:** credencial ou PII em claro. **Média:** query strings não ofuscadas. Rotas 404 de scanner não geram achado. | Qualidade: **5** |
| `BP-26` | Scanners, bots e AAP | Agrupar spans HTTP públicas (7 dias) por `service`, IP cliente, User-Agent, status e porta. Procurar IPs com mais de 100 erros 404/403, User-Agents de scanner (`sqlmap`, `nikto`, `nuclei`, `zgrab`, `masscan`, `curl`, `python-requests`, `Go-http-client`, `wpscan`), rotas típicas (`/.env`, `/wp-admin`, `/.git`, `/phpmyadmin`, `/actuator`, `/cgi-bin`), POST multipart na raiz e status do AAP (`@appsec.*`, `_dd.appsec.enabled`, `source:appsec`). | **Alta:** scanner acha rota 200/5xx, entra por porta interna exposta ou distorce taxa de erro. **Média:** serviço público com varredura relevante sem AAP. **Baixa:** AAP ativo sem bloqueio. Correção: `DD_APPSEC_ENABLED=true`, WAF/firewall, fechar portas e rate limit. | — |

### 5.2 Monitores e Alertas (`MON`) — Frente Prioritária
| Código | Nome | O que verificar e como coletar | Critério de severidade | Peso no Score |
|---|---|---|---|---|
| `Categoria` | Alertas perdidos e sem destino | Em `listMonitors` (`id`, `name`, `type`, `overall_state`, `message`, `query`, `tags`, `priority`), contar por estado (`Alert`, `No Data`, `OK`, `Warn`), checar ausência de `@handle` (regex `@[\w.\-+]+`) ou destinatários desativados, cruzar com `source:alert` (7 dias) para quantificar alertas perdidos e checar alertas `[TESTE]`/billing em `Alert`. | **Alta:** alertas em produção sem destinatário ou com disparos perdidos em 7 dias. **Média:** alertas `[TESTE]` ou de billing presos em `Alert`. | — |
| `Categoria` | Cobertura APM de produção | Listar 100% dos serviços de produção em `services[]` (`trace.*.hits` pico/h em `env:prod`, 7 dias) e cruzar com monitores `trace-analytics`/`query alert` `trace.*` de erro e latência. Monitores em No Data, sem destino ou silenciados não contam. | **Alta:** serviço de produção com tráfego sem monitor de erro (ou sem erro e latência). **Média:** apenas sem monitor de latência. **Baixa:** sem tráfego relevante. | Alertas: **15** (Erro 10 + Latência 5) |
| `BP-01` | Alerta de No Data | Verificar `options.notify_no_data` falso ou ausente nos monitores de produção (identificando os monitores de consulta e `no_data_timeframe`). | **Média:** monitor de produção sem notificação de No Data. | Alertas: **5** (junto com `BP-20`) |
| `BP-02` | Monitores ruidosos ou presos | Contar transições em 7 dias (`aggregate_events` `source:alert` por `@monitor.id`) e checar `overall_state_modified` em monitores em `Alert`/`Warn`. | **Média:** mais de 20 transições em 7 dias ou estado `Alert`/`Warn` preso há mais de 7 dias. | — |
| `BP-03` | Higiene de monitores | Conferir presença de tags (`service`, `team`, `env`), `@handle`, link de runbook ou dashboard e variáveis dinâmicas na mensagem. | **Baixa:** monitores sem tags padronizadas, sem destinatário, sem runbook ou sem variáveis. | — |
| `BP-04` | Objetivos de Nível de Serviço (SLOs) | Coletar `v1.ServiceLevelObjectivesApi.listSLOs({limit:1000})` verificando quantidade, alvo, janela, status, error budget e cobertura dos serviços de produção. | **Alta:** error budget negativo (`< 0%`). **Média:** serviço de produção sem SLO. **Baixa:** SLO sem alerta de burn rate. | Alertas: **5** |
| `BP-20` | Downtimes e mutes esquecidos | Verificar `options.silenced`, downtimes (`v2.DowntimesApi.listDowntimes`) e eventos `source:downtime` (90 dias). | **Alta:** mute ou downtime sem fim em produção ou escopo amplo. **Média:** duração acima de 30 dias. **Baixa:** recorrente sem dono. Sem API no MCP: `NV`. | Alertas: **5** (junto com `BP-01`) |
| `BP-21` | Destinatário único (SPOF) | Classificar destinatários entre pessoa individual, canal de equipe (`@slack-*`, `@teams-*`, `@webhook-*`, e-mail de grupo) e on-call (`@pagerduty-*`, `@opsgenie-*`, `@oncall-*`, `@incident-*`). | **Alta:** pessoa recebe mais de 50% dos monitores de serviço crítico ou todos os destinatários estão desativados. **Média:** produção notificando apenas uma pessoa. **Baixa:** serviço crítico sem on-call. | Alertas: **5** |
| `BP-22` | Forecast de capacidade | Verificar monitores com `forecast(` ou sobre `system.disk.*`/`system.mem.pct_usable`, cruzando com o uso máximo de disco em 7 dias (e tendência de 7/30 dias se acima de 85%). | **Alta:** disco acima de 85% sem monitor. **Média:** host de produção sem monitor de disco. **Baixa:** apenas limite fixo (sem `forecast(`). | — |
| `BP-23` | Rastreio de deploys | Checar versões por serviço (30 dias) e eventos `deployment`, `github`, `jenkins`, `gitlab`, `argocd` ou `kubernetes`. | **Média:** quando houver hipótese de deploy inconclusiva em investigação. **Baixa:** serviços sem rastreio de versão/deploy. Correção: `DD_VERSION` e `datadog-ci`. | Governança: **5** |

### 5.3 Aplicações e Performance (`APM`) — Frente Prioritária
| Código | Nome | O que verificar e como coletar | Critério de severidade | Peso no Score |
|---|---|---|---|---|
| `Categoria` | Saúde dos serviços APM | Avaliar hits, erros, taxa de erro (7 dias), p50/p95/p99 atual comparado à semana anterior, top endpoints ofensores e tags `env`/`service`/`version`. | Sinalizar serviços sem `version`, com nome genérico, erro alto ou regressão de latência (disparam Investigação na Fase 3). | — |
| `Categoria` | Alertas Watchdog (30 dias) | Coletar `v2.EventsApi.listEvents` / `search_datadog_events` com `source:watchdog` deduplicado por `story_key` (`/watchdog/story/{storyKey}`), agrupando 1 achado por serviço. | **Alta:** story `ongoing` em `env:prod` ou 3 ou mais stories no serviço. **Média:** demais stories. | — |
| `BP-05` | Unified Service Tagging | Comparar valores de `env`, `service` e `version` entre spans APM, hosts, containers, logs e Synthetics. | **Média:** grafias diferentes de `env`, hosts/containers APM sem `service`/`env` ou `version` divergente entre APM e logs. | Sinais: **5** |
| `BP-06` | Cardinalidade de recursos | Calcular `CARDINALITY` de `resource_name` por serviço (7 dias) e procurar rotas contendo IDs dinâmicos. | **Média:** mais de 500 recursos distintos por serviço ou rotas com IDs não parametrizados. | Qualidade: **5** |
| `BP-07` | Retenção de traces | Comparar `datadog.estimated_usage.apm.ingested_spans` e `indexed_spans` (7 dias e mês) e presença de retention filter para erros. | **Média:** retenção abaixo de 0,1% com erro relevante, acima de 50% ou sem filtro de retenção de erros. Sem dado: `NV`. | — |
| `BP-15` | Propagação de contexto | Inspecionar spans `client`/`producer` (`@peer.service`/`@out.host`) em 3 a 5 traces distribuídos. | **Média:** traces quebrados, mais de 80% com apenas 1 serviço apesar de chamadas externas ou estilos divergentes. Correção: `DD_TRACE_PROPAGATION_STYLE=datadog,tracecontext`. | Sinais: **5** |
| `BP-16` | Runtime metrics | Verificar métricas `runtime.*`, `jvm.*`, `runtime.{node,python,dotnet,go,ruby}.*` por serviço (24 horas). | **Média:** serviço com problema de latência ou em investigação. **Baixa:** demais serviços sem runtime metrics. Correção: `DD_RUNTIME_METRICS_ENABLED=true`. | Sinais: **5** |
| `BP-17` | Continuous Profiler | Verificar `datadog.estimated_usage.profiling.{hosts,containers}` e spans com `@_dd.profiling.enabled:1` por serviço. | **Média:** serviço com latência inconclusiva. **Baixa:** demais sem profiler. Sem atribuição por serviço: `NV`. Correção: `DD_PROFILING_ENABLED=true`. | Sinais: **5** |
| `BP-18` | Mapeamento de erros HTTP | Agrupar spans HTTP top-level por `service`, `@http.status_code` e `status`. | **Média:** respostas 5xx com `status:ok`, 4xx (exceto 429) marcadas como erro acima de 1% ou 100 spans, ou erro sem `@error.type`/`@error.message`. Correção: `DD_TRACE_HTTP_SERVER_ERROR_STATUSES=500-599`. | Qualidade: **5** (apenas serviços HTTP) |

### 5.4 Infraestrutura e Integrações (`INF` / `INT`)
| Código | Nome | O que verificar e como coletar | Critério de severidade | Peso no Score |
|---|---|---|---|---|
| `Categoria` | Inventário e saúde dos hosts | Conferir hosts sem tag `env`, comparar `datadog.estimated_usage.hosts` (máximo do mês) com o inventário e montar `hosts[]` (`up`, `apps`, disco máximo 7 dias ignorando loops `snap` em 100%, `ntp.offset` ou `null`). | **Média:** hosts de produção sem tag `env` ou discrepância relevante entre inventário e consumo. | — |
| `Categoria` | Coletores parados (`INT`) | Identificar coletores e integrações parados via monitores em `No Data` ou Private Locations com `"stopped reporting"`, correlacionando com `BP-24`. | **Alta:** coletor crítico de produção parado. **Média:** coletor auxiliar ou Private Location parada. | — |
| `BP-08` | Hosts sem reportar | Verificar `up` e `lastReportedTime` em `v1.HostsApi.listHosts`. | **Alta:** host de produção sem reportar há mais de 1 hora. **Média:** outros ambientes. **Baixa:** inativo há mais de 30 dias. | — |
| `BP-09` | Kubernetes | Verificar presença de `kubernetes.*`, `kubernetes_state.*` e `kube_cluster_name`; se existir, checar Cluster Agent, kube-state-metrics, tags e `datadog.orchestrator.*`. | Sem Kubernetes na conta: `OK`. Com Kubernetes: **Média** se faltarem Cluster Agent, tags essenciais ou Orchestrator. | — |
| `BP-24` | Checks do Datadog Agent | Consultar `datadog.agent.running`, `datadog.agent.check_status`/`checks.*` (24 horas) e eventos `source:datadog`/`agent` (7 dias). | **Alta:** check crítico em erro em produção há mais de 1 hora. **Média:** mais de 5 falhas em 7 dias ou mais de 3 reinícios. **Baixa:** integração sem métricas em 24 horas. Sem dado: `NV`. | — |
| `BP-25` | Sincronização NTP (relógio) | Consultar máximo absoluto de `ntp.offset` por host (7 dias; `null` se sem métrica). | **Alta:** desvio acima de 60 segundos em produção. **Média:** desvio entre 1 e 60 segundos. **Baixa:** sem métrica. **OK:** abaixo de 1 segundo. | — |
| `BP-27` | Tags em integrações de nuvem | Verificar `aws.*`, `gcp.*`, `azure.*` e `cloud_provider` quanto ao percentual sem `env`, `team` e `service`. | **Média:** bancos ou Load Balancers de produção sem `env`/`service`. **Baixa:** mais de 20% sem `env`. Sem nuvem integrada: `OK`. | — |

### 5.5 Correlação entre Telemetrias (`COR`)
| Código | Nome | O que verificar e como coletar | Critério de severidade | Peso no Score |
|---|---|---|---|---|
| `Categoria` | Trace ↔ Logs | Rodar `analyze_datadog_logs` (7 dias). Se 0 logs, gerar 1 achado `'APM sem logs no Datadog'`; se houver logs, calcular percentual com `@dd.trace_id:*` por serviço. | **Média:** conta APM sem logs no Datadog ou serviços sem correlação de `trace_id`. | Sinais: **10** |
| `Categoria` | Trace ↔ DBM | Sempre `NV` (`'não há ferramenta de DBM no MCP'`); registrar em `NV-001` e recomendar `DD_DBM_PROPAGATION_MODE=full`. | Não gera achado próprio (apenas item em `NV-001`). | — |
| `Categoria` | APM ↔ Código-fonte | Verificar presença de `@git.repository_url:*` e `@git.repository.id:*` por serviço e tentar leitura no commit via GitHub MCP (sem acesso: `NV` em `NV-001`). | **Média:** serviços com taxa de erro alta sem repositório vinculado. **Baixa:** demais serviços sem vínculo. Correção: `DD_GIT_REPOSITORY_URL`, `DD_GIT_COMMIT_SHA`. | Governança: **5** |

### 5.6 Monitoramento Sintético e Experiência do Usuário (`SYN` / `RUM`)
| Código | Nome | O que verificar e como coletar | Critério de severidade | Peso no Score |
|---|---|---|---|---|
| `BP-12` | Testes Synthetics | Avaliar `v1.SyntheticsApi.listTests()` (total, pausados `status:paused`, tipos, locations, Private Locations com `"stopped reporting"`) cruzando com domínios públicos das spans. | **Alta:** serviço público sem teste ativo. **Média:** teste pausado ou falhando há mais de 24 horas. **Baixa:** apenas 1 location ou sem destinatário. | Alertas: **5** (apenas serviço público) |
| `BP-14` | Real User Monitoring (RUM) | Verificar `v2.RUMApi.getRUMApplications()`, sessões estimadas, privacidade do Session Replay e correlação `@_dd.origin:rum` com APM. | **Média:** RUM sem spans correlacionadas ou Session Replay como `allow`. **Baixa:** sem `version` ou `env`. | Sinais: **5** (apenas serviço com frontend) |

### 5.7 Consumo e FinOps (`USO`)
| Código | Nome | O que verificar e como coletar | Critério de severidade | Peso no Score |
|---|---|---|---|---|
| `Categoria` | Consumo Estimado | Coletar Estimated Usage por produto (hosts, custom metrics, spans ingeridos/indexados, logs, RUM, Synthetics). | Sem contrato informado: **Info** em nota (`'excedente não avaliado'`). | — |
| `BP-10` | Métricas customizadas | Verificar top 10 por `metric_name` ou usar fallback do total `datadog.estimated_usage.metrics.custom` (máximo em 30 dias). | **Média:** mais de 1.000 séries ou tags de alta cardinalidade. Abaixo de 1.000 no total: `OK`; acima sem quebra: `NV` para a quebra. | — |
| `BP-11` | Higiene de logs | Analisar `v1.LogsIndexesApi.listLogIndexes()` (índices, retenção, exclusion filters) e distribuição por status/serviço (`v2.LogsApi.aggregateLogs`) e health checks. | **Média:** logs de `debug` ou health checks acima de 30%, ou índice sem quota ou filtro de exclusão. | — |

### 5.8 Governança (`GOV`)
| Código | Nome | O que verificar e como coletar | Critério de severidade | Peso no Score |
|---|---|---|---|---|
| `BP-28` | Higiene de dashboards | Quando existir `v1.DashboardsApi.listDashboards`, avaliar abandonados, duplicados, sem tags, autor inexistente, widgets sem dado (até 20), públicos e serviços de produção sem dashboard. | **Média:** dashboard público exibindo dados internos. **Baixa:** demais problemas de higiene. Sem API no MCP: `NV` em `NV-001`. | — |
| `BP-29` | Software Catalog | Avaliar `v2.SoftwareCatalogApi.listCatalogEntity` / `search_datadog_entities` (`owner`/`team`, `tier`, `lifecycle`, `languages`, `links`, `contacts`, `integrations`, `dependsOn`). | **Média:** serviço de produção sem entidade ou sem `tier`. **Baixa:** completude abaixo de 60%. Correção: `entity.datadog.yaml` v3. | Governança: **5** |
| `BP-30` | Score de Maturidade | Consolidar pontuação determinística dos 18 critérios (Seção 7) por serviço e para a conta. | **Info:** resumo da maturidade e plano de evolução na aba `Score & Maturidade`. | — |

---

## 6. Fase 3 · Investigações Aprofundadas (INV) e Diagramas Mermaid

### Gatilhos e priorização (teto de 8 investigações)
Dispare uma Investigação (`INV-001…`) para cada item elegível abaixo, sem duplicar alvo + mesma causa:
1. Todos os achados **Críticos**.
2. Todo serviço APM com taxa de erro ≥ 5% (ou ≥ 1% com mais de 100 erros em 7 dias), p95/p99 +50% frente à semana anterior ou p95 > 1 segundo em endpoint HTTP, ou story Watchdog de erro/latência.
3. Todos os achados **Altos** (Segurança, Confiabilidade, Alertas, Infraestrutura ou Synthetics).
4. Qualquer problema novo descoberto por uma hipótese de outra investigação.

- **Priorização acima de 8 investigações:** 1º Críticos → 2º APM de produção → 3º Segurança Altos → 4º Confiabilidade e Alertas Altos.

### Trilha APM (problemas de aplicação, erro, latência ou Watchdog)
1. Quantifique o sintoma e a série temporal (`aggregate_spans` com `interval`) comparando com a semana anterior.
2. Recorte por `resource_name`, `@http.status_code`, `@error.type`, `@error.message`, `env`, `host`, `version`, porta, IP e User-Agent.
3. Analise **3 a 5 traces reais** via `get_datadog_trace` (root span, caminho crítico, spans com erro ou maior latência, chamadas repetitivas N+1 agrupadas e desfecho).
4. Teste de fato **3 a 6 hipóteses** com queries e números desta coleta (`Confirmada`, `Plausível`, `Possível` ou `Descartada`).
5. Tente inspecionar o código via GitHub MCP no commit das spans (sem acesso: `NV` com motivo).
6. Feche a conclusão: **Conclusiva** apenas com 1 hipótese confirmada por evidência direta e concorrentes descartadas; caso contrário, **Inconclusiva**.

### Trilha Infraestrutura, Segurança e Alertas (achados não-APM)
1. Mapeie linha do tempo, recorrência e lista exata de ativos impactados.
2. Cruze evidências concretas: aplicabilidade real de CVE nos checks/SO dos hosts; contagem de alertas perdidos em `source:alert` (7 dias); curva de crescimento de disco acima de 85%; rotas 200/5xx atingidas por scanners e efeito na taxa de erro.
3. Teste de fato **3 a 5 hipóteses** com evidências numéricas desta coleta e conclua com causa raiz e ações priorizadas.

### Representação visual obrigatória (na Page e no chat)
- **Regra obrigatória para traces reais (`mermaidFlow`):**
  - Sempre que a investigação analisar traces reais, gere o diagrama de fluxo de requisições com o **root span**, o **caminho crítico**, os **spans com erro (vermelho) ou maior latência (amarelo)**, as **chamadas repetitivas agrupadas** e o **desfecho**.
  - Se não houve análise de trace individual, declare explicitamente em `note` e use `mermaidFlow` para a cadeia causal.
- **`mermaidHyps`:** diagrama Mermaid (`flowchart TD`) da árvore de hipóteses (`Sintoma → H1..Hn` com status e evidência curta `→ Causa Raiz → Ações`).
- **`steps[]`:** passos estruturados para `.steps` (entrada/root, serviços ou monitores envolvidos e desfecho) com variantes `ok` (verde), `warn` (amarelo), `err` (vermelho) ou padrão.
- **`hyps[]`:** hipóteses estruturadas para `.hyp` (`{t, label, sev, text}` com rótulo `Confirmada`, `Plausível`, `Possível` ou `Descartada` e severidade coerente).

---

## 7. Fase 4 · Sistema de Pontuação (Score BP-30) e Severidades

### Score de Maturidade Determinístico (nunca inventado nem qualitativo)
- **Fórmula por serviço APM com tráfego (0 a 100):** `Math.round(100 × soma dos pesos ✓ ÷ soma dos pesos aplicáveis)`. Critérios marcados como `NV` ou `'—'` saem do denominador.
- **Distribuição dos 100 pontos (18 critérios `CRIT` detalhados na coluna `Peso no Score` da Seção 5):** **Sinais (35)** · **Alertas (35)** · **Qualidade (15)** · **Governança (15)**.
- **Casos de borda:** serviço com 0 monitores recebe `✗` em `BP-01`+`BP-20`; serviço não-HTTP recebe `'—'` em `BP-18`; conta com 0 logs no Datadog recebe `✗` em Trace↔Logs.
- **Agregação da conta:**
  - `meta.score.value`: média ponderada pelos hits dos últimos 7 dias (score oficial). Use `"Não calculado"` apenas se não houver serviços APM com tráfego ou faltarem os dados base.
  - `meta.pillars`: os 4 pilares calculados pela mesma fórmula determinística (nunca estimativa qualitativa).
  - Calcule também `mediaSimples` (média aritmética dos serviços) e `concentracaoHits` (`{servico, pct, alerta: pct > 70}`).
- **Régua de 4 níveis:** `0–39` Risco alto · `40–59` Em evolução · `60–79` Estável · `80–100` Maduro.
- **Explicação na Page:** preencha `meta.score.note` (fórmula, ponderação, média simples e alerta se 1 serviço concentra > 70% dos hits), `meta.score.levelNote` (exemplo real desta coleta: `'{servico}: X de Y pontos aplicáveis = Z'`) e `meta.score.criteria` (os 18 critérios `CRIT`).

### Níveis de Severidade e Prazos (SLA)
Critérios específicos de cada item estão na Seção 5. Use esta tabela para classificação geral e prazos:

| Severidade | Definição geral | Prazo (SLA) |
|---|---|---|
| **Crítico** | Perda total de detecção em produção, CVE aplicável corrigido ou exposição ativa | `≤ 7 d` |
| **Alta** | Impacto direto em disponibilidade, alertas perdidos/sem destino, risco alto de segurança ou produção sem cobertura essencial | `≤ 30 d` |
| **Média** | Reduz capacidade de análise, gera ruído/custo relevante ou lacuna moderada de governança/segurança | `≤ 90 d` |
| **Baixa** | Higiene operacional, padronização ou instrumentação complementar ausente | Próximo ciclo |
| **Info** | Limites de cobertura da revisão (`NV-001`) e contexto sem ação obrigatória | `—` |

---

# PARTE 2 · Contrato Técnico da Grafana Page e Validação

## 8. Contrato de Dados (`src/data.ts`) e Profundidade das Fichas

### Mapeamento exato `Campo → Origem` em `src/data.ts`
| Campo em `src/data.ts` | Origem e regra de preenchimento |
|---|---|
| `meta.client`, `meta.mcp` | Nome do cliente e nome exato do servidor MCP (`{mcpName}`). |
| `meta.collectedAt`, `meta.window` | Data/hora de início e fim no fuso `America/Sao_Paulo` (escrito) e janela (`'7 d'`). |
| `meta.doneP1` | Contagens exatas dos 8 itens de inventário (Seção 4). |
| `meta.doneP2` | Total de BPs (`30`), quantas têm resultado (`{verified}`) e quantas ficaram `NV`. |
| `meta.keyFindings` | 4 pares `[negrito, texto]` das 4 fichas de maior severidade, com número real e consequência. |
| `meta.impact` | 2 parágrafos: efeito prático dos riscos principais e prioridade de correção. |
| `meta.headline` | Frase de risco geral (`"Risco crítico"` se houver ficha Crítico; `"Risco alto"` se houver ficha Alta). |
| `meta.score` | `{label, value, note, levelNote, mediaSimples?, concentracaoHits?, criteria?}` (Seção 7). |
| `meta.pillars` | 4 itens `[[nome, Sev \| 'OK', 0-100]]` calculados deterministicamente por pilar. |
| `meta.quickWins` | Ações das fichas Crítico, Alta e Média: `[[ação, fichaId, Sev, esforço]]` (prazo do SLA; esforço: `Baixo`, `Médio` ou `Alto`). |
| `findings[]` | `{id, sev, cat, title, evidence, impact, fix, resources[]}`, 1 ficha por problema, ordenada por severidade (`NV-001` para limites/NVs). |
| `extra[id]` | `{ev[], why, steps[], done, conf}` — análise e recomendações do autor sobre os fatos coletados (sinalizar na UI e no chat). |
| `hosts[]` | `{name, up, apps, disk \| null, ntp \| null}` (ignorando loops `snap` em 100%). |
| `services[]` | `{name, env, peak, err, lat}` (`peak` = hits/h em 7 dias em `env:prod`; série vazia = `"sem dado"`). |
| `bps[]` | Exatamente 30 itens `{id, name, st: 'OK' \| 'Crítico' \| 'Alta' \| 'Média' \| 'Baixa' \| 'NV', note}`. |
| `investigations[]` | `{id, title, targetLabel, target, sev, status, mermaidFlow, mermaidHyps, steps[{cls, t, s}], note, hyps[{t, label, sev, text}]}`. |

### Profundidade mínima obrigatória por ficha (`findings[]` e `extra[id]`)
Use IDs por categoria (`SEC-`, `APM-`, `MON-`, `SLO-`, `LOG-`, `INF-`, `SYN-`, `RUM-`, `USO-`, `GOV-`, `NV-001`). Nenhuma ficha pode ter texto genérico de 1 linha:
- **`findings[]`:** `title` com fato objetivo e número real; `evidence`, `impact` e `fix` com ≥ 80 caracteres cada; `resources[]` completo sem `"etc."`.
- **`extra[id]`:**
  - `ev[]` com ≥ 2 fatos coletados contendo números e fontes; `why` com ≥ 100 caracteres;
  - `steps[]` com ≥ 3 passos práticos (incluindo comandos, variáveis `DD_*` ou YAML reais);
  - `done` com critério verificável na Datadog (≥ 60 caracteres) e `conf` no formato `"Alta/Média/Baixa · fonte"`.

---

## 9. Gate Determinístico em Node (Validação Obrigatória)

Execute um script Node validando `src/data.ts` **antes** do `pages build`. Se qualquer item falhar, corrija e reexecute antes de entregar:

1. **Contagens consistentes:** totais em `meta` (`doneP1`, `doneP2`, resumo) batem exatamente com `findings`, `bps` (`bps.length === 30`), `hosts`, `services` e `investigations`.
2. **Profundidade e não duplicidade:** todo achado (exceto `NV-001` Info) possui `extra[id]` cumprindo os mínimos da Seção 8 (`ev.length >= 2`, `why >= 100`, `steps.length >= 3`, `done >= 60`, `conf` preenchido), com IDs únicos e sem duplicidade.
3. **Investigações e diagramas:** todo Crítico e serviço APM elegível (mais Altos priorizados até o teto de 8) tem `INV` com `hyps.length >= 3`, `steps.length >= 3`, `mermaidFlow` e `mermaidHyps` não vazios.
4. **Recálculo independente do Score:** o score oficial, os 4 pilares, `mediaSimples` e `levelNote` conferem por recálculo independente em Node.
5. **Privacidade e ausência de histórico:** `grep` negativo em `src/data.ts` e `src/App.tsx` para `'execução anterior'`, `'recoleta'`, `'mudou desde'`, tokens, senhas, CPFs, e-mails completos de pessoas, IPs completos de clientes e URLs públicas de dashboard.

---

## 10. Contrato Visual da Page (`src/App.tsx`)

### 10.1 Princípios de estilo e regra central da severidade
- **Estilização nativa:** `@grafana/pages` (`useUrlState` para `tab`, `sev`, `bp`), CSS escopado em `.dd` usando exclusivamente variáveis `--grafana-page-*`, sem pack externo, `pages.design.json` nem tema Datadog.
- **Tokens de severidade:** Crítico e Alta = `var(--grafana-page-error)` · Média = `var(--grafana-page-warning)` · Baixa = `#3274D9` (azul fixo para diferenciar de OK) · Info = `var(--grafana-page-text-secondary)` · OK = `var(--grafana-page-success)` · NV = `var(--grafana-page-text-disabled)`.
- **Regra da faixa lateral (6px):** severidade aparece como faixa lateral colorida (`.sev` em cards; `.srow` em linhas de tabela) com texto colorido `SevTxt`. Não usar pill de severidade nas tabelas de Cobertura, Verificações e Score (pills apenas em cabeçalho de investigação, hipótese e pilares).
- **Responsividade e acessibilidade:** layout responsivo até `400 px` (breakpoint `720 px`), `tabular-nums` em números, foco visível e `prefers-reduced-motion`.

### 10.2 Estrutura fixa das 6 abas
Slugs e ordem obrigatória: `resumo` (**Resumo Executivo**) · `score` (**Score & Maturidade**) · `investigacoes` (**Investigações**) · `achados` (**Achados**) · `cobertura` (**Cobertura & Infra**) · `verificacoes` (**Verificações**).

1. **Resumo Executivo (`resumo`):**
   - Hero de classificação geral (`meta.headline` + contagens) e narrativa `.card.narr` em 3 blocos (*O que foi feito*, *Principais achados*, *Impacto na observabilidade*) + nota de instantâneo estático.
   - 5 cards clicáveis por severidade filtrando `achados`, distribuição (donut SVG + barras empilhadas categoria × severidade) e 4 cards de Principais riscos.
2. **Score & Maturidade (`score`):** Score real (ou `"Não calculado"`), régua de 4 níveis, 4 pilares com barras, bloco `"Como funciona o sistema de pontuação"` (fórmula, tabela `CRIT` e exemplo real) e tabela `"Plano de ganho rápido"` com esforço e prazo SLA.
3. **Investigações (`investigacoes`):** 1 card por INV com diagramas **Mermaid (`mermaidFlow` e `mermaidHyps`)**, fluxo `.steps` (`ok`, `warn`, `err`), nota de limites e hipóteses `.hyp`.
4. **Achados (`achados`):**
   - Filtros por severidade + `FindingCard` colapsável pelo cabeçalho inteiro (`role="button"`, Enter/Espaço, **sem botões `"Expandir"` nem `"Copiar"`**).
   - Quando aberta, exibe Evidência, Por que importa, Como corrigir (`ol.steps2`), Critério de conclusão, Recursos afetados (`.chip`) e nota de confiança/prazo.
5. **Cobertura & Infra (`cobertura`):** Matriz de serviços de produção (pico hits/h + Monitor de erro e latência `✔ Sim`/`✘ Não`) e grid de hosts (status, apps, disco > 85% vermelho / > 70% amarelo / verde, NTP > 1 segundo amarelo, `NV` se `null`, nota de limites).
6. **Verificações (`verificacoes`):** barra `.stack` proporcional a 30, filtros + busca e tabela (`ID`, `Verificação`, `Nota`) com faixa `.srow` (sem coluna de resultado).

### 10.3 Extensões pontuais do template (congelar após aplicar)
Se `src/App.tsx` copiado da Page template ainda não possuir os 2 itens abaixo, incorpore-os uma única vez e mantenha `src/App.tsx` congelado nas execuções seguintes:
1. Renderização de `mermaidFlow` e `mermaidHyps` via `mermaid` sincronizado ao tema `--grafana-page-*` (scroll horizontal e fallback limpo sem texto cru ou erro se o pacote não carregar).
2. Bloco `.card` `"Como funciona o sistema de pontuação"` na aba `Score & Maturidade` exibindo fórmula, tabela dos 18 critérios `meta.score.criteria` por pilar e exemplo real.

---

## 11. Capturas Obrigatórias, Entrega e Resposta no Chat

1. **Capturas obrigatórias após o build:**
   - Capture screenshots das **6 abas** em **desktop**, **400 px** (mobile) e **tema claro** usando seletores únicos (exemplo: `#root .tab:nth-child(N)`).
   - Confira Achados (com filtro ativo e 1 ficha aberta) e Investigações (Mermaid + `.steps` + `.hyp`), corrigindo qualquer corte ou sobreposição antes de responder.
2. **Entrega:** entregue sempre como rascunho; publique somente se o usuário pedir (perguntando antes pasta ou link não listado).
3. **Resposta no chat** (breve, em português do Brasil, nesta ordem fixa):
   1. Servidor MCP (`{mcpName}`) e link/status da Page (rascunho ou publicada).
   2. **Comprovação do Gate:** `'30/30 BPs verificadas ({verified} com resultado, {nv} NV) · {qtdInv} INVs · {qtdFindings} fichas validadas · build + capturas desktop/400px/tema claro OK'`.
   3. Score da conta (valor real ou `"Não calculado"`, 4 pilares, média simples e alerta > 70% se aplicável) e principal ação de ganho rápido.
   4. Achados por severidade e os 3 mais urgentes (lembrando que `extra[id]` contém análise e recomendações do autor sobre fatos coletados).
   5. Investigações: alvo, status, causa raiz e **diagramas Mermaid completos** (fluxo do trace/investigação e árvore de hipóteses).
   6. Itens que ficaram `NV` (APIs ausentes no MCP) e, **somente no chat** (se houver snapshot anterior), o que mudou desde a execução anterior.
