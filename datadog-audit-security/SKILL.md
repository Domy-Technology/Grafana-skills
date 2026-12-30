---
name: datadog-audit-security
description: >-
  Auditoria especializada avulsa de Segurança e Acesso no Datadog pela Domy
  (somente leitura, sem Bits AI). Audita versões e CVEs do Datadog Agent via
  GitHub MCP, segurança da conta (BP-13), dados sensíveis em spans (BP-19) e
  scanners, bots e AAP (BP-26), entregando diagnóstico profundo e plano de ação
  no chat (com reuso opcional do cache em /tmp/dd-audit/{mcpSlug}/).
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura) e GitHub
  MCP Server para consulta de releases e CVEs do DataDog/datadog-agent.
metadata:
  author: Domy
  version: "5.1"
  language: pt-BR
  role: specialist
---

# Domy · Datadog Audit · Segurança e Acesso

Skill especialista para auditorias avulsas profundas de **Segurança (`SEC`)** no Datadog (também compatível com o cache `/tmp/dd-audit/{mcpSlug}/` da revisão completa).

---

## 1. Salvaguardas Obrigatórias

1. **Somente leitura e sem IA nativa da Datadog:** nunca use `execute_code_write`, métodos mutáveis (`create*`, `update*`, `delete*`, `mute*`, `edit*`, `post*`, `put*`, `patch*`) nem ferramentas de IA (`bits`, `bits_ai`, `ask`, `chat`, `investigate`, `rca`, `summary`, `insights`).
2. **Mascaramento estrito:**
   - Em `BP-19`, **nunca** grave valores reais de tokens, senhas, chaves, CPFs ou segredos — registre apenas o padrão detectado e o endpoint/serviço.
   - Nunca exiba valores de chaves API/App. Trunque e-mails pessoais antes do `@` e mascare o último octeto de IPs de clientes (`.x`).
3. **Zero `NV` por atalho:** marque `NV` somente quando a operação não existir no SDK do MCP ou falhar por erro ou permissão, registrando motivo exato em `nv[]`.
4. **Idioma e rigor:** português do Brasil em frases curtas; todo número vem de consulta real (nunca estime).

---

## 2. Descoberta do MCP, Coleta e Reuso de Cache

1. **Escolha do MCP (uso avulso):** se o servidor MCP da Datadog ainda não foi escolhido na conversa, pergunte via `assistant_question` tipo `single` listando os servidores encontrados em `mcp search` e valide operações com `search_datadog_sdk`.
2. **Reuso de cache ou coleta própria:**
   - Se `/tmp/dd-audit/{mcpSlug}/base-config.json` e `base-telemetry.json` já existirem no sandbox, reaproveite-os.
   - Caso contrário, execute **1 script `execute_code` somente leitura** coletando `listUsers`, `listHosts`, spans HTTP públicas, `@http.url` top 100, buscas `BP-19` e sinais de AAP (`BP-26`).
3. **GitHub MCP (`DataDog/datadog-agent`):** consulte `get_latest_release` e leia **Security Notes** e **Upgrade Notes** entre a menor `agent_version` dos hosts e a última versão estável (gravando `github-cves.json` se o sandbox estiver ativo).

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

## 5. Entrega no Chat e Contrato JSON Opcional (`area-security.json`)

- **Entrega avulsa no chat:** entregue resumo de Segurança, tabela de `BP-13`/`BP-19`/`BP-26` + CVEs com aplicabilidade real, fichas `SEC-` completas (evidência, impacto, passos e conclusão) e itens `NV`. Se o usuário pedir Grafana Page, consulte `domy-health-report-page` via `search_skills`.
- **Contrato JSON (se gravar `/tmp/dd-audit/{mcpSlug}/area-security.json` no sandbox):**
  - `area: "security"`, `mcpSlug`, `collectedAt`, `bps[]` (`BP-13`, `BP-19`, `BP-26`), `findings[]` + `extra{}` (`SEC-001…`), `nv[]`, `rcaCandidates[]` e `scoreSignals` (`BP-19` por serviço).
