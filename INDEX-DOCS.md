# 📚 Índice Completo da Documentação SDD

Bem-vindo! Este é o guia de navegação de toda a documentação.

---

## 🚀 COMEÇAR AQUI

Escolha por situação:

### Se você... → Leia

| Situação | Arquivo |
|----------|---------|
| **Não sabe por onde começar** | [QUICK_START.md](QUICK_START.md) |
| **Quer exemplos de prompts prontos** | [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md) ⭐ |
| **Quer ver exemplos completos (30+)** | [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) |
| **Quer entender o workflow** | [WORKFLOW-SDD.md](WORKFLOW-SDD.md) |
| **Quer quick start técnico** | [README-SDD.md](README-SDD.md) |
| **Quer saber tudo sobre SDD** | [README.md](README.md) |
| **Está começando um projeto novo** | 1. [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md) → 2. Use `@discovery-agent` |

---

## 📖 Documentação por Tópico

### 🎯 Conceitos Fundamentais

- [WORKFLOW-SDD.md](WORKFLOW-SDD.md) - O fluxo de 8 passos (Discovery → Business Spec → Technical Spec → Implementation → QA → Release)
- [README-SDD.md](README-SDD.md) - Guia rápido dos conceitos
- [README.md](README.md) - Documentação completa

### 💬 Prompts & Exemplos

- [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md) ⭐ **← COPIAR DAQUI!**
  - Templates prontos para cada fase
  - Anti-patterns (o que NÃO fazer)
  - Atalhos por situação

- [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md)
  - 30+ exemplos reais
  - Bom vs Ruim para cada fase
  - Ciclo completo de projeto
  - Checklist de prompts bons

### 🤖 Agentes Especializados

- [AGENTS.md](AGENTS.md) - Visão geral de todos os 5 agentes
- `/agents/discovery-agent/.agent.md` - Agent de descoberta (600+ linhas)
- `/agents/backend-agent/.agent.md` - Agent backend (Spring Boot)
- `/agents/frontend-agent/.agent.md` - Agent frontend (Angular)
- `/agents/qa-agent/.agent.md` - Agent QA (testes)
- `/agents/architect-agent/.agent.md` - Agent arquiteto (ADRs)

### 📋 Instruções (Comportamento)

- `copilot-instructions.md` - Instruções gerais + Guard Rails + Exemplos
- `/agents/[agent]/.instructions.md` - Comportamento específico de cada agent

### 📐 Templates Reutilizáveis

- `/templates/business-spec-template.md` - Template para especificação de negócio
- `/templates/technical-spec-template.md` - Template para especificação técnica
- `/templates/qa-spec-template.md` - Template para plano de QA
- `/templates/release-spec-template.md` - Template para release
- `/templates/adr-template.md` - Template para decisão arquitetural

### 💾 State Management (Atualizável)

- `state/progress.json` - Fase atual, completeness, blockers
- `state/open_questions.json` - Perguntas abertas (bloqueador se count > 0)
- `state/decisions.json` - Decisões tomadas (evita rediscussão)
- `state/assumptions.json` - Assumptions validadas
- `state/context_summary.md` - L1 context layer (mini resumo)

### 🗂️ Documentação de Projeto

- [QUICK_START.md](QUICK_START.md) - Primeiros passos
- [INDEX.md](INDEX.md) - Índice de tópicos
- [MANIFEST.md](MANIFEST.md) - Manifesto SDD
- [SUMMARY.md](SUMMARY.md) - Resumo executivo
- `/docs/GUIA_COMPLETO.md` - Guia completo em português
- `/docs/STACK_CONCEPTS.md` - Conceitos da stack (Spring, Angular, etc)
- `/docs/MULTI_PROJECT.md` - Como gerenciar múltiplos projetos

---

## 🔄 Fluxo Recomendado de Leitura

### Para Novatos:
```
1. QUICK_START.md (2 min)
2. PROMPTS-QUICK-REFERENCE.md (10 min)
3. PROMPT-EXAMPLES.md (20 min)
4. Comece um projeto: @discovery-agent
```

### Para Usuários Experientes:
```
1. PROMPTS-QUICK-REFERENCE.md (copiar prompt)
2. Use @agent-name
3. Consulte state/progress.json conforme necessário
```

### Para Gerentes/POs:
```
1. README-SDD.md (entender fluxo)
2. WORKFLOW-SDD.md (ver diagrama)
3. Participar em discovery e aprovação de specs
```

### Para Arquitetos:
```
1. README.md (visão geral)
2. WORKFLOW-SDD.md (processo)
3. `/templates/adr-template.md` (como documentar)
4. Consulte com architect-agent
```

---

## ⚡ Referência Rápida por Fase

