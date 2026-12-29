# Coleta, 30 Boas Práticas, Investigações, Severidade e Score de Maturidade

Referência técnica para os **Passos 2 e 3** de `datadog-account-health-review`.

---

## 1. Tabela Mestra das 30 Boas Práticas

Cada BP abaixo gera ao menos uma verificação em `verificacoes`.

| BP | Cat. | Nome | Peso Score | Critérios de Severidade e N/A |
|---|---|---|---|---|
| BP-01 | MON | No Data | 5 (c/ BP-20) | Média: monitor de produção com `notifyNoData` falso/ausente |
| BP-02 | MON | Monitores ruidosos/presos | — | Média: > 20 transições em 7 d ou Alert/Warn com `overallStateModified` > 7 d |
| BP-03 | MON | Higiene dos monitores | — | Baixa: sem tags `service`/`team`/`env`, sem @-handle, sem link de runbook/dashboard ou sem variáveis |
| BP-04 | MON | SLOs | 5 | Alta: budget < 0%; Média: produção sem SLO; Baixa: sem burn rate |
| BP-05 | APM | Unified tags | 5 | Média: grafias diferentes de `env`, hosts/containers APM sem `service`/`env`, `version` diferente entre APM e logs |
| BP-06 | APM | Cardinalidade de recursos | 5 | Média: > 500 `resource_name` ou rotas com IDs (rotas de scanner são contexto de BP-26) |
| BP-07 | APM | Retenção de traces | — | Média: < 0,1% com erro relevante, > 50% ou sem retention filter para erros; sem dado = NV |
| BP-08 | INF | Hosts sem reportar | — | Alta: produção > 1 h; Média: demais ambientes; Baixa: > 30 dias |
| BP-09 | INF | Kubernetes | — | Avaliar Cluster Agent, kube-state-metrics, tags e `datadog.orchestrator.*`; sem Kubernetes = OK |
| BP-10 | USO | Custom metrics | — | Média: > 1.000 séries ou tags de alta cardinalidade (fallback total < 1.000 = OK; senão NV para quebra) |
| BP-11 | USO | Higiene de logs | — | Média: debug/health > 30% ou índice sem quota/exclusão |
| BP-12 | SYN | Synthetics | 5 (só público) | Alta: serviço público sem teste ativo; Média: pausado ou falhando > 24 h; Baixa: 1 só location ou sem destinatário |
| BP-13 | SEC | Segurança da conta | — | Alta: usuário inativo com role Admin; Média: chaves sem uso > 90 d ou criadas há > 1 ano, Admins > 3 ou > 10% dos ativos; Baixa: demais usuários inativos; Info: sem SSO/SAML ou 2FA |
| BP-14 | RUM | RUM | 5 (só frontend) | Média: RUM sem spans correlacionadas ou Session Replay `allow`; Baixa: sem `version`/`env` |
| BP-15 | APM | Propagação de contexto | 5 | Média: trace quebrado, > 80% de traces com 1 serviço apesar de chamadas a jusante, estilos diferentes |
| BP-16 | APM | Runtime metrics | 5 | Média: serviço com latência ou em investigação; Baixa: demais serviços sem runtime metrics |
| BP-17 | APM | Continuous Profiler | 5 | Média: serviço com latência Inconclusiva; Baixa: demais sem profiler; sem atribuição = NV |
| BP-18 | APM | Erros HTTP | 5 (só HTTP) | Média: 5xx com `status:ok`, 4xx (exceto 429) como error > 1% ou > 100 spans, erro sem `@error.type`/`@error.message` |
| BP-19 | APM | Dados sensíveis | 5 | Alta: credencial ou dado pessoal em claro; Média: query strings não ofuscadas (rotas de scanner com 404 não são achado) |
| BP-20 | MON | Downtimes e mutes | 5 (c/ BP-01) | Alta: produção/escopo amplo sem fim; Média: > 30 dias; Baixa: recorrente sem dono |
| BP-21 | MON | Destinatário único | 5 | Alta: serviço crítico com pessoa recebendo > 50% dos monitores ou destinatários todos desativados; Média: produção só para uma pessoa; Baixa: crítico sem on-call |
| BP-22 | MON | Forecast de capacidade | — | Alta: disco > 85% sem monitor; Média: produção sem monitor de disco; Baixa: só limite fixo (sem `forecast(`) |
| BP-23 | MON | Deploys | 5 | Média: com hipótese de deploy Inconclusiva; Baixa: sem rastreio de versões/eventos |
| BP-24 | INF | Checks do Agent | — | Alta: check crítico em erro em produção > 1 h; Média: > 5 falhas em 7 d ou > 3 reinícios; Baixa: integração sem métricas em 24 h; sem dado = NV |
| BP-25 | INF | NTP / relógio | — | Alta: > 60 s em produção; Média: 1–60 s; Baixa: sem métrica; OK: < 1 s |
| BP-26 | SEC | Scanners e bots | — | Alta: scanner acha rota com 200/5xx, entra por porta interna exposta ou distorce taxa de erro; Média: serviço público com scanner relevante sem AAP; Baixa: AAP ativo sem bloqueio |
| BP-27 | INF | Tags de nuvem | — | Média: bancos/balanceadores de produção sem `env`/`service`; Baixa: > 20% sem `env`; sem nuvem = OK |
| BP-28 | GOV | Dashboards | — | Média: público com dados internos; Baixa: abandonados, duplicados, sem tags, autor inexistente, widgets sem dado (até 20), serviço de produção sem dashboard |
| BP-29 | GOV | Software Catalog | 5 | Média: produção sem entidade ou sem `tier`; Baixa: completude < 60% |
| BP-30 | GOV | Maturidade | — | Info: resumo do score da conta com link `#mat-sec` |

