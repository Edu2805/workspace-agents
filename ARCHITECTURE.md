# 🏗️ ARCHITECTURE - Specification-Driven Development (SDD)

**Versão**: 2.0  
**Data**: 31 de maio de 2026  
**Propósito**: Explicar arquitetura e filosofia do workspace SDD

---

## 🎯 O Que é SDD?

**Specification-Driven Development** é uma metodologia onde:

1. **Especificações governam tudo** - Não é opinião, é documento
2. **Decisões são documentadas** - ADRs (Architecture Decision Records)
3. **Estado é centralizado** - JSON files sincronizam conhecimento
4. **Contexto é economizado** - Layering L0→L3 reduz tokens
5. **Confiança é métrica** - < 80% = volte para discovery

---

## 🔄 Workflow SDD (8 Passos)

```
┌────────────────────────────────────────────────────────┐
│ 1. REQUISITO                                           │
│    ↓ Entrada do projeto                               │
├────────────────────────────────────────────────────────┤
│ 2. DISCOVERY (discovery-agent)                        │
│    ↓ Elicita requisitos, faz perguntas                │
│    ↓ Calcula confiança (< 80% = volta)                │
├────────────────────────────────────────────────────────┤
│ 3. BUSINESS SPEC                                       │
│    ↓ PO + Tech Lead aprovam                           │
│    ↓ Regras, casos de uso, critérios de aceite        │
├────────────────────────────────────────────────────────┤
│ 4. TECHNICAL SPEC + ADRs (architect-agent)           │
│    ↓ Arquiteto cria ADRs para decisões                │
│    ↓ Design review aprova                             │
├────────────────────────────────────────────────────────┤
│ 5. IMPLEMENTATION                                      │
│    ↓ backend-agent (API Spring Boot)                  │
│    ↓ frontend-agent (UI Angular)                      │
│    ↓ 80%+ tests obrigatório                           │
├────────────────────────────────────────────────────────┤
│ 6. CODE REVIEW                                         │
│    ↓ Peers revisam código                             │
│    ↓ Testes + cobertura OK?                           │
├────────────────────────────────────────────────────────┤
│ 7. QA (qa-agent)                                      │
│    ↓ Valida: funcionalidade, performance, security    │
│    ↓ Bugs críticos = bloqueia release                 │
├────────────────────────────────────────────────────────┤
│ 8. RELEASE                                             │
│    ↓ Deploy em produção                               │
│    ↓ Monitoramento + runbook                          │
└────────────────────────────────────────────────────────┘
```

---

## 🛡️ Guard Rails (Invioláveis)

### Guard Rail 1: SEM BUSINESS SPEC APROVADA = SEM CÓDIGO

```
Se alguém tenta:
  Dev: "Vou começar a codificar"

Sistema: ❌ BLOQUEADO
Motivo: Falta business spec aprovada
Solução: Voltar para discovery-agent
```

**Por quê?** Evita código sem direção, refatorações desnecessárias, desperdício de tempo.

---

### Guard Rail 2: open_questions > 0 = BLOQUEIO DE IMPLEMENTAÇÃO

```
Estado: {
  "open_questions": [
    "Como persistir dados?",
    "Qual é SLA de performance?"
  ],
  "count": 2
}

Se count > 0:
  Sistema: ❌ BLOQUEADO
  Motivo: open_questions não respondidas
  Solução: Responder perguntas em discovery
```

**Por quê?** Implementar com ambiguidade = refactoring futuro.

---

### Guard Rail 3: DECISÃO ARQUITETURAL = ADR OBRIGATÓRIA

```
Se alguém tenta:
  Dev: "Vamos trocar RabbitMQ por Kafka"

Sistema: ❌ EXIJA ADR
Motivo: Decisão arquitetural = ADR obrigatória
Processo:
  1. @architect-agent cria ADR
  2. Tech Lead + Arquiteto aprovam
  3. decisions.json atualizado
  4. Implementação pode prosseguir
```

**Por quê?** Evita rediscussão, documentação, rastreabilidade.

---

## 💾 State Management (L0→L3)

### O Problema Clássico

```
Tradicional:
  - Agente 1 carrega contexto completo (5KB)
  - Agente 2 carrega contexto completo (5KB)
  - Agente 3 carrega contexto completo (5KB)
  - Total: 15KB por solicitação
  - Com 50 agentes = 250KB! 😱

SDD com Layering:
  - Sempre carrega: progress.json (90 bytes) ✅
  - Se precisar: context_summary.md (500 bytes)
  - Atual: Spec sendo usado (1KB)
  - Demanda: Docs relacionados
  - Total: ~600 bytes
```

