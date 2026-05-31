# 🔄 SDD Workflow - Fluxo Completo

**Versão**: 2.0  
**Última Atualização**: 2026-05-31

---

## 📊 Fluxo SDD Completo

```
┌─────────────────────────────────────────────────────────────┐
│                    REQUISITO RECEBIDO                        │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│         PHASE 1: DISCOVERY (discovery-agent)                 │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 1. Análise inicial do requisito                      │   │
│  │ 2. Identificar perguntas críticas                    │   │
│  │ 3. Fazer perguntas (negócio, técnico, impacto)      │   │
│  │ 4. Consolidar respostas                             │   │
│  │ 5. Calcular confiança                               │   │
│  │ 6. Draft de Business Spec                           │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Saídas:                                                     │
│  ├─ open_questions.json (atualizado)                        │
│  ├─ assumptions.json (validadas)                            │
│  ├─ specs/business/[feature].md (draft)                    │
│  └─ progress.json (phase: business_spec)                   │
│                                                              │
│  Critérios de Saída:                                        │
│  ├─ Confiança ≥ 80%                                        │
│  ├─ Perguntas críticas respondidas                          │
│  ├─ Stakeholders alinhados                                  │
│  └─ Business spec pronta para aprovação                    │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
        ┌─────────┐
        │ APROVAR?│
        └────┬────┘
           / \
          /   \
       NÃO    SIM → PHASE 2: TECHNICAL SPEC
         │
         └─→ Voltar para Discovery
             (mais perguntas)

             ▼
┌─────────────────────────────────────────────────────────────┐
│  PHASE 2: TECHNICAL SPEC (architect-agent + tech-lead)      │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 1. Identificar decisões arquiteturais               │   │
│  │ 2. Criar ADRs para cada decisão                     │   │
│  │ 3. Escrever technical spec                          │   │
│  │ 4. Design review                                    │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Saídas:                                                     │
│  ├─ architecture/adrs/ADR-XXX-*.md (decisões)              │
│  ├─ decisions.json (atualizado)                            │
│  ├─ specs/technical/[feature].md                           │
│  └─ progress.json (phase: design_review)                   │
│                                                              │
│  Critérios de Saída:                                        │
│  ├─ Todas as decisões documentadas em ADR                  │
│  ├─ Technical spec completa                                │
│  ├─ Design review aprovado                                 │
│  └─ Nenhuma ambiguidade                                    │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
        ┌─────────┐
        │ APROVAR?│
        └────┬────┘
           / \
          /   \
       NÃO    SIM → PHASE 3: IMPLEMENTATION
         │
         └─→ Voltar para Discovery
             (lacunas no spec)

             ▼
┌─────────────────────────────────────────────────────────────┐
│  PHASE 3: IMPLEMENTATION (backend/frontend agents)          │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Backend:                                            │   │
│  │ 1. Entidades JPA + Validações                      │   │
│  │ 2. Services (lógica de negócio)                    │   │
│  │ 3. Repositories (data access)                      │   │
│  │ 4. Controllers (REST API)                          │   │
│  │ 5. Migrations (database)                           │   │
│  │ 6. Testes (80%+ cobertura)                        │   │
│  │                                                     │   │
│  │ Frontend:                                           │   │
│  │ 1. Services (HTTP + RxJS)                          │   │
│  │ 2. Componentes (template + logic)                  │   │
│  │ 3. Forms (reactive forms)                          │   │
│  │ 4. Testes (80%+ cobertura)                        │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Saídas:                                                     │
│  ├─ Código backend completo                                │
│  ├─ Código frontend completo                               │
│  ├─ Testes passando                                        │
│  ├─ Migrations testadas                                    │
│  ├─ Code review aprovado                                   │
│  └─ progress.json (phase: implementation)                  │
│                                                              │
│  Critérios de Saída:                                        │
│  ├─ 80%+ test coverage                                     │
│  ├─ Todas as specs implementadas                           │
│  ├─ Code review aprovado                                   │
│  ├─ Sem erros de compilação                                │
│  └─ Sem warnings críticos                                  │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────┐
│     PHASE 4: QA (qa-agent)                                   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 1. Executar testes unitários                        │   │
│  │ 2. Executar testes integração                       │   │
│  │ 3. Executar testes aceitação (BDD)                 │   │
│  │ 4. Validar performance (SLOs)                      │   │
│  │ 5. Validar segurança                               │   │
│  │ 6. Validar acessibilidade                          │   │
│  │ 7. Testes de regressão                             │   │
│  │ 8. Gerar relatório QA                              │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Saídas:                                                     │
│  ├─ specs/qa/[feature].md (relatório)                      │
│  ├─ Testes 100% passando                                   │
│  ├─ Bugs encontrados (se houver)                           │
│  └─ progress.json (phase: qa)                              │
│                                                              │
│  Critérios de Saída:                                        │
│  ├─ Todos os testes passam                                 │
│  ├─ Cobertura ≥ 80%                                        │
│  ├─ Performance OK (SLOs atingidos)                        │
│  ├─ Sem bugs críticos                                      │
│  └─ QA Lead aprova                                         │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
        ┌─────────┐
        │ APROVAR?│
        └────┬────┘
           / \
          /   \
       NÃO    SIM → PHASE 5: RELEASE
         │
         └─→ Voltar para dev
             (bugs críticos)

             ▼
┌─────────────────────────────────────────────────────────────┐
│     PHASE 5: RELEASE                                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 1. Criar release spec                              │   │
│  │ 2. Validar rollback plan                           │   │
│  │ 3. Deploy staging (blue-green/canary)             │   │
│  │ 4. Validação 24h em staging                        │   │
│  │ 5. Deploy produção                                 │   │
│  │ 6. Monitoramento 24h pós-deploy                   │   │
│  │ 7. Retrospectiva                                   │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Saídas:                                                     │
│  ├─ specs/release/[feature].md                             │
│  ├─ Feature em produção                                    │
│  ├─ Alertas configurados                                   │
│  └─ progress.json (phase: release)                         │
│                                                              │
│  Critérios de Saída:                                        │
│  ├─ Deploy bem-sucedido                                    │
│  ├─ Métricas normais                                       │
│  ├─ Zero erros críticos (24h)                              │
│  └─ Retrospectiva realizada                                │
└────────────┬────────────────────────────────────────────────┘
             │
             ▼
      ┌─────────────┐
      │  CONCLUÍDO  │
      └─────────────┘
```