---

## 2. Roteiro de coleta por categoria

1. **SEC · Segurança e Agents**
   - Hosts: `agent_version`, SO e método de instalação.
   - GitHub `DataDog/datadog-agent`: `get_latest_release` e release notes entre a versão instalada e a mais recente. Para cada CVE das `'Security Notes'`: release que corrige, componente, CVSS (ou `'—'`) e aplicabilidade (`Aplica` / `Condicional` / `Não aplica`, com motivo). Leia os `'Upgrade Notes'`. Se as releases intermediárias não puderem ser lidas, registre `NV` e não classifique como Crítico. Agent com CVE aplicável corrigido em release posterior = **Crítico**.
   - **BP-13:** chaves sem uso > 90 d ou criadas há > 1 ano, contagem de Admins, usuários inativos (cruzando com roles Admin), SSO/SAML e 2FA. Nunca exiba valores de chaves.
   - **BP-26:** `aggregate_spans` (7 d, top-level HTTP público) COUNT por `service`, `@http.client_ip`/`@network.client.ip`, `@http.useragent`, `@http.status_code`, `@http.url_details.port`. Varredura: IPs com > 100 respostas 404/403, user-agents de scanner (`sqlmap`, `nikto`, `nuclei`, `zgrab`, `masscan`, `curl`, `python-requests`, `Go-http-client`, `wpscan`) ou falsos, rotas típicas (`/.env`, `/wp-admin`, `/.git`, `/phpmyadmin`, `/actuator`, `/cgi-bin`) e POST multipart na raiz com boundary fixo. AAP/ASM: `@appsec.*`, `_dd.appsec.enabled`, `source:appsec`, `search_datadog_security_signals`. Correção: `DD_APPSEC_ENABLED=true`, bloqueio no AAP/WAF/firewall, fechar portas internas, rate limit, excluir os IPs dos monitores. Tabela na evidência: `Serviço | IP/User-agent | Requisições 7d | Status | Rotas`.

