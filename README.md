# Domy · Grafana Assistant Skills (`v5.1`)

Repositório oficial de skills modulares da Domy para o **Grafana Assistant**, seguindo a especificação [agentskills.io](https://agentskills.io/specification) (1 arquivo `SKILL.md` por pasta, compatível com o importador GitHub do Grafana Assistant).

---

## Arquitetura Otimizada para o Grafana Assistant (`v5.1`)

A arquitetura foi desenhada levando em conta o comportamento real do Grafana Assistant (`search_skills` em trechos para skills customizadas e inicialização explícita do sandbox local para gravar `/tmp/dd-audit/{mcpSlug}/`):

- **Fluxo completo em 1 execução (`3 skills`):** o orquestrador `datadog-account-health-review` já embute a coleta base em 2 scripts e a **matriz executável das 30 Boas Práticas**, consultando via `search_skills` apenas **`datadog-rca-investigation`** e **`domy-health-report-page`**.
- **Auditorias avulsas profundas (`5 skills`):** as 5 skills `datadog-audit-*` são **autossuficientes** quando invocadas diretamente (entrando 100% inteiras no contexto sem `search_skills`) e reaproveitam o cache `/tmp/dd-audit/{mcpSlug}/` quando já existir.

```mermaid
flowchart TD
  U["Revisão completa: /datadog-account-health-review"] --> O["1. datadog-account-health-review\n(Sandbox Passo 1 + Coleta Base 2 scripts + 30 BPs)"]
  O --> CACHE[("/tmp/dd-audit/{mcpSlug}/\nmeta · base-config · base-telemetry · github-cves")]
  CACHE --> RCA["2. datadog-rca-investigation\n(via search_skills · até 8 INVs · 5 seções + Mermaid)"]
  RCA --> PAGE["3. domy-health-report-page\n(via search_skills · Score · Gate único · CSS zero hex · QA)"]

  AV["Auditorias avulsas profundas (/datadog-audit-*)"] --> S1["datadog-audit-security"]
  AV --> S2["datadog-audit-alerting"]
  AV --> S3["datadog-audit-apm"]
  AV --> S4["datadog-audit-infra"]
  AV --> S5["datadog-audit-finops-gov"]
  S1 & S2 & S3 & S4 & S5 -. "reuso opcional" .-> CACHE

  INC["Incidente / erro / latência real"] -.-> RCA
  FUT["Futuras auditorias (AWS / K8s / Grafana)"] -.-> PAGE
```

### Catálogo das 8 Skills

| # | Skill | Modo de uso | Cobertura |
|---|---|---|---|
| 1 | [datadog-account-health-review](datadog-account-health-review/SKILL.md) | **Revisão completa (núcleo)** | Escolha MCP, sandbox `/tmp/dd-audit/{mcpSlug}/`, coleta base (2 scripts), matriz executável das 30 BPs + 18 critérios do Score, chamada via `search_skills` a RCA + Page e resumo enxuto no chat |
| 2 | [datadog-rca-investigation](datadog-rca-investigation/SKILL.md) | **Núcleo + Avulsa (incidentes)** | Investigação aprofundada (traces reais + GitHub + hipóteses + 5 seções obrigatórias + Mermaid) |
| 3 | [domy-health-report-page](domy-health-report-page/SKILL.md) | **Núcleo + Avulsa (agnóstica)** | Motor determinístico de Score, Gate único em Node, guia CSS `--grafana-page-*` zero hex, 6 abas e QA visual |
| 4 | [datadog-audit-security](datadog-audit-security/SKILL.md) | **Avulsa profunda** | Agents/CVEs via GitHub MCP, `BP-13`, `BP-19`, `BP-26` + receitas de hardening |
| 5 | [datadog-audit-alerting](datadog-audit-alerting/SKILL.md) | **Avulsa profunda** | Alertas perdidos, cobertura APM produção, `BP-01`–`04`, `BP-20`–`23` + queries prontas |
| 6 | [datadog-audit-apm](datadog-audit-apm/SKILL.md) | **Avulsa profunda** | Saúde APM, Watchdog, `BP-05`–`07`, `BP-12`, `BP-14`–`18`, Correlações (`Logs`/`DBM`/`Código`) |
| 7 | [datadog-audit-infra](datadog-audit-infra/SKILL.md) | **Avulsa profunda** | Saúde hosts/disco (ignorando `snap`), coletores `INT`, `BP-08`, `BP-09`, `BP-24`, `BP-25`, `BP-27` |
| 8 | [datadog-audit-finops-gov](datadog-audit-finops-gov/SKILL.md) | **Avulsa profunda** | Consumo `USO`, `BP-10`, `BP-11`, `BP-28`, `BP-29` + receitas FinOps/Catalog |

---

## Como Importar no Grafana Assistant

Em **AI > Settings > Skills > Import from GitHub**:

- **Obrigatórias para a revisão completa (3 skills):**
  1. `domy-health-report-page/SKILL.md`
  2. `datadog-rca-investigation/SKILL.md`
  3. `datadog-account-health-review/SKILL.md`
- **Opcionais para auditorias avulsas profundas por área (5 skills):**
  4. `datadog-audit-security/SKILL.md`
  5. `datadog-audit-alerting/SKILL.md`
  6. `datadog-audit-apm/SKILL.md`
  7. `datadog-audit-infra/SKILL.md`
  8. `datadog-audit-finops-gov/SKILL.md`

---

## Padrões Técnicos Garantidos

- **Conformidade `agentskills.io`:** `name` idêntico ao diretório, arquivo único `SKILL.md` por pasta e todos os arquivos bem abaixo do limite de `64 KB`.
- **Imunidade ao sanitizador GitHub do Grafana:** zero tags HTML/XML (`<...>`) no texto ou em comentários de código.
- **Zero cores hexadecimais na Page:** 100% variáveis `--grafana-page-*` (com `--grafana-page-link` no tema claro) e detecção de tema Mermaid por luminância do fundo (`< 384`).
- **Execução resiliente:** abertura explícita do sandbox no Passo 1 para gravar `/tmp/dd-audit/{mcpSlug}/`, uso explícito de `search_skills` (nunca `load_skill`) para skills customizadas e condição obrigatória de encerramento somente após `pages build` + capturas validadas.
