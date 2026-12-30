---
name: datadog-audit-finops-gov
description: >-
  Auditoria especializada avulsa de FinOps, Logs e Governança no Datadog pela
  Domy (somente leitura, sem Bits AI). Audita Consumo Estimado, métricas
  customizadas (BP-10), higiene de logs (BP-11), dashboards (BP-28) e Software
  Catalog (BP-29), entregando diagnóstico profundo e plano de ação no chat.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura).
metadata:
  author: Domy
  version: "5.1"
  language: pt-BR
  role: specialist
---

# Domy · Datadog Audit · FinOps, Logs e Governança

Skill especialista para auditorias avulsas profundas de **Consumo/FinOps (`USO`), Logs (`LOG`) e Governança (`GOV`)** no Datadog (também compatível com `/tmp/dd-audit/{mcpSlug}/`).

---

## 1. Salvaguardas Obrigatórias

1. **Somente leitura e sem IA nativa da Datadog:** nunca use `execute_code_write`, métodos mutáveis nem ferramentas de IA da Datadog.
2. **Mascaramento obrigatório:** nunca inclua URL pública de dashboard em achados, evidências ou recursos (em `BP-28`, informe apenas o ID interno e o título do dashboard).
3. **Sem inventar contrato ou excedente:** se o contrato do cliente não foi informado, registre o Consumo Estimado como contexto informativo (`'excedente não avaliado'`).
4. **Zero `NV` por atalho e PT-BR:** marque `BP-28` como `NV` apenas se `v1.DashboardsApi.listDashboards` realmente não existir no SDK do MCP (confirmado em `meta.json`).

---

## 2. Descoberta do MCP, Coleta e Armadilhas

1. **Escolha do MCP (uso avulso):** se o servidor MCP da Datadog ainda não foi escolhido na conversa, pergunte via `assistant_question` tipo `single` e valide operações com `search_datadog_sdk`.
2. **Reuso de cache ou coleta própria:**
   - Se `/tmp/dd-audit/{mcpSlug}/base-config.json` e `base-telemetry.json` já existirem no sandbox, reaproveite-os.
   - Caso contrário, rode **1 script `execute_code`** coletando `listLogIndexes()`, `listCatalogEntity`/`search_datadog_entities`, tentativa de `listDashboards`, Estimated Usage (30 d), `metrics.custom` (30 d) e `aggregateLogs` (`status`×`service` 7 d).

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

## 5. Entrega no Chat e Contrato JSON Opcional (`area-finops-gov.json`)

- **Entrega avulsa no chat:** entregue Consumo Estimado (`'excedente não avaliado'` sem contrato), status de `BP-10`/`BP-11`/`BP-28`/`BP-29`, fichas `USO-`/`LOG-`/`GOV-` e itens `NV`. Se o usuário pedir Grafana Page, consulte `domy-health-report-page` via `search_skills`.
- **Contrato JSON (se gravar `/tmp/dd-audit/{mcpSlug}/area-finops-gov.json` no sandbox):**
  - `area: "finops-gov"`, `mcpSlug`, `collectedAt`, `bps[]` (`BP-10`, `BP-11`, `BP-28`, `BP-29`), `findings[]` + `extra{}` (`USO-`/`LOG-`/`GOV-`), `nv[]`, `rcaCandidates[]` e `scoreSignals` (`BP-29` por serviço).