2. **APM · Aplicações e APM**
   - Serviços (`apm`): hits, erros, taxa de erro (7 d), p50/p95/p99 das spans top-level, tags `env`/`service`/`version`. Sinalize serviços sem `version`, nome genérico, erro relevante ou latência elevada.
   - **BP-05:** `env` em spans, hosts, containers, logs e Synthetics. Tabela: `Fonte | Valores de env | Sem tag`.
   - **BP-06:** `CARDINALITY` de `resource_name` por `service` (7 d).
   - **BP-07:** `datadog.estimated_usage.apm.ingested_spans` e `indexed_spans` (`sum`, 7 d e mês).
   - **BP-15:** spans `client`/`producer` com `@peer.service`/`@out.host`; inspecione 3 a 5 traces. Correção: `DD_TRACE_PROPAGATION_STYLE=datadog,tracecontext`.
   - **BP-16:** `runtime.*`, `jvm.*`, `runtime.node.*`, `runtime.python.*`, `runtime.dotnet.*`, `runtime.go.*`, `runtime.ruby.*` por `service` (24 h). Correção: `DD_RUNTIME_METRICS_ENABLED=true`.
   - **BP-17:** `datadog.estimated_usage.profiling.hosts`/`.containers` e spans `@_dd.profiling.enabled:1` por `service`. Correção: `DD_PROFILING_ENABLED=true`.
   - **BP-18:** top-level HTTP por `service`, `@http.status_code`, `status`. Correção: `DD_TRACE_HTTP_SERVER_ERROR_STATUSES=500-599`.
   - **BP-19:** `@http.url` (top 100) e buscas por `*token=*`, `*password=*`, `*senha=*`, `*api_key=*`, `*apikey=*`, `*authorization*`, `*secret*`, e-mails e CPF em `@http.url`, `@http.url_details.queryString`, `@db.statement`, `@error.message`. NUNCA grave nem exiba o valor.
   - **Watchdog (30 d):** `search_datadog_events` `source:watchdog` (pagine; contagens via `aggregate_events`). Deduplique por `story_key`. Extraia `service`, `env`, `story_type`, `story_category`, `story_status`, `resource_name`, título, primeiro e último timestamp, eventos e link `/watchdog/story/{storyKey}`. Um achado por serviço; as stories vão no campo `watchdog` da ficha. **Alta:** ongoing em `env:prod` ou ≥ 3 stories; **Média:** demais.

3. **INF · Infraestrutura e Tags**
   - Hosts sem `env`; `datadog.estimated_usage.hosts` (máximo no mês) × inventário.
   - **Saúde dos hosts (`hosts`):** um item por host do inventário com `host`, `env`, versão do Agent (`agent`), checks com erro (`checks`, BP-24), offset NTP (`ntp`, BP-25), disco máximo de todos os volumes em 7 d (`disco` formatado e `discoPct` numérico `0–100`, `system.disk.in_use`) e monitor de disco (`monDisco`, BP-22: `'✓'` ou `'✗ {id}'`).
   - **BP-08:** hosts sem reportar (`lastReportedTime`/`up`).
   - **BP-09:** `kubernetes.*`, `kubernetes_state.*`, `kube_cluster_name`. Se existir: Cluster Agent, kube-state-metrics, tags `kube_namespace`/`kube_deployment`, `datadog.orchestrator.*`.
   - **BP-24:** `datadog.agent.running`, `datadog.agent.check_status`/`datadog.agent.checks.*` por `host` e `check_name` (24 h), eventos `source:datadog`/`source:agent` (7 d).
   - **BP-25:** `ntp.offset` por `host` (máximo absoluto em 24 h).
   - **BP-27:** `aws.*`, `gcp.*`, `azure.*` e `cloud_provider`; `%` sem `env`, `team`, `service` (24 h).

4. **INT · Integrações**
   - Coletores parados identificados pelo estado `No Data` dos monitores (CDN/WAF, Private Locations etc.); correlacione com BP-24.

5. **MON · Monitores e Alertas**
   - `MonitorsApi.listMonitors` (todos). Sinalize monitores em Alert sem destinatário e monitores que notificam somente usuários desativados (cruze os `@`-handles com `listUsers`).
   - **Cobertura por serviço:** um monitor cobre o serviço quando a query, tags ou escopo o citam. Erro: `trace.*.errors`, razão com `trace.*.hits` ou APM error rate. Latência: `trace.*.duration`, p95/p99 ou APM latency. Gere **UM** achado com tabela `Serviço | Erro | Latência | Monitores`. **Alta:** produção com tráfego sem monitor de erro; **Média:** só sem latência; **Baixa:** sem tráfego relevante. Monitores em No Data, sem destinatário ou silenciados não contam como cobertura.
   - **BP-01, BP-02** (`aggregate_events` `source:alert` 7 d por `@monitor.id`), **BP-03, BP-04**.
   - **BP-20:** `options.silenced`, downtimes ou eventos `source:downtime` (90 d).
   - **BP-21:** diferencie pessoa, canal de equipe (`@slack-*`, `@teams-*`, `@webhook-*`, e-mail de grupo) e on-call (`@pagerduty-*`, `@opsgenie-*`, `@oncall-*`, `@incident-*`).
   - **BP-22:** monitores com `forecast(` ou sobre `system.disk.*`, `system.mem.pct_usable`; `system.disk.in_use` máximo (7 d).
   - **BP-23:** versões por `service` (30 d) e eventos `source:deployment`/`github`/`jenkins`/`gitlab`/`argocd`/`kubernetes`. Correção: `DD_VERSION` e `datadog-ci`.

