---
name: datadog-rca-investigation
description: >-
  Especialista em Investigação de Causa Raiz (RCA) no Datadog para incidentes,
  erros, regressões de latência, alertas Watchdog, segurança e alertas críticos.
  Funciona tanto acionada pelo orquestrador datadog-account-health-review
  (gravando area-rca.json) quanto de forma avulsa em incidentes reais, gerando
  as 5 seções completas (explicação do ocorrido, mapa em árvore de hipóteses,
  análise de causa raiz, impacto e ações recomendadas) e diagramas Mermaid.
compatibility: >-
  Requer Grafana Assistant com Datadog MCP Server (somente leitura) e GitHub
  MCP Server (opcional, para leitura de código no commit das spans).
metadata:
  author: Domy
  version: "5.1"
  language: pt-BR
  role: rca
---

# Domy · Datadog RCA · Investigação de Causa Raiz

Skill especialista para conduzir **Investigações Aprofundadas (`INV`)** de incidentes, erros, latência, segurança, infraestrutura e alertas no Datadog. Opera em **Modo Orquestrado** (dentro de `datadog-account-health-review`) e em **Modo Avulso** (para incidentes reais sob demanda).

---

## 1. Salvaguardas Obrigatórias

1. **Somente leitura e sem IA nativa da Datadog:** nunca use `execute_code_write`, métodos mutáveis nem Bits AI, Watchdog RCA/Explains ou ferramentas de resumo/RCA da Datadog (stories do Watchdog são apenas sinal de entrada).
2. **Proibido inventar causa raiz:** classifique como **`Conclusiva`** **somente** quando houver 1 hipótese confirmada por evidência direta (traces, métricas, logs ou código) e hipóteses concorrentes descartadas; caso contrário, classifique como **`Inconclusiva`**.
3. **Mascaramento estrito e PT-BR:** nunca grave valores sensíveis de spans, chaves API/App, e-mails pessoais completos (trunque antes do `@`) nem IPs completos de clientes (use `.x`). Use fuso `America/Sao_Paulo` e números reais desta coleta.

---

## 2. Modos de Operação e Seleção de Alvos

### Modo A · Orquestrado (`datadog-account-health-review`)
1. Leia `/tmp/dd-audit/{mcpSlug}/meta.json`, `base-config.json`, `base-telemetry.json`, `github-cves.json` (e quaisquer `area-*.json` presentes no sandbox) para reunir os candidatos de investigação.
2. Consolide `rcaCandidates[]` eliminando duplicatas (mesmo alvo + mesma causa) e garanta disparo para:
   - Todos os achados **Críticos**;
   - Todo serviço APM com taxa de erro ≥ 5% (ou ≥ 1% com mais de 100 erros em 7 dias), p95/p99 +50% frente à semana anterior, p95 > 1 segundo em endpoint HTTP, ou story Watchdog de erro/latência;
   - Todos os achados **Altos** (Segurança, Confiabilidade, Alertas, Infraestrutura ou Synthetics);
   - Qualquer problema novo descoberto por uma hipótese durante outra investigação.
3. **Teto de 8 investigações:** se houver mais de 8 candidatos, priorize na ordem: `1º Críticos → 2º APM de produção → 3º Segurança Altos → 4º Confiabilidade e Alertas Altos`.
4. Grave o resultado final em `/tmp/dd-audit/{mcpSlug}/area-rca.json`.

### Modo B · Avulso (incidente, erro ou latência real sob demanda)
1. Se o servidor MCP da Datadog ainda não foi escolhido na conversa, pergunte usando o componente nativo `assistant_question` tipo `single` listando os servidores encontrados via `mcp search`.
2. Pergunte ou confirme alvo (serviço, endpoint, monitor ou incidente) e janela temporal (padrão: 24 horas para incidente ativo ou 7 dias para regressão) se não estiverem claros no pedido.
3. Execute a trilha correspondente abaixo e entregue **diretamente no chat** as **5 seções completas** + os **2 diagramas Mermaid** (e, se o usuário pedir uma Grafana Page dedicada, consulte `domy-health-report-page` via `search_skills`).

---

## 3. Trilhas de Investigação

### Trilha 1 · APM (incidentes de aplicação, erro, latência ou Watchdog)
1. **Série temporal e sintoma:** quantifique o comportamento com `v2.SpansApi.aggregateSpans` (`interval`) e `v1.MetricsApi.queryMetrics` comparando o período atual à semana anterior.
2. **Recortes objetivos:** quebre por `resource_name`, `@http.status_code`, `@error.type`, `@error.message`, `env`, `host`, `version`, porta, IP (`.x`) e User-Agent.
3. **Traces reais (3 a 5 amostras):** chame `get_datadog_trace` em traces representativos do erro ou p95/p99 e mapeie: **root span**, **caminho crítico**, **spans com erro ou maior latência**, **chamadas repetitivas (N+1) agrupadas** e **desfecho**.
4. **Teste real de hipóteses (3 a 6 hipóteses):** valide cada hipótese com queries e números desta coleta, classificando em `Confirmada`, `Plausível`, `Possível` ou `Descartada`.
5. **Inspeção de código (GitHub MCP):** se as spans trouxerem `@git.repository_url` e commit, inspecione o trecho relacionado no commit exato (sem acesso ao repositório: registre em `nv[]` e em `rootCause.gaps[]`).
6. **Fechamento:** defina `Conclusiva` ou `Inconclusiva` conforme a Regra 2 da Seção 1.

