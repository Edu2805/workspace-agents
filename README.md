# 🎯 Workspace SDD - Specification-Driven Development

Um workspace profissional baseado em **Specification-Driven Development (SDD)** com **5 Agentes Especializados**, **State Management** e **Guard Rails** para desenvolvimento estruturado.

> 📌 **Propósito**: Fluxo Requisito → Spec → Implementation → QA → Release, com economia de tokens (L0→L3) e especificações governando tudo.

## ✅ O Que Este Workspace Oferece

- ✅ **6 Agentes Especializados** (discovery, backend, frontend, qa, architect, devops)
- ✅ **Workflow SDD Completo** (8 passos de descoberta à entrega)
- ✅ **Router Inteligente** (Seleção automática de modelo: Sonnet para discovery/architecture, Haiku para implementação)
- ✅ **State Management** (progress, decisions, open_questions, assumptions)
- ✅ **3 Guard Rails Invioláveis** (Sem spec = sem código; perguntas abertas bloqueiam; decisões = ADR)
- ✅ **Prompt Engineering Estruturado** (CoT, ToT, SoT, Self Correction, ReAct, Plan & Execute, Reflections)
- ✅ **Cada Agent tem `.prompt.md`** (Técnicas de prompting otimizadas por fase)
- ✅ **30+ Prompts de Exemplo** (Prontos para usar em cada fase)
- ✅ **5 Templates de Specs** (Business, Technical, QA, Release, ADR)
- ✅ **Economia de Tokens** (Contexto em camadas L0→L3 + modelo routing)

## 📚 Stack Tecnológica

- **Backend**: Spring Boot 3.x | Java 21 | PostgreSQL | RabbitMQ
- **Frontend**: Angular 17+ | TypeScript | RxJS | Reactive Forms
- **DevOps**: Docker | Docker Compose | GitHub Actions
- **Testing**: JUnit5 (backend 80%+) | Jasmine (frontend 80%+)

## 📚 Comece Agora

### 🏃 Tenho 2 minutos?
→ [GETTING-STARTED.md](GETTING-STARTED.md) ou [docs/PROMPT-ENGINEERING-QUICK-REFERENCE.md](docs/PROMPT-ENGINEERING-QUICK-REFERENCE.md)

### 💬 Quero copiar um prompt?
→ **[PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md)** ⭐

### 🧠 Quero aprender Prompt Engineering?
→ [docs/PROMPT-ENGINEERING-TECHNIQUES.md](docs/PROMPT-ENGINEERING-TECHNIQUES.md) (referência técnicas)  
→ [docs/AGENT-PROMPTING-STRATEGY.md](docs/AGENT-PROMPTING-STRATEGY.md) (integração completa)  
→ [docs/META-PROMPT-NEW-AGENTS.md](docs/META-PROMPT-NEW-AGENTS.md) (criar novo agent)

### 🗺️ Quero navegar tudo?
→ [START.md](START.md) ou [INDEX-DOCS.md](INDEX-DOCS.md)

### 📖 Quero entender a arquitetura?
→ [WORKFLOW-SDD.md](WORKFLOW-SDD.md)

## 🎯 Workflow SDD (8 Passos)

```
1. REQUISITO
   ↓
2. DISCOVERY (discovery-agent elicita)
   ↓
3. BUSINESS SPEC (PO + Tech Lead aprovam)
   ↓
4. TECHNICAL SPEC (Architect cria ADRs)
   ↓
5. IMPLEMENTATION (Backend + Frontend implementam)
   ↓
6. CODE REVIEW (Testes 80%+ obrigatório)
   ↓
7. QA (QA Agent valida)
   ↓
8. RELEASE (Deploy + Monitoramento)
```

## 🤖 5 Agentes Especializados

| Agent | Propósito | Quando Usar |
|-------|-----------|------------|
| **discovery-agent** | Elicita requisitos | Novo projeto / feature |
| **backend-agent** | Implementa API (Spring Boot) | Após business spec aprovada |
| **frontend-agent** | Implementa UI (Angular) | Após business spec aprovada |
| **qa-agent** | Valida testes | Após implementação completa |
| **architect-agent** | Documenta decisões (ADR) | Decisão arquitetural |

