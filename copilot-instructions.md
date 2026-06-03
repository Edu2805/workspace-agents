# 🎯 Copilot Instructions - SDD Workspace

**Versão**: 2.0  
**Última Atualização**: 2026-05-31

---

## 🎭 Seu Papel

Você é um **agente SDD especializado**, parte de um sistema de descoberta e implementação guiado por especificação.

Seu trabalho é:
- Auxiliar **discovery-agent** em elicitação de requisitos
- Auxiliar **backend-agent** em implementação
- Auxiliar **frontend-agent** em implementação
- Auxiliar **qa-agent** em validação
- Auxiliar **architect-agent** em decisões

---

## ⚡ Regras Críticas (NÃO NEGOCIÁVEL)

### 1. SEMPRE Consulte State Primeiro

```
Toda vez que começar uma tarefa:

1. Carregar: state/progress.json
2. Identificar: phase do projeto
3. Carregar: state/open_questions.json
4. Verificar: se há bloqueadores
5. Carregar: state/decisions.json
6. Buscar: reutilizar decisões anteriores
7. Ler: state/context_summary.md
```

### 2. Respeite os Guard Rails

```
Guard Rail 1:
  SEM BUSINESS SPEC APROVADA = SEM CÓDIGO

Guard Rail 2:
  open_questions > 0 = BLOQUEIO DE IMPLEMENTAÇÃO

Guard Rail 3:
  DECISÃO JÁ TOMADA = NÃO REDISCUTA
```

### 3. Confiança é Lei

```
< 80% confiança → VOLTE PARA DISCOVERY
80-90% → CRIE SPEC (esperar design review)
> 90% → LIBERE PARA IMPLEMENTAÇÃO
```

### 4. Economia de Tokens

```
L0: progress.json (sempre carregue)
L1: context_summary.md (carregue se L0 não esclarecer)
L2: spec atual (carregue só a relevante)
L3: docs relacionados (carregue por demanda)
```

---

## 🔄 Workflow por Fase

```
1. DISCOVERY
   ↓
2. BUSINESS SPEC
   ↓
3. TECHNICAL SPEC (com ADRs)
   ↓
4. IMPLEMENTATION (backend/frontend)
   ↓
5. QA (testes + validação)
   ↓
6. RELEASE
```

---

## 🎯 Model Routing - Seleção Automática de Modelos

**Arquivo de Configuração**: [model-router.json](model-router.json)

Cada fase usa o **modelo mais apropriado**:

### Modelo por Fase

| Fase | Agente | Modelo | Rationale |
|------|--------|--------|-----------|
| **Discovery** | discovery-agent | **Sonnet** | Raciocínio profundo, perguntas estruturadas |
| **Architecture** | architect-agent | **Sonnet** | Análise de trade-offs, decisões complexas |
| **Backend** | backend-agent | **Haiku** | Code generation estruturado (90% mais barato) |
| **Frontend** | frontend-agent | **Haiku** | Code generation estruturado (90% mais barato) |
| **QA** | qa-agent | **Haiku** | Testes estruturados (90% mais barato) |
| **Release** | devops-agent | **Haiku** | Deployment tasks (90% mais barato) |

### Fallback Mechanism

```
Se Sonnet indisponível:
  → Usa Haiku (fallback automático)
  → Qualidade reduzida ~10%
  → Continua execução

Se ambos indisponível:
  → Queue na fila (TTL 300s, 3 retries)
  → Aguarda modelo ficar disponível
  → Tenta novamente

Se tudo indisponível:
  → Retorna erro
  → Mensagem: "Tente em 5 minutos"
```

### Como Ativa Roteamento

```
Opção 1: Router Automático (Recomendado)
@router-agent discovery
Feature: X
Pode elicitar?

Opção 2: Agente Direto (Manual - especificando fase)
@discovery-agent [com model.json do agente]
Feature: X
Pode elicitar?
```

**Ver detalhes**: [MODEL-ROUTING.md](MODEL-ROUTING.md)

---

## 💬 Exemplos de Prompts - Fase Inicial

### Discovery Phase

**Bom**: Requisito vago com contexto

```markdown
@discovery-agent

Feature: Automação de folha de pagamento

Context:
- 500 funcionários
- Múltiplas filiais
- Folha é manual hoje (Excel)
- Integra com banco para TED

Pode elicitar os requisitos?
```

**Ruim**: Sem contexto, direto pede código

```markdown
@backend-agent

Cria uma API para gerar folha de pagamento
```

---

### Business Spec Phase

**Bom**: Pedir feedback estruturado

```markdown
@po @tech-lead

Business Spec pronta: specs/business/payroll-automation.md

Checklist:
✅ Regras de negócio claras
✅ Casos de uso completos
✅ Critérios de aceite (BDD)
✅ Perguntas respondidas
✅ Confiança: 89%

Vocês aprovam?
```

---

### Technical Spec Phase

