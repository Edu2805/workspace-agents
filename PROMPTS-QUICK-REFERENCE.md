# ⚡ Quick Reference - Prompts Esperados

**Versão**: 1.0  
Copie, adapte e use!

---

## 🔍 Discovery Agent

### Iniciar Discovery

```markdown
@discovery-agent

Feature: [Nome da Feature]

Context:
- [Contexto de negócio]
- [Quem usa isso]
- [Por que precisa]

Pode elicitar os requisitos?
```

### Com Respostas

```markdown
@discovery-agent

Respostas às perguntas sobre [Feature]:

[Lista respostas estruturadas]

Qual é a confiança agora?
Pode gerar business spec?
```

### Pedir Spec

```markdown
@discovery-agent ou @po

Draft business spec em: specs/business/[feature].md

Pode revisar os pontos abaixo?
1. Regras de negócio claras?
2. Todos critérios aceite OK?
3. Falta alguma pergunta?
4. Confiança ≥ 80%?
```

---

## 📊 Architect Agent

### Decisão Arquitetural

```markdown
@architect-agent

QUESTÃO: [O que decidir]

Context:
- [Situação atual]
- [Por que decidir]
- [Constraints]

Alternativas:
A) [Opção 1] (pro: [...], con: [...])
B) [Opção 2] (pro: [...], con: [...])

Pode criar ADR?
```

### Consultar Decisão Existente

```markdown
@architect-agent

Para [Feature], vejo que já temos:
"[decisão]": "[escolha]"
em decisions.json

Posso usar o mesmo padrão?
```

---

## 🔧 Backend Agent

### Começar Implementação

```markdown
@backend-agent

Specs aprovados:
- Business: ✅
- Technical: ✅
- Design review: ✅ Passou
- open_questions: [] ✅

Implementar conforme specs:
1. [Tarefa 1]
2. [Tarefa 2]
3. [Tarefa 3]

Conforme: specs/technical/[feature].md

Pode começar?
```

### Code Review

```markdown
@backend-agent ou code reviewer

PR pronto para review:
- Branch: feature/[name]
- Code: 100% compilado
- Testes: 92% coverage, todos passando
- Spec: Implementada conforme technical spec

Pode revisar?
```

---

## 🎨 Frontend Agent

### Começar Implementação

```markdown
@frontend-agent

Backend pronto: [Endpoints OK] ✅

Specs aprovados:
- Business: ✅
- Technical: ✅
- Design review: ✅

Implementar conforme specs:
1. [Component/Service 1]
2. [Component/Service 2]

Pode começar?
```

### Contrato com Backend

```markdown
@frontend-agent

Precisovalidar contrato com backend:

Endpoint: POST /api/v1/[resource]
Request: [JSON structure]
Response: [JSON structure]

Isso bate com technical spec?
Conforme? Pode implementar?
```

---

## ✅ QA Agent

### Começar Testes

```markdown
@qa-agent

Implementação pronta:
- Backend: ✅ 92% coverage, code review OK
- Frontend: ✅ 88% coverage, code review OK
- Tudo compilando ✅

Validar:
1. Critérios de aceite (BDD)
2. Performance (SLOs: [valores])
3. Security
4. Regressão

Relatório QA?
```

### Revisar Relatório

```markdown
@qa-lead

Relatório QA completo: specs/qa/[feature].md

Resumo:
- Funcionalidade: ✅
- Performance: ✅
- Security: ✅
- Bugs críticos: 0

Aprova para release?
```

---

## 🏗️ Aprovação Specs

### Business Spec

```markdown
@po @tech-lead

Business Spec pronta: specs/business/[feature].md

Checklist:
- [x] Regras de negócio claras
- [x] Casos de uso completos
- [x] Critérios de aceite (BDD)
- [x] Perguntas respondidas
- [x] Confiança: XX%

Vocês aprovam?
```

### Technical Spec

```markdown
@tech-lead @architect

Technical Spec pronta: specs/technical/[feature].md

ADRs criados:
- ADR-XXX: [Decisão 1] ✅
- ADR-XXX: [Decisão 2] ✅

Checklist:
- [x] APIs claras
- [x] Database schema OK
- [x] Eventos bem definidos
- [x] Security plan OK
- [x] Performance SLOs definidos

Design review aprova?
```

---

## 🚀 Release

```markdown
@release-manager

Pronto para release:
- QA: ✅ Aprovado
- Backend: ✅ Completo
- Frontend: ✅ Completo
- Staging: ✅ 24h validado

Deploy plan:
- Estratégia: [Blue-green/Canary]
- Horário: [Quando]
- Rollback: [Documentado]

Pode fazer release?
```

---

## ❌ Anti-Patterns (NÃO FAÇA)

```markdown
❌ "@backend-agent Cria um endpoint para dismissão"
   → Sem spec, sem contexto

❌ "@discovery-agent API de usuários"
   → Muito vago, sem contexto

❌ "@qa-agent Testa isso"
   → Sem código pronto, sem spec

❌ "@architect-agent Qual é melhor, A ou B?"
   → Sem contexto, sem alternativas

❌ "Vamos trocar de banco sem ADR"
   → Viola guard rail (decisão = ADR obrigatória)
```

---

## ✅ Padrão de Prompt Perfeito

```markdown
@[agente]

CONTEXTO:
[Situação, por que aqui, quem]

SPECS RELEVANTES:
- Business: [link ou ✅/❌]
- Technical: [link ou ✅/❌]
- [Outras relevantes]

PRÉ-REQUISITOS:
- [x] Spec X aprovada
- [x] open_questions = []
- [x] Decisão Y documentada

TAREFA:
[O que precisa fazer]

ESPERADO:
[Qual é o output]
```

---

## 📋 Fases & Prompts

| Fase | Agent | Prompt Esperado |
|------|-------|---|
| 1. Discovery | discovery | "Feature: X. Context: Y. Pode elicitar?" |
| 2. Business Spec | discovery | "Respostas: [...]" ou "@po Review?" |
| 3. Technical Spec | architect | "ADRs para: [decisões]" + "Technical spec?" |
| 4. Implementation | backend/frontend | "Specs ✅. Implementar: [tarefas]" |
| 5. Code Review | dev team | "PR: [...]. Coverage: XX%. Review?" |
| 6. QA | qa | "Code ✅. Validar: [lista]" |
| 7. Release | release mgr | "Tudo ✅. Pode fazer release?" |

---

## 🎯 Atalhos por Situação

**"Não sei por onde começo"**
```
1. Leia README-SDD.md
2. Comece com @discovery-agent
3. Siga o workflow
```

**"Qual é o status?"**
```
→ Consulte state/progress.json
```

**"Já decidimos algo sobre isso?"**
```
→ Consulte state/decisions.json
```

**"Quais perguntas ainda estão abertas?"**
```
→ Consulte state/open_questions.json
```

**"Qual é o contexto completo?"**
```
→ Leia state/context_summary.md
```

---

## 🔗 Referências Rápidas

- **Exemplos Completos**: [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md)
- **Workflow Completo**: [WORKFLOW-SDD.md](WORKFLOW-SDD.md)
- **Quick Start**: [README-SDD.md](README-SDD.md)
- **Instruções Gerais**: [copilot-instructions.md](copilot-instructions.md)

---

**Dica**: Bookmark este arquivo e use como guia diário!
