---
name: datadog-account-health-review
description: >-
  Orquestrador autossuficiente da revisão completa de saúde de contas Datadog
  pela Domy via Datadog MCP e GitHub MCP (sem Bits AI nem IA nativa da
  Datadog). Inicializa o sandbox local (/tmp/dd-audit/{mcpSlug}/), executa a
  coleta base em 2 scripts, audita todas as 30 Boas Práticas (BP-01 a BP-30),
  monta a matriz de 18 critérios do Score e usa search_skills apenas para as
  2 skills companheiras (datadog-rca-investigation e domy-health-report-page).
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura), GitHub MCP
  Server, Grafana Pages, Node.js e as 2 skills companheiras
  datadog-rca-investigation e domy-health-report-page importadas.
metadata:
  author: Domy
  version: "5.1"
  language: pt-BR
  role: orchestrator
---

# Domy · Datadog Account Health Review (Orquestrador `v5.1`)

Guia de execução integral para auditar contas Datadog de ponta a ponta em **uma única execução contínua**, com a **matriz executável das 30 Boas Práticas** embutida e apenas **2 skills companheiras** (`datadog-rca-investigation` e `domy-health-report-page`).

As 5 skills `datadog-audit-*` do repositório existem para **auditorias avulsas profundas** por área e **não** precisam ser carregadas durante a revisão completa.

---

## 1. Regras de Ouro e Condição Obrigatória de Encerramento

1. **Condição obrigatória de encerramento (PROIBIDO parar cedo):**
   - **Nunca** interrompa a execução por julgar que o fluxo completo é longo demais para um turno e **nunca** devolva resumo parcial da coleta no chat.
   - Você só pode responder ao usuário depois de concluir: (a) 30/30 BPs avaliadas, (b) INVs executadas, (c) Gate único em Node sem erros, (d) `pages build` concluído e (e) capturas desktop, `400px` e tema claro validadas.
   - Se a própria plataforma encerrar o turno por limite físico, a retomada lerá `/tmp/dd-audit/{mcpSlug}/` e continuará exatamente de onde parou sem recoletar o que já foi gravado.
2. **Sandbox local obrigatório desde o Passo 1:** `execute_code` do Datadog MCP roda **remoto** e não cria arquivos locais; inicialize o sandbox local (via workspace da Page ou shell local com `mkdir -p /tmp/dd-audit/{mcpSlug}`) **antes** da coleta e grave cada JSON retornado imediatamente em disco.
3. **Como ler as 2 skills companheiras (`search_skills`, NUNCA `load_skill`):**
   - `load_skill` lista apenas Agent Skills nativas da conversa e não abre skills customizadas do GitHub.
   - Use **`search_skills`** com consultas específicas por seção apenas para **`datadog-rca-investigation`** e **`domy-health-report-page`** (no máximo 2–4 consultas focadas ao todo).