### Trilha 2 · Infraestrutura, Segurança e Alertas (achados não-APM)
1. **Linha do tempo e escopo:** mapeie início, recorrência e lista exata de ativos impactados (hosts, monitores, usuários, rotas ou coletores).
2. **Cruzamento factual:** valide aplicabilidade real de CVE nos checks/SO dos hosts, contagem de alertas perdidos em `source:alert` (7 dias), curva de crescimento de disco acima de 85% ou rotas `200`/`5xx` atingidas por scanners e efeito na taxa de erro.
3. **Teste real de hipóteses (3 a 5 hipóteses):** teste hipóteses concorrentes com dados desta coleta (`Confirmada`, `Plausível`, `Possível` ou `Descartada`) e feche `Conclusiva` ou `Inconclusiva`.

---

## 4. As 5 Seções Obrigatórias de Toda Investigação (`INV`)

Padronize exatamente estas **5 seções** em toda investigação (tanto na Trilha 1 quanto na Trilha 2):

1. **Explicação do ocorrido (`summary` + `mermaidFlow` + `steps[]` + `note`):**
   - `summary` (≥ 100 caracteres): narrativa clara e técnica explicando janela temporal, sintoma observado com números reais e mecanismo da falha.
   - `mermaidFlow`: com traces reais, diagrama do fluxo (**root span**, **caminho crítico**, **erros em vermelho**, **gargalos em amarelo**, **chamadas repetitivas agrupadas** e **desfecho**); sem trace individual, declare em `note` e desenhe a cadeia causal.
   - `steps[]` (≥ 3 passos): passos estruturados para `.steps` (`{cls: '' | 'ok' | 'warn' | 'err', t, s}`).
2. **Mapa em árvore das hipóteses investigadas (`mermaidHyps` + `hyps[]`):**
   - `mermaidHyps`: diagrama Mermaid (`flowchart TD`) no formato `Sintoma → H1..Hn` (com status e evidência curta) `→ Causa Raiz (ou Lacunas) → Ações`.
   - `hyps[]` (≥ 3 itens): lista estruturada para `.hyp` (`{t, label: 'Confirmada' | 'Plausível' | 'Possível' | 'Descartada', sev, text}`) com números reais desta coleta.
3. **Análise da causa raiz (`rootCause`):**
   - `headline`: frase curta (1 linha) usada no cabeçalho colapsável da Page e no resumo enxuto do chat.
   - `analysis` (≥ 100 caracteres): explicação técnica aprofundada do porquê o problema ocorre.
   - Se **`Conclusiva`**: exibir título `"Análise da causa raiz"` com `evidence[]` (≥ 2 evidências diretas ligando traces, queries, métricas ou código à causa confirmada).
   - Se **`Inconclusiva`**: exibir título `"Análise atual (Inconclusiva)"` indicando a hipótese mais provável, `gaps[]` (≥ 1 item explicando exatamente qual dado/telemetria faltou) e `unblock` (ação/coleta exata que destrava a confirmação).
4. **Impacto (`impact`):**
   - Formato enxuto e factual, sem inventar dados de negócio: `summary` (≥ 80 caracteres descrevendo o efeito prático) e `affected[]` (≥ 1 item listando serviços, endpoints, hosts, monitores ou volumes/usuários afetados).
5. **Ações recomendadas (`actions[]`):**
   - Mínimo 2 itens diferenciados por `type: 'Imediata' | 'Estrutural'`, cada um com passo objetivo (`step`), vínculo à ficha (`findingId`, quando existir na revisão) e critério curto de confirmação na Datadog (`verify`, obrigatório quando não houver `findingId`).

---

## 5. Contrato de Saída (`/tmp/dd-audit/{mcpSlug}/area-rca.json`)

No **Modo Orquestrado**, grave `area-rca.json` com:
```json
{
  "area": "rca",
  "mcpSlug": "{mcpSlug}",
  "collectedAt": "YYYY-MM-DD HH:mm America/Sao_Paulo",
  "investigations": [
    {
      "id": "INV-001",
      "title": "...",
      "targetLabel": "Alvo",
      "target": "...",
      "sev": "Alta",
      "status": "Conclusiva",
      "summary": "...",
      "mermaidFlow": "flowchart LR\n...",
      "mermaidHyps": "flowchart TD\n...",
      "steps": [{ "cls": "err", "t": "...", "s": "..." }],
      "note": "...",
      "hyps": [{ "t": "H1", "label": "Confirmada", "sev": "Alta", "text": "..." }],
      "rootCause": {
        "headline": "...",
        "analysis": "...",
        "evidence": ["...", "..."],
        "gaps": [],
        "unblock": ""
      },
      "impact": { "summary": "...", "affected": ["..."] },
      "actions": [
        { "type": "Imediata", "step": "...", "findingId": "APM-001", "verify": "..." }
      ]
    }
  ],
  "extraFindings": [],
  "extraDetails": {},
  "nv": []
}
```
- Se uma hipótese descobrir um achado inédito, adicione em `extraFindings[]` e `extraDetails{}` cumprindo a profundidade mínima de fichas.
