# 🚀 SDD Workspace - Quick Start

**Versão**: 2.0  
**Stack**: Java 17+, Angular 17+, PostgreSQL, RabbitMQ

---

## O Que é Isso?

Este é um **workspace SDD (Specification Driven Development)** onde:

✅ **Requisitos claros** vêm antes do código  
✅ **Decisões arquiteturais** são documentadas em ADRs  
✅ **Especificações** guiam a implementação  
✅ **Economia de tokens** via state management inteligente  

---

## 🎯 Começar Rápido

### 1. Novo Projeto?

```bash
# Criar novo projeto
mkdir projects/my-feature
cd projects/my-feature

# Iniciar discovery
# → Chamar @discovery-agent
# → Responder perguntas
# → Obter business spec aprovada
```

### 2. Estrutura Básica

```
workspace-agents/
├── state/                          # Estado do workspace
│   ├── progress.json              # Fase atual
│   ├── open_questions.json        # Bloqueadores
│   ├── decisions.json             # Decisões tomadas
│   ├── assumptions.json           # Suposições
│   └── context_summary.md         # Resumo L1
│
├── specs/                          # Especificações
│   ├── business/                  # Specs de negócio
│   ├── technical/                 # Specs técnicas
│   ├── qa/                        # Planos de teste
│   └── release/                   # Planos de release
│
├── templates/                      # Templates prontos
│   ├── business-spec-template.md
│   ├── technical-spec-template.md
│   ├── qa-spec-template.md
│   ├── release-spec-template.md
│   └── adr-template.md
│
├── architecture/                   # Arquitetura
│   └── adrs/                      # Decisões documentadas
│
├── agents/                         # Agentes SDD
│   ├── discovery-agent/           # Elicita requisitos
│   ├── backend-agent/             # Implementa backend
│   ├── frontend-agent/            # Implementa frontend
│   ├── qa-agent/                  # Testa & valida
│   └── architect-agent/           # Gerencia decisões
│
└── projects/                       # Seus projetos
    └── my-feature/                # Um projeto
```

---

## 🔄 Workflow em 5 Fases

### Fase 1️⃣: Discovery (discovery-agent)
```
Requisito → Perguntas → Refinamento → Confiança ≥ 80% → Business Spec
```
**Saída**: `specs/business/[feature].md`

### Fase 2️⃣: Technical Spec (architect-agent)
```
Business Spec → Decisões (ADRs) → Technical Spec → Design Review
```
**Saída**: `specs/technical/[feature].md` + `architecture/adrs/ADR-*.md`

### Fase 3️⃣: Implementation (backend/frontend agents)
```
Technical Spec → Código → Testes (80%+) → Code Review
```
**Saída**: Código + Testes

### Fase 4️⃣: QA (qa-agent)
```
Código → Testes Completos → Validação → Relatório QA
```
**Saída**: `specs/qa/[feature].md`

### Fase 5️⃣: Release
```
Aprovação → Deploy Staging → Deploy Produção → Monitoramento
```
**Saída**: Feature em produção + Retrospectiva

---

## 📊 State Management - O Coração

### Sempre Carregue Antes de Agir

```python
# Pseudo-código
state = {
  "progress": load("state/progress.json"),        # L0: Fase atual
  "open_questions": load("state/open_questions.json"),  # L0: Bloqueadores
  "decisions": load("state/decisions.json"),      # L0: Decisões
  "context": load("state/context_summary.md"),    # L1: Resumo
  "spec": load(current_spec_phase)                # L2: Spec atual
}

# Verificações críticas
if progress["phase"] != "implementation":
  return "Não está em fase de implementação"

if len(open_questions) > 0:
  return "Perguntas abertas bloqueiam implementação"

if decisions["database"] == "postgresql":
  use_postgresql()  # Não rediscuta!
```

---

## 🛑 Guard Rails (Invioláveis!)

### Guard Rail 1: Sem Spec = Sem Código
```
if business_spec.status != "approved":
  → PARAR implementação
```

### Guard Rail 2: Perguntas Abertas = Bloqueio
```
if open_questions.length > 0 and phase < technical_spec:
  → PARAR implementação
```

### Guard Rail 3: Decisão = ADR Obrigatória
```
Se quiser mudar banco de dados:
  → Criar ADR ANTES
  → Não é negociável
```

---

## 💡 Confiança

```
< 80%  → CONTINUE com discovery
80-90% → CRIE spec (espere design review)
> 90%  → LIBERE para implementação
```

---

## 📝 Quando Chamar Cada Agente

### @discovery-agent
```
"Preciso esclarecer o requisito X"
"Quais são as perguntas críticas?"
"Posso ter 85% de confiança?"
```

