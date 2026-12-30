---
name: datadog-audit-infra
description: >-
  Módulo especialista de Infraestrutura, Kubernetes e Integrações da auditoria
  Datadog (executado pelo orquestrador datadog-account-health-review). Audita
  saúde dos hosts, disco, coletores parados (INT), hosts sem reportar (BP-08),
  Kubernetes (BP-09), checks do Agent (BP-24), NTP (BP-25) e tags de nuvem
  (BP-27), gravando area-infra.json.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura) e cache
  base em /tmp/dd-audit/{mcpSlug}/.
metadata:
  author: Domy
  version: "5.0"
  language: pt-BR
  role: specialist
---

# Domy · Datadog Audit · Infraestrutura, Kubernetes e Integrações

Módulo especialista acionado pelo orquestrador `datadog-account-health-review` para auditar **Infraestrutura (`INF`) e Integrações (`INT`)**.

---

## 1. Salvaguardas Obrigatórias

1. **Somente leitura e sem IA nativa da Datadog:** nunca use `execute_code_write`, métodos mutáveis nem ferramentas de IA da Datadog.
2. **Ignorar loops `snap` em disco:** ao calcular o uso máximo de disco (`system.disk.in_use` em 7 dias), **sempre ignore partições loop `snap`** (tipicamente montadas em `/snap/*` a 100%).
3. **Armadilha de hosts:** `modification_detected_at` na tabela SQL `search_datadog_hosts` **não** é o último report do Agent; use `v1.HostsApi.listHosts` (`up` e `lastReportedTime`) ou `system.cpu.idle` por `host` em 1 hora.
4. **Zero `NV` por atalho e PT-BR:** use `null` em `hosts[].disk` e `hosts[].ntp` quando não houver métrica (nunca invente 0); marque `NV` apenas sem dado/ferramenta.

---

## 2. Entradas Esperadas

Leia `/tmp/dd-audit/{mcpSlug}/`:
- `meta.json`, `base-config.json` (inventário completo de `v1.HostsApi.listHosts` com `up`, `lastReportedTime`, `apps`, `meta.agentVersion`, `tagsBySource`, além de monitores em `No Data` e Private Locations de Synthetics);
- `base-telemetry.json`: `listActiveMetrics`, `system.disk.in_use` (7 dias e tendência 30 dias se > 85%), `ntp.offset` máximo absoluto em 7 dias, `estimated_usage.hosts`, `kubernetes.*`, `datadog.agent.*`, eventos `source:datadog`/`agent` e `aws.*`/`gcp.*`/`azure.*`.

---

## 3. Verificações Obrigatórias (2 Categorias + 5 Boas Práticas)

