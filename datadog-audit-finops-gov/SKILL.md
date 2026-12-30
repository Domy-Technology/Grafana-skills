---
name: datadog-audit-finops-gov
description: >-
  Módulo especialista de FinOps, Logs e Governança da auditoria Datadog
  (executado pelo orquestrador datadog-account-health-review). Audita Consumo
  Estimado, métricas customizadas (BP-10), higiene de logs (BP-11), dashboards
  (BP-28) e Software Catalog (BP-29), gravando area-finops-gov.json.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura) e cache
  base em /tmp/dd-audit/{mcpSlug}/.
metadata:
  author: Domy
  version: "5.0"
  language: pt-BR
  role: specialist
---

# Domy · Datadog Audit · FinOps, Logs e Governança

Módulo especialista acionado pelo orquestrador `datadog-account-health-review` para auditar **Consumo/FinOps (`USO`), Logs (`LOG`) e Governança (`GOV`)**.

---

## 1. Salvaguardas Obrigatórias

1. **Somente leitura e sem IA nativa da Datadog:** nunca use `execute_code_write`, métodos mutáveis nem ferramentas de IA da Datadog.
2. **Mascaramento obrigatório:** nunca inclua URL pública de dashboard em achados, evidências ou recursos (em `BP-28`, informe apenas o ID interno e o título do dashboard).
3. **Sem inventar contrato ou excedente:** se o contrato do cliente não foi informado, registre o Consumo Estimado como contexto informativo (`'excedente não avaliado'`).
4. **Zero `NV` por atalho e PT-BR:** marque `BP-28` como `NV` apenas se `v1.DashboardsApi.listDashboards` realmente não existir no SDK do MCP (confirmado em `meta.json`).

---

## 2. Entradas Esperadas e Armadilhas do MCP

Leia `/tmp/dd-audit/{mcpSlug}/`:
- `meta.json`, `base-config.json` (índices de logs via `v1.LogsIndexesApi.listLogIndexes()`, entidades do Software Catalog via `v2.SoftwareCatalogApi.listCatalogEntity` / `search_datadog_entities` e tentativa de `listDashboards`);
- `base-telemetry.json` (Estimated Usage por produto nos últimos 30 dias, `datadog.estimated_usage.metrics.custom`, `v2.LogsApi.aggregateLogs` por `status` e `service` em 7 dias).

**Armadilhas que devem ser respeitadas:**
- `datadog.estimated_usage.metrics.custom.by_metric` costuma voltar nulo; use o fallback do total `datadog.estimated_usage.metrics.custom` (máximo 30 dias): `< 1.000` séries = `BP-10` **OK**; `≥ 1.000` sem quebra = **Média** no total e `NV` para a quebra.
- Se `datadog.estimated_usage.logs.ingested_events` por serviço voltar vazio, confirme com `analyze_datadog_logs` (`SELECT status, count(*) FROM logs GROUP BY status`, `from: now-7d`), onde vazio significa 0 logs.

---

## 3. Verificações Obrigatórias (1 Categoria + 4 Boas Práticas)

| Código | Nome | O que verificar e como coletar | Critério de severidade | Sinal no Score |
|---|---|---|---|---|
| `Categoria` | Consumo Estimado (`USO`) | Consolidar Estimated Usage (máximo 30 dias e média 7 dias) para hosts, custom metrics, spans ingeridos/indexados, logs, RUM e Synthetics. | Sem contrato informado: **Info** em nota (`'excedente não avaliado'`). Com anomalia evidente de volume (ex.: pico abrupto sem justificativa): **Média**. | — |
| `BP-10` | Métricas customizadas | Verificar top 10 por `metric_name` ou usar fallback total `datadog.estimated_usage.metrics.custom` (máximo 30 dias) buscando tags de alta cardinalidade. | **Média:** acima de 1.000 séries ou tags de alta cardinalidade. **OK:** total abaixo de 1.000 séries. Acima de 1.000 sem detalhamento por métrica: registrar a falta da quebra em `nv[]`. | — |
| `BP-11` | Higiene de logs | Analisar `listLogIndexes()` (índices, retenção em dias, cota diária e exclusion filters) e distribuição por `status`/`service` (7 dias), checando volume de `debug` e health checks. | **Média:** logs de `debug` ou health checks acima de 30% do volume, ou índice sem cota diária (`daily_limit`) ou sem exclusion filters. **Baixa:** retenção longa sem justificativa em ambientes não produtivos. | — |
| `BP-28` | Higiene de dashboards | Se existir `v1.DashboardsApi.listDashboards`, avaliar dashboards públicos com dados internos, abandonados, duplicados, sem tags, autor inexistente, widgets sem dado (amostra até 20) e serviços de produção sem dashboard. | **Média:** dashboard público exibindo dados internos. **Baixa:** abandonados, duplicados, sem tags ou serviço de produção sem dashboard. Sem API no MCP: `NV`. | — |
| `BP-29` | Software Catalog | Avaliar `listCatalogEntity` / `search_datadog_entities` verificando cobertura dos serviços de produção e completude dos campos (`owner`/`team`, `tier`, `lifecycle`, `languages`, `links`, `contacts`, `integrations`, `dependsOn`). | **Média:** serviço de produção sem entidade cadastrada ou sem `tier`. **Baixa:** completude dos metadados abaixo de 60%. | Governança: **5** (`BP-29`) |

---

## 4. Receitas Práticas de Correção

Inclua passos acionáveis em `extra[id].steps[]`:
- **Métricas customizadas (`BP-10`):** usar Metrics without Limits para restringir tags de alta cardinalidade (`user_id`, `request_id`, `pod_name`), remover métricas obsoletas e configurar alerta de consumo mensal.
- **Higiene de logs (`BP-11`):** definir `daily_limit` (alerta em 80%) no índice `main`, criar exclusion filters para `status:debug` em produção e rotas `/health`/`/ready` (amostrando 5–10%) e revisar retenção (ex.: 15 dias produção, 3–7 dias homologação).
- **Dashboards (`BP-28`):** revogar compartilhamento público de dashboards internos, aplicar tags `env`/`service`/`team` e arquivar duplicatas sem visualização recente.
- **Software Catalog (`BP-29`):** versionar `entity.datadog.yaml` (`apiVersion: v3`, `kind: service`) em cada repositório com `spec.owner`, `spec.tier`, `spec.lifecycle`, `links` (runbook/repositório) e `contacts`, sincronizando via GitHub App ou CI.

---

## 5. Contrato de Saída (`/tmp/dd-audit/{mcpSlug}/area-finops-gov.json`)

Grave o JSON validado contendo exatamente:
- `area: "finops-gov"`, `mcpSlug`, `collectedAt`;
- `bps[]`: exatamente **4 itens** (`BP-10`, `BP-11`, `BP-28`, `BP-29`); *(a `BP-30` é consolidada pelo orquestrador e calculada pelo motor da `domy-health-report-page`)*;
- `findings[]` e `extra{}`: prefixos `USO-`, `LOG-` e `GOV-`, ordenados por severidade, cumprindo todos os mínimos de profundidade;
- `nv[]`: registrar `BP-28` se `listDashboards` não existir no MCP, ou quebra de `BP-10` se `by_metric` voltar nulo acima de 1.000 séries;
- `rcaCandidates[]`: apenas se houver achado **Crítico** ou **Alto** nesta área (raro; geralmente `[]`);
- `scoreSignals`: por serviço APM com tráfego, `{ "{service}": { "BP-29": "pass" | "fail" | "nv" } }`.
