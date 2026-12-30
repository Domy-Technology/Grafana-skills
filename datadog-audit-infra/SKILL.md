---
name: datadog-audit-infra
description: >-
  Auditoria especializada avulsa de Infraestrutura, Kubernetes e Integrações no
  Datadog pela Domy (somente leitura, sem Bits AI). Audita saúde dos hosts,
  disco, coletores parados (INT), hosts sem reportar (BP-08), Kubernetes
  (BP-09), checks do Agent (BP-24), NTP (BP-25) e tags de nuvem (BP-27),
  entregando diagnóstico profundo e plano de ação no chat.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura).
metadata:
  author: Domy
  version: "5.1"
  language: pt-BR
  role: specialist
---

# Domy · Datadog Audit · Infraestrutura, Kubernetes e Integrações

Skill especialista para auditorias avulsas profundas de **Infraestrutura (`INF`) e Integrações (`INT`)** no Datadog (também compatível com `/tmp/dd-audit/{mcpSlug}/`).

---

## 1. Salvaguardas Obrigatórias

1. **Somente leitura e sem IA nativa da Datadog:** nunca use `execute_code_write`, métodos mutáveis nem ferramentas de IA da Datadog.
2. **Ignorar loops `snap` em disco:** ao calcular o uso máximo de disco (`system.disk.in_use` em 7 dias), **sempre ignore partições loop `snap`** (tipicamente montadas em `/snap/*` a 100%).
3. **Armadilha de hosts:** `modification_detected_at` na tabela SQL `search_datadog_hosts` **não** é o último report do Agent; use `v1.HostsApi.listHosts` (`up` e `lastReportedTime`) ou `system.cpu.idle` por `host` em 1 hora.
4. **Zero `NV` por atalho e PT-BR:** use `null` em `hosts[].disk` e `hosts[].ntp` quando não houver métrica (nunca invente 0); marque `NV` apenas sem dado/ferramenta.

---

## 2. Descoberta do MCP, Coleta e Reuso de Cache

1. **Escolha do MCP (uso avulso):** se o servidor MCP da Datadog ainda não foi escolhido na conversa, pergunte via `assistant_question` tipo `single` e valide operações com `search_datadog_sdk`.
2. **Reuso de cache ou coleta própria:**
   - Se `/tmp/dd-audit/{mcpSlug}/base-config.json` e `base-telemetry.json` já existirem no sandbox, reaproveite-os.
   - Caso contrário, rode **1 script `execute_code`** iniciando com `listActiveMetrics` e coletando `listHosts`, monitores `No Data`, Private Locations, `system.disk.in_use` (7 d + 30 d se > 85%), `ntp.offset`, `estimated_usage.hosts`, `kubernetes.*`, `datadog.agent.*` e nuvem.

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

## 5. Entrega no Chat e Contrato JSON Opcional (`area-infra.json`)

- **Entrega avulsa no chat:** entregue tabela de saúde dos hosts (`up`, `apps`, disco ignorando `snap`, `ntp`), status das 5 BPs + `INT`, fichas `INF-` com comandos práticos de correção e itens `NV`. Se o usuário pedir uma Grafana Page, consulte `domy-health-report-page` via `search_skills`.
- **Contrato JSON (se gravar `/tmp/dd-audit/{mcpSlug}/area-infra.json` no sandbox):**
  - `area: "infra"`, `mcpSlug`, `collectedAt`, `bps[]` (`BP-08`, `BP-09`, `BP-24`, `BP-25`, `BP-27`), `hosts[]`, `findings[]` + `extra{}` (`INF-`), `nv[]`, `rcaCandidates[]` e `scoreSignals: {}`.
