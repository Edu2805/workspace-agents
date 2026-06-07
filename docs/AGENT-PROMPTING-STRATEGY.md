---
name: Agent Prompting Strategy - Complete Integration
version: "1.0"
date: "7 Junho 2026"
---

# 🧠 Estratégia de Prompting de Agentes - Integração Completa

**Objetivo**: Documentar como todos os agentes usam técnicas de prompt engineering de forma estruturada e integrada no fluxo SDD.

---

## 🎯 Visão Geral

Cada agente usa uma **combinação específica** de técnicas de prompt engineering, otimizadas para sua fase do SDD:

```
┌─────────────────────────────────────────────────────────────────┐
│                      SDD WORKFLOW                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Discovery          Architecture      Implementation   QA       │
│  (Active Prompt+CoT)(ToT+SelfCorr)    (SoT+CoT)      (CoT+SC)  │
│       ↓                  ↓                 ↓            ↓       │
│     [DA]→[AA]→[BA+FA]→[QA]→[DA-Release]                       │
│     90%   85%    70%     80%    90%                             │
│    confd confd  confd   confd  confd                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 Matriz Técnicas × Agents

| Agent | Fase | Primária | Secundária | Avançada | Entrada | Saída |
|-------|------|----------|------------|----------|---------|-------|
| **Discovery** | Requirements | Active Prompt | CoT | ReAct | Req vago | Spec 80%+ |
| **Architect** | Design | ToT | Self Correction | Reflections | Spec | ADRs |
| **Backend** | Code | SoT | CoT | Plan & Execute | Spec+ADR | Code + Tests |
| **Frontend** | Code | SoT | CoT | Plan & Execute | Spec+ADR | Code + Tests |
| **QA** | Validation | CoT | Self Correction | Reflections | Code | Report 80%+ |
| **DevOps** | Release | Plan & Execute | ReAct | Chain of Thought | QA ✅ | Live |
| **Code Review** | - | Self Correction | Reflections | - | PR | Approved |
| **Novo Agent** | Custom | Meta Prompt | - | Plan & Execute | Req | Agent |

---

## 🔄 Fluxo Integrado: Feature do Zero ao Deploy

### 1️⃣ DISCOVERY (Active Prompt + CoT)

**Quando**: Novo requisito recebido  
**Entrada**: "Quero um sistema de login"  
**Técnicas**:
- **Active Prompt**: Investigação ativa, perguntas com propósito
- **CoT**: 5 passos de análise estruturada
- **ReAct** (se necessário): Iteração com usuário

**Estrutura**:
```
ATIVAÇÃO (Active Prompt)
├─ 5 perguntas investigativas
├─ Cada pergunta explica seu propósito
└─ Aguarda respostas

ANÁLISE (CoT)
├─ Passo 1: Escopo
├─ Passo 2: Contexto Negócio
├─ Passo 3: Restrições
├─ Passo 4: Ambiguidades
└─ Passo 5: Confiança (80%+?)

ESPECIFICAÇÃO
├─ Requisitos Funcionais
├─ Requisitos Não-Funcionais
├─ Critérios de Sucesso
├─ Assunções
└─ Dependências
```

**Saída**: SPEC-001 aprovada com 80%+ confiança

**Arquivo**: [agents/discovery-agent/.prompt.md](agents/discovery-agent/.prompt.md)

---

### 2️⃣ ARCHITECTURE (ToT + Self Correction)

**Quando**: Spec aprovada recebida  
**Entrada**: SPEC-001 + contexto técnico  
**Técnicas**:
- **ToT**: Explora 3+ alternativas arquiteturais
- **Self Correction**: Valida 6+ critérios
- **Reflections**: Metacognição sobre trade-offs

**Estrutura**:
```
ÁRVORE DE DECISÕES (ToT)
├─ Opção A: [Arquitetura]
│  ├─ Prós: [lista]
│  ├─ Contras: [lista]
│  ├─ Score: X/10
│  └─ Complexidade: Alta/Média/Baixa
├─ Opção B: [similar]
├─ Opção C: [similar]
└─ Análise Comparativa: Tabela score

AUTO-VALIDAÇÃO (Self Correction)
├─ ☐ Escalabilidade
├─ ☐ Manutenibilidade
├─ ☐ Segurança
├─ ☐ Performance
├─ ☐ Dependências
└─ ☐ Custos

