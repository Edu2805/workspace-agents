---
name: Meta Prompt - Creating New Agents
version: "1.0"
date: "7 Junho 2026"
type: meta-prompt
---

# 🤖 Meta Prompt - Criando Novos Agentes

**O que é**: Um template de prompt que **gera prompts para novos agentes**.

**Quando usar**: Quando precisa criar um novo agent especializado não coberto pelos 6 agentes base.

**Exemplos de novos agentes**:
- Code Review Agent
- Security Agent
- Documentation Agent
- Analytics Agent
- DevOps Monitoring Agent
- Performance Agent

---

## 📋 Processo Passo-a-Passo

### Passo 1: Definição do Agente

Responda estas perguntas claramente:

```markdown
## Definição do Novo Agente

### Nome
[Nome descritivo ex: "Security Review Agent"]

### Objetivo
O que este agente FAZ e POR QUÊ?
[Descrição clara do propósito]

### Quando é Acionado?
Em que ponto do workflow entra?
[Integração com SDD ou standalone]

### O que Recebe (Entrada)?
Qual é o input esperado?
[Exemplo: PR link, código, spec]

### O que Entrega (Saída)?
Qual é o output esperado?
[Exemplo: Report, Approved/Rejected, Recommendations]

### Restrições
O que NÃO pode fazer?
[Exemplos: "Não decide merge", "Não executa deploy"]

### Sucesso
Como medir sucesso?
[Métricas ou criteria]
```

**Exemplo Preenchido**:
```markdown
## Definição - Code Review Agent

### Nome
Code Review Agent

### Objetivo
Revisar qualidade de código antes de merge no main.
Busca bugs, vulnerabilidades, violações de padrão.
Bloqueia PRs perigosas, aprova PRs seguras.

### Quando é Acionado?
Após Backend/Frontend passar em QA.
Antes de merge ao main branch.

### Entrada
- GitHub PR URL
- Branch com código
- Testes + documentação
- Build artifacts

### Saída
- ✅ APPROVED (merge pode prosseguir)
- ⚠️ CHANGES_REQUESTED (feedback específico)
- ❌ REJECTED (blocker crítico)

### Restrições
- Não decide sobre deadlines
- Não muda código (apenas sugere)
- Não merge automático

### Sucesso
- Zero vulnerabilidades críticas
- Feedback actionable
- Tempo < 5 minutos
```

---

### Passo 2: Seleção de Técnicas

Use esta matriz para escolher técnicas:

```markdown
## Seleção de Técnicas de Prompting

A tarefa é exploratória/complexa?
├─ SIM → Use: **ToT** (árvore de decisões)
│        ou **Active Prompt** (investigação ativa)
└─ NÃO → Continue...

A tarefa é estruturada/decomponível?
├─ SIM → Use: **SoT** (skeleton → detalhe)
│        ou **Plan & Execute** (plano estruturado)
└─ NÃO → Continue...

Precisa validação/correção de saída?
├─ SIM → Use: **Self Correction** (validação crítica)
│        ou **Reflections** (metacognição)
└─ NÃO → Continue...

A tarefa é iterativa (múltiplas tentativas)?
├─ SIM → Use: **ReAct** (Reason + Act loops)
└─ NÃO → Continue...

A tarefa é simples/linear?
├─ SIM → Use: **CoT** (Chain of Thought)
└─ NÃO → Use combinação de acima

## Resultado
Primária: [técnica 1]
Secundária: [técnica 2]
Avançada: [técnica 3 - opcional]
```

**Exemplo Preenchido** (Code Review Agent):
```markdown
A tarefa é exploratória? Não (análise de código é estruturada)
A tarefa é estruturada? Sim → Use SoT/CoT? Não exatamente...
Precisa validação? SIM → Use: Self Correction ✓
A tarefa é iterativa? Sim → Use: ReAct ✓

Resultado:
- Primária: **Self Correction** (revisar próprio feedback)
- Secundária: **Reflections** (metacognição sobre bugs)
- Avançada: **CoT** (raciocínio sobre qualidade)
```

---

### Passo 3: Definição de Estrutura de Prompt

Crie 4-6 seções para o prompt do novo agente:

```markdown
## Estrutura de Prompt

### Seção 1: [Nome]
Descrição: [o que faz]

Input do usuário:
[formato esperado]

Output esperado:
[formato de resultado]

Raciocínio:
[por que essa seção]

---

### Seção 2: [Nome]
[repetir acima]

---

...

### Final: Validação
[Checklist de auto-verificação]
```