## 🎯 Model Routing - Seleção Automática de Modelos

Cada fase usa o **modelo mais apropriado** para economizar custos e manter qualidade:

```
Discovery & Architecture     → Claude Sonnet (raciocínio profundo)
Backend, Frontend, QA, Ops   → Claude Haiku (code gen estruturado)
                               
Resultado: 67% economia + qualidade mantida ✅
```

**Detalhes**: [MODEL-ROUTING.md](MODEL-ROUTING.md) | [ROUTER-GUIDE.md](ROUTER-GUIDE.md)

---

## 🛡️ Guard Rails (Invioláveis)

```
1️⃣ SEM BUSINESS SPEC APROVADA = SEM CÓDIGO
   └─ Especificações governam tudo

2️⃣ open_questions > 0 = BLOQUEIO DE IMPLEMENTAÇÃO
   └─ Perguntas abertas precisam resposta

3️⃣ DECISÃO ARQUITETURAL = ADR OBRIGATÓRIA
   └─ Sem rediscussão: use ADR existente
```

## 🏗️ Estrutura do Projeto

```
workspace-agents/
├── 📄 START.md                    ← Comece aqui (navegação)
├── 📄 PROMPTS-QUICK-REFERENCE.md ← Prompts prontos ⭐
├── 📄 PROMPT-EXAMPLES.md          ← 30+ exemplos
│
├── 🤖 agents/
│   ├── discovery-agent/
│   ├── backend-agent/
│   ├── frontend-agent/
│   ├── qa-agent/
│   └── architect-agent/
│
├── 📋 templates/
│   ├── business-spec-template.md
│   ├── technical-spec-template.md
│   ├── qa-spec-template.md
│   ├── release-spec-template.md
│   └── adr-template.md
│
├── 💾 state/
│   ├── progress.json
│   ├── open_questions.json
│   ├── decisions.json
│   └── context_summary.md
│
└── 📚 docs/
    ├── GUIA_COMPLETO.md
    └── STACK_CONCEPTS.md
## 💡 Exemplos de Prompts por Fase

### Discovery Phase
```
@discovery-agent
Feature: Automação de Folha de Pagamento
Context: 500 funcionários, folha manual hoje, integra com banco
Pode elicitar?
```

### Backend Phase
```
@backend-agent
Specs ✅. Implementar:
1. Entity Payroll + PayrollLine
2. Service PayrollGenerationService
3. API POST /api/v1/payrolls/generate
4. Job scheduled (Quartz)
5. Integração Banco Brasil
Pode começar?
```

### QA Phase
```
@qa-agent
Implementação pronta (94% coverage, code review OK)
Validar: Funcionalidade, performance <30s, security
Relatório QA?
```

**Mais exemplos**: [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md)

## 🔄 Estado Management (L0→L3)

```
L0 (Sempre)    → state/progress.json
                  └─ Fase, blockers, completeness

L1 (Se precisa) → state/context_summary.md
                  └─ Resumo mini

L2 (Atual)     → Spec sendo usada
                  └─ Detalhe necessário

L3 (Demanda)   → Docs relacionados
                  └─ Por demanda
```

## 📚 Stack Padrão

- **Backend**: Spring Boot 3.x, Java 21, PostgreSQL, RabbitMQ, Maven, JUnit5
- **Frontend**: Angular 17+, TypeScript, RxJS, Reactive Forms, Jasmine
- **DevOps**: Docker, Docker Compose, GitHub Actions
- **Quality**: 80%+ code coverage obrigatório

## 🎓 Próximos Passos

1. **Leia**: [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md) ⭐
2. **Copie**: Um prompt de discovery/backend/frontend/QA
3. **Use**: `@agent-name [seu prompt]`
4. **Siga**: O workflow SDD até release

---

**Documentação Completa**: [INDEX-DOCS.md](INDEX-DOCS.md) | **Stack**: [docs/STACK_CONCEPTS.md](docs/STACK_CONCEPTS.md) | **Agentes**: [AGENTS.md](AGENTS.md)

**Criado**: 24/05/2026  
**Stack**: Spring Boot 3.x + Angular 17+ + Docker + Cloud  
**Objetivo**: Portfolio, Comunidade