ADR (Architecture Decision Record)
├─ Contexto
├─ Alternativas Consideradas
├─ Decisão
├─ Consequências
└─ Validação de Qualidade
```

**Saída**: ADR-001 aprovado (por exemplo, JWT)

**Arquivo**: [agents/architect-agent/.prompt.md](agents/architect-agent/.prompt.md)

---

### 3️⃣ BACKEND + FRONTEND (SoT + CoT + Plan & Execute)

**Quando**: Spec + ADRs aprovados  
**Entrada**: SPEC-001 + ADR-001 + ADR-002...  
**Técnicas**:
- **SoT**: Estrutura primeiro (6 seções), detalha depois
- **CoT**: Implementação passo-a-passo
- **Plan & Execute**: Planar fases antes de coding

**Estrutura**:
```
SKELETON (SoT)
├─ 1. Setup Inicial
├─ 2. Camada Domain/Services
├─ 3. Camada Presentation
├─ 4. Camada Integration
├─ 5. Tests (80%+)
└─ 6. Documentation

DETALHE (CoT)
├─ Passo 1: [implementação]
│  └─ Por quê: [justificativa]
├─ Passo 2: [implementação]
│  └─ Por quê: [justificativa]
└─ ... cada passo com raciocínio

EXECUÇÃO (Plan & Execute)
├─ Fase 1: Setup (Dia 1)
├─ Fase 2: Domain (Dia 1-2)
├─ Fase 3: Presentation (Dia 2)
├─ Fase 4: Integration (Dia 3)
├─ Fase 5: Tests (Dia 3-4)
└─ Fase 6: Review (Dia 4)

PRE-FLIGHT CHECKLIST
├─ ☐ Spec aprovada
├─ ☐ ADRs entendidas
├─ ☐ Tech spec disponível
├─ ☐ DB migrations planejadas
└─ ☐ 80%+ coverage required
```

**Saída**: Código testado (Backend 82% + Frontend 81%), pronto para QA

**Arquivos**: 
- [agents/backend-agent/.prompt.md](agents/backend-agent/.prompt.md)
- [agents/frontend-agent/.prompt.md](agents/frontend-agent/.prompt.md)

---

### 4️⃣ QA (CoT + Self Correction + Reflections)

**Quando**: Backend + Frontend código pronto  
**Entrada**: Código backend + frontend  
**Técnicas**:
- **CoT**: Raciocínio sobre testes (5 passos)
- **Self Correction**: Validação crítica (8 critérios)
- **Reflections**: Metacognição sobre cobertura

**Estrutura**:
```
ANÁLISE (CoT)
├─ Passo 1: Escopo de Testes
├─ Passo 2: Coverage Atual
├─ Passo 3: Plano de Testes
├─ Passo 4: Validação Segurança
└─ Passo 5: Performance

AUTO-VALIDAÇÃO (Self Correction)
├─ ☐ Completude
├─ ☐ Correção
├─ ☐ Isolação
├─ ☐ Setup
├─ ☐ Assertions
├─ ☐ Coverage (80%+)
├─ ☐ BDD (Gherkin)
└─ ☐ Security (OWASP)

REFLEXÃO (Reflections)
├─ Premissas: Quais assunções fiz?
├─ Viés: Foquei demais em happy path?
├─ Limites: Qual é realmente o escopo?
├─ Impacto: Um bug aqui = qual problema?
└─ Alternativas: Poderia testar diferente?

RESULTADO
├─ ✅ Unit tests (80%+)
├─ ✅ Integration tests
├─ ✅ E2E tests
├─ ✅ BDD scenarios
├─ ✅ Security tests
└─ ✅ Performance within SLA
```

**Saída**: QA Approved ✅ (84% backend, 82% frontend, zero críticos)

**Arquivo**: [agents/qa-agent/.prompt.md](agents/qa-agent/.prompt.md)

---

### 5️⃣ DEVOPS (Plan & Execute + ReAct)

**Quando**: QA aprovado  
**Entrada**: Código aprovado + deployment spec  
**Técnicas**:
- **Plan & Execute**: Plano explícito antes de deploy
- **ReAct**: Iterate se necessário (canary testing)
- **CoT**: Raciocínio sobre pipeline

**Estrutura**:
```
PLANEJAMENTO (Plan)
├─ Fase 1: Pre-flight Check
├─ Fase 2: Deploy Staging
├─ Fase 3: Deploy Produção
├─ Fase 4: Post-deployment
├─ Checklist de Pre-deployment
├─ Riscos Identificados + Mitigações
└─ Rollback Plan

EXECUÇÃO (Execute)
├─ Build container
├─ Push registry
├─ Deploy staging (smoke tests)
├─ Database backup
├─ Canary deployment (10%)
├─ Monitor 5 min
├─ Gradual rollout (10%→100%)
└─ Post-deployment validation

ITERAÇÃO (ReAct - se necessário)
├─ REASON: Problema detectado
├─ ACTION: Ação corretiva
└─ OBSERVATION: Resultado