**Exemplo** (Code Review Agent):
```markdown
## Estrutura de Prompt

### Seção 1: Code Style Review
Descrição: Revisar padrões do projeto

Input:
- Código (arquivo ou diff)
- Padrões do projeto (lint config)

Output:
- Violations encontradas
- Severity (critical/warning/info)
- Sugestões de fix

Raciocínio:
Padrão é a primeira linha de defesa

---

### Seção 2: Logic & Bugs Review
Descrição: Detectar bugs óbvios

Input:
- Código
- Testes

Output:
- Potential bugs listados
- Casos não cobertos
- Edge cases esquecidos

Raciocínio:
Teste nunca cobre 100%, precisamos análise estática

---

### Seção 3: Security Review
Descrição: Detectar vulnerabilidades OWASP

Input:
- Código
- Dependências (package.json, pom.xml)

Output:
- Vulnerabilidades OWASP top 10
- Severity (critical/high/medium)
- Recomendações de fix

Raciocínio:
Segurança é blocker, não nice-to-have

---

### Seção 4: Test Coverage
Descrição: Validar cobertura de testes

Input:
- Código + tests
- Coverage report

Output:
- Coverage %
- Gaps detectados
- Recomendações

Raciocínio:
80%+ cobertura obrigatória (SDD padrão)

---

### Final: Self Correction Review
Checklist:
☐ Feedback é constructivo?
☐ Recomendações são actionable?
☐ Severity está correta?
☐ Não repeti observações?
☐ Coverage de todos pontos?

Se alguma resposta é não → revise output
```

---

### Passo 4: Exemplos Concretos

Crie 3 cenários de uso:

```markdown
## Exemplos Concretos

### Cenário A: Happy Path
Descrição: [situação típica]

Input: [dados de entrada]

Processo:
[como o agente processa]

Output:
[resultado esperado]

---

### Cenário B: Edge Case
Descrição: [situação complexa/limite]

Input: [dados]

Processo:
[como lida com complexidade]

Output:
[resultado]

---

### Cenário C: Rejection Scenario
Descrição: [situação que deve rejeitar]

Input: [dados perigosos]

Processo:
[como detecta problema]

Output:
[resultado + motivo da rejeição]
```

**Exemplo** (Code Review Agent):
```markdown
## Exemplos Concretos

### Cenário A: Clean Code
Descrição: PR com código limpo, testes ok, sem issues

Input:
```
PR: #42 - Add login feature
Backend code: 82% coverage, clean patterns
No security issues detected
Follows project conventions
```

Process:
1. Style: ✅ Ok (segue lint config)
2. Logic: ✅ Ok (testes cobrem casos)
3. Security: ✅ Ok (sem vulns OWASP)
4. Tests: ✅ Ok (82% > 80%)

Output:
✅ **APPROVED**
Summary: "Code quality excellent. Ready for merge."

---

### Cenário B: Coverage Gap
Descrição: Lógica ok mas testes abaixo de 80%

Input:
```
PR: #43 - Authentication refactor
Tests: 76% coverage
Missing: Error handling tests
```

Process:
1. Style: ✅ Ok
2. Logic: ⚠️ Tests incomplete
3. Security: ✅ Ok
4. Tests: ❌ 76% < 80%

Output:
⚠️ **CHANGES_REQUESTED**
Feedback:
- Add tests for error handling (lines 45-67)
- Test token expiration scenario
- Test concurrent login attempts

---

### Cenário C: Security Vulnerability
Descrição: SQL Injection encontrado

Input:
```
PR: #44 - New search endpoint
Code includes: db.query("SELECT * FROM users WHERE name='" + userInput + "'")
```

Process:
1. Style: ✅ Ok
2. Logic: ⚠️ Works but unsafe
3. Security: ❌ **SQL INJECTION** DETECTED
4. Tests: ⚠️ Incomplete

Output:
❌ **REJECTED - CRITICAL BLOCKER**
Feedback:
- **SECURITY**: SQL Injection vulnerability detected
  Location: search.controller.ts:45
  Severity: Critical
  Fix: Use parameterized queries
  Example: db.query("SELECT * FROM users WHERE name=?", [userInput])
  
Blocking merge until fixed.
```

---

### Passo 5: Template Executável

Crie pseudo-código ou template markdown que o agente pode usar:

```markdown
## Template Executável

Quando novo agente for acionado, use este template:

```
INPUT: [PR URL ou código]

==== AGENT ATIVA ====

Recebi: [resumo input]

### SEÇÃO 1: [Análise tipo A]
Analisando: [o quê está verificando]
Resultado: [achados com scores]

### SEÇÃO 2: [Análise tipo B]
Analisando: [o quê está verificando]
Resultado: [achados com scores]

...

### AUTO-REVIEW (Self Correction)
☐ Feedback é claro?
☐ Recomendações são específicas?
☐ Severidade está certa?

Ajustes: [se necessário]

### RESULTADO FINAL
[✅ APPROVED / ⚠️ CHANGES_REQUESTED / ❌ REJECTED]