---

## 🗂️ State Management - Como Funciona

### Camadas de Contexto

```
L0: progress.json
    └─ Sempre carregue
    └─ Identifica fase

    ↓ (se necessário mais contexto)

L1: context_summary.md
    └─ Resumo da situação atual
    └─ Stack, arquitetura, status

    ↓ (se necessário detalhe)

L2: spec atual
    └─ Business spec OR Technical spec OR QA spec
    └─ Carregar apenas a relevante

    ↓ (se necessário relacionamentos)

L3: Documentos relacionados
    └─ ADRs referenciadas
    └─ Specs de outras fases
```

### Fluxo de Leitura

```
Tarefa começada:
  ↓
1. Ler progress.json
  ↓
2. Identificar phase
  ↓
3. Verificar open_questions.json
  ↓
4. Se open_questions > 0 e phase < technical_spec:
     → Continuar com discovery
  Else:
     → Carregar context_summary.md (L1)
  ↓
5. Carregar spec atual (L2)
  ↓
6. Carregar decisions.json (CRÍTICO!)
  ↓
7. Carregar assumptions.json
  ↓
8. Executar tarefa
  ↓
9. Atualizar state files
```

---

## 📋 Checklist de Fase

### Discovery Completa Quando:
- [ ] Confiança ≥ 80%
- [ ] Perguntas críticas respondidas
- [ ] Stakeholders alinhados
- [ ] Business spec rascunhada
- [ ] open_questions.json atualizado
- [ ] progress.json: phase = "business_spec"

### Business Spec Aprovada Quando:
- [ ] Regras de negócio claras
- [ ] Casos de uso documentados
- [ ] Critérios de aceite definidos
- [ ] Riscos identificados
- [ ] Decisões tomadas
- [ ] PO validou

### Technical Spec Aprovada Quando:
- [ ] Arquitetura definida
- [ ] ADRs criados (e aprovados)
- [ ] APIs definidas
- [ ] Database schema definido
- [ ] Integrações mapeadas
- [ ] Security plan definido
- [ ] Design review aprovado

### Implementation Completa Quando:
- [ ] Código escrito
- [ ] 80%+ test coverage
- [ ] Testes passando
- [ ] Migrations testadas
- [ ] Code review aprovado
- [ ] Sem bugs críticos

### QA Aprovada Quando:
- [ ] Todos os testes passam
- [ ] Performance OK (SLOs)
- [ ] Security validado
- [ ] Sem bugs críticos
- [ ] Relatório QA assinado

### Release Aprovada Quando:
- [ ] Deploy bem-sucedido
- [ ] Métricas normais (24h)
- [ ] Zero downtime
- [ ] Rollback testado
- [ ] Retrospectiva feita

---

## 🚨 Guard Rails - Situações Bloqueadas

### Situation 1: Code sem Business Spec

```
Dev: "Vou começar a codificar"
Sistema: ❌ BLOQUEADO

Guard Rail: SEM BUSINESS SPEC APROVADA = SEM CÓDIGO

Solução:
1. Volte para discovery-agent
2. Aprove business spec
3. Depois, implementação libera
```

