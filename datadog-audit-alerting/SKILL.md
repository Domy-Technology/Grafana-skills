---
name: datadog-audit-alerting
description: >-
  Módulo especialista de Monitores, Alertas e SLOs da auditoria Datadog
  (executado pelo orquestrador datadog-account-health-review). Audita alertas
  perdidos, cobertura APM de produção, No Data (BP-01), ruído (BP-02), higiene
  (BP-03), SLOs (BP-04), downtimes/mutes (BP-20), SPOF (BP-21), forecast
  (BP-22) e rastreio de deploys (BP-23), gravando area-alerting.json.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura) e cache
  base em /tmp/dd-audit/{mcpSlug}/.
metadata:
  author: Domy
  version: "5.0"
  language: pt-BR
  role: specialist
---

# Domy · Datadog Audit · Monitores, Alertas e SLOs

Módulo especialista acionado pelo orquestrador `datadog-account-health-review` para auditar **Monitores, Alertas, SLOs e Capacidade (`MON` / `SLO`)**.

---

## 1. Salvaguardas Obrigatórias

1. **Somente leitura e sem IA nativa da Datadog:** nunca use `execute_code_write`, métodos mutáveis nem ferramentas de IA da Datadog.
2. **Mascaramento estrito:** trunque e-mails pessoais antes do `@` ao listar destinatários de monitores ou SPOFs.
3. **Zero `NV` por atalho:** marque `NV` apenas se a operação não existir no SDK do MCP (ex.: `v2.DowntimesApi.listDowntimes`) ou falhar por erro ou permissão.
4. **Série vazia não é zero:** em `services[]`, série vazia de erro/latência é `"sem dado"`, nunca zero confirmado; todo número vem de consulta real em português do Brasil.

---

## 2. Entradas Esperadas e Armadilhas do MCP

Leia o cache compartilhado em `/tmp/dd-audit/{mcpSlug}/`:
- `meta.json`, `base-config.json` (todos os monitores via `v1.MonitorsApi.listMonitors({pageSize:1000})`, SLOs via `v1.ServiceLevelObjectivesApi.listSLOs({limit:1000})`, usuários e tentativa de `listDowntimes`);
- `base-telemetry.json` (eventos `source:alert` em 7 dias agrupados por `@monitor.id`, métricas `trace.*.hits` em `env:prod`, disco máximo 7 dias e eventos de deploy em 30 dias).

**Armadilhas que devem ser respeitadas:**
- Nunca confie em `search_datadog_monitors` para `options.notify_no_data` ou `options.silenced` (esses campos só vêm completos em `v1.MonitorsApi.listMonitors`).
- Em `aggregate_events` (`source:alert`), agrupe sempre por `@monitor.id` (`monitor_id`, `monitor` e `title` voltam vazios).
- Um monitor de erro ou latência APM **não conta** como cobertura ativa se estiver em `No Data`, sem `@handle` válido ou silenciado (`options.silenced`).

---

## 3. Verificações Obrigatórias (2 Categorias + 8 Boas Práticas)

| Código | Nome | O que verificar e como coletar | Critério de severidade | Sinal no Score |
|---|---|---|---|---|
| `Categoria` | Alertas perdidos e sem destino | Contar monitores por estado (`Alert`, `No Data`, `OK`, `Warn`), detectar ausência de `@handle` (regex `@[\w.\-+]+`) ou destinatários desativados (cruzando com `listUsers`), cruzar com `source:alert` (7 dias) para quantificar alertas disparados e perdidos, e listar alertas `[TESTE]` ou de billing presos em `Alert`. | **Alta:** alertas em produção sem destinatário válido ou com disparos perdidos em 7 dias. **Média:** alertas `[TESTE]` ou de billing presos em `Alert` gerando ruído. | — |
| `Categoria` | Cobertura APM de produção | Listar 100% dos serviços com tráfego em 7 dias em `env:prod` (`trace.*.hits`, pico por hora) montando `services[]`, e cruzar com monitores `trace-analytics` ou `query alert` (`trace.*`) ativos de erro e latência. | **Alta:** serviço de produção com tráfego sem monitor de erro (ou sem erro e latência). **Média:** apenas sem monitor de latência. **Baixa:** serviço sem tráfego relevante. | Alertas: **15** (`MON-ERR`: 10, `MON-LAT`: 5) |
| `BP-01` | Alerta de No Data | Verificar `options.notify_no_data` falso ou ausente nos monitores de produção (identificando quais são monitores de consulta e `no_data_timeframe`). | **Média:** monitor de produção sem notificação de No Data. | Alertas: **5** (junto com `BP-20`) |
| `BP-02` | Monitores ruidosos ou presos | Contar transições por `@monitor.id` em 7 dias (`source:alert`) e verificar `overall_state_modified` nos monitores em `Alert`/`Warn`. | **Média:** mais de 20 transições em 7 dias ou monitor preso em `Alert`/`Warn` há mais de 7 dias. | — |
| `BP-03` | Higiene de monitores | Checar tags obrigatórias (`service`, `team`, `env`), presença de `@handle`, link de runbook/dashboard e variáveis dinâmicas (`{{host.name}}`, `{{value}}`) na mensagem. | **Baixa:** ausência recorrente de tags padrão, runbook, destinatário ou variáveis dinâmicas. | — |
| `BP-04` | Objetivos de Nível de Serviço (SLOs) | Avaliar `listSLOs`: quantidade, alvo, janela, status, error budget atual e cobertura dos serviços de produção. | **Alta:** error budget negativo (`< 0%`). **Média:** serviço de produção sem SLO. **Baixa:** SLO sem alerta de burn rate. | Alertas: **5** (`BP-04`) |
| `BP-20` | Downtimes e mutes esquecidos | Verificar `options.silenced` nos monitores, `v2.DowntimesApi.listDowntimes` e eventos `source:downtime` (90 dias). | **Alta:** mute ou downtime sem fim em produção ou escopo amplo. **Média:** duração acima de 30 dias. **Baixa:** recorrente sem dono. Sem API no MCP (e sem mutes silenciados visíveis): `NV`. | Alertas: **5** (junto com `BP-01`) |
| `BP-21` | Destinatário único (SPOF) | Classificar destinatários entre pessoa individual, canal de equipe (`@slack-*`, `@teams-*`, `@webhook-*`, lista de grupo) e on-call (`@pagerduty-*`, `@opsgenie-*`, `@oncall-*`, `@incident-*`). | **Alta:** uma pessoa recebe mais de 50% dos monitores de serviço crítico ou todos os destinatários estão desativados. **Média:** produção notificando apenas 1 pessoa. **Baixa:** serviço crítico sem on-call. | Alertas: **5** (`BP-21`) |
| `BP-22` | Forecast de capacidade | Checar monitores com função `forecast(` ou sobre `system.disk.*`/`system.mem.pct_usable`, cruzando com uso máximo de disco em 7 dias (e tendência de 7/30 dias quando > 85%). | **Alta:** disco acima de 85% sem monitor ativo. **Média:** host de produção sem monitor de disco. **Baixa:** apenas limite estático (sem `forecast(`). | — |
| `BP-23` | Rastreio de deploys | Checar tags `version` por serviço nos últimos 30 dias e eventos `deployment`, `github`, `jenkins`, `gitlab`, `argocd` ou `kubernetes`. | **Média:** quando houver hipótese de deploy inconclusiva em investigação. **Baixa:** serviços sem rastreio de versão/deploy. | Governança: **5** (`BP-23`) |