4. **Somente leitura e sem IA nativa da Datadog:**
   - Nunca use `execute_code_write` nem métodos mutáveis (`create*`, `update*`, `delete*`, `mute*`, `edit*`, `post*`, `put*`, `patch*`).
   - Nunca use ferramentas de IA (`bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `summary`, `insights`, Watchdog RCA/Explains); stories do Watchdog são apenas sinal de entrada.
5. **Zero `NV` por atalho, mascaramento e PT-BR:**
   - Marque `NV` apenas se a operação não existir no SDK do MCP ou falhar por erro/permissão (detalhe em `NV-001`).
   - Nunca grave valores sensíveis de `BP-19`, nunca exiba chaves API/App, trunque e-mails pessoais antes do `@`, mascare IPs de clientes (`.x`) e nunca inclua URL pública de dashboard.
   - Fuso `America/Sao_Paulo`, números reais (série vazia de APM = `"sem dado"`), skill somente leitura (`skills update` proibido) e entrega da Page sempre como **rascunho** (publique só se o usuário pedir).

---

## 2. Passos 0 e 1 · Servidor MCP, Page Individual e Sandbox Local

### Passo 0 · Escolha do Servidor MCP
1. Liste servidores MCP da Datadog via `mcp search` (`'Datadog'`). Sem servidor configurado, pare e informe.
2. **Sempre** pergunte qual servidor MCP usar com o componente nativo `assistant_question` tipo `single` listando cada servidor, mesmo quando houver apenas um (reutilize se já respondido nesta conversa).
3. Não colete nada antes da resposta e use apenas o servidor escolhido. Guarde `{mcpName}` (exato) e `{mcpSlug}` (minúsculas, sem acentos NFD, espaços/símbolos viram `-`).
4. Liste as ferramentas disponíveis e valide nomes de classes via `search_datadog_sdk`.

### Passo 1 · Page Individual, Snapshot Anterior e Inicialização do Sandbox
Cada servidor MCP tem sua própria Page (nunca misture servidores):
- **Identidade:** título `'Domy · Datadog Account Health Review · {mcpName}'`; descrição `'Revisão de saúde da conta Datadog ({mcpName}), com fichas detalhadas, investigações com análise de causa raiz e Mermaid, score de maturidade e ações recomendadas.'`; label `mcpServer: '{mcpSlug}'`.
- **Descoberta (`pages list` conferindo sufixo `'· {mcpName}'`):**
  - Se existir: abra com `pages edit` (isso já inicializa o sandbox!) e leia em memória um resumo leve do `src/data.ts` anterior (data, score, totais por severidade e achados) **apenas para o comparativo no chat** (nunca na Page).
  - Se não existir: crie com `pages create` (runtime React nativo `@grafana/pages`, inicializando o sandbox).
- **Persistência obrigatória:** com o sandbox ativo, execute `mkdir -p /tmp/dd-audit/{mcpSlug}` e verifique se já existem `base-config.json`, `base-telemetry.json`, `github-cves.json`, `area-rca.json` ou `report-input.json` (em retomada de turno, reutilize o que já estiver válido em disco).

---

## 3. Passo 2 · Coleta Base em Lote (2 Scripts `execute_code` + Gravação em Disco)

Consolide toda a coleta base em **apenas 2 scripts `execute_code`** (tratando HTTP `429` com backoff, máximo 3 tentativas) e grave imediatamente os retornos no sandbox em `/tmp/dd-audit/{mcpSlug}/`:

1. **`meta.json`:** `{mcpName}`, `{mcpSlug}`, início/fim em `America/Sao_Paulo`, ferramentas MCP, operações ausentes confirmadas em `search_datadog_sdk` e os **8 contadores de inventário** (monitores, SLOs, usuários, Synthetics, RUM, índices de logs, hosts e serviços APM).
2. **Script 1 (`execute_code` → gravar `base-config.json`):**
   - Colete em 1 script (`try/catch` por chamada): `v1.MonitorsApi.listMonitors({pageSize:1000})`, `v1.ServiceLevelObjectivesApi.listSLOs({limit:1000})`, `v2.UsersApi.listUsers({pageSize:100, filter:'@'})`, `v1.SyntheticsApi.listTests()`, `v2.RUMApi.getRUMApplications()`.
   - No mesmo script: `v1.LogsIndexesApi.listLogIndexes()`, `v1.HostsApi.listHosts()`, `v2.SoftwareCatalogApi.listCatalogEntity` (ou `search_datadog_entities`) e tentativa de `listDashboards` e `listDowntimes`.
3. **Script 2 (`execute_code` → gravar `base-telemetry.json`):**
   - Comece chamando **`v1.MetricsApi.listActiveMetrics`** (24 horas e 7 dias) para descobrir em 1 chamada os nomes reais de `trace.*`, `runtime.*`, `jvm.*`, `kubernetes.*`, `aws.*`/`gcp.*`/`azure.*`, `ntp.*` e `datadog.agent.*` (**nunca chute nomes**).
   - No mesmo script: `queryMetrics` (hits/erros/p50/p95/p99 7 dias vs semana anterior, `system.disk.in_use` ignorando `snap`, `ntp.offset`, `estimated_usage` 30 dias, `metrics.custom` 30 dias, checks do Agent e nuvem/Kubernetes).
   - Colete também `v2.SpansApi.aggregateSpans` (`BP-05`/`06`/`18`/`19`/`26` e `status:error` por serviço), `v2.LogsApi.aggregateLogs` (`status`×`service` 7 dias) e `v2.EventsApi.listEvents` (Watchdog 30 d, `source:alert` 7 d por `@monitor.id`, deploys 30 d e downtimes 90 d).
4. **GitHub MCP (paralelo → gravar `github-cves.json`):** consulte `DataDog/datadog-agent` (`get_latest_release` + Security/Upgrade Notes entre a menor `agent_version` dos hosts e a última versão estável).

**Armadilhas do MCP:**
- `search_datadog_monitors` não traz `notify_no_data`/`silenced`; `listUsers` exige `filter:'@'` e roles vêm em `included`; `modification_detected_at` em `search_datadog_hosts` não é último report; em `aggregate_events` agrupe por `@monitor.id`.
- `aggregateSpans` limita 10.000 grupos (use até 2 dimensões); `trace.{op}.errors` vazia deve cruzar com `aggregateSpans status:error`; `metrics.custom.by_metric` costuma voltar nulo (use total 30 d); se `estimated_usage.logs` vier vazio, confirme com `analyze_datadog_logs` (`now-7d`).

---

## 4. Passo 3 · Matriz Executável das 30 Boas Práticas (Sem `search_skills`)

Avalie **100% das 30 Boas Práticas (`BP-01` a `BP-30`)** e todas as **Categorias obrigatórias** abaixo diretamente a partir do cache em `/tmp/dd-audit/{mcpSlug}/`, sem precisar carregar as 5 skills `datadog-audit-*`:

### 4.1 Segurança (`SEC`)
| Código | O que verificar | Severidade | Score |
|---|---|---|---|
| `Agents/CVEs` | Comparar `agent_version` dos hosts com `github-cves.json`; cruzar cada CVE (release, componente, CVSS) com SO e `apps`/checks (`Aplica`/`Condicional`/`Não aplica`). | **Crítico:** CVE `Aplica` corrigido. Sem ler intermediárias = `NV` (nunca Crítico). | — |
| `BP-13` | Usuários inativos com Admin, demais inativos, total Admins, chaves API/App sem uso > 90 d ou > 1 ano, SSO/SAML/MFA. | **Alta:** inativo Admin (ou bloco Admins ativos sem MFA). **Média:** chaves antigas ou Admins > 3 (> 10%). **Baixa:** demais inativos. **Info:** sem SSO/MFA. | — |
| `BP-19` | Top 100 `@http.url` + buscas `*token=*`, `*password=*`, `*senha=*`, `*api_key=*`, `*authorization*`, `*secret*`, e-mails, CPF em URL/query/`@db.statement`/`@error.message`. | **Alta:** credencial/PII em claro. **Média:** query strings não ofuscadas. 404 de scanner não gera achado. | Qual: **5** |
| `BP-26` | Spans HTTP públicas (7 d): IPs > 100 404/403, User-Agents scanner (`sqlmap`, `nikto`, `nuclei`, `zgrab`, `masscan`, `curl`, `python-requests`, `Go-http-client`, `wpscan`), rotas (`/.env`, `/wp-admin`, `/.git`, `/phpmyadmin`, `/actuator`, `/cgi-bin`), POST multipart raiz, AAP (`@appsec.*`, `source:appsec`). | **Alta:** acha 200/5xx, porta interna exposta ou distorce erro. **Média:** scanner relevante sem AAP. **Baixa:** AAP sem bloqueio. | — |

### 4.2 Monitores, Alertas e SLOs (`MON` / `SLO`)
| Código | O que verificar | Severidade | Score |
|---|---|---|---|
| `Alertas perdidos` | Contagem por estado, sem `@handle` (`@[\w.\-+]+`) ou destinos desativados, cruzamento com `source:alert` (7 d) para disparos perdidos e alertas `[TESTE]`/billing em `Alert`. | **Alta:** alerta sem destino ou disparos perdidos em 7 d. **Média:** `[TESTE]`/billing presos em `Alert`. | — |
| `Cobertura APM` | 100% dos serviços em `env:prod` (`trace.*.hits` pico/h em `services[]`) cruzados com monitores ativos de erro e latência (No Data, sem destino ou silenciado não conta). | **Alta:** serviço de produção sem erro (ou erro+latência). **Média:** só sem latência. **Baixa:** sem tráfego relevante. | Alert: **15** (10+5) |
| `BP-01` | `options.notify_no_data` falso/ausente em produção (e `no_data_timeframe`). | **Média:** monitor de produção sem No Data. | Alert: **5** (`+BP-20`) |
| `BP-02` | Transições em 7 d (`@monitor.id`) e `overall_state_modified` em `Alert`/`Warn`. | **Média:** > 20 transições em 7 d ou preso > 7 d. | — |
| `BP-03` | Tags (`service`, `team`, `env`), `@handle`, runbook e variáveis na mensagem. | **Baixa:** higiene incompleta. | — |
| `BP-04` | `listSLOs`: quantidade, alvo, error budget e cobertura de produção. | **Alta:** budget `< 0%`. **Média:** produção sem SLO. **Baixa:** sem burn rate. | Alert: **5** |
| `BP-20` | `options.silenced`, `listDowntimes` e `source:downtime` (90 d). | **Alta:** mute/downtime sem fim em produção. **Média:** > 30 d. **Baixa:** recorrente sem dono. Sem API: `NV`. | Alert: **5** (`+BP-01`) |
| `BP-21` | Destinatários: pessoa única vs canal de equipe (`@slack-*`, `@teams-*`, `@webhook-*`) vs on-call (`@pagerduty-*`, `@opsgenie-*`). | **Alta:** 1 pessoa > 50% crítico ou todos desativados. **Média:** produção só 1 pessoa. **Baixa:** crítico sem on-call. | Alert: **5** |
| `BP-22` | Monitores `forecast(` ou `system.disk.*`/`mem` cruzados com disco máximo 7 d (e tendência 30 d se > 85%). | **Alta:** disco > 85% sem monitor. **Média:** produção sem monitor disco. **Baixa:** só limite fixo. | — |
| `BP-23` | `version` por serviço (30 d) e eventos `deployment`/`github`/`gitlab`/`argocd`/`kubernetes`. | **Média:** hipótese de deploy inconclusiva. **Baixa:** sem rastreio (`DD_VERSION`/`datadog-ci`). | Gov: **5** |

### 4.3 APM, Correlação, Synthetics e RUM (`APM` / `COR` / `SYN` / `RUM`)
| Código | O que verificar | Severidade | Score |
|---|---|---|---|
| `Saúde APM` | Hits, erros, taxa de erro 7 d, p50/p95/p99 vs semana anterior, top endpoints e `env`/`service`/`version`. | Dispara RCA se erro ≥ 5% (ou ≥ 1% e > 100 erros), p95/p99 +50% ou p95 > 1 s HTTP. | — |
| `Watchdog` | `source:watchdog` (30 d) deduplicado por `story_key` (1 achado/serviço). | **Alta:** `ongoing` produção ou ≥ 3 stories (erro/latência → RCA). **Média:** demais. | — |
| `BP-05` | Unified tags (`env`, `service`, `version`) entre spans, hosts, containers, logs e Synthetics. | **Média:** grafias divergentes ou tags ausentes. | Sinais: **5** |
| `BP-06` | `CARDINALITY` de `resource_name` (7 d) e rotas com IDs dinâmicos. | **Média:** > 500 recursos ou IDs não parametrizados. | Qual: **5** |
| `BP-07` | `ingested_spans` vs `indexed_spans` (7 d/mês) e retention filter de erros. | **Média:** < 0,1% com erro, > 50% ou sem filtro. Sem dado: `NV`. | — |
| `BP-15` | Spans `client`/`producer` em 3–5 traces distribuídos (`@peer.service`/`@out.host`). | **Média:** traces quebrados ou > 80% com 1 serviço (`DD_TRACE_PROPAGATION_STYLE`). | Sinais: **5** |
| `BP-16` | Métricas `runtime.*`/`jvm.*` reais (24 h) descobertas via `listActiveMetrics`. | **Média:** latência/RCA. **Baixa:** demais (`DD_RUNTIME_METRICS_ENABLED=true`). | Sinais: **5** |
| `BP-17` | `estimated_usage.profiling.*` e `@_dd.profiling.enabled:1`. | **Média:** latência inconclusiva. **Baixa:** demais (`DD_PROFILING_ENABLED=true`). Sem atribuição: `NV`. | Sinais: **5** |
| `BP-18` | Spans HTTP top-level: `service`, `@http.status_code`, `status`, `@error.*`. | **Média:** 5xx `ok`, 4xx ≠ 429 erro > 1% ou > 100 spans, erro sem `@error.type`/`message`. | Qual: **5** (HTTP) |
| `Trace↔Logs` | `analyze_datadog_logs` (7 d): 0 logs = `'APM sem logs no Datadog'`; com logs = `%` `@dd.trace_id:*`. | **Média:** sem logs ou sem correlação (`DD_LOGS_INJECTION=true`). | Sinais: **10** |
| `Trace↔DBM` | **Sempre `NV`** (`'não há ferramenta de DBM no MCP'`); registrar em `NV-001` (`DD_DBM_PROPAGATION_MODE=full`). | Sem ficha própria (apenas `NV-001`). | — |
| `APM↔Código` | `@git.repository_url:*`/`id:*` (sem acesso GitHub: `NV`). | **Média:** erro alto sem repo. **Baixa:** demais (`DD_GIT_REPOSITORY_URL`/`COMMIT_SHA`). | Gov: **5** |
| `BP-12` | `listTests()`: total, pausados, tipos, Private Locations `"stopped reporting"` vs domínios públicos. | **Alta:** público sem teste ativo. **Média:** pausado/falhando > 24 h. **Baixa:** 1 location/sem destino. | Alert: **5** (púb.) |
| `BP-14` | `getRUMApplications()`, sessões, duplicatas/teste, Session Replay e `@_dd.origin:rum`. | **Média:** sem spans correlacionadas ou Replay `allow`. **Baixa:** sem `version`/`env` ou apps teste. | Sinais: **5** (front) |

### 4.4 Infraestrutura (`INF` / `INT`), FinOps (`USO` / `LOG`) e Governança (`GOV`)
| Código | O que verificar | Severidade | Score |
|---|---|---|---|
| `Hosts & INT` | `hosts[]` (`up`, `apps`, disco 7 d ignorando `snap`, `ntp` ou `null`), hosts sem `env`, `estimated_usage.hosts` e coletores parados (`No Data` / Private Locations). | **Alta:** disco > 85% crítico ou coletor crítico parado. **Média:** produção sem `env` ou coletor auxiliar parado. | — |
| `BP-08` | `up` e `lastReportedTime` em `listHosts`. | **Alta:** produção > 1 h sem reportar. **Média:** outros. **Baixa:** > 30 d. | — |
| `BP-09` | `kubernetes.*`, Cluster Agent, `kube-state-metrics`, tags e Orchestrator. | **OK:** sem K8s ou íntegro. **Média:** componentes/tags ausentes. | — |
| `BP-24` | `datadog.agent.running`, `check_status` (24 h) e eventos `agent` (7 d). | **Alta:** check crítico erro produção > 1 h. **Média:** > 5 falhas/7 d ou > 3 reinícios. **Baixa:** sem métricas 24 h. Sem dado: `NV`. | — |
| `BP-25` | Máximo absoluto `ntp.offset` (7 d). | **Alta:** > 60 s produção. **Média:** 1–60 s. **Baixa:** sem métrica. **OK:** < 1 s. | — |
| `BP-27` | `aws.*`/`gcp.*`/`azure.*` sem `env`, `team`, `service`. | **OK:** sem nuvem ou OK. **Média:** bancos/Load Balancers produção sem `env`/`service`. **Baixa:** > 20% sem `env`. | — |
| `USO` | Estimated Usage (30 d): hosts, custom metrics, spans, logs, RUM, Synthetics. | Sem contrato: **Info** em nota (`'excedente não avaliado'`). | — |
| `BP-10` | Custom metrics top 10 ou fallback total `metrics.custom` (máximo 30 d). | **OK:** `< 1.000`. **Média:** `≥ 1.000` ou alta cardinalidade (sem quebra = `NV` para a quebra). | — |
| `BP-11` | `listLogIndexes()` (retenção, `daily_limit`, exclusion filters) + `debug`/health > 30%. | **Média:** sem cota/exclusion ou > 30% ruído. | — |
| `BP-28` | `listDashboards`: públicos com dados internos, abandonados, duplicados, sem tags. | **Média:** público interno. **Baixa:** higiene. Sem API no MCP: `NV`. | — |
| `BP-29` | `listCatalogEntity` / `search_datadog_entities`: `owner`, `tier`, `lifecycle`, `links`. | **Média:** produção sem entidade/`tier`. **Baixa:** completude < 60%. | Gov: **5** |
| `BP-30` | Score determinístico dos 18 critérios (100 pontos = Sinais 35 + Alertas 35 + Qualidade 15 + Governança 15). | **Info:** consolidado na aba `Score & Maturidade`. | — |

**Profundidade mínima das fichas (`findings[]` + `extra[id]`):**
- Ordene por severidade (`Crítico ≤ 7 d`, `Alta ≤ 30 d`, `Média ≤ 90 d`, `Baixa Próximo ciclo`, `Info —`), usando IDs `SEC-`/`MON-`/`SLO-`/`APM-`/`SYN-`/`RUM-`/`INF-`/`USO-`/`LOG-`/`GOV-`/`NV-001`.
- Cada ficha exige `evidence`/`impact`/`fix >= 80`, `ev >= 2`, `why >= 100`, `steps >= 3` (comandos/`DD_*`/YAML reais), `done >= 60`, `conf` e `resources[]` sem `"etc."`.

---

## 5. Passo 4 · Investigações RCA (`datadog-rca-investigation`)

1. Use **`search_skills`** com a consulta `'datadog-rca-investigation Trilhas 5 Seções Obrigatórias'` para confirmar as regras completas da skill (nunca `load_skill`).
2. Priorize até **8 investigações (`INV-001…`)** na ordem `1º Críticos → 2º APM produção → 3º Segurança Altos → 4º Confiabilidade/Alertas Altos` (sem duplicar alvo + causa), executando `get_datadog_trace` (3–5 traces reais na trilha APM) e GitHub MCP quando houver commit.
3. Toda `INV` **deve** conter as **5 seções obrigatórias** em `/tmp/dd-audit/{mcpSlug}/area-rca.json`:
   - `summary` (≥ 100 caracteres) + `mermaidFlow` + `steps[]` (≥ 3) + `note`;
   - `mermaidHyps` (`flowchart TD`) + `hyps[]` (≥ 3 hipóteses testadas com números reais);
   - `rootCause`: `{headline, analysis (>= 100), evidence[] (>= 2 se Conclusiva), gaps[] (>= 1 se Inconclusiva), unblock (se Inconclusiva)}`;
   - `impact`: `{summary (>= 80), affected[] (>= 1)}` (enxuto e factual, sem inventar dados de negócio);
   - `actions[]` (≥ 2 itens `{type: 'Imediata' | 'Estrutural', step, findingId?, verify?}`, com `verify` obrigatório se sem `findingId`).

---

## 6. Passo 5 · Consolidação, Page (`domy-health-report-page`) e Resposta Final

1. Grave `/tmp/dd-audit/{mcpSlug}/report-input.json` unificando `meta`, `bps[]` (30 itens `BP-01`–`BP-30`), `findings[]`, `extra{}`, `NV-001`, `services[]`, `hosts[]`, `investigations[]` e a matriz `scoring` dos **18 critérios** por serviço APM (`trafficWeight` = hits 7 dias).
   - Casos de borda do Score: 0 monitores = `fail` em `BP-01-20`; não-HTTP = `na` em `BP-18`; interno = `na` em `BP-12`; backend = `na` em `BP-14`; 0 logs = `fail` em `COR-LOGS`.
2. Use **`search_skills`** com 2–3 consultas focadas na skill **`domy-health-report-page`** (`'domy-health-report-page Motor Score Gate Determinístico'`, `'domy-health-report-page CSS de Referência Degradês'`, `'domy-health-report-page 6 Abas Capturas'`) e execute:
   - Cálculo determinístico do Score + 4 pilares + `mediaSimples` + `concentracaoHits`;
   - **Gate único em Node** sobre `src/data.ts` e `src/App.tsx` (contagens, profundidade de fichas e INVs, recálculo do Score, privacidade/zero histórico e `grep` zero hex/`#fff`);
   - Geração/atualização de `src/data.ts` e `src/App.tsx` (100% `--grafana-page-*`, `--c`, `--grafana-page-link`, `.grid2`, Mermaid por luminância `< 384`, 1ª INV aberta e demais colapsadas via `.fh`);
   - `pages build` + capturas das **6 abas** em **desktop**, **`400px`** e **tema claro** (rascunho por padrão).
3. **Resposta final no chat** (breve, PT-BR, ordem fixa — **somente após build + capturas OK**):
   1. Servidor MCP (`{mcpName}`) e link/status da Page (rascunho ou publicada).
   2. **Comprovação do Gate:** `'30/30 BPs verificadas ({verified} com resultado, {nv} NV) · {qtdInv} INVs · {qtdFindings} fichas validadas · zero hex · build + capturas desktop/400px/tema claro OK'`.
   3. Score da conta (valor real ou `"Não calculado"`, 4 pilares, média simples e alerta > 70% se aplicável) e principal ação de ganho rápido.
   4. Achados por severidade e os 3 mais urgentes (sinalizando que `extra[id]` contém análise e recomendações do autor).
   5. Investigações (formato enxuto): alvo, status, `rootCause.headline` e **diagramas Mermaid completos** (fluxo e árvore de hipóteses); as 5 seções completas ficam na Page.
   6. Itens `NV` (APIs ausentes) e, **somente no chat** (se houver snapshot anterior), o que mudou desde a execução anterior.