### @backend-agent
```
Pré-requisitos:
✅ Business spec aprovada
✅ Technical spec aprovada
✅ open_questions = []

"Implementar Feature X"
```

### @frontend-agent
```
(Mesmo pré-requisitos que backend)

"Implementar componente Y"
```

### @qa-agent
```
Pré-requisitos:
✅ Backend + Frontend código completo
✅ Todos os testes passando

"Validar Feature X conforme QA spec"
```

### @architect-agent
```
"Qual é a melhor forma de fazer cache?"
"Trocar PostgreSQL por MongoDB?"

→ Cria ADR
→ Atualiza decisions.json
```

---

## � Exemplos de Prompts Reais

### Discovery - Início

```markdown
@discovery-agent

Precisamos de um sistema de dismissão de funcionário.
A empresa quer desligar pessoas de forma mais estruturada.
Atualmente é tudo manual em planilha.

Context:
- 500 funcionários
- Múltiplas filiais
- RH centralizado

Pode ajudar a elicitar os requisitos?
```

**Resposta esperada**: discovery-agent faz 5-8 perguntas críticas (negócio, técnico, impacto)

---

### Business Spec - Feedback

```markdown
@discovery-agent

Revi suas perguntas sobre dismissão.

Respostas do PO:
- Pode recontratar: Sim, após 6 meses
- Integra payroll: Sim, bloqueia salário futuro
- Soft delete: Sim, precisa auditoria
- Notificações: Email + evento RabbitMQ (assíncrono)

Com essas respostas, qual é a confiança agora?
Pode gerar business spec draft para revisar?
```

**Resposta esperada**: spec draft em `specs/business/dismissal-workflow.md` com confiança ≥ 80%

---

### Technical Spec - Iniciar

```markdown
@architect-agent

Business spec aprovada: specs/business/dismissal-workflow.md ✅

Preciso de:
1. Decisões arquiteturais (crie ADRs)
2. Technical spec com APIs, DB schema, eventos, security

Main decisions to document:
- Soft delete vs hard delete (auditoria)
- Sync vs async notifications
- Auth mechanism (JWT reuse)

Pode começar?
```

**Resposta esperada**: ADRs + technical spec em `specs/technical/` + `architecture/adrs/`

---

### Implementation - Backend

```markdown
@backend-agent

Specs aprovados:
- Business spec: ✅
- Technical spec: ✅
- Design review: ✅ Passou
- open_questions: [] ✅

Implementar:
1. Entity Employee (soft delete)
2. Service EmployeeDismissalService
3. API POST /api/v1/employees/{id}/dismiss
4. Migrations
5. RabbitMQ eventos
6. Testes JUnit5

Conforme specs. Pode começar?
```

**Resposta esperada**: Code + testes 80%+ + code review

---

### Implementation - Frontend

```markdown
@frontend-agent

Backend API completo: POST /api/v1/employees/{id}/dismiss ✅

Implementar:
1. Service EmployeeDismissalService (chama API)
2. Component ConfirmDismissalDialog
3. Integrar com EmployeeListComponent
4. Testes

Conforme technical spec.
Pode começar?
```

**Resposta esperada**: Components + services + testes 80%+

---

### QA - Validar

```markdown
@qa-agent

Implementação pronta para QA:

Backend: ✅ 92% coverage, code review OK
Frontend: ✅ 88% coverage, code review OK

Validar:
1. Critérios de aceite (BDD)
2. Performance OK?
3. Security OK?
4. Sem bugs críticos?

Relatório QA?
```

**Resposta esperada**: specs/qa/dismissal-workflow.md com checklist completo

---

### Arquitetura - Decisão

```markdown
@architect-agent

Para dismissão, preciso decidir:

QUESTÃO: Soft Delete vs Hard Delete?

Context:
- Auditoria precisa dados (7 anos)
- Pode recontratar
- LGPD permite retenção

Alternativas:
A) Hard delete (simples, sem dados)
B) Soft delete (complexo, conserva dados)
C) Arquivamento em outro DB

Pode criar ADR?
```

**Resposta esperada**: ADR-XXX-soft-delete.md com alternativas + rationale

---

## 📖 Mais Exemplos

Para exemplos **completos e detalhados** de prompts, veja:
→ **[PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md)**

Lá tem:
- 30+ exemplos reais
- Bom vs Ruim (anti-patterns)
- Ciclo completo de um projeto
- Template universal de prompt

---

## �🚀 Exemplo: Feature "Dismissão de Funcionário"

