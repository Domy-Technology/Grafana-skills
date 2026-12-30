# Domy · Grafana Assistant Skills (`v5.0`)

Repositório oficial de skills modulares da Domy para o **Grafana Assistant**, seguindo a especificação [agentskills.io](https://agentskills.io/specification) (1 arquivo `SKILL.md` por pasta, compatível com o importador GitHub do Grafana Assistant).

---

## Arquitetura Multi-Skill (`8 skills`)

```mermaid
flowchart TD
  U["Usuário: /datadog-account-health-review"] --> O["1. datadog-account-health-review\n(Orquestrador + Coleta Base em lote)"]
  O --> CACHE[("/tmp/dd-audit/{mcpSlug}/\nmeta.json · base-config.json · base-telemetry.json")]
  CACHE --> S1["2. datadog-audit-security\n(CVEs, BP-13/19/26)"]
  CACHE --> S2["3. datadog-audit-alerting\n(Alertas, BP-01..04/20..23)"]
  CACHE --> S3["4. datadog-audit-apm\n(APM, Watchdog, BP-05..07/12/14..18, COR)"]
  CACHE --> S4["5. datadog-audit-infra\n(Hosts, INT, BP-08/09/24/25/27)"]
  CACHE --> S5["6. datadog-audit-finops-gov\n(USO, BP-10/11/28/29)"]
  S1 & S2 & S3 & S4 & S5 --> RCA["7. datadog-rca-investigation\n(Até 8 INVs · 5 seções + Mermaid)"]
  RCA --> MERGE["Consolidação + Matriz BP-30\n(report-input.json)"]
  MERGE --> PAGE["8. domy-health-report-page\n(Score · Gate Node · CSS zero hex · Build/QA)"]
  INC["Incidente real sob demanda"] -.-> RCA
  FUT["Futuras auditorias (AWS/K8s/Grafana)"] -.-> PAGE
```

### Catálogo de Skills

| # | Skill | Papel | Uso avulso | Cobertura |
|---|---|---|---|---|
| 1 | [datadog-account-health-review](datadog-account-health-review/SKILL.md) | **Orquestrador** | Sim (ponto de entrada) | Escolha MCP, coleta base (2 scripts `execute_code`), coordenação progressiva, matriz `BP-30` e resumo no chat |
| 2 | [datadog-audit-security](datadog-audit-security/SKILL.md) | Especialista | Módulo do orquestrador | Agents/CVEs via GitHub MCP, `BP-13`, `BP-19`, `BP-26` |
| 3 | [datadog-audit-alerting](datadog-audit-alerting/SKILL.md) | Especialista | Módulo do orquestrador | Alertas perdidos, cobertura APM produção, `BP-01`–`04`, `BP-20`–`23` |
| 4 | [datadog-audit-apm](datadog-audit-apm/SKILL.md) | Especialista | Módulo do orquestrador | Saúde APM, Watchdog, `BP-05`–`07`, `BP-12`, `BP-14`–`18`, Correlações (`Logs`/`DBM`/`Código`) |
| 5 | [datadog-audit-infra](datadog-audit-infra/SKILL.md) | Especialista | Módulo do orquestrador | Saúde hosts/disco, coletores `INT`, `BP-08`, `BP-09`, `BP-24`, `BP-25`, `BP-27` |
| 6 | [datadog-audit-finops-gov](datadog-audit-finops-gov/SKILL.md) | Especialista | Módulo do orquestrador | Consumo `USO`, `BP-10`, `BP-11`, `BP-28`, `BP-29` |
| 7 | [datadog-rca-investigation](datadog-rca-investigation/SKILL.md) | **Especialista RCA** | **Sim (incidentes reais)** | Investigação aprofundada (traces reais + hipóteses + 5 seções obrigatórias + Mermaid) |
| 8 | [domy-health-report-page](domy-health-report-page/SKILL.md) | **Relatório e Page** | **Sim (agnóstica)** | Motor de Score determinístico, Gate unificado em Node, CSS `--grafana-page-*` zero hex, 6 abas e QA visual |

---

## Como Importar no Grafana Assistant

Em **AI > Settings > Skills > Import from GitHub**, importe **todas as 8 skills** deste repositório (cada pasta contém um único `SKILL.md`):

1. `domy-health-report-page/SKILL.md`
2. `datadog-rca-investigation/SKILL.md`
3. `datadog-audit-security/SKILL.md`
4. `datadog-audit-alerting/SKILL.md`
5. `datadog-audit-apm/SKILL.md`
6. `datadog-audit-infra/SKILL.md`
7. `datadog-audit-finops-gov/SKILL.md`
8. `datadog-account-health-review/SKILL.md`

---

## Padrões Técnicos Garantidos em Todas as Skills

- **Conformidade `agentskills.io`:** `name` idêntico ao diretório, limites de metadados respeitados e cada arquivo bem abaixo do limite de `64 KB` do Grafana Assistant.
- **Imunidade ao sanitizador GitHub do Grafana:** zero tags HTML/XML (`<...>`) no texto ou em comentários de código.
- **Zero cores hexadecimais na Page:** 100% variáveis `--grafana-page-*` (incluindo `--grafana-page-link` no tema claro) e detecção de tema Mermaid por luminância do fundo (`< 384`).
- **Somente leitura e mascaramento:** nenhuma escrita no Datadog MCP, nenhuma chamada à IA nativa da Datadog e mascaramento obrigatório de credenciais, e-mails pessoais, IPs de clientes e URLs públicas de dashboards.
