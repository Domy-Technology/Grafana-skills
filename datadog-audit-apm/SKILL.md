---
name: datadog-audit-apm
description: >-
  Módulo especialista de APM, Correlação, Synthetics e RUM da auditoria Datadog
  (executado pelo orquestrador datadog-account-health-review). Audita saúde
  APM, Watchdog, BP-05, BP-06, BP-07, BP-12, BP-14, BP-15, BP-16, BP-17, BP-18
  e correlações Logs/DBM/Código, gravando area-apm.json.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura) e cache
  base em /tmp/dd-audit/{mcpSlug}/.
metadata:
  author: Domy
  version: "5.0"
  language: pt-BR
  role: specialist
---

# Domy · Datadog Audit · APM, Correlação, Synthetics e RUM

Módulo especialista acionado pelo orquestrador `datadog-account-health-review` para auditar **Aplicações (`APM`), Correlação (`COR`), Monitoramento Sintético (`SYN`) e Real User Monitoring (`RUM`)**.

---

## 1. Salvaguardas Obrigatórias

1. **Somente leitura e sem IA nativa da Datadog:** nunca use `execute_code_write`, métodos mutáveis nem Watchdog RCA/Explains ou Bits AI (stories do Watchdog são apenas sinal de entrada).
2. **Zero chute de métricas:** use exclusivamente os nomes reais de `trace.*`, `runtime.*` e `jvm.*` descobertos via `v1.MetricsApi.listActiveMetrics` no cache `base-telemetry.json`.
3. **Série vazia não é zero confirmado:** cruze `trace.{op}.errors` vazia com `v2.SpansApi.aggregateSpans` (`status:error` por `service`) para diferenciar `"0 erros reais"` de `"sem dado"`.
4. **Zero `NV` por atalho e PT-BR:** marque `NV` apenas quando não houver ferramenta/dado real (ex.: `Trace ↔ DBM` é sempre `NV` no MCP).

---

## 2. Entradas Esperadas e Coletas Complementares

Leia `/tmp/dd-audit/{mcpSlug}/`:
- `meta.json`, `base-config.json` (testes Synthetics via `v1.SyntheticsApi.listTests()` e aplicações RUM via `v2.RUMApi.getRUMApplications()`);
- `base-telemetry.json` (`listActiveMetrics`, hits/erros/p50/p95/p99 de 7 dias vs semana anterior, `aggregateSpans` para `BP-05`/`06`/`18`, Watchdog 30 dias, `ingested_spans`/`indexed_spans` e logs 7 dias).

**Coleta complementar exclusiva deste módulo (máximo 1 chamada se necessário):**
- Para `BP-15` (propagação de contexto), inspecione **3 a 5 traces distribuídos** (`listSpansGet` / `get_datadog_trace`) focando spans `client`/`producer` (`@peer.service`, `@out.host`).
- Se `estimated_usage.logs.ingested_events` veio vazio, confirme com `analyze_datadog_logs` (`SELECT status, count(*) FROM logs GROUP BY status`, `from: now-7d`), onde vazio significa 0 logs.

---

## 3. Verificações Obrigatórias (5 Categorias + 9 Boas Práticas)

