# 🎬 SYSTEM-VISUALIZATION - Model Router em Ação

**Versão**: 2.0  
**Data**: 2 de junho de 2026

---

## 🎯 Sistema Completo de Roteamento

```
┌─────────────────────────────────────────────────────────────────┐
│                    🚀 TASK / REQUISIÇÃO                         │
│                                                                 │
│  @router-agent [phase]                                          │
│  Feature: ...                                                   │
│  Context: ...                                                   │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ↓ ROUTER INTELIGENTE
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ↓                    ↓                    ↓
    DISCOVERY         ARCHITECTURE          IMPLEMENTATION
  (discovery-agent)   (architect-agent)  (backend/frontend/qa)
        │                    │                    │
        ├─ Preferido:        ├─ Preferido:        ├─ Preferido:
        │  Claude Sonnet     │  Claude Sonnet     │  Claude Haiku
        │                    │                    │
        ├─ Fallback:         ├─ Fallback:         ├─ Fallback:
        │  Claude Haiku      │  Claude Haiku      │  Claude Haiku
        │                    │                    │
        └─ model.json        └─ model.json        └─ model.json
           carregado            carregado            carregado
           ✅                    ✅                   ✅
        
        Executa com:        Executa com:       Executa com:
        ✅ Guardrails       ✅ Guardrails      ✅ Guardrails
        ✅ State files      ✅ State files     ✅ State files
        ✅ Temperatura      ✅ Temperatura     ✅ Temperatura
           específica          específica         específica
```

---

## 📊 Fluxo Completo: Feature de Pedidos (7 dias)

### DIA 1: Discovery

```
ENTRADA:
┌──────────────────────────────────────────────────────────┐
│ @router-agent discovery                                  │
│                                                          │
│ Feature: Sistema de Pedidos Online                      │
│ Context: E-commerce, 100 pedidos/dia, integra pagamento│
│                                                          │
│ Pode elicitar?                                          │
└────────────┬─────────────────────────────────────────────┘
             │
             ↓ Router detecta phase=discovery
             │
             ├─ 📋 Load: model-router.json
             │  ├─ Agente: discovery-agent
             │  ├─ Modelo preferido: claude-sonnet
             │  └─ Fallback: claude-haiku
             │
             ├─ 📄 Load: agents/discovery-agent/model.json
             │  ├─ capabilities: elicitation, confidence calc
             │  ├─ guardrails: NO CODE GENERATION
             │  └─ state_files: progress, open_questions
             │
             ├─ ✅ Check: claude-sonnet available?
             │  └─ SIM → Use Sonnet
             │
             ├─ 🔄 Executa Discovery
             │  ├─ Faz 15 perguntas estruturadas
             │  ├─ Calcula confiança: 87%
             │  └─ ✅ Confidence >= 80%
             │
             └─ 📤 OUTPUT
                ├─ 📄 business-spec-template.md (preenchida)
                ├─ 📊 state/progress.json (updated)
                ├─ 📝 state/open_questions.json (zeros)
                └─ 📊 state/context_summary.md (mini-resume)
```

---

### DIA 2: Architecture

```
ENTRADA:
┌──────────────────────────────────────────────────────────┐
│ @router-agent architecture                               │
│                                                          │
│ Business Spec: ✅ Aprovada                              │
│ ADRs needed:                                             │
│ - Persistência (PostgreSQL vs MongoDB?)                 │
│ - Autenticação (JWT vs OAuth?)                          │
│ - Cache (Redis vs Memcached?)                           │
│                                                          │
│ Pode criar?                                             │
└────────────┬─────────────────────────────────────────────┘
             │
             ↓ Router detecta phase=architecture
             │
             ├─ 📋 Load: model-router.json
             │  ├─ Agente: architect-agent
             │  ├─ Modelo preferido: claude-sonnet ✅
             │  └─ Fallback: claude-haiku
             │
             ├─ 📄 Load: agents/architect-agent/model.json
             │  ├─ capabilities: ADR creation, trade-off analysis
             │  ├─ guardrails: EVERY decision needs ADR
             │  └─ state_files: decisions, assumptions
             │
             ├─ 🔄 Executa Architecture
             │  ├─ ADR-1: PostgreSQL
             │  │  ├─ Context: ACID transactions needed
             │  │  ├─ Decision: PostgreSQL
             │  │  └─ Rationale: Reliability > flexibility
             │  │
             │  ├─ ADR-2: JWT
             │  │  ├─ Context: Stateless API preferred
             │  │  ├─ Decision: JWT
             │  │  └─ Rationale: Scalability
             │  │
             │  └─ ADR-3: Redis
             │     ├─ Context: Need TTL + data structures
             │     ├─ Decision: Redis
             │     └─ Rationale: Rich ops + TTL
             │
             └─ 📤 OUTPUT
                ├─ 📄 technical-spec-template.md (preenchida)
                ├─ 📋 adr-template.md × 3 (ADR-1, 2, 3)
                ├─ 📊 state/decisions.json (updated)
                └─ 🔐 Próxima tentativa rediscutir = BLOQUEADA
```