6. **COR · Correlação**
   - **Trace ↔ Logs:** `analyze_datadog_logs` (7 d). Zero logs: UM achado `'APM sem logs no Datadog'` (**Média**). Com logs: `%` com `@dd.trace_id:*` por serviço.
   - **Trace ↔ DBM:** SEMPRE `NV` (`'não há ferramenta de DBM no MCP'`) com tabela `Serviço | Banco | Host | Spans 7d` em `naoVerificavel`; recomende `DD_DBM_PROPAGATION_MODE=full`. Não gera achado.
   - **APM ↔ Código:** `@git.repository_url:*` e `@git.repository.id:*` por `service`. UM achado reunindo todos os serviços sem repositório (**Baixa**; **Média** com erro alto). Correção: `DD_GIT_REPOSITORY_URL`, `DD_GIT_COMMIT_SHA`.

7. **SYN · BP-12 Synthetics:** `SyntheticsApi.listTests` (tipo, host, locations, status); cruze com domínios públicos das spans.

8. **RUM · BP-14:** aplicações e `datadog.estimated_usage.rum.sessions`; spans `@_dd.origin:rum` por `service`.

9. **USO · Consumo (`usage`):** Estimated Usage por produto (hosts máx. 30 d, hosts no inventário, custom metrics, spans ingeridos e indexados 7 d, logs 30 d, sessões RUM, Synthetics). Sem contrato: Info `'excedente não avaliado'`. Colete **BP-10** (top 10 por `metric_name` ou fallback do total) e **BP-11** (COUNT por `status`/`service`, health checks e índices).

10. **GOV · Governança:** **BP-28** (dashboards: abandonados, duplicados, sem tags, autor inexistente, widgets sem dado até 20, públicos); **BP-29** (`owner`/`team`, `tier`, `lifecycle`, `languages`, `links`, `contacts`, `integrations`, `dependsOn`, `%` de completude, correção `entity.datadog.yaml` v3); **BP-30** (Score de maturidade).

---

## 3. INV · Investigação de problemas de aplicação (obrigatória)

- **Gatilho:** UMA investigação por serviço e sintoma quando houver: taxa de erro ≥ 5% (ou ≥ 1% com > 100 erros), p95/p99 +50% frente à semana anterior ou p95 > 1 s em endpoint HTTP, story de Watchdog de latência/erro, ou hipótese de outra investigação que revele um problema novo.
- **Sem duplicar:** mesmo serviço e mesma causa provável = UMA investigação. Numere a partir de `INV-001` em ordem de severidade. Nunca carregue INVs antigas.
- **Ferramentas (sem IA):** `aggregate_spans`, `search_datadog_spans`, `get_datadog_trace`, `get_datadog_metric`, `search_datadog_events`, `search_datadog_monitors`, `search_datadog_hosts`, métricas de host, logs, `search_datadog_entities` e GitHub; cruzar com BP-16, 23, 24 e 25.
- **Procedimento em 6 passos:**
  1. Quantifique o sintoma e a linha do tempo (`aggregate_spans` com `interval`).
  2. Recorte por `resource_name`, `@http.status_code`, `@error.type`, `@error.message`, `env`, `host`, `version`, `@http.url_details.path`, `@http.url_details.port`, `@http.client_ip`, `@http.useragent`, `@appsec.*`.
  3. Amostre 3 a 5 traces: root span, caminho crítico, spans com erro, maior duração e chamadas a jusante.
  4. Teste 3 a 6 hipóteses: pergunta, teste (ferramenta + query + período), evidência (números DESTA coleta), resultado (**Confirmada** / **Descartada** / **Inconclusiva**).
  5. Código: se houver `git.repository_url`/`git.repository.id` nas spans, tente ler o repositório via GitHub MCP no commit das spans. Sem acesso: `NV` com motivo.
  6. Conclusão (`status`): **Conclusiva** (uma hipótese confirmada com evidência direta e as concorrentes descartadas) ou **Inconclusiva**; informe confiança, causa, o que falta e próximas ações.
