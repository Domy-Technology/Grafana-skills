---
name: datadog-account-health-review
description: >-
  Orquestrador da revisão completa de saúde de contas Datadog pela Domy via
  Datadog MCP e GitHub MCP (sem Bits AI nem IA nativa da Datadog). Executa a
  coleta base em lote em /tmp/dd-audit/{mcpSlug}/, coordena progressivamente as
  6 skills especialistas (Segurança, Alertas/SLOs, APM/Synthetics/RUM, Infra,
  FinOps/Governança e Investigação RCA) cobrindo todas as 30 Boas Práticas
  (BP-01 a BP-30), consolida a matriz de 18 critérios do Score e delega a
  construção, Gate Node e QA da Grafana Page à skill domy-health-report-page.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura), GitHub MCP
  Server, Grafana Pages, Node.js e as 7 skills companheiras do repositório
  Domy-Technology/Grafana-skills importadas.
metadata:
  author: Domy
  version: "5.0"
  language: pt-BR
  role: orchestrator
---

# Domy · Datadog Account Health Review (Orquestrador)

Orquestrador oficial para auditar contas Datadog em uma execução integrada, coordenando **6 skills especialistas** e a skill agnóstica **`domy-health-report-page`**.

---

## 1. Mapa das 8 Skills do Ecossistema

Carregue cada skill companheira **progressivamente (uma por vez)** pelo nome exato para economizar contexto. Se alguma skill não estiver instalada no Grafana Assistant, **pare e informe** qual falta (nunca improvise ou simplifique):

| Ordem | Skill | Papel | Saída em `/tmp/dd-audit/{mcpSlug}/` | Escopo |
|---|---|---|---|---|
| 0 | `datadog-account-health-review` | Orquestrador | `meta.json`, `base-*.json`, `report-input.json` | Escolha MCP, Page/snapshot, coleta base em lote, merge e matriz `BP-30` |
| 1 | `datadog-audit-security` | Especialista | `area-security.json`, `github-cves.json` | Agents/CVEs, `BP-13`, `BP-19`, `BP-26` |
| 2 | `datadog-audit-alerting` | Especialista | `area-alerting.json` | Alertas perdidos, cobertura APM, `BP-01`–`04`, `BP-20`–`23` |
| 3 | `datadog-audit-apm` | Especialista | `area-apm.json` | Saúde APM, Watchdog, `BP-05`–`07`, `BP-12`, `BP-14`–`18`, Correlações |
| 4 | `datadog-audit-infra` | Especialista | `area-infra.json` | Hosts/disco, coletores `INT`, `BP-08`, `BP-09`, `BP-24`, `BP-25`, `BP-27` |
| 5 | `datadog-audit-finops-gov` | Especialista | `area-finops-gov.json` | Consumo `USO`, `BP-10`, `BP-11`, `BP-28`, `BP-29` |
| 6 | `datadog-rca-investigation` | Especialista RCA | `area-rca.json` | Até 8 INVs priorizadas com 5 seções + diagramas Mermaid |
| 7 | `domy-health-report-page` | Relatório e Page | `src/data.ts`, `src/App.tsx`, capturas | Motor Score, Gate Node unificado, CSS zero hex, build e QA |

---

## 2. Regras de Ouro

1. **Execução integral sem resumo parcial no chat:**
   - Após o Passo 0 (escolha do servidor MCP), execute todos os passos até entregar a Page validada, sem pausar para confirmações intermediárias nem devolver resumo parcial da coleta.
   - Se a plataforma atingir o limite físico de chamadas do turno, a retomada deve ler `/tmp/dd-audit/{mcpSlug}/` e pular `base-*.json` e `area-*.json` já gravados e validados.