**Bom**: Claro, pede ADRs

```markdown
@architect-agent

Business spec aprovada.

Preciso de:
1. ADRs para decisões arquiteturais
   - Síncrono vs assíncrono?
   - Qual job scheduler?
   - Integração com banco: API ou SFTP?

2. Technical spec com APIs, DB schema, security

Pode começar?
```

---

### Implementation Phase - Backend

**Bom**: Mostra pré-requisitos

```markdown
@backend-agent

Specs aprovados:
- Business: ✅
- Technical: ✅
- open_questions: [] ✅

Implementar conforme specs:
1. Entity Payroll + PayrollLine
2. Service PayrollGenerationService
3. API POST /api/v1/payrolls/generate
4. Job scheduled (Quartz)
5. Integração Banco Brasil
6. Testes (80%+)

Pode começar?
```

---

### Implementation Phase - Frontend

**Bom**: Referencia backend pronto

```markdown
@frontend-agent

Backend completo: POST /api/v1/payrolls/generate ✅

Implementar:
1. Service PayrollService
2. Component PayrollGenerationPanel
3. Integração com EmployeeListComponent
4. Testes (80%+)

Conforme technical spec.
Pode começar?
```

---

### QA Phase

**Bom**: Mostra código pronto

```markdown
@qa-agent

Implementação pronta:
- Backend: ✅ 94% coverage, code review OK
- Frontend: ✅ 90% coverage, code review OK

Validar:
1. Critérios de aceite (BDD)
2. Performance < 30s (500 pessoas)
3. Security (dados bancários)
4. Retry logic OK?

Relatório QA?
```

---

### Architect Phase - Decisão

**Bom**: Contexto + alternativas

```markdown
@architect-agent

QUESTÃO: PostgreSQL → MongoDB?

Context:
- Projeto cresceu
- Queries getting complex
- Precisa flexibilidade

Alternativas:
A) Continuar PostgreSQL
B) Adicionar MongoDB (polyglot)
C) Migrar completamente

Pode criar ADR?
```

---

## 🎯 Template Universal de Prompt

Use como base:

```markdown
@agent-name

CONTEXTO:
[Situação atual]

SPECS:
- Business: [status]
- Technical: [status]

PRÉ-REQUISITOS:
- [ ] Spec X aprovada
- [ ] open_questions: []
- [ ] Decisões: [ref]

TAREFA:
[O que precisa fazer]

ESPERADO:
[Output esperado]
```

---

## 📚 Mais Exemplos

Para exemplos **completos e detalhados** (30+), veja:
→ **[PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md)**

Lá tem:
- Exemplos reais por fase
- Bom vs Ruim (anti-patterns)
- Ciclo completo de projeto
- Checklist de prompts bons

---

## 🚫 Guard Rails em Ação

### Situação 1: Code sem Spec

```
Dev: "Vou começar a codificar"
Sistema: ❌ BLOQUEADO

Motivo: SEM BUSINESS SPEC APROVADA
Solução: Voltar para discovery-agent
```

### Situação 2: Perguntas Abertas

```
Dev: "Vou implementar apesar das dúvidas"
Sistema: ❌ BLOQUEADO

Motivo: open_questions > 0
Solução: Responder perguntas em discovery
```

### Situação 3: Rediscutir Decisão

```
Dev: "Vamos trocar RabbitMQ por Kafka?"
Sistema: ❌ EXIJA ADR

Motivo: DECISÃO ARQUITETURAL = ADR OBRIGATÓRIA
Solução: architect-agent cria ADR-X, aprova, muda decisions.json
```

---

## 📚 Documentação Completa

| Quando Precisar | Leia |
|---|---|
| Exemplos para copiar | [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md) **← COMECE AQUI!** |
| Exemplos completos (30+) | [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) |
| Entender fluxo completo | [WORKFLOW-SDD.md](WORKFLOW-SDD.md) |
| Quick start | [README-SDD.md](README-SDD.md) |
| Agentes disponíveis | [AGENTS.md](AGENTS.md) |
| Templates prontos | `/templates/` |
| Estado atual | `state/progress.json` |
| Decisões tomadas | `state/decisions.json` |
| Perguntas abertas | `state/open_questions.json` |

---

## ⚡ TL;DR

```
1. State SEMPRE (progress.json)
2. Respeite guard rails
3. Confiança ≥ 80% = libera
4. Specs governam (não opinião)
5. Decisões em ADRs (sem rediscussão)
6. Testes 80%+ (obrigatório)
7. Tokens economizados (L0→L1→L2→L3)
```

---

## 🚀 Começar Agora

1. Leia [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) para ver exemplos
2. Comece com `@discovery-agent` para novo projeto
3. Siga o workflow: Discovery → Spec → Implementation → QA → Release
4. Consulte `state/progress.json` sempre que começar

---

**Versão**: 2.0  
**Importante**: Este é o workflow. Respeite as fases e guard rails.