- No chat, inclua o diagrama do fluxo do trace em Mermaid (root span, caminho crítico, erro, maior latência, chamadas repetidas agrupadas e desfecho).

---

## 4. Regra de não duplicidade e padrão de recursos relacionados

- **Não duplicidade:**
  - Cada problema tem UMA ficha, com UM ID (`{CAT}-{NNN}`), em UMA categoria escolhida pela causa (scanner = `SEC`; falta de monitor = `MON`; falta de logs = `COR`).
  - Uma BP gera no máximo UM achado por problema; múltiplos serviços/recursos afetados entram como linhas da tabela `'Recursos relacionados'` da mesma ficha.
  - Investigações aparecem somente em `'Investigações'`. A ficha que originou a INV referencia o ID no campo `investigacao` (`'Ver investigação INV-NNN'`).
  - Duas INVs não podem ter o mesmo serviço e a mesma causa. Se a causa de uma INV já for um achado, a INV cita o ID do achado.
  - Resumo executivo, matriz, saúde dos hosts, maturidade e boas práticas não criam fichas próprias: exibem `✓`/`✗`/números e links `#{id}`.
- **Padrão de `recursos`:**
  - Sempre array de objetos `{tipo, nome, detalhe}` (nunca strings soltas).
  - `tipo` permitido: `Serviço` · `Host` · `Monitor` · `Teste Synthetics` · `Dashboard` · `Aplicação RUM` · `IP / endpoint` · `Rota` · `Componente` · `Conta`.
  - `nome`: completo, sem cortar (IP de cliente termina em `.x`); nunca coloque ID entre parênteses dentro de `nome`.
  - `detalhe`: ID público, `env`, porta, versão ou estado (`cy8-ra6-e2s`, `env:prod`, `Monitor #123 · Alert`); `'—'` quando não houver.
  - Renderização: bloco `.recs-blk` com tabela `.recs-t` (`# | Tipo | Nome | Detalhe`, `word-break:break-word`, `overflow-x:auto`), sem chips. O índice exibe apenas `'N recurso(s)'`. O CSV exporta a coluna `Recursos` como `'Tipo: Nome (detalhe); Tipo: Nome'`. `app.js` mantém `REC(r)` apenas para compatibilidade legada.

---

## 5. Classificação de severidade (tokens WCAG AA)

| Severidade | Acento | Badge Light (fundo / texto) | Badge Dark (fundo / texto) | Quando usar | Prazo |
|---|---|---|---|---|---|
| Crítico | `#DC2626` | `#FEF2F2` / `#991B1B` | `#450A0A` / `#FCA5A5` | Risco de segurança explorável, Agent com CVE aplicável corrigido em release posterior ou perda de visibilidade em produção | Imediato (até 7 dias) |
| Alta | `#EA580C` | `#FFF7ED` / `#9A3412` | `#431407` / `#FDBA74` | Impacto em disponibilidade, alertas sem entrega, erro alto em produção, produção sem monitor de erro, Watchdog ongoing em produção, host de produção sem reportar, SLO esgotado, site público sem Synthetics, credencial/dado pessoal em claro, usuário inativo Admin, monitor silenciado sem fim, ponto único de falha na notificação, disco > 85% sem monitor, check crítico em erro, relógio > 60 s, scanner que acha rota sensível ou porta interna | Até 30 dias |
| Média | `#D97706` | `#FFFBEB` / `#92400E` | `#451A03` / `#FCD34D` | Reduz análise ou gera ruído/custo, correlação ausente, traces quebrados, erros HTTP mal classificados, mutes antigos, alerta para uma só pessoa, sem monitor de disco, checks intermitentes, NTP 1–60 s, scanners sem AAP, nuvem sem tags, dashboard público, fora do catálogo, chaves antigas/sem uso ou Admins em excesso | Até 90 dias |
| Baixa | `#2563EB` | `#EFF6FF` / `#1E40AF` | `#172554` / `#93C5FD` | Higiene, instrumentação complementar ausente, deploys sem evento, disco sem forecast, integração sem métricas, NTP desligado, AAP sem bloqueio, dashboards abandonados, catálogo < 60%, Synthetics em 1 location, usuários inativos comuns | Próximo ciclo |
| Info | `#64748B` | `#F1F5F9` / `#334155` | `#1E293B` / `#CBD5E1` | Contexto sem ação obrigatória (score, excedente sem contrato, ausência de SSO) | — |