| Código | Nome | O que verificar e como coletar | Critério de severidade | Sinal no Score |
|---|---|---|---|---|
| `Categoria` | Saúde dos serviços APM | Avaliar hits, erros, taxa de erro (7 dias), p50/p95/p99 atual comparado à semana anterior, top endpoints ofensores e tags `env`/`service`/`version`. | Sinalizar serviços sem `version`, nome genérico, erro ≥ 5% (ou ≥ 1% com > 100 erros), p95/p99 +50% ou p95 > 1 s HTTP (enviar para `rcaCandidates[]`). | — |
| `Categoria` | Alertas Watchdog (30 dias) | `v2.EventsApi.listEvents` / `search_datadog_events` com `source:watchdog` deduplicado por `story_key` (`/watchdog/story/{storyKey}`); 1 achado por serviço. | **Alta:** story `ongoing` em `env:prod` ou 3 ou mais stories no serviço (enviar erro/latência para `rcaCandidates[]`). **Média:** demais stories. | — |
| `BP-05` | Unified Service Tagging | Comparar valores de `env`, `service` e `version` entre spans APM, hosts, containers, logs e Synthetics. | **Média:** grafias diferentes de `env`, hosts/containers APM sem `service`/`env` ou `version` divergente entre APM e logs. | Sinais: **5** (`BP-05`) |
| `BP-06` | Cardinalidade de recursos | Calcular `CARDINALITY` de `resource_name` por serviço (7 dias) e procurar rotas contendo IDs dinâmicos não parametrizados. | **Média:** mais de 500 recursos distintos por serviço ou rotas com IDs em claro. | Qualidade: **5** (`BP-06`) |
| `BP-07` | Retenção de traces | Comparar `datadog.estimated_usage.apm.ingested_spans` e `indexed_spans` (7 dias e mês) e presença de retention filter para erros. | **Média:** retenção abaixo de 0,1% com erro relevante, acima de 50% ou sem filtro de retenção de erros. Sem dado: `NV`. | — |
| `BP-15` | Propagação de contexto | Inspecionar spans `client`/`producer` (`@peer.service`/`@out.host`) em 3 a 5 traces distribuídos. | **Média:** traces quebrados, mais de 80% com apenas 1 serviço apesar de chamadas externas ou estilos de header divergentes. | Sinais: **5** (`BP-15`) |
| `BP-16` | Runtime metrics | Verificar métricas reais `runtime.*`, `jvm.*` descobertas via `listActiveMetrics` por serviço (24 horas). | **Média:** serviço com problema de latência ou candidato a RCA. **Baixa:** demais serviços sem runtime metrics. | Sinais: **5** (`BP-16`) |
| `BP-17` | Continuous Profiler | Verificar `datadog.estimated_usage.profiling.{hosts,containers}` e spans com `@_dd.profiling.enabled:1` por serviço. | **Média:** serviço com latência inconclusiva. **Baixa:** demais sem profiler. Sem atribuição por serviço: `NV`. | Sinais: **5** (`BP-17`) |
| `BP-18` | Mapeamento de erros HTTP | Agrupar spans HTTP top-level por `service`, `@http.status_code` e `status`. | **Média:** 5xx com `status:ok`, 4xx (exceto 429) marcadas como erro acima de 1% ou 100 spans, ou erro sem `@error.type`/`@error.message`. | Qualidade: **5** (`BP-18`, só HTTP) |
| `Categoria` | Trace ↔ Logs (`COR`) | Rodar `analyze_datadog_logs` (7 dias). Se 0 logs, gerar 1 achado `'APM sem logs no Datadog'`; se houver logs, calcular percentual com `@dd.trace_id:*` por serviço. | **Média:** conta APM sem logs no Datadog ou serviços sem correlação de `trace_id`. | Sinais: **10** (`COR-LOGS`) |
| `Categoria` | Trace ↔ DBM (`COR`) | **Sempre `NV`** (`'não há ferramenta de DBM no MCP'`); registrar em `nv[]` e recomendar `DD_DBM_PROPAGATION_MODE=full`. | Não gera ficha própria (vai para `NV-001`). | — |
| `Categoria` | APM ↔ Código (`COR`) | Verificar `@git.repository_url:*` e `@git.repository.id:*` por serviço (sem acesso GitHub ao repo: registrar em `nv[]`). | **Média:** serviços com taxa de erro alta sem repositório vinculado. **Baixa:** demais serviços sem vínculo. | Governança: **5** (`COR-REPO`) |
| `BP-12` | Testes Synthetics | Avaliar `listTests()` (total, `status:paused`, tipos, locations, Private Locations `"stopped reporting"`) cruzando com domínios públicos das spans. | **Alta:** serviço público sem teste ativo. **Média:** teste pausado ou falhando há mais de 24 horas. **Baixa:** apenas 1 location ou sem destinatário. | Alertas: **5** (`BP-12`, só público) |
| `BP-14` | Real User Monitoring (RUM) | Verificar `getRUMApplications()`, sessões estimadas, nomes duplicados/teste, privacidade Session Replay e correlação `@_dd.origin:rum` com APM. | **Média:** RUM sem spans correlacionadas ou Session Replay como `allow`. **Baixa:** sem `version`/`env` ou apps de teste abandonados. | Sinais: **5** (`BP-14`, só frontend) |

---

## 4. Casos de Borda e Receitas Práticas de Correção

- **Critérios não aplicáveis no Score (`'na'`):** serviço não-HTTP recebe `na` em `BP-18`; serviço interno recebe `na` em `BP-12`; serviço backend puro sem frontend recebe `na` em `BP-14`; conta com 0 logs recebe `fail` em `COR-LOGS`.
- **Receitas concretas para `extra[id].steps[]`:**
  - `BP-05`: padronizar `DD_ENV`, `DD_SERVICE` e `DD_VERSION` no deployment e no `datadog.yaml`.
  - `BP-15`: definir `DD_TRACE_PROPAGATION_STYLE=datadog,tracecontext` nos serviços emissores e receptores.
  - `BP-16` / `BP-17`: habilitar `DD_RUNTIME_METRICS_ENABLED=true` e `DD_PROFILING_ENABLED=true`.
  - `BP-18`: configurar `DD_TRACE_HTTP_SERVER_ERROR_STATUSES=500-599` e registrar exceções com `span.setTag('error.type', ...)` / `error.message`.
  - `COR`: habilitar `DD_LOGS_INJECTION=true` (Trace↔Logs), `DD_DBM_PROPAGATION_MODE=full` (DBM) e `DD_GIT_REPOSITORY_URL` + `DD_GIT_COMMIT_SHA` (APM↔Código).
  - `BP-14`: configurar `allowedTracingUrls` no SDK RUM e `defaultPrivacyLevel: 'mask-user-input'` no Session Replay.

---

## 5. Contrato de Saída (`/tmp/dd-audit/{mcpSlug}/area-apm.json`)

Grave o JSON validado contendo exatamente:
- `area: "apm"`, `mcpSlug`, `collectedAt`;
- `bps[]`: exatamente **9 itens** (`BP-05`, `BP-06`, `BP-07`, `BP-12`, `BP-14`, `BP-15`, `BP-16`, `BP-17`, `BP-18`);
- `serviceTelemetry[]`: por serviço APM, hits 7 dias (usado na ponderação do Score), taxa de erro, p50/p95/p99 atual vs semana anterior, `isHttp`, `isPublic` e `hasFrontend`;
- `findings[]` e `extra{}`: prefixos `APM-`, `SYN-` e `RUM-`, ordenados por severidade, cumprindo todos os mínimos de profundidade;
- `nv[]`: sempre inclui `Trace ↔ DBM` + qualquer outra lacuna real;
- `rcaCandidates[]`: todo serviço APM com erro ≥ 5% (ou ≥ 1% com > 100 erros 7 dias), p95/p99 +50%, p95 > 1 s HTTP ou Watchdog de erro/latência (`track: "apm"`), além de achados **Altos** de `SYN`/`RUM` (`track: "infra-sec-alert"`);
- `scoreSignals`: por serviço APM com tráfego, `{ "{service}": { "BP-05", "COR-LOGS", "BP-16", "BP-17", "BP-15", "BP-14", "BP-12", "BP-18", "BP-06", "COR-REPO": "pass" | "fail" | "na" | "nv" } }`.