KUBERNETES MANIFESTS
├─ Deployment config
├─ Service config
├─ ConfigMap + Secrets
└─ Monitoring setup

RESULTADO
├─ ✅ Deployment successful
├─ ✅ All metrics within SLA
├─ ✅ Monitoring ativo
└─ ✅ Retrospective scheduled
```

**Saída**: Feature LIVE em produção 🚀

**Arquivo**: [agents/devops-agent/.prompt.md](agents/devops-agent/.prompt.md)

---

## 🆕 Criando Novo Agent (Meta Prompt)

**Quando**: Preciso criar um novo agent especializado  
**Exemplo**: Code Review Agent, Security Agent, Analytics Agent

### Processo de Criação (Meta Prompt)

```markdown
## Meta Prompt: Criando Novo Agent [Nome]

### 1. Definição
- Qual é o objetivo? [...]
- Quando é acionado? [...]
- O que recebe como entrada? [...]
- O que entrega como saída? [...]

### 2. Seleção de Técnicas
Responda:
- A tarefa é exploratória? → Use ToT ou Active Prompt
- A tarefa é estruturada? → Use SoT ou Plan & Execute
- Precisa validação? → Use Self Correction ou Reflections
- É iterativa? → Use ReAct
- É simples e direto? → Use CoT

Resultado: Técnica Primária, Secundária, Avançada

### 3. Estrutura de Prompt
Defina:
- Entrada esperada
- 3-5 seções de análise
- Validação/Correção
- Saída final
- Checklist

### 4. Exemplos Concretos
- Cenário A: [caso típico]
- Cenário B: [caso edge]
- Cenário C: [caso erro]

### 5. Template Executável
Código/pseudo-código que o novo agent pode usar

### 6. Integração SDD
- Qual agente chama este?
- O que passa para próximo?
- Onde no workflow?
```

### Exemplo: Code Review Agent

```markdown
## Meta Prompt: Code Review Agent

### 1. Definição
- Objetivo: Revisar PR antes de merge
- Acionado: Após Backend/Frontend completo
- Entrada: Código + testes + documentação
- Saída: Approved/Rejected + feedback

### 2. Técnicas Selecionadas
- Self Correction: Revisar próprias observações
- Reflections: Metacognição sobre bugs potenciais
- CoT: Raciocínio estruturado sobre qualidade

### 3. Estrutura

ANÁLISE (CoT)
├─ Code Style: Padrões do projeto?
├─ Logic: Bugs óbvios?
├─ Tests: Cobertura ok?
├─ Docs: Está documentado?
└─ Security: Vulnerabilidades?

AUTO-REVIEW (Self Correction)
├─ ☐ Meu feedback é consistente?
├─ ☐ Faltam observações?
├─ ☐ Recomendações são constructivas?
├─ ☐ Severidade correta?
└─ ☐ É blocker ou nice-to-have?

REFLEXÃO (Reflections)
├─ Viés: Sou muito rigoroso?
├─ Alternativa: Poderia ser implementado de outro jeito?
└─ Contexto: Qual é a pressão de timeline?

RESULTADO
├─ ✅ APPROVED (se tudo ok)
├─ ⚠️ CHANGES REQUESTED (se fixável)
└─ ❌ REJECTED (se blocker crítico)

### 4. Exemplos

Cenário A (Aprovar):
- Code é limpo
- Tests têm 85% coverage
- Docs completa
- Sem security issues
→ APPROVED

Cenário B (Mudanças):
- Logic correcta mas código não segue padrão
- Tests 78% (abaixo de 80%)
- Falta documentação de 1 método
→ CHANGES REQUESTED + feedback específico

Cenário C (Rejeitar):
- Segurança: SQL injection detectada
- Dados sensíveis em logs
- Sem testes para caminho crítico
→ REJECTED + feedback severo

### 5. Integração
- Acionado por: @code-review [PR-URL]
- Recebe: Código + testes + spec
- Retorna para: Desenvolvedor
- Se tudo ok → Libera para QA
```

---

## 🛠️ Como Usar Esta Estratégia

### Para Executar Feature Completa

```bash
# 1. Discovery
@discovery-agent discovery
# Fornece: Perguntas investigativas ativas
# Resultado: SPEC-001 (confiança 85%)

# 2. Architecture
@architect-agent architecture
# Recebe: SPEC-001
# Fornece: Árvore de decisões + análise trade-offs
# Resultado: ADR-001 (JWT), ADR-002 (etc)

# 3. Backend + Frontend (Paralelo)
@backend-agent implementation
# Recebe: SPEC-001 + ADRs
# Fornece: Skeleton → Detalhe → Código
# Resultado: Code 82% coverage

