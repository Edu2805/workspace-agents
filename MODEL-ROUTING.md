# 🎯 MODEL-ROUTING - Sistema Inteligente de Roteamento

**Versão**: 2.0  
**Data**: 2 de junho de 2026  
**Propósito**: Sistema seguro e certeiro de roteamento automático de tarefas para agentes com seleção inteligente de modelos

---

## 🔄 Visão Geral

```
Tarefa/Requisição
    ↓
Router Inteligente
    ↓ (Identifica fase)
Seleciona Agente + Modelo
    ↓ (Verifica disponibilidade)
Aplica Fallback (se necessário)
    ↓
Executa com Guardrails
    ↓
Resultado
```

---

## 📊 Matriz de Roteamento

| Fase | Agente | Modelo Preferido | Fallback | Rationale |
|------|--------|------------------|----------|-----------|
| **Discovery** | discovery-agent | Sonnet | Haiku | Raciocínio profundo necessário |
| **Business Spec** | discovery-agent | Sonnet | Haiku | Validação e análise |
| **Architecture** | architect-agent | Sonnet | Haiku | Trade-offs complexos |
| **Backend** | backend-agent | Haiku | Haiku | Code gen estruturado |
| **Frontend** | frontend-agent | Haiku | Haiku | Code gen estruturado |
| **QA** | qa-agent | Haiku | Haiku | Testes estruturados |
| **Release** | devops-agent | Haiku | Haiku | Deployment tasks |

---

## 🤖 6 Agentes com Model Config

### 1. discovery-agent (Sonnet)

```json
{
  "agent": "discovery-agent",
  "phase": "discovery",
  "preferredModel": "claude-sonnet",
  "fallbackModel": "claude-haiku",
  "capabilities": {
    "elicitation": true,
    "codeGeneration": false,
    "questionGeneration": true
  },
  "guardrails": [
    "NEVER generate code",
    "ALWAYS calculate confidence",
    "open_questions MUST be tracked"
  ]
}
```

**Quando usar**:
- Novo requisito/feature
- Precisa clarificar escopo
- Questões abertas existem

**Exemplo**:
```
@router-agent discovery
Feature: Sistema de Pedidos
Context: E-commerce, 100 usuários/dia
Pode elicitar requisitos?
```

---

### 2. architect-agent (Sonnet)

```json
{
  "agent": "architect-agent",
  "phase": "architecture",
  "preferredModel": "claude-sonnet",
  "fallbackModel": "claude-haiku",
  "capabilities": {
    "adrCreation": true,
    "decisionAnalysis": true,
    "codeGeneration": false
  },
  "guardrails": [
    "EVERY decision requires ADR",
    "NEVER rediscuss documented decisions",
    "decisions.json must be updated"
  ]
}
```

**Quando usar**:
- Decidir arquitetura (DB, auth, cache, messaging)
- Analisar trade-offs
- Documentar decisões como ADRs

**Exemplo**:
```
@router-agent architecture
ADRs necessários:
- Como persistir dados? (PostgreSQL vs MongoDB)
- Como autenticar? (JWT vs OAuth)
Pode criar?
```

---

### 3. backend-agent (Haiku)

```json
{
  "agent": "backend-agent",
  "phase": "backend-implementation",
  "preferredModel": "claude-haiku",
  "fallbackModel": "claude-haiku",
  "stack": "Spring Boot 3.x, Java 21, PostgreSQL",
  "guardrails": [
    "MUST have business spec approved",
    "Code coverage MUST be >= 80%",
    "open_questions MUST be empty"
  ]
}
```

**Quando usar**:
- Specs aprovadas
- Pronto para implementar
- Sem questões abertas

**Exemplo**:
```
@router-agent backend
Specs: ✅ aprovadas
Implementar:
  1. Entity Order + Item
  2. Service OrderService
  3. API POST /orders
  4. Testes (80%+)
Pode começar?
```

---

### 4. frontend-agent (Haiku)

```json
{
  "agent": "frontend-agent",
  "phase": "frontend-implementation",
  "preferredModel": "claude-haiku",
  "fallbackModel": "claude-haiku",
  "stack": "Angular 17+, TypeScript, RxJS",
  "guardrails": [
    "MUST have backend API ready",
    "Code coverage MUST be >= 80%",
    "Reactive Forms REQUIRED"
  ]
}
```

**Quando usar**:
- Backend pronto
- Specs aprovadas
- Sem questões abertas

---

### 5. qa-agent (Haiku)

```json
{
  "agent": "qa-agent",
  "phase": "qa",
  "preferredModel": "claude-haiku",
  "fallbackModel": "claude-haiku",
  "capabilities": {
    "testGeneration": true,
    "performanceTesting": true,
    "securityTesting": true,
    "bddScenarios": true
  },
  "guardrails": [
    "Code coverage MUST be >= 80%",
    "BDD scenarios MUST be included",
    "BLOCKING if critical bugs found"
  ]
}
```