### 4 Camadas de Contexto

#### L0: Sempre Carregar (Crítico)
```json
{
  "progress.json": {
    "phase": "implementation",
    "blockers": ["open_questions: 2"],
    "completeness": "75%"
  }
}
```

**Usa**: 90 bytes  
**Quando**: SEMPRE, em toda solicitação  
**Por quê**: Responde "em qual fase estamos?"

---

#### L1: Se L0 Não Esclarecer
```markdown
# Context Summary (Mini Resumo)

## Projeto: Automação de Folha
- Fase: Technical Spec
- Status: ADRs criados
- Stack: Spring Boot 3.x + Angular 17+
- Decisions: 3 (auth, messaging, cache)
```

**Usa**: ~500 bytes  
**Quando**: Se progress.json não esclarecer a situação  
**Por quê**: Resumo rápido para ambiguidade

---

#### L2: Spec Atual (Detalhe Necessário)
```markdown
# Business Spec: Automação de Folha

## Objetivo
Automatizar folha de pagamento para 500 funcionários

## Regras
- Cálculo de impostos conforme Resoluções do Banco Central
- TED bancária automática
- Notificação por email

## Critérios de Aceite
- [ ] Folha gerada em < 30 segundos
- [ ] 0 erros de cálculo (validação 100%)
- [ ] Compatível com 10 bancos diferentes
```

**Usa**: 2-5KB  
**Quando**: Precisa implementar algo  
**Por quê**: Detalhe específico para a tarefa

---

#### L3: Docs Relacionados (Por Demanda)
```
Exemplo:
  Agente procura: "Qual foi a decisão sobre autenticação?"
  Consulta: decisions.json → encontra ADR-3
  Carrega: architecture/adrs/ADR-3.md
  Resultado: Contexto completo sem carregar tudo antes
```

**Usa**: Sob demanda  
**Quando**: Precisa de conhecimento específico  
**Por quê**: Evita carregar docs irrelevantes

---

## 🎯 Confiança como Métrica

```
Confiança = Quão bem entendemos o projeto?

Menos de 80%:
  ❌ NÃO implemente
  ✅ Volte para discovery-agent
  └─ Faça mais perguntas

80% a 90%:
  ⚠️ Pode criar spec
  ✅ Business spec pronta
  └─ Aguarde aprovação

Acima de 90%:
  ✅ LIBERE para implementação
  └─ Especificação é clara e completa
```

**Calculada Por**:
- Clareza das regras (25 pontos)
- Respostas às perguntas (25 pontos)
- Validação técnica (25 pontos)
- Alinhamento de stakeholders (25 pontos)

---

## 🤖 5 Agentes Especializados

### discovery-agent
**Responsabilidade**: NUNCA gera código

```
Quando usar:
  - Novo projeto / feature
  - Requisitos vagos
  - Precisa clarificar escopo

Fluxo:
  1. Recebe: Descrição vaga
  2. Faz: Perguntas estruturadas
  3. Calcula: Confiança (%)
  4. Gera: Business spec se ≥ 80%
  5. Aguarda: Aprovação PO
```

**Exemplo**:
```
@discovery-agent
Feature: Sistema de Agendamentos
Context: Clínica com 10 médicos, 50 pacientes/dia
Pode elicitar?
```

---

### backend-agent
**Responsabilidade**: Implementa conforme spec

```
Pré-requisitos:
  ✓ Business spec aprovada
  ✓ Technical spec aprovada
  ✓ open_questions = []

Stack: Spring Boot 3.x, Java 21, PostgreSQL
Testes: JUnit5 + Testcontainers (80%+)
```

**Exemplo**:
```
@backend-agent
Specs ✅
Implementar:
  1. Entity Schedule + Appointment
  2. Service AppointmentService
  3. API POST /schedules (criar)
  4. Testes (80%+)
Pode começar?
```

---

### frontend-agent
**Responsabilidade**: Implementa conforme spec

```
Pré-requisitos:
  ✓ Backend pronto
  ✓ Contract validado
  ✓ open_questions = []

Stack: Angular 17+, TypeScript, RxJS
Testes: Jasmine + Karma (80%+)
```

---

### qa-agent
**Responsabilidade**: Valida tudo