@frontend-agent implementation
# Recebe: SPEC-001 + ADRs
# Fornece: Skeleton → Detalhe → Código
# Resultado: Code 81% coverage

# 4. QA
@qa-agent validation
# Recebe: Backend code + Frontend code
# Fornece: Análise estruturada + testes
# Resultado: ✅ Approved (zero críticos)

# 5. DevOps
@devops-agent release
# Recebe: QA ✅
# Fornece: Plano → Execução → Canary → Prod
# Resultado: 🚀 LIVE
```

---

## 📚 Referência Rápida

### Por Fase

| Fase | Agent | Técnica | Entrada | Saída |
|------|-------|---------|---------|-------|
| Discovery | Discovery | Active Prompt + CoT | Req | Spec 80%+ |
| Architecture | Architect | ToT + Self Correction | Spec | ADRs |
| Implementation | Backend/Frontend | SoT + CoT | ADRs | Code 80%+ |
| Validation | QA | CoT + Self Correction | Code | ✅ Approved |
| Release | DevOps | Plan & Execute | QA ✅ | 🚀 Live |

### Por Técnica

| Técnica | Quando | Agente | Arquivo |
|---------|--------|--------|---------|
| **Active Prompt** | Exploração ativa | Discovery | `.prompt.md` |
| **CoT** | Raciocínio linear | Discovery, QA, DevOps | `.prompt.md` |
| **ToT** | Múltiplas opções | Architect | `.prompt.md` |
| **SoT** | Estrutura + detalhe | Backend, Frontend | `.prompt.md` |
| **Self Correction** | Validação crítica | Architect, QA, Code Review | `.prompt.md` |
| **ReAct** | Iteração | Discovery, DevOps | `.prompt.md` |
| **Plan & Execute** | Planejamento | Backend, Frontend, DevOps | `.prompt.md` |
| **Reflections** | Metacognição | Architect, QA, Code Review | `.prompt.md` |
| **Context Engineering** | Todo agent | Global | `.instructions.md` |

---

## ✅ Checklist Implementação

- [ ] Leu PROMPT-ENGINEERING-TECHNIQUES.md (referência)
- [ ] Leu este arquivo (integração)
- [ ] Explorou cada `.prompt.md` em agents/
- [ ] Entendeu fluxo de feature completa
- [ ] Testou Discovery → Architect → Backend/Frontend → QA → DevOps
- [ ] Criou novo agent usando Meta Prompt (se necessário)
- [ ] Documentou feedback/lições aprendidas

---

## 📖 Estrutura de Arquivos

```
workspace-agents/
├── docs/
│   ├── PROMPT-ENGINEERING-TECHNIQUES.md  ← Referência técnicas
│   └── AGENT-PROMPTING-STRATEGY.md       ← Integração (ESTE ARQUIVO)
├── agents/
│   ├── discovery-agent/
│   │   ├── .agent.md
│   │   ├── .instructions.md
│   │   ├── .prompt.md                    ← Active Prompt + CoT
│   │   └── model.json
│   ├── architect-agent/
│   │   ├── .agent.md
│   │   ├── .instructions.md
│   │   ├── .prompt.md                    ← ToT + Self Correction
│   │   └── model.json
│   ├── backend-agent/
│   │   ├── .agent.md
│   │   ├── .instructions.md
│   │   ├── .prompt.md                    ← SoT + CoT + Plan & Execute
│   │   └── model.json
│   ├── frontend-agent/
│   │   ├── .agent.md
│   │   ├── .instructions.md
│   │   ├── .prompt.md                    ← SoT + CoT + Plan & Execute
│   │   └── model.json
│   ├── qa-agent/
│   │   ├── .agent.md
│   │   ├── .instructions.md
│   │   ├── .prompt.md                    ← CoT + Self Correction + Reflections
│   │   └── model.json
│   ├── devops-agent/
│   │   ├── .agent.md
│   │   ├── .prompt.md                    ← Plan & Execute + ReAct + CoT
│   │   └── model.json
│   └── code-review-agent/ (novo exemplo)
│       ├── .agent.md
│       ├── .instructions.md
│       ├── .prompt.md                    ← Self Correction + Reflections
│       └── model.json
```

---

## 🎯 Próximos Passos

1. **Revisar**: Leia cada `.prompt.md` para entender estrutura
2. **Experimentar**: Execute feature completa usando agentes
3. **Iterar**: Refine prompts baseado em feedback
4. **Expandir**: Crie novo agent usando Meta Prompt
5. **Documentar**: Registre padrões que funcionam bem

---

**Versão**: 1.0  
**Data**: 7 Junho 2026  
**Status**: ✅ Production Ready  
**Mantenedor**: SDD Team