**Quando usar**:
- Code ready
- Backend + Frontend done
- Precisa validar tudo

---

### 6. devops-agent (Haiku)

```json
{
  "agent": "devops-agent",
  "phase": "release",
  "preferredModel": "claude-haiku",
  "fallbackModel": "claude-haiku",
  "capabilities": {
    "dockerization": true,
    "cicdPipelines": true,
    "deploymentAutomation": true
  },
  "guardrails": [
    "MUST have QA approval",
    "MUST include monitoring setup",
    "MUST include rollback plan"
  ]
}
```

---

## 🛡️ Sistema de Fallback

### Mecanismo de Fallback

```json
{
  "fallbackStrategy": "graceful-degradation",
  "rules": [
    {
      "condition": "Sonnet unavailable (discovery)",
      "action": "Switch to Haiku",
      "cost": "10x mais barato",
      "quality": "Redução ~10% em análise"
    },
    {
      "condition": "Both models unavailable",
      "action": "Queue request",
      "ttl": "300 segundos",
      "maxRetries": 3
    },
    {
      "condition": "All models unavailable",
      "action": "Return error",
      "message": "Nenhum modelo disponível. Tente em 5 min."
    }
  ]
}
```

### Exemplo de Fallback em Ação

```
Cenário: Sonnet indisponível, discovery em progresso

1️⃣ Router tenta: claude-sonnet
   ❌ Status: unavailable

2️⃣ Router ativa fallback
   ✅ Usa: claude-haiku

3️⃣ Executa com Haiku
   ⚠️ Nota: Qualidade reduzida 10%

4️⃣ Monitora retorno
   📊 Métrica: fallback_activation_rate++
```

---

## 🔐 Guardrails por Agente

### Discovery - Invioláveis
```
❌ NUNCA gere código
✅ SEMPRE faça perguntas estruturadas
✅ SEMPRE calcule confiança (%)
✅ SEMPRE peça aprovação antes de spec
```

### Architect - Invioláveis
```
❌ NUNCA rediscuta decisões em decisions.json
✅ SEMPRE crie ADR para decisão
✅ SEMPRE analise trade-offs
✅ SEMPRE atualize decisions.json
```

### Backend - Invioláveis
```
❌ NUNCA implemente sem business spec
✅ SEMPRE tenha 80%+ cobertura de testes
✅ SEMPRE siga padrões Spring 3.x
✅ SEMPRE validar open_questions = []
```

### Frontend - Invioláveis
```
❌ NUNCA implemente sem backend pronto
✅ SEMPRE tenha 80%+ cobertura de testes
✅ SEMPRE use Reactive Forms
✅ SEMPRE use RxJS patterns
```

### QA - Invioláveis
```
❌ NUNCA permita < 80% coverage
✅ SEMPRE inclua BDD scenarios
✅ SEMPRE valide SLOs de performance
✅ SEMPRE bloqueie bugs críticos
```

### DevOps - Invioláveis
```
❌ NUNCA deploy sem QA approval
✅ SEMPRE tenha rollback plan
✅ SEMPRE configure monitoring
✅ SEMPRE teste em staging
```

---

## 💡 Exemplos Práticos

### Exemplo 1: Discovery com Fallback

```
Entrada: @router-agent discovery
         Feature: Gestão de Estoque
         Pode elicitar?

Passo 1: Router identifica → discovery-agent
Passo 2: Seleciona → claude-sonnet
Passo 3: Tenta conectar a Sonnet
        ❌ Unavailable

Passo 4: Fallback ativado → claude-haiku
Passo 5: Executa com Haiku
        ⚠️ Confiança calculada: 75%
           (Normalmente seria 85% com Sonnet)

Passo 6: Continua questions/answers
Passo 7: Fallback resolve? SIM
        ✅ Confiança final: 82%
        ✅ Business spec gerada
```

---

### Exemplo 2: Architecture com ADRs

```
Entrada: @router-agent architecture
         Implementar pedidos online
         ADRs: persistence, auth, cache

Passo 1: Router identifica → architect-agent
Passo 2: Seleciona → claude-sonnet
Passo 3: Verifica Sonnet
        ✅ Available

Passo 4: Executa com Sonnet (full power)
        ✅ ADR-1: PostgreSQL (vs MongoDB)
           - Rationale: Transações ACID críticas
           - Consequences: Menos flexibilidade schema
        
        ✅ ADR-2: JWT (vs OAuth)
           - Rationale: Simples, stateless
           - Consequences: Refresh tokens needed
        
        ✅ ADR-3: Redis (vs Memcached)
           - Rationale: Data structures + TTL
           - Consequences: Extra dependency

Passo 5: decisions.json atualizado
        ✅ Próxima tentativa de rediscussão é bloqueada
```

---

### Exemplo 3: Implementation Backend