```
Testes obrigatórios:
  ✓ Funcionalidade (BDD)
  ✓ Performance (SLOs)
  ✓ Security (OWASP Top 10)
  ✓ Regressão
  ✓ Acessibilidade

Bloqueia se:
  - Coverage < 80%
  - Bugs críticos encontrados
  - SLOs violados
```

---

### architect-agent
**Responsabilidade**: Documenta decisões (ADRs)

```
Quando usar:
  - Escolher DB (PostgreSQL vs MongoDB?)
  - Escolher padrão de auth (JWT vs OAuth?)
  - Escolher cache (Redis vs Memcached?)
  - Escolher messaging (RabbitMQ vs Kafka?)

Resultado: ADR documentado em decisions.json
Regra: Não rediscuta decisões já em decisions.json
```

---

## 📐 Templates

### Business Spec Template
```markdown
# Business Spec: [Nome da Feature]

## Objetivo
[Por que precisamos disso?]

## Regras de Negócio
- [Regra 1]
- [Regra 2]

## Casos de Uso
- UC1: [Descrição]
- UC2: [Descrição]

## Critérios de Aceite
- [ ] Critério 1
- [ ] Critério 2

## Perguntas Respondidas
- P1: [Resposta]
- P2: [Resposta]

## Decisões
- [Decisão 1]
- [Decisão 2]
```

---

### Technical Spec Template
```markdown
# Technical Spec: [Nome da Feature]

## Arquitetura
[Diagrama / descrição]

## APIs
- POST /resource (criar)
- GET /resource (listar)

## Database Schema
[Descrição / ERD]

## Security
[Autenticação, autorização]

## Performance SLOs
- Latência: < 500ms
- Throughput: 1000 req/s
```

---

### ADR Template
```markdown
# ADR-XXX: [Título da Decisão]

## Context
[Situação atual e por que decidir?]

## Decision
[Qual é a escolha?]

## Rationale
Vantagens:
- [+1]
- [+2]

Desvantagens:
- [-1]
- [-2]

Alternativas:
- A) [Rejeitada por: ...]
- B) [Rejeitada por: ...]

## Consequences
[O que muda com essa decisão?]
```

---

## 💬 Prompts Esperados por Fase

### Phase 1: Discovery
```
@discovery-agent
Feature: [Nome]
Context: [Contexto]
Pode elicitar?
```

### Phase 2: Business Spec
```
@po
Business Spec pronta.
Aprova?
```

### Phase 3: Technical Spec + ADR
```
@architect-agent
ADRs necessários: [...]
Pode criar?
```

### Phase 4: Implementation
```
@backend-agent ou @frontend-agent
Specs ✅
Implementar: [...]
Pode começar?
```

### Phase 5: QA
```
@qa-agent
Code ✅
Validar: [...]
Relatório?
```

---

## 📊 Comparação: Antes vs Depois (SDD)

| Aspecto | Antes | Com SDD |
|---------|-------|---------|
| **Clareza** | Vaga | Documentada |
| **Rediscussão** | Frequente | Nunca (ADRs) |
| **Contexto** | 250KB por agente | 600 bytes (L0→L3) |
| **Confiança** | Desconhecida | Métrica (< 80%, 80-90%, > 90%) |
| **Código sem spec** | Frequente ❌ | Bloqueado ✅ |
| **Implementação com dúvidas** | Frequente ❌ | Bloqueado ✅ |
| **Decisão sem doc** | Frequente ❌ | ADR obrigatória ✅ |
| **Testes < 80%** | Comum ❌ | Rejeitado ✅ |

---

## 🚀 Por Que SDD Funciona

1. **Especificações governam** - Sem ambiguidade
2. **Contexto economizado** - Menos tokens, mais clareza
3. **Decisões documentadas** - Sem rediscussão
4. **Estado sincronizado** - Múltiplos agentes falam a mesma linguagem
5. **Confiança clara** - Sabe quando está pronto
6. **Guard Rails** - Previne erros comuns
7. **Testes obrigatórios** - Qualidade garantida

---

## 📚 Leitura Recomendada

- [README.md](README.md) - Visão geral
- [WORKFLOW-SDD.md](WORKFLOW-SDD.md) - Fluxo detalhado
- [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md) - Exemplos práticos
- [copilot-instructions.md](copilot-instructions.md) - Guard Rails em ação

---

**Versão**: 2.0  
**Atualizado**: 31 de maio de 2026  
**Mantido por**: GitHub Copilot