---

### DIA 3: Backend Implementation

```
ENTRADA:
┌──────────────────────────────────────────────────────────┐
│ @router-agent backend                                    │
│                                                          │
│ Specs: ✅ aprovadas                                      │
│ ADRs: ✅ criadas                                         │
│ open_questions: 0                                        │
│                                                          │
│ Implementar:                                             │
│ 1. JPA Entities (Order, Item, Payment)                  │
│ 2. Services (OrderService)                              │
│ 3. APIs REST                                            │
│ 4. Testes (80%+)                                        │
│                                                          │
│ Pode começar?                                           │
└────────────┬─────────────────────────────────────────────┘
             │
             ↓ Router detecta phase=backend-implementation
             │
             ├─ 📋 Load: model-router.json
             │  ├─ Agente: backend-agent
             │  ├─ Modelo preferido: claude-haiku ✅ (cheapest)
             │  └─ Fallback: claude-haiku
             │
             ├─ 📄 Load: agents/backend-agent/model.json
             │  ├─ stack: Spring Boot 3.x, Java 21, PostgreSQL
             │  ├─ guardrails: Coverage >= 80%, No code without spec
             │  └─ state_files: progress, decisions, open_questions
             │
             ├─ ✅ Check: claude-haiku available?
             │  └─ SIM → Use Haiku (90% mais barato)
             │
             ├─ ✅ Valida pré-requisitos:
             │  ├─ Business spec? SIM ✅
             │  ├─ Technical spec? SIM ✅
             │  ├─ ADRs? SIM (3) ✅
             │  ├─ open_questions? 0 ✅
             │  └─ Pode implementar? SIM ✅
             │
             ├─ 🔄 Executa Implementação
             │  ├─ Entity Order.java (JPA)
             │  ├─ Entity Item.java (JPA)
             │  ├─ Entity Payment.java (JPA)
             │  ├─ Service OrderService.java
             │  ├─ Controller OrderController.java
             │  │  ├─ POST /api/v1/orders
             │  │  ├─ GET /api/v1/orders
             │  │  ├─ GET /api/v1/orders/{id}
             │  │  └─ PATCH /api/v1/orders/{id}/payment
             │  │
             │  └─ Tests (JUnit5 + Testcontainers)
             │     ├─ OrderServiceTest (12 cenários)
             │     ├─ OrderControllerTest (8 cenários)
             │     └─ Coverage: 84% ✅
             │
             └─ 📤 OUTPUT
                ├─ 💻 Code pronto
                ├─ ✅ Tests passing (84% coverage)
                ├─ 📊 state/progress.json (updated)
                └─ 👀 Ready for code review
```

---

### DIA 4: Frontend Implementation