### 1️⃣ Discovery
- **Leia**: [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md#-discovery-agent) (seção Discovery)
- **Use**: `@discovery-agent`
- **Template**: Requisito + contexto
- **Output**: business-spec.md
- **Confiança**: ≥ 80%

### 2️⃣ Business Spec
- **Leia**: [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) (seção Business Spec)
- **Aprove com**: `@po` e `@tech-lead`
- **Template**: `/templates/business-spec-template.md`
- **Checklist**: Regras, casos uso, critérios aceite

### 3️⃣ Technical Spec
- **Leia**: [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md#-architect-agent)
- **Use**: `@architect-agent` (criar ADRs primeiro)
- **Template**: `/templates/technical-spec-template.md`
- **Aprove com**: `@tech-lead` + `@architect`
- **Incluir**: APIs, DB schema, security

### 4️⃣ Implementation
- **Backend**: `@backend-agent` com [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md#-backend-agent)
- **Frontend**: `@frontend-agent` com [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md#-frontend-agent)
- **Coverage**: 80%+ obrigatório
- **Code Review**: Antes de QA

### 5️⃣ QA
- **Leia**: [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md#-qa-agent)
- **Use**: `@qa-agent`
- **Template**: `/templates/qa-spec-template.md`
- **Validar**: Funcionalidade, performance, security, regressão

### 6️⃣ Release
- **Leia**: `/templates/release-spec-template.md`
- **Coordene**: Com `@release-manager`
- **Validar**: Staging 24h, rollback plan

---

## 🛠️ Úteis Durante Desenvolvimento

### Consultando Estado
```
Estado atual      → state/progress.json
Perguntas abertas → state/open_questions.json
Decisões tomadas  → state/decisions.json
Contexto resumido → state/context_summary.md
```

### Criando Novo
```
Business Spec  → /templates/business-spec-template.md
Technical Spec → /templates/technical-spec-template.md
ADR            → /templates/adr-template.md
QA Plan        → /templates/qa-spec-template.md
Release Plan   → /templates/release-spec-template.md
```

### Entendendo Conceitos
```
SDD geral      → README.md
Stack (Spring) → /docs/STACK_CONCEPTS.md
Stack (Angular)→ /docs/STACK_CONCEPTS.md
Multi-projeto  → /docs/MULTI_PROJECT.md
```

---

## 📌 Documentos Críticos (Leia Primeiro!)

1. **[PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md)** - Copie prompts daqui!
2. **[copilot-instructions.md](copilot-instructions.md)** - Regras críticas + Guard Rails
3. **[WORKFLOW-SDD.md](WORKFLOW-SDD.md)** - Entenda o fluxo
4. **[README-SDD.md](README-SDD.md)** - Quick start

---

## 🚫 Guard Rails (Sempre Respeite)

```
1. SEM BUSINESS SPEC APROVADA = SEM CÓDIGO
2. open_questions > 0 = BLOQUEIO DE IMPLEMENTAÇÃO
3. DECISÃO ARQUITETURAL = ADR OBRIGATÓRIA
```

Ver mais em: [copilot-instructions.md](copilot-instructions.md#-guard-rails-em-ação)

---

## 🎯 Anti-Patterns (NÃO FAÇA)

- ❌ Começar código sem spec
- ❌ Ignorar open_questions
- ❌ Mudar decisão sem ADR
- ❌ Implementar sem aprovação
- ❌ Tests com < 80% coverage

Ver exemplos: [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md#-anti-patterns-não-faça)

---

## 🌍 Estrutura de Pastas

```
workspace-agents/
├── 📄 PROMPTS-QUICK-REFERENCE.md  ← COMECE AQUI!
├── 📄 README-SDD.md
├── 📄 WORKFLOW-SDD.md
├── 📄 PROMPT-EXAMPLES.md
├── 📄 copilot-instructions.md
├── 📄 README.md
├── 🤖 agents/
│   ├── discovery-agent/.agent.md
│   ├── backend-agent/.agent.md
│   ├── frontend-agent/.agent.md
│   ├── qa-agent/.agent.md
│   └── architect-agent/.agent.md
├── 📋 templates/
│   ├── business-spec-template.md
│   ├── technical-spec-template.md
│   ├── qa-spec-template.md
│   └── adr-template.md
├── 💾 state/
│   ├── progress.json
│   ├── open_questions.json
│   ├── decisions.json
│   └── context_summary.md
├── 📚 docs/
│   ├── GUIA_COMPLETO.md
│   ├── STACK_CONCEPTS.md
│   └── MULTI_PROJECT.md
└── 📁 projects/
    └── [seus projetos aqui]
```

---

## 🎓 Exemplos Completos

Para ver um projeto inteiro do início ao fim:
→ [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) - seção "Ciclo Completo: Automação de Folha de Pagamento"

---

## 💬 Precisa de Ajuda?

| Dúvida | Resposta |
|--------|----------|
| Como fazer um prompt bom? | [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md#-padrão-de-prompt-perfeito) |
| Qual é o workflow? | [WORKFLOW-SDD.md](WORKFLOW-SDD.md) |
| Que exemplos existem? | [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) |
| Como funciona o state? | [WORKFLOW-SDD.md](WORKFLOW-SDD.md#-state-management--layering) |
| Quais são os agentes? | [AGENTS.md](AGENTS.md) |
| Qual é o tech stack? | [/docs/STACK_CONCEPTS.md](/docs/STACK_CONCEPTS.md) |

---

**Versão**: 1.0  
**Última Atualização**: 2026-05-31  
**Status**: ✅ Documentação Completa
