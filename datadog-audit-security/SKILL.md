---
name: datadog-audit-security
description: >-
  Módulo especialista de Segurança e Acesso da auditoria Datadog (executado
  pelo orquestrador datadog-account-health-review). Audita versões e CVEs do
  Datadog Agent via GitHub MCP, segurança da conta (BP-13), exposição de dados
  sensíveis em spans (BP-19) e scanners, bots e App and API Protection (BP-26),
  gravando o fragmento padronizado area-security.json.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura) e GitHub
  MCP Server para consulta de releases e CVEs do DataDog/datadog-agent.
metadata:
  author: Domy
  version: "5.0"
  language: pt-BR
  role: specialist
---

# Domy · Datadog Audit · Segurança e Acesso

Módulo especialista acionado pelo orquestrador `datadog-account-health-review` para auditar **Segurança (`SEC`)** com profundidade máxima.

---

## 1. Salvaguardas Obrigatórias

1. **Somente leitura e sem IA nativa da Datadog:** nunca use `execute_code_write`, métodos mutáveis (`create*`, `update*`, `delete*`, `mute*`, `edit*`, `post*`, `put*`, `patch*`) nem ferramentas de IA (`bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `summary`, `insights`).
2. **Mascaramento estrito:**
   - Em `BP-19`, **nunca** grave valores reais de tokens, senhas, chaves, CPFs ou segredos — registre apenas o padrão detectado e o endpoint/serviço.
   - Nunca exiba valores de chaves API/App. Trunque e-mails pessoais antes do `@` e mascare o último octeto de IPs de clientes (`.x`).
3. **Zero `NV` por atalho:** marque `NV` somente quando a operação não existir no SDK do MCP ou falhar por erro ou permissão, registrando motivo exato em `nv[]`.
4. **Idioma e rigor:** português do Brasil em frases curtas; todo número vem de consulta real (nunca estime).

---

## 2. Entradas Esperadas e Coletas Complementares

Leia primeiro o cache compartilhado em `/tmp/dd-audit/{mcpSlug}/`:
- `meta.json` (servidor MCP, ferramentas disponíveis, janela e timestamps em `America/Sao_Paulo`);
- `base-config.json` (usuários, roles, hosts com `agent_version`, SO, `apps`/checks ativos e chaves API/App se disponíveis);
- `base-telemetry.json` (agregações de spans HTTP públicas, `@http.url` top 100, buscas de dados sensíveis e sinais de AAP).

**Coletas complementares exclusivas deste módulo:**
1. **GitHub MCP (`DataDog/datadog-agent`):** consulte `get_latest_release` e leia as **Security Notes** e **Upgrade Notes** de todas as releases intermediárias entre a menor `agent_version` encontrada nos hosts e a última versão estável. Salve em `/tmp/dd-audit/{mcpSlug}/github-cves.json`.
2. **Buscas direcionadas de `BP-19` e `BP-26` (se algum padrão faltar no cache):** execute no máximo 1 script `execute_code` somente leitura para completar buscas em spans e `search_datadog_security_signals` (se disponível).

---

## 3. Verificações Obrigatórias (1 Categoria + 3 Boas Práticas)

| Código | Nome | O que verificar e como coletar | Critério de severidade | Sinal no Score |
|---|---|---|---|---|
| `Categoria` | Agents desatualizados e CVEs | Comparar `agent_version` de todos os hosts com `DataDog/datadog-agent`. Para cada CVE das releases intermediárias, registrar release que corrige, componente, CVSS (`'—'` se ausente) e aplicabilidade real cruzada com SO e `apps`/checks ativos (`Aplica`, `Condicional` ou `Não aplica` com motivo). | **Crítico:** CVE com aplicabilidade `Aplica` corrigido em release posterior. **Média:** versão obsoleta sem CVE aplicável. Sem ler releases intermediárias, marcar `NV` e **nunca** classificar como Crítico. | — |
| `BP-13` | Segurança da conta | Auditar usuários em `v2.UsersApi.listUsers({pageSize:100, filter:'@'})` (`attributes.status`/`disabled` e roles em `included` tipo `roles` via `relationships.roles.data`). Checar inativos com role Admin, demais inativos, total de Admins ativos, chaves API/App sem uso há mais de 90 dias ou criadas há mais de 1 ano, e estado de SSO/SAML/MFA. | **Alta:** usuário inativo com role Admin (ou grande bloco de Admins ativos sem MFA quando exposto). **Média:** chaves antigas/sem uso ou Admins acima de 3 (ou mais de 10% dos ativos). **Baixa:** demais usuários inativos. **Info:** sem SSO/SAML ou MFA sem dado de exposição adicional. | — |
| `BP-19` | Dados sensíveis em spans | Inspecionar top 100 `@http.url` e buscar `*token=*`, `*password=*`, `*senha=*`, `*api_key=*`, `*apikey=*`, `*authorization*`, `*secret*`, e-mails e CPF em `@http.url`, `@http.url_details.queryString`, `@db.statement` e `@error.message`. | **Alta:** credencial ou PII em claro em qualquer span real. **Média:** query strings não ofuscadas com potencial de vazamento. **OK:** sem exposição. Rotas `404` geradas por scanners externos não geram achado de `BP-19`. | Qualidade: **5** (`BP-19`) |
| `BP-26` | Scanners, bots e AAP | Agrupar spans HTTP públicas (7 dias) por `service`, `@http.client_ip`/`@network.client.ip`, `@http.useragent`, `@http.status_code` e `@http.url_details.port`. Identificar IPs com mais de 100 respostas `404`/`403`, User-Agents de scanner (`sqlmap`, `nikto`, `nuclei`, `zgrab`, `masscan`, `curl`, `python-requests`, `Go-http-client`, `wpscan`), rotas típicas (`/.env`, `/wp-admin`, `/.git`, `/phpmyadmin`, `/actuator`, `/cgi-bin`), POST multipart na raiz com boundary fixo e status do AAP (`@appsec.*`, `_dd.appsec.enabled`, `source:appsec`, `search_datadog_security_signals`). | **Alta:** scanner atinge rota `200`/`5xx`, acessa porta interna exposta ou distorce taxa de erro do serviço. **Média:** serviço público com varredura relevante sem AAP ativo. **Baixa:** AAP ativo apenas em monitoramento sem bloqueio. | — |

---

## 4. Casos de Borda e Receitas Práticas de Correção

Inclua comandos e configurações concretas em `extra[id].steps[]` (mínimo 3 passos por ficha):

- **Agents/CVEs (`SEC-`):**
  - Cite exatamente os hosts afetados, versão atual, versão alvo e lista de CVEs aplicáveis com componente.
  - Validação (`done`): `v1.HostsApi.listHosts` mostrando `meta.agentVersion` atualizada em todos os hosts afetados e `datadog.agent.running` estável por 24 horas.
- **Conta e Acesso (`BP-13`):**
  - Se a API de chaves API/App ou MFA não existir no MCP, avalie o que existe em `listUsers` e registre a parcela ausente em `nv[]` (sem marcar `BP-13` inteira como `NV` se já houver achado em usuários/roles).
  - Passos práticos: revogar role `Datadog Admin Role` de inativos, aplicar princípio do menor privilégio (`Datadog Standard Role` ou roles customizadas), exigir SAML/SSO e MFA obrigatório, e rotacionar chaves sem uso > 90 dias.
- **Dados Sensíveis (`BP-19`):**
  - Ative ofuscação de query strings e headers no Agent (`datadog.yaml`: `apm_config.obfuscation.http.remove_query_string: true` e `remove_paths_with_digits: true`) e no Sensitive Data Scanner.
  - Mova tokens e credenciais de query string para header `Authorization` (descartado por padrão no tracer).
- **Scanners, Bots e AAP (`BP-26`):**
  - Habilite App and API Protection com `DD_APPSEC_ENABLED=true` e `DD_IAST_ENABLED=false` (ou conforme política de produção) nos serviços expostos.
  - Configure WAF/firewall na borda para bloquear rotas inexistentes (`/.env`, `/.git`, `/wp-admin`), feche portas administrativas/internas e aplique rate limit por IP.

---

## 5. Contrato de Saída (`/tmp/dd-audit/{mcpSlug}/area-security.json`)

Grave o JSON validado contendo exatamente:
- `area: "security"`, `mcpSlug`, `collectedAt`;
- `bps[]`: exatamente **3 itens** (`BP-13`, `BP-19`, `BP-26`) com `{id, name, st, note}`;
- `findings[]` e `extra{}`: prefixo `SEC-` (`SEC-001…`), ordenados por severidade; cada ficha com `evidence`/`impact`/`fix` ≥ 80 caracteres, `ev.length >= 2`, `why >= 100`, `steps.length >= 3`, `done >= 60` e `conf` preenchido;
- `nv[]`: lista de lacunas reais (ex.: sem acesso ao GitHub MCP ou sem API de chaves API/App);
- `rcaCandidates[]`: todo achado **Crítico** (ex.: CVE aplicável) ou **Alto** (ex.: scanner atingindo `200`/`5xx`, porta interna exposta, credencial em claro ou bloqueio de segurança crítico), informando `{target, track: "infra-sec-alert", sev, reason, findingId}`;
- `scoreSignals`: por serviço APM com tráfego, `{ "{service}": { "BP-19": "pass" | "fail" | "nv" } }`.