```
Entrada: @router-agent backend
         Specs: ✅
         Implementar: OrderService + APIs
         Testes: 80%+

Passo 1: Router identifica → backend-agent
Passo 2: Seleciona → claude-haiku (suficiente)
Passo 3: Verifica Haiku
        ✅ Available

Passo 4: Valida pré-requisitos
        ✅ Business spec? SIM (em state/)
        ✅ Technical spec? SIM (em state/)
        ✅ open_questions? 0 (bloqueado se > 0)
        ✅ decisions.json? SIM (consulta)

Passo 5: Executa implementação
        ✅ JPA Entities criadas
        ✅ Services com lógica
        ✅ APIs RESTful
        ✅ JUnit5 tests (81% coverage)

Passo 6: Guardrails validados
        ✅ Spring Boot 3.x? SIM
        ✅ Java 21? SIM
        ✅ 80%+ tests? SIM (81%)
        ✅ Segue padrões? SIM
```

---

## 📈 Otimização de Custos

### Estratégia: Usar Haiku Quando Possível

```
Estimativa de Economia:

Abordagem tradicional (Sonnet em tudo):
  - Discovery (Sonnet): $30
  - Architecture (Sonnet): $20
  - Backend (Sonnet): $50 ← DESPERDÍCIO
  - Frontend (Sonnet): $50 ← DESPERDÍCIO
  - QA (Sonnet): $30 ← DESPERDÍCIO
  - DevOps (Sonnet): $20 ← DESPERDÍCIO
  ────────────────────────────
  Total: $200

SDD com Roteamento Inteligente:
  - Discovery (Sonnet): $30
  - Architecture (Sonnet): $20
  - Backend (Haiku): $5 ← 90% mais barato
  - Frontend (Haiku): $5 ← 90% mais barato
  - QA (Haiku): $3 ← 90% mais barato
  - DevOps (Haiku): $2 ← 90% mais barato
  ────────────────────────────
  Total: $65

✅ ECONOMIA: 67% (~$135 por ciclo)
```

---

## 📊 Monitoramento

### Métricas Rastreadas

```json
{
  "metrics": {
    "model_usage_by_phase": {
      "discovery": "95% Sonnet, 5% Haiku (fallback)",
      "architecture": "98% Sonnet, 2% Haiku (fallback)",
      "backend": "100% Haiku",
      "frontend": "100% Haiku",
      "qa": "100% Haiku",
      "devops": "100% Haiku"
    },
    "fallback_activation_rate": "3.2% (semanal)",
    "average_context_used": {
      "discovery": "~140KB",
      "architecture": "~160KB",
      "backend": "~180KB",
      "frontend": "~170KB",
      "qa": "~120KB",
      "devops": "~100KB"
    },
    "guardrail_violations": {
      "weekly": 2,
      "types": ["no_spec_approved", "coverage_low"]
    }
  }
}
```

---

## 🚀 Como Usar

### Opção 1: Router Automático (Recomendado)

```
@router-agent [fase]
[Contexto da tarefa]
Pode executar?
```

**Router detecta fase automaticamente** ✅

---

### Opção 2: Agente Direto (Manual)

```
@discovery-agent
Feature: X
Context: Y
Pode elicitar?

@architect-agent
ADRs necessários: Z
Pode criar?

@backend-agent
Specs: ✅
Implementar: A
Pode começar?
```

---

## 📁 Estrutura de Arquivos

```
workspace-agents/
├── model-router.json ← Configuração global
├── agents/
│   ├── discovery-agent/
│   │   ├── .agent.md
│   │   └── model.json ← Config específica
│   ├── architect-agent/
│   │   ├── .agent.md
│   │   └── model.json
│   ├── backend-agent/
│   │   ├── .agent.md
│   │   └── model.json
│   ├── frontend-agent/
│   │   ├── .agent.md
│   │   └── model.json
│   ├── qa-agent/
│   │   ├── .agent.md
│   │   └── model.json
│   └── devops-agent/
│       ├── .agent.md
│       └── model.json
└── state/ ← Sincroniza conhecimento
    ├── progress.json
    ├── open_questions.json
    ├── decisions.json
    ├── assumptions.json
    └── context_summary.md
```

---

## ✅ Checklist: Está Configurado?

- [ ] `model-router.json` existe na raiz
- [ ] Cada agente tem `model.json`
- [ ] Guardrails documentados em cada `model.json`
- [ ] Fallback mechanism entendido
- [ ] Estado sincronizado (`state/` files)

---

## 🔗 Referências

- [README.md](README.md) - Visão geral SDD
- [ARCHITECTURE.md](ARCHITECTURE.md) - Design SDD
- [copilot-instructions.md](copilot-instructions.md) - Guard Rails
- [QUICK_START.md](QUICK_START.md) - Como começar

---

**Versão**: 2.0  
**Atualizado**: 2 de junho de 2026  
**Mantido por**: GitHub Copilot