```
ENTRADA:
┌──────────────────────────────────────────────────────────┐
│ @router-agent frontend                                   │
│                                                          │
│ Backend: ✅ Code reviewed                               │
│ APIs: ✅ Validadas                                      │
│                                                          │
│ Implementar:                                             │
│ 1. Service OrderService (HTTP)                          │
│ 2. Component ListaOrders                                │
│ 3. Component CriarOrder                                 │
│ 4. Testes (80%+)                                        │
│                                                          │
│ Pode começar?                                           │
└────────────┬─────────────────────────────────────────────┘
             │
             ↓ Router detecta phase=frontend-implementation
             │
             ├─ 📋 Load: model-router.json
             │  ├─ Agente: frontend-agent
             │  ├─ Modelo preferido: claude-haiku ✅
             │  └─ Fallback: claude-haiku
             │
             ├─ 📄 Load: agents/frontend-agent/model.json
             │  ├─ stack: Angular 17+, TypeScript, RxJS
             │  ├─ guardrails: Reactive Forms, 80% coverage
             │  └─ state_files: progress, decisions
             │
             ├─ ✅ Check: Backend pronto?
             │  └─ SIM ✅
             │
             ├─ 🔄 Executa Implementação
             │  ├─ Service: order.service.ts
             │  ├─ Component: lista-orders.component.ts
             │  │  ├─ Table com paginação
             │  │  ├─ Filtros
             │  │  └─ Actions (edit, delete)
             │  │
             │  ├─ Component: criar-order.component.ts
             │  │  ├─ Reactive Form
             │  │  ├─ Validações
             │  │  └─ Upload items
             │  │
             │  └─ Tests (Jasmine + Karma)
             │     ├─ OrderService.spec (6 cenários)
             │     ├─ ListaComponent.spec (8 cenários)
             │     ├─ FormComponent.spec (10 cenários)
             │     └─ Coverage: 82% ✅
             │
             └─ 📤 OUTPUT
                ├─ 💻 Code pronto
                ├─ ✅ Tests passing (82% coverage)
                └─ 👀 Ready for code review
```

---

### DIA 5: QA

```
ENTRADA:
┌──────────────────────────────────────────────────────────┐
│ @router-agent qa                                         │
│                                                          │
│ Backend: ✅ Reviewed                                    │
│ Frontend: ✅ Reviewed                                   │
│                                                          │
│ Validar:                                                │
│ - BDD scenarios                                         │
│ - Performance (< 500ms)                                 │
│ - Security (OWASP)                                      │
│ - Coverage (>= 80%)                                     │
│                                                          │
│ Pronto?                                                 │
└────────────┬─────────────────────────────────────────────┘
             │
             ↓ Router detecta phase=qa
             │
             ├─ 📋 Load: model-router.json
             │  ├─ Agente: qa-agent
             │  ├─ Modelo preferido: claude-haiku ✅
             │  └─ Fallback: claude-haiku
             │
             ├─ 📄 Load: agents/qa-agent/model.json
             │  ├─ capabilities: BDD, performance, security testing
             │  ├─ guardrails: Coverage >= 80%, no critical bugs
             │  └─ testingLayers: unit, integration, BDD, perf
             │
             ├─ 🔄 Valida Coverage
             │  ├─ Backend: 84% ✅
             │  ├─ Frontend: 82% ✅
             │  └─ Média: 83% ✅ (>= 80%)
             │
             ├─ 🔄 Valida BDD Scenarios
             │  ├─ Scenario: User creates order
             │  ├─ Scenario: Order validation
             │  ├─ Scenario: Payment processing
             │  └─ [+5 cenários]
             │
             ├─ 🔄 Valida Performance
             │  ├─ GET /orders: 120ms ✅ (< 500ms)
             │  ├─ POST /orders: 250ms ✅
             │  └─ PATCH /orders/{id}: 180ms ✅
             │
             ├─ 🔄 Valida Security
             │  ├─ SQL Injection: ✅ (parameterized)
             │  ├─ CSRF: ✅ (tokens)
             │  ├─ XSS: ✅ (sanitized)
             │  └─ Auth: ✅ (JWT role-based)
             │
             └─ 📤 OUTPUT
                ├─ ✅ QA APPROVED
                ├─ 📄 QA Report (83% coverage, all secure)
                └─ 🚀 Ready for release
```

---

### DIA 6: Release (DevOps)