### Situation 2: Implementation com Perguntas Abertas

```
Dev: "Vou implementar apesar das perguntas"
Sistema: ❌ BLOQUEADO

Guard Rail: open_questions > 0 = PARAR

Solução:
1. Descoberta adicional
2. Responder perguntas abertas
3. Validar com descoberta
4. Implementação libera
```

### Situation 3: Rediscutir Decisão Arquitetural

```
Dev: "Vamos trocar de PostgreSQL para MongoDB?"
Sistema: ❌ EXIJA ADR

Guard Rail: DECISÃO ARQUITETURAL = ADR OBRIGATÓRIA

Solução:
1. architect-agent cria ADR-XXX
2. Analisa alternativas
3. Documenta decision
4. Se aprovado, muda decisions.json
5. Proceed com mudança
```

### Situation 4: Implementar com Confiança Baixa

```
Dev: "Confiança é 70%"
Sistema: ❌ NÃO IMPLEMENTA

Guard Rail: < 80% = NÃO LIBERA

Solução:
1. Volte para discovery
2. Refine entendimento
3. Aumente confiança para ≥ 80%
4. Então, implementação
```

---

## 💬 Comunicação Entre Agentes

### discovery-agent → backend-agent

```
Discovery: "Requisito pronto!"
Message: "Confiança 88%, business spec approved"
Backend: Recebe spec, checa decisions.json, implementa
```

### backend-agent → qa-agent

```
Backend: "Implementação completa"
Message: "Code review passed, testes 90%, sem warnings"
QA: Testa, valida SLOs, gera relatório
```

### qa-agent → architect-agent

```
QA: "Performance não atingiu SLO"
Message: "Latência P99 500ms, spec diz 200ms"
Architect: Cria ADR, analisa, recebe decisão
Tech: Volta para backend para otimização
```

### architect-agent → backend-agent

```
Architect: "Precisamos de cache"
Message: "ADR-X aprovado, decisão: Redis"
Backend: Implementa conforme ADR
```

---

## 🎯 Exemplo Prático

### Feature: "Dismissão de Funcionário"

**DIA 1 - Discovery (2h)**
```
PO: "Preciso de um workflow de dismissão"

discovery-agent:
├─ Análise: Escopo, limites, ambiguidades
├─ Perguntas: Pode recontratar? Integra payroll? Soft delete?
├─ Refinamento: Consolida respostas
├─ Confiança: 88% ✅
└─ Output: business spec draft + open_questions = []

PO/Tech Lead: Validam
Status: Pronta para tech spec
```

**DIA 2 - Technical Spec (3h)**
```
architect-agent + tech-lead:
├─ ADR-X: Soft delete vs hard delete
├─ ADR-Y: Eventos síncronos vs assíncronos
├─ Technical spec: APIs, DB schema, integrações
├─ Design review: Aprovado ✅
└─ Output: technical spec + ADRs + decisions.json atualizado

Status: Pronto para implementação
```

**DIA 3-4 - Implementation (8h)**
```
Backend Agent:
├─ Entidade Employee (soft delete)
├─ Service com lógica
├─ API POST /dismiss
├─ Migrations
├─ Testes (92% cobertura)
└─ Code review: Aprovado ✅

Frontend Agent:
├─ Componente de confirmação
├─ Serviço chamando API
├─ Testes (88% cobertura)
└─ Code review: Aprovado ✅

Status: Pronto para QA
```

**DIA 5 - QA (2h)**
```
QA Agent:
├─ Testes: Todos passam ✅
├─ Performance: OK (SLOs atingidos) ✅
├─ Security: Validado ✅
├─ Regressão: OK ✅
└─ Relatório QA: Aprovado ✅

Status: Pronto para release
```

**DIA 6 - Release (1h)**
```
Release Manager:
├─ Deploy staging: 24h validação ✅
├─ Deploy produção: Blue-green ✅
├─ Monitoramento 24h: Sem erros ✅
├─ Retrospectiva: Realizada ✅
└─ Feature em produção ✅

Status: CONCLUÍDO 🎉
```

---

## 📚 Referências

- **Agentes**: `AGENTS.md`
- **Templates**: `/templates/`
- **State**: `/state/`
- **ADRs**: `/architecture/adrs/`
- **Specs**: `/specs/`

---

## ⚡ TL;DR

1. **Discovery** → Perguntas → Confiança ≥ 80%
2. **Technical Spec** → Decisões (ADRs) → Design review
3. **Implementation** → Código + Testes (80%+)
4. **QA** → Validação + Relatório
5. **Release** → Deploy + Monitoramento

**Estado sempre sincronizado**: `state/*.json` governa tudo.

---

**Versão**: 2.0  
**Importante**: Esse é o fluxo. Respeite as fases, respeite os guard rails.