### Dia 1: Discovery
```
PO: "Preciso de dismissão de funcionário"

discovery-agent:
  ✅ Perguntas: "Pode recontratar? Integra payroll? Soft delete?"
  ✅ Confiança: 88%
  ✅ Business spec criada
  
Status: Pronta para tech spec
```

### Dia 2: Technical Spec
```
architect-agent:
  ✅ ADR-1: Soft delete vs hard delete
  ✅ ADR-2: Eventos síncronos vs async
  ✅ Technical spec criada
  ✅ Design review: Aprovado
  
Status: Pronta para implementação
```

### Dia 3-4: Implementation
```
backend-agent:
  ✅ Entidade Employee (soft delete)
  ✅ Service + API
  ✅ Migrations
  ✅ Testes (92% cobertura)

frontend-agent:
  ✅ Componente confirmação
  ✅ Serviço
  ✅ Testes (88% cobertura)
  
Status: Pronta para QA
```

### Dia 5: QA
```
qa-agent:
  ✅ Testes: 100% passando
  ✅ Performance: OK
  ✅ Security: OK
  
Status: Pronta para release
```

### Dia 6: Release
```
Release manager:
  ✅ Deploy staging: 24h OK
  ✅ Deploy produção: OK
  ✅ Monitoramento 24h: OK
  
Status: EM PRODUÇÃO 🎉
```

---

## 📚 Documentação Completa

| Documento | Para Quem | Leia Quando |
|-----------|-----------|------------|
| `copilot-instructions.md` | Você (agora!) | Sempre |
| `WORKFLOW-SDD.md` | Todos | Começar novo projeto |
| `AGENTS.md` | Devs | Chamar um agente |
| `templates/*` | Devs | Criar nova spec |
| `architecture/adrs/` | Todos | Decisão arquitetural |
| `state/context_summary.md` | Todos | Entender contexto |

---

## 🎓 Dicas de Ouro

### 1. Confiança Primeiro
Não pule discovery. Investir 2h em discovery economiza 8h depois em re-trabalho.

### 2. Economize Tokens
```
L0 → L1 → L2 → L3 (só carregue o necessário)
```

### 3. ADRs são Seus Amigos
```
Não vai haver rediscussão de banco de dados em 2 semanas.
Por quê? Porque tem ADR documentando.
```

### 4. Testes Não São Opcionais
```
80%+ cobertura. Sem exceção.
Testes = confiança de deploy.
```

### 5. Specs Governam Tudo
```
Se está em spec, implementa.
Se não está em spec, não implementa.
Se quer adicionar, volta para discovery.
```

---

## 🆘 Troubleshooting

### "Quero fazer X mas não está em spec"
```
→ Volte para discovery-agent
→ Refine spec
→ Aumente confiança a ≥ 80%
→ Aprove spec
→ ENTÃO implementa X
```

### "Tenho 73% de confiança"
```
→ Volte para discovery-agent
→ Faça mais perguntas
→ Refine até ≥ 80%
```

### "Mas já decidi fazer Y"
```
Se Y é arquitetural e não está em decisions.json:
→ Criar ADR primeiro
→ Não negocie

Se Y é implementação:
→ Checar spec
→ Se não está, voltar para discovery
```

### "Testes falhando"
```
→ QA agent ou Dev?
→ Se QA encontrou, voltar para dev
→ Pair programming até passar
→ Sem atalhos
```

---

## 📞 Contato & Referências

**Workspace**: `/Users/eduardo/Documents/Programacao/Projetos/IA/workspace/workspace-agents`

**Arquivos Principais**:
- `copilot-instructions.md` - Instruções gerais
- `WORKFLOW-SDD.md` - Fluxo completo
- `AGENTS.md` - Descrição dos agentes
- `state/progress.json` - Estado atual
- `templates/` - Templates prontos

**Agentes**:
- `@discovery-agent` - Requisitos
- `@backend-agent` - Backend
- `@frontend-agent` - Frontend
- `@qa-agent` - Testes
- `@architect-agent` - Decisões

---

## ✨ Resumo

```
1. State primeiro (progress.json)
2. Identifique fase
3. Consulte open_questions (bloqueadores?)
4. Respeite decisions.json (sem rediscussão)
5. Carregue spec
6. Execute tarefa
7. Atualize state
8. Próximo agente
```

**Confiança ≥ 80%?**  
→ Sim = procede  
→ Não = volta discovery

---

**Bem-vindo ao SDD Workspace!**

Agora você tem clareza, especificações confiáveis e economia de tokens.

Comece com um `@discovery-agent`. Boa sorte! 🚀

---

**Versão**: 2.0  
**Última Atualização**: 2026-05-31