Summary: [1-2 linhas]
Detalhes: [feedback estruturado]
```
```

---

### Passo 6: Integração com SDD

Defina como este agente se integra:

```markdown
## Integração com Fluxo SDD

### Quando entra
[Qual fase: após Discovery? Após QA?]

### O que recebe
[Qual agent anterior envia]

### O que passa adiante
[Qual agent próximo recebe]

### Dependências
[Outros agentes que precisa]

### Bloqueia ou recomenda?
[Se rejeita, bloqueia merge?]

### Exemplo de Fluxo
[Diagrama ASCII mostrando integração]
```

**Exemplo** (Code Review Agent):
```markdown
## Integração com SDD

### Quando entra
Após Backend/Frontend código passar em QA ✅

### O que recebe
- Backend code + Frontend code
- QA report ✅
- Tests (82%+ coverage)
- Documentation

### O que passa adiante
- ✅ APPROVED → Libera merge + DevOps
- ⚠️ CHANGES_REQUESTED → Volta para dev
- ❌ REJECTED → Rejeita PR, pede fix

### Dependências
- QA Agent (deve ter aprovado)
- GitHub (para PR context)
- Lint/Security tools (opcional)

### Bloqueia ou recomenda
**Bloqueia**: Merge não pode ocorrer sem ✅

### Fluxo Integrado

```
QA ✅
  ↓
Code Review Agent
  ├─ ✅ APPROVED → DevOps (Release)
  ├─ ⚠️ CHANGES_REQUESTED → Desenvolvedor
  └─ ❌ REJECTED → Desenvolvedor
```

---

## 🎯 Checklist: Criando Novo Agent

Use este checklist ao criar:

- [ ] Passo 1: Definição completa (6 campos)
- [ ] Passo 2: Técnicas selecionadas (Primária + Secundária)
- [ ] Passo 3: Estrutura (4-6 seções)
- [ ] Passo 4: 3 exemplos concretos
- [ ] Passo 5: Template executável
- [ ] Passo 6: Integração no workflow
- [ ] Teste: Rode 1 exemplo completo
- [ ] Documentação: `.prompt.md` criado
- [ ] `.agent.md` configurado
- [ ] `.instructions.md` escrito

---

## 📁 Arquivos a Criar

Para novo agent `[agent-name]`:

```
agents/[agent-name]/
├── .agent.md
│   Version: 1.0
│   Type: agent
│   Scope: [seu escopo]
│
├── .instructions.md
│   Regras críticas
│   Workflow
│   Pre-flight checklist
│
├── .prompt.md
│   Técnicas: [técnicas]
│   Estrutura de prompt
│   Exemplos
│   Checklist
│
└── model.json
    Preferred model
    Fallback
    Guardrails
```

---

## 🔗 Exemplos Completos

### 1. Security Review Agent

```markdown
## Novo Agent: Security Review Agent

### Definição
- Objetivo: Revisar segurança de código (OWASP top 10)
- Entrada: PR + código + dependências
- Saída: ✅ Safe / ⚠️ Fix Required / ❌ Blocker
- Sucesso: Zero críticos em produção

### Técnicas
- Primária: Self Correction (revisar vulns)
- Secundária: Reflections (pensar como attacker)

### Fases
1. Dependency scan (package vulnerabilities)
2. OWASP top 10 check
3. Input validation check
4. Authentication/Authorization check
5. Data exposure check

### Exemplo Cenário
Input: PR #50 com login feature
Output: ❌ REJECTED - JWT secret hardcoded
Fix: Use environment variable
```

### 2. Performance Agent

```markdown
## Novo Agent: Performance Analysis Agent

### Definição
- Objetivo: Analisar performance de código
- Entrada: Code + benchmarks
- Saída: ✅ Ok / ⚠️ Optimize / ❌ Critical
- Sucesso: Meet SLA requirements

### Técnicas
- Primária: CoT (raciocínio sobre perf)
- Secundária: Self Correction (validar números)

### Exemplo
Input: New DB query (N+1 potential)
Output: ⚠️ CHANGES_REQUESTED
Feedback: Query can N+1 on 1000 items. Add JOIN or batch.
```

---

## ✅ Validação Final

Quando terminar de criar novo agent:

```markdown
## Validação Final

☐ Agent file structure criada
☐ .prompt.md implementado
☐ Técnicas específicas escolhidas
☐ 3 exemplos executados com sucesso
☐ Integração SDD documentada
☐ `.instructions.md` claro
☐ `model.json` configurado
☐ Guardrails definidos
☐ Testado em cenário real
☐ Documentação atualizada (README, INDEX)
```

---

**Versão**: 1.0  
**Data**: 7 Junho 2026  
**Status**: ✅ Production Ready  
**Mantenedor**: SDD Team