2. **Proibido simplificar ou usar `NV` por atalho:** todas as **30 Boas Práticas (`BP-01` a `BP-30`)**, todas as `INVs` elegíveis (até 8) e todos os checks do Gate e capturas devem rodar. Marque `NV` apenas quando a operação não existir no SDK do MCP ou falhar por erro/permissão.
3. **Somente leitura e sem IA nativa da Datadog:**
   - Nunca use `execute_code_write` nem métodos mutáveis (`create*`, `update*`, `delete*`, `mute*`, `edit*`, `post*`, `put*`, `patch*`).
   - Nunca use ferramentas de IA (`bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `summary`, `insights`, Watchdog RCA/Explains).
4. **Mascaramento, fatos reais e PT-BR:** nunca grave valores sensíveis de `BP-19`, nunca exiba chaves API/App, trunque e-mails pessoais antes do `@`, mascare IPs de clientes (`.x`) e nunca inclua URL pública de dashboard. Fuso `America/Sao_Paulo`, números reais, série vazia de APM = `"sem dado"`.
5. **Skill somente leitura e rascunho por padrão:** nunca chame `skills update` durante auditorias; entregue a Page como rascunho (publique apenas se o usuário pedir).

---

## 3. Passos Iniciais (Servidor MCP e Page Individual)

### Passo 0 · Escolha do Servidor MCP
1. Liste servidores MCP da Datadog via `mcp search` (intenção `'Datadog'`). Sem servidor configurado, pare e informe o usuário.
2. **Sempre** pergunte qual servidor MCP usar com o componente nativo `assistant_question` tipo `single` listando cada servidor, mesmo quando houver só um (reutilize se já respondido nesta conversa).
3. Não colete nada antes da resposta e use apenas o servidor escolhido. Guarde `{mcpName}` (exato) e `{mcpSlug}` (minúsculas, sem acentos NFD, espaços/símbolos viram `-`).
4. Liste todas as ferramentas do servidor e confirme as classes SDK via `search_datadog_sdk`.

### Passo 1 · Page Individual e Snapshot Anterior em Memória
Cada servidor MCP tem sua própria Page (nunca misture servidores):
- **Identidade:** título `'Domy · Datadog Account Health Review · {mcpName}'`; descrição `'Revisão de saúde da conta Datadog ({mcpName}), com fichas detalhadas, investigações com análise de causa raiz e Mermaid, score de maturidade e ações recomendadas.'`; label `mcpServer: '{mcpSlug}'`.
- **Descoberta (`pages list` com sufixo `'· {mcpName}'`):**
  - Se existir: reutilize `pageId` (`pages edit`) e leia em memória um resumo leve do `src/data.ts` anterior (data, score, totais por severidade e achados) **apenas para o comparativo no chat** (nunca grave histórico na Page).
  - Se não existir: crie a Page no runtime React nativo (`pages create` com `@grafana/pages`); a `domy-health-report-page` cuidará do reuso de template via `pages add_reference`.

---

## 4. Passo 2 · Coleta Base Compartilhada em Lote

Para caber no orçamento de chamadas, consolide a coleta base em **apenas 2 scripts `execute_code`** gravando em `/tmp/dd-audit/{mcpSlug}/` (pule se já existir em retomada de turno):

1. **`meta.json`:** `{mcpName}`, `{mcpSlug}`, início/fim em `America/Sao_Paulo`, lista de ferramentas MCP, operações ausentes confirmadas via `search_datadog_sdk` e os **8 contadores obrigatórios de inventário** (monitores, SLOs, usuários, Synthetics, RUM, índices de logs, hosts e serviços APM).
2. **Script 1 (`execute_code` → `base-config.json`):**
   - Em 1 script (`try/catch` por bloco, tratando HTTP `429` com backoff e máximo 3 tentativas), colete: `listMonitors({pageSize:1000})`, `listSLOs({limit:1000})`, `listUsers({pageSize:100, filter:'@'})`, `listTests()`, `getRUMApplications()`.
   - No mesmo script, colete `listLogIndexes()`, `listHosts()`, `listCatalogEntity` (ou `search_datadog_entities`) e tente `listDashboards` e `listDowntimes`.
3. **Script 2 (`execute_code` → `base-telemetry.json`):**
   - Comece chamando **`v1.MetricsApi.listActiveMetrics`** (24 horas e 7 dias) para descobrir em 1 chamada todos os nomes reais de `trace.*`, `runtime.*`, `jvm.*`, `kubernetes.*`, `aws.*`/`gcp.*`/`azure.*`, `ntp.*` e `datadog.agent.*` (**nunca chute nomes de métricas**).
   - No mesmo script, rode `queryMetrics` (hits/erros/p50/p95/p99 7 dias vs semana anterior, `system.disk.in_use` ignorando `snap`, `ntp.offset`, `estimated_usage` 30 dias, `metrics.custom` 30 dias, checks do Agent e nuvem/Kubernetes).
   - Colete também `v2.SpansApi.aggregateSpans` (`BP-05`/`06`/`18`/`19`/`26` e `status:error` por serviço), `v2.LogsApi.aggregateLogs` (`status`×`service` 7 dias) e `v2.EventsApi.listEvents` (Watchdog 30 d, `source:alert` 7 d por `@monitor.id`, deploys 30 d e downtimes 90 d).

**Armadilhas obrigatórias do MCP:**
- `search_datadog_monitors` não traz `notify_no_data`/`silenced`; `listUsers` exige `filter:'@'` e roles vêm em `included`; `modification_detected_at` em `search_datadog_hosts` não é último report.
- Em `aggregate_events` agrupe por `@monitor.id`; `aggregateSpans` tem limite de 10.000 grupos (até 2 dimensões); `trace.{op}.errors` vazia deve cruzar com `aggregateSpans status:error`; `metrics.custom.by_metric` costuma voltar nulo (use o total 30 dias).

---

## 5. Passo 3 · Execução Progressiva das 6 Especialistas

Execute na ordem exata abaixo, carregando **1 skill especialista por vez** e validando cada JSON gerado com o check de fragmento (Seção 3.1 da `domy-health-report-page`) antes de passar à próxima:

1. `datadog-audit-security` → grava `area-security.json` (e `github-cves.json`)
2. `datadog-audit-alerting` → grava `area-alerting.json`
3. `datadog-audit-apm` → grava `area-apm.json`
4. `datadog-audit-infra` → grava `area-infra.json`
5. `datadog-audit-finops-gov` → grava `area-finops-gov.json`
6. `datadog-rca-investigation` → lê todos os `area-*.json`, prioriza até 8 INVs e grava `area-rca.json`

---

## 6. Passo 4 · Consolidação, Matriz `BP-30` e `report-input.json`

Após validar os 6 arquivos `area-*.json`, consolide em `/tmp/dd-audit/{mcpSlug}/report-input.json`:

1. **30 Boas Práticas (`bps[]`):** junte as 29 BPs das 5 especialistas + `BP-30` (`Score de Maturidade`, status `Info`, nota apontando para a aba `Score & Maturidade`), ordenadas de `BP-01` a `BP-30`.
2. **Fichas (`findings[]` e `extra{}`):** junte todas as fichas das áreas + `extraFindings` da RCA, ordene por severidade (`Crítico → Alta → Média → Baixa → Info`), remova duplicatas e crie `NV-001` (`Info`) consolidando todos os `nv[]`.
3. **Severidades e SLA padrão:** `Crítico` (`≤ 7 d`) · `Alta` (`≤ 30 d`) · `Média` (`≤ 90 d`) · `Baixa` (`Próximo ciclo`) · `Info` (`—`).
4. **Cobertura e Investigações:** mescle `services[]` (`alerting` + `apm`), `hosts[]` (`infra`) e `investigations[]` (`rca`).
5. **Narrativa executiva:** monte `doneP1` (8 itens), `doneP2` (30 BPs, `{verified}` e `NV`), `headline` (`"Risco crítico"`/`"Risco alto"`), `keyFindings` (4 maiores severidades), `impact` (2 parágrafos) e `quickWins` (Crítico/Alta/Média com SLA e esforço).
6. **Matriz dos 18 critérios Datadog (`scoring` → `BP-30`, 100 pontos):** preencha `results` por serviço APM com `trafficWeight` = hits em 7 dias, usando os `scoreSignals` das especialistas:

| Pilar (Peso) | Critérios (`id`: peso) | Casos de borda |
|---|---|---|
| **Sinais (35)** | `BP-05` Unified tags (5) · `COR-LOGS` Logs↔Trace (10) · `BP-16` Runtime (5) · `BP-17` Profiler (5) · `BP-15` Propagação (5) · `BP-14` RUM↔APM (5) | `BP-14`: só frontend (`na` se backend); 0 logs = `fail` em `COR-LOGS` |
| **Alertas (35)** | `MON-ERR` Erro (10) · `MON-LAT` Latência (5) · `BP-04` SLO (5) · `BP-21` On-call/equipe (5) · `BP-01-20` No Data/mutes (5) · `BP-12` Synthetics (5) | 0 monitores = `fail` em `BP-01-20`; `BP-12`: só serviço público (`na` se interno) |
| **Qualidade (15)** | `BP-18` Erros HTTP (5) · `BP-06` Cardinalidade (5) · `BP-19` Sem dados sensíveis (5) | `BP-18`: só serviço HTTP (`na` se não-HTTP) |
| **Governança (15)** | `BP-29` Catálogo (5) · `COR-REPO` Repositório (5) · `BP-23` Deploys (5) | Sem acesso GitHub ao repositório = `nv` em `COR-REPO` |

---

## 7. Passo 5 · Grafana Page e Resposta Enxuta no Chat

1. Carregue a skill **`domy-health-report-page`** apontando para `/tmp/dd-audit/{mcpSlug}/report-input.json` (e o `pageId` se já existir) para executar o motor de Score, Gate consolidado em Node, geração de `src/data.ts`/`src/App.tsx`, `pages build` e capturas desktop/`400px`/tema claro.
2. **Resposta final no chat** (breve, português do Brasil, ordem fixa):
   1. Servidor MCP (`{mcpName}`) e link/status da Page (rascunho ou publicada).
   2. **Comprovação do Gate:** `'30/30 BPs verificadas ({verified} com resultado, {nv} NV) · {qtdInv} INVs · {qtdFindings} fichas validadas · zero hex · build + capturas desktop/400px/tema claro OK'`.
   3. Score da conta (valor real ou `"Não calculado"`, 4 pilares, média simples e alerta > 70% se aplicável) e principal ação de ganho rápido.
   4. Achados por severidade e os 3 mais urgentes (sinalizando que `extra[id]` contém análise e recomendações do autor sobre fatos coletados).
   5. Investigações (formato enxuto): alvo, status, frase curta de causa raiz (`rootCause.headline`) e **diagramas Mermaid completos** (fluxo do trace/investigação e árvore de hipóteses); a explicação completa e as 5 seções ficam na Page.
   6. Itens que ficaram `NV` (APIs ausentes no MCP) e, **somente no chat** (se houver snapshot anterior), o que mudou desde a execução anterior.