---

## 4. Casos de Borda e Receitas Práticas de Correção

- **Serviço com 0 monitores:** recebe `fail` tanto em `MON-ERR`/`MON-LAT` quanto no critério composto `BP-01-20` do Score.
- **Downtimes (`BP-20`) com API ausente:** se `v2.DowntimesApi` não existir no MCP, registre `BP-20` em `nv[]`; porém, se `listMonitors` já expuser monitores críticos silenciados indefinidamente em `options.silenced`, reporte esse fato em ficha `MON-` explicando o limite de downtimes.
- **Receitas práticas para `extra[id].steps[]`:**
  - Cobertura APM: criar monitor `query alert` de taxa de erro (`sum:trace.{op}.errors{env:prod,service:{svc}}.as_count() / sum:trace.{op}.hits{env:prod,service:{svc}}.as_count()`) e de latência p95 com `notify_no_data: true`, `@slack-` ou on-call e link de runbook.
  - SLO (`BP-04`): definir SLO métrico (disponibilidade 99,9% e latência p95 em 30 dias) com monitor de burn rate (janela curta 1 h + longa 6 h).
  - Forecast (`BP-22`): usar `anomalies` ou `forecast(avg:system.disk.in_use{env:prod} by {host,device}, 'linear', 1, interval='60m', history='1w') >= 0.90`.
  - Deploys (`BP-23`): propagar `DD_VERSION` no pipeline CI/CD e enviar eventos com `datadog-ci tag` ou webhook de deploy.

---

## 5. Contrato de Saída (`/tmp/dd-audit/{mcpSlug}/area-alerting.json`)

Grave o JSON validado contendo exatamente:
- `area: "alerting"`, `mcpSlug`, `collectedAt`;
- `bps[]`: exatamente **8 itens** (`BP-01`, `BP-02`, `BP-03`, `BP-04`, `BP-20`, `BP-21`, `BP-22`, `BP-23`);
- `services[]`: lista de serviços de produção `{name, env, peak, err, lat}` com `peak` (hits/hora em 7 dias) e booleanos `err`/`lat` refletindo cobertura válida;
- `findings[]` e `extra{}`: prefixos `MON-` e `SLO-`, ordenados por severidade, cumprindo todos os mínimos de profundidade (`evidence`/`impact`/`fix` ≥ 80, `ev >= 2`, `why >= 100`, `steps >= 3`, `done >= 60`, `conf`);
- `nv[]`: APIs ausentes (ex.: `v2.DowntimesApi.listDowntimes`);
- `rcaCandidates[]`: todo achado **Crítico** ou **Alto** (ex.: alertas perdidos em produção, serviços de produção sem monitor de erro/latência, SLO negativo, SPOF crítico ou disco > 85% sem monitor) com `{target, track: "infra-sec-alert", sev, reason, findingId}`;
- `scoreSignals`: por serviço APM com tráfego, `{ "{service}": { "MON-ERR", "MON-LAT", "BP-04", "BP-21", "BP-01-20", "BP-23": "pass" | "fail" | "nv" } }`.