```
ENTRADA:
┌──────────────────────────────────────────────────────────┐
│ @router-agent release                                    │
│                                                          │
│ QA: ✅ Aprovado                                         │
│ All tests: ✅ Passing                                   │
│                                                          │
│ Deploy:                                                  │
│ - Build Docker                                          │
│ - Push registry                                         │
│ - Staging: smoke tests                                  │
│ - Production: Azure AppService                          │
│ - Monitoring: Application Insights                      │
│                                                          │
│ Pode fazer release?                                     │
└────────────┬─────────────────────────────────────────────┘
             │
             ↓ Router detecta phase=release
             │
             ├─ 📋 Load: model-router.json
             │  ├─ Agente: devops-agent
             │  ├─ Modelo preferido: claude-haiku ✅
             │  └─ Fallback: claude-haiku
             │
             ├─ 📄 Load: agents/devops-agent/model.json
             │  ├─ pipeline: build → test → security → deploy
             │  ├─ guardrails: QA approval, monitoring, rollback
             │  └─ platforms: Docker, CI/CD, Azure, AWS
             │
             ├─ 🔄 Build & Deploy
             │  ├─ Docker image: build ✅
             │  ├─ Push: registry ✅
             │  ├─ Deploy Staging: ✅
             │  │  ├─ Health checks: OK
             │  │  └─ Smoke tests: PASS
             │  │
             │  └─ Deploy Production: ✅
             │     ├─ DB migrations: OK
             │     ├─ Health checks: OK
             │     └─ Feature flags: ON
             │
             ├─ 🔄 Monitoring (24h)
             │  ├─ Errors: 0 ✅
             │  ├─ CPU: 15-20% ✅
             │  ├─ Memory: OK ✅
             │  └─ Response time: < 500ms ✅
             │
             └─ 📤 OUTPUT
                ├─ 🎉 Feature em Produção
                ├─ 📊 Monitoring ativo
                ├─ 📝 Runbook ready
                └─ 📧 Stakeholders notificados
```

---

## 💰 Análise de Custos: SDD vs Tradicional

```
┌─────────────────────────────────────────────────────────────┐
│ ABORDAGEM TRADICIONAL (Sonnet em tudo)                     │
├─────────────────────────────────────────────────────────────┤
│ Discovery (Sonnet)      │ $30                              │
│ Architecture (Sonnet)   │ $20                              │
│ Backend (Sonnet)        │ $50 ← DESPERDÍCIO              │
│ Frontend (Sonnet)       │ $50 ← DESPERDÍCIO              │
│ QA (Sonnet)            │ $30 ← DESPERDÍCIO              │
│ DevOps (Sonnet)        │ $20 ← DESPERDÍCIO              │
│                         ────────────                      │
│ TOTAL:                  │ $200                             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ ABORDAGEM SDD (Routing Inteligente)                         │
├─────────────────────────────────────────────────────────────┤
│ Discovery (Sonnet)      │ $30   ← Raciocínio profundo    │
│ Architecture (Sonnet)   │ $20   ← Trade-offs complexos  │
│ Backend (Haiku)        │ $5    ← Code gen estruturado  │
│ Frontend (Haiku)       │ $5    ← Code gen estruturado  │
│ QA (Haiku)            │ $3    ← Testes estruturados   │
│ DevOps (Haiku)        │ $2    ← Deploy tasks          │
│                         ────────────                      │
│ TOTAL:                  │ $65                              │
│                         ════════════════════════          │
│ ECONOMIA: 67% ($135)    │ 🎉 Significante               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 Resumo: O Sistema Em Ação

```
┌─────────────────────────────────────────────────────────────┐
│ ✅ SISTEMA COMPLETO DE ROTEAMENTO OPERACIONAL              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ 1️⃣ AUTOMÁTICO                                             │
│    └─ @router-agent [phase] → Deteta automaticamente      │
│                                                             │
│ 2️⃣ INTELIGENTE                                            │
│    └─ Seleciona modelo correto: Sonnet (discovery/arch)  │
│       Haiku (backend/frontend/qa/devops)                 │
│                                                             │
│ 3️⃣ RESILIENTE                                             │
│    └─ Fallback automático se modelo preferido indisponível
│                                                             │
│ 4️⃣ GUARDRAILS                                             │
│    └─ Cada agente com regras específicas no model.json   │
│                                                             │
│ 5️⃣ CUSTO-EFETIVO                                          │
│    └─ 67% economia usando Haiku onde apropriado          │
│                                                             │
│ 6️⃣ DOCUMENTADO                                            │
│    └─ 4 arquivos de documentação + exemplos práticos     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚀 Status: PRONTO PARA USAR

```
✅ model-router.json
✅ 6 × model.json (um por agente)
✅ MODEL-ROUTING.md (documentação técnica)
✅ ROUTER-GUIDE.md (exemplos práticos)
✅ Integração com copilot-instructions.md
✅ Referências em README, MANIFEST, INDEX

🎉 Sistema completo e funcional!
```

---

**Versão**: 2.0  
**Data**: 2 de junho de 2026  
**Status**: ✅ Production Ready