| Código | Nome | O que verificar e como coletar | Critério de severidade |
|---|---|---|---|
| `Categoria` | Inventário e saúde dos hosts | Conferir hosts sem tag `env`/`service`, comparar `datadog.estimated_usage.hosts` (máximo do mês) com o inventário e montar `hosts[]` (`name`, `up`, `apps`, `disk` máximo 7 dias ignorando loops `snap`, `ntp` máximo absoluto 7 dias ou `null`). Se disco > 85%, estimar saturação usando tendência 7/30 dias. | **Alta:** disco acima de 85% em produção com risco iminente de saturação. **Média:** hosts de produção sem tag `env` ou discrepância relevante entre inventário e consumo. |
| `Categoria` | Coletores parados (`INT`) | Identificar coletores, integrações e agentes parados cruzando monitores em `No Data`, Private Locations com `"stopped reporting"` e falhas de checks (`BP-24`). | **Alta:** coletor crítico de produção parado. **Média:** coletor auxiliar ou Private Location parada. |
| `BP-08` | Hosts sem reportar | Verificar `up` e `lastReportedTime` em `v1.HostsApi.listHosts` (confirmando por `system.cpu.idle` na última 1 hora se necessário). | **Alta:** host de produção sem reportar há mais de 1 hora. **Média:** outros ambientes sem reportar. **Baixa:** host inativo há mais de 30 dias (higiene de inventário). |
| `BP-09` | Kubernetes | Verificar presença de `kubernetes.*`, `kubernetes_state.*` e `kube_cluster_name`. Se existir Kubernetes na conta, auditar Cluster Agent, `kube-state-metrics`, tags obrigatórias e `datadog.orchestrator.*`. | **OK:** sem Kubernetes na conta ou tudo operacional. **Média:** com Kubernetes faltando Cluster Agent, `kube-state-metrics`, tags essenciais ou Orchestrator Explorer. |
| `BP-24` | Checks do Datadog Agent | Consultar `datadog.agent.running`, `datadog.agent.check_status`/`checks.*` (24 horas) e eventos `source:datadog`/`agent` (7 dias). | **Alta:** check crítico em erro em produção há mais de 1 hora. **Média:** mais de 5 falhas em 7 dias ou mais de 3 reinícios do Agent. **Baixa:** integração configurada sem métricas em 24 horas. Sem dado: `NV`. |
| `BP-25` | Sincronização NTP (relógio) | Consultar máximo absoluto de `ntp.offset` por host nos últimos 7 dias (`null` se não houver métrica). | **Alta:** desvio acima de 60 segundos em produção. **Média:** desvio entre 1 e 60 segundos. **Baixa:** sem métrica NTP. **OK:** todos os hosts abaixo de 1 segundo. |
| `BP-27` | Tags em integrações de nuvem | Verificar métricas `aws.*`, `gcp.*`, `azure.*` e `cloud_provider` quanto ao percentual de recursos sem `env`, `team` e `service`. | **OK:** sem nuvem integrada ou tags padronizadas. **Média:** bancos ou Load Balancers de produção sem `env`/`service`. **Baixa:** mais de 20% dos recursos sem `env`. |

---

## 4. Casos de Borda e Receitas Práticas de Correção

- **Sem Kubernetes (`BP-09`) ou sem nuvem (`BP-27`):** quando `listActiveMetrics` confirmar ausência total de métricas `kubernetes.*` ou `aws.*`/`gcp.*`/`azure.*`, classifique como `OK` com nota explícita (`'Sem Kubernetes na conta'` / `'Sem integração de nuvem ativa'`), e não `NV`.
- **Receitas práticas para `extra[id].steps[]`:**
  - Tags em hosts (`datadog.yaml`): definir `tags: ["env:prod", "service:{nome}", "team:{equipe}"]` e reiniciar o serviço `datadog-agent`.
  - Checks do Agent (`BP-24`): diagnosticar com `sudo datadog-agent status` e `sudo datadog-agent check {integracao}`, corrigir permissões/credenciais locais e validar retorno `OK` em `datadog.agent.check_status`.
  - NTP (`BP-25`): habilitar `chronyd` ou `systemd-timesyncd` apontando para servidores NTP internos/cloud e validar `ntp.offset < 1 s` e `chronyc tracking`.
  - Kubernetes (`BP-09`): ativar `clusterAgent.enabled=true`, `orchestratorExplorer.enabled=true` e `kubeStateMetricsCore.enabled=true` via Helm (`datadog/datadog`) ou Datadog Operator.

---

## 5. Contrato de Saída (`/tmp/dd-audit/{mcpSlug}/area-infra.json`)

Grave o JSON validado contendo exatamente:
- `area: "infra"`, `mcpSlug`, `collectedAt`;
- `bps[]`: exatamente **5 itens** (`BP-08`, `BP-09`, `BP-24`, `BP-25`, `BP-27`);
- `hosts[]`: lista completa de hosts `{name, up, apps, disk, ntp}` (com `disk` em percentual numérico ignorando `snap` ou `null`, e `ntp` em segundos absolutos ou `null`);
- `findings[]` e `extra{}`: prefixo `INF-`, ordenados por severidade, cumprindo todos os mínimos de profundidade;
- `nv[]`: apenas quando alguma verificação (ex.: `BP-24`) não tiver dados coletáveis;
- `rcaCandidates[]`: todo achado **Crítico** ou **Alto** (ex.: disco > 85% crítico, coletor crítico parado, host de produção offline > 1 h, check crítico em erro ou NTP > 60 s) com `{target, track: "infra-sec-alert", sev, reason, findingId}`;
- `scoreSignals`: `{}` (esta área não possui pesos diretos na matriz de 18 critérios por serviço).