Cada achado traz obrigatoriamente `justificativaSeveridade` em uma frase. Os pares de badge atendem contraste WCAG AA (evitando texto amarelo puro sobre branco).

---

## 6. Score de maturidade (BP-30)

- **Escopo:** score de `0` a `100` por serviço APM com tráfego. Critério `✓` soma o peso; `NV` ou `'—'` sai do denominador: `score = Math.round(100 × soma dos pesos ✓ ÷ soma dos pesos aplicáveis)`.
- **Critérios (100 pontos totais — constante `CRIT` no gerador; cada item vem de uma verificação desta execução):**
  - **Sinais (35):** Unified tags `5` (BP-05) · Logs↔Trace `10` (COR) · Runtime metrics `5` (BP-16) · Profiler `5` (BP-17) · Propagação `5` (BP-15) · RUM↔APM `5` (BP-14, só com frontend).
  - **Alertas (35):** Monitor de erro `10` e Monitor de latência `5` (MON) · SLO `5` (BP-04) · On-call/equipe `5` (BP-21) · No Data e mutes `5` (BP-01 e BP-20) · Synthetics `5` (BP-12, só serviço público).
  - **Qualidade (15):** Erros HTTP `5` (BP-18, só serviços com spans HTTP) · Cardinalidade `5` (BP-06) · Sem dados sensíveis `5` (BP-19).
  - **Governança (15):** Catálogo `5` (BP-29) · Repositório `5` (COR) · Deploys `5` (BP-23).
- **Regras obrigatórias de casos de borda:**
  - Serviço com **0 monitores**: `No Data e mutes (5)` é marcado como `✗` (0 pontos — nunca `✓` por vacuidade).
  - Serviço **não-HTTP** (workers, filas, gRPC, batch): `Erros HTTP (5)` é marcado como `'—'` (N/A, fora do denominador).
  - Conta com **0 logs no Datadog**: `Logs↔Trace (10)` é marcado como `✗` (avalia maturidade na Datadog).
- **Agregação da conta e transparência de volume:**
  - Score por pilar: mesma fórmula usando apenas os critérios do pilar.
  - **Score oficial da conta (`conta`):** média ponderada pelos hits de 7 d.
  - **Média simples (`mediaSimples`):** média aritmética simples dos scores dos serviços (arredondada), exibida junto ao score oficial.
  - **Alerta de concentração (`concentracaoHits`):** quando um único serviço concentra `> 70%` dos hits totais de 7 d, grave `{servico, pct, alerta: true}` e sinalize visualmente (na Page e no chat) que o score ponderado reflete majoritariamente esse serviço; caso contrário, `alerta: false`.
- **Níveis:** `0–39` **Inicial** (`#DC2626`) · `40–59` **Básico** (`#EA580C`) · `60–79` **Intermediário** (`#D97706`) · `80–100` **Avançado** (`#16A34A`) — usando badges suaves de alto contraste (mesmo padrão WCAG AA da tabela de severidades).
- **Ações, critérios e plano (calculados no gerador e gravados em `data.js`):**
  - `servicos[].acoes`: top 3 critérios `✗` de maior peso com ganho (`Math.round(100 × peso ÷ soma dos pesos aplicáveis)`) e ID da ficha.
  - `criterios`: array completo de `CRIT` (`[{pilar, nome, origem, peso, regraNA}]`) para renderização direta em `'Como calculamos'`.
  - `plano`: simulação cumulativa do score da conta aplicando as ações de `servicos[].acoes` em ordem de maior impacto ponderado (`[{passo, acao, achado, scoreConta, nivel}]`).
  - `exemplo`: frase calculada no gerador usando um serviço real desta coleta (ex.: `'checkout-api: 15 de 90 pontos aplicáveis = 17 (Inicial)'`).
- **Achado de resumo:** gere UM achado `Info` em `GOV` com título `'Maturidade de observabilidade: {score}/100 ({nivel})'`, `bp: 'BP-30'` e verificação `ferramenta: 'Cálculo'`; resume e linka `#mat-sec`.
