---
name: Prompt Engineering - Audit Checklist
version: "1.0"
date: "7 Junho 2026"
type: checklist
---

# ✅ Auditoria: Agentes com Prompt Engineering Estruturado

**Objetivo**: Validar que todos os agentes têm estruturas de prompting otimizadas

**Data da Auditoria**: 7 Junho 2026  
**Status**: ✅ PRONTO PARA USO

---

## 🔍 Verificação por Agent

### 1️⃣ Discovery Agent

**Estrutura de Prompting**: Active Prompt + CoT

- [x] `.prompt.md` existe
- [x] **Técnica 1 - Active Prompt**
  - [x] Seção de investigação ativa (perguntas com propósito)
  - [x] 5+ perguntas investigativas
  - [x] Cada pergunta explica seu "Por quê"
  - [x] Formato: questões → raciocínio → conclusão
  
- [x] **Técnica 2 - CoT (Chain of Thought)**
  - [x] 5 passos de análise estruturada
  - [x] Passo 1: Escopo
  - [x] Passo 2: Contexto Negócio
  - [x] Passo 3: Restrições
  - [x] Passo 4: Ambiguidades
  - [x] Passo 5: Confiança (80%+?)

- [x] **Técnica 3 - ReAct (Avançada)**
  - [x] Pattern Reason → Action → Observation
  - [x] Iteração com usuário se necessário

- [x] **Exemplo Concreto**
  - [x] Template executável
  - [x] Entrada: Requisito vago
  - [x] Processo: Investigação → Análise → Spec
  - [x] Saída: SPEC com confiança 80%+

- [x] **Documentação**
  - [x] Referência em `.instructions.md`
  - [x] Pre-flight checklist completo
  - [x] Próximo agent (architect-agent) identificado

**✅ Status**: PRONTO

---

### 2️⃣ Architect Agent

**Estrutura de Prompting**: ToT + Self Correction + Reflections

- [x] `.prompt.md` existe
- [x] **Técnica 1 - ToT (Tree of Thoughts)**
  - [x] Árvore de decisões com 3+ opções
  - [x] Cada opção tem: Prós, Contras, Score
  - [x] Análise comparativa em tabela
  - [x] Recomendação com justificativa
  - [x] Trade-off explícito

- [x] **Técnica 2 - Self Correction**
  - [x] 6+ critérios de validação
  - [x] Auto-review: Escalabilidade, Manutenibilidade, Segurança, Performance, Dependências, Custos
  - [x] Correções aplicadas se necessário

- [x] **Técnica 3 - Reflections (Avançada)**
  - [x] Premissas iniciais explicitadas
  - [x] Reflexão crítica (5 dimensões)
  - [x] Resposta refinada

- [x] **Saída**
  - [x] ADR (Architecture Decision Record)
  - [x] Contexto, Alternativas, Decisão, Consequências
  - [x] Validação de qualidade

- [x] **Exemplo Concreto**
  - [x] Entrada: SPEC + contexto
  - [x] Processo: Árvore → Validação → ADR
  - [x] Saída: ADR-001 aprovado

- [x] **Documentação**
  - [x] Integração com Discovery (recebe spec)
  - [x] Referência em `.instructions.md`
  - [x] Próximo: Backend + Frontend

**✅ Status**: PRONTO

---

### 3️⃣ Backend Agent

**Estrutura de Prompting**: SoT + CoT + Plan & Execute

- [x] `.prompt.md` existe
- [x] **Técnica 1 - SoT (Skeleton of Thought)**
  - [x] 6 seções estruturais definidas
  - [x] 1. Setup Inicial
  - [x] 2. Camada Domain/Services
  - [x] 3. Camada Presentation
  - [x] 4. Camada Integration
  - [x] 5. Tests (80%+ obrigatório)
  - [x] 6. Documentation

- [x] **Técnica 2 - CoT (Chain of Thought)**
  - [x] Cada seção com detalhes passo-a-passo
  - [x] Cada passo tem "Por quê" justificado
  - [x] Exemplos de código
  - [x] Raciocínio estruturado

- [x] **Técnica 3 - Plan & Execute (Avançada)**
  - [x] PLAN: 6 fases com cronograma
  - [x] EXECUTE: Implementação de cada fase
  - [x] VALIDATE: Checklist de validação

- [x] **Pre-flight Checklist**
  - [x] ☐ Spec aprovada
  - [x] ☐ ADRs entendidas
  - [x] ☐ Tech spec disponível
  - [x] ☐ DB migrations planejadas
  - [x] ☐ 80%+ coverage obrigatório

- [x] **Exemplo Concreto**
  - [x] Feature login completa
  - [x] Setup → Domain → API → Testes → Deploy

- [x] **Documentação**
  - [x] Integração com Architect
  - [x] Paralelo com Frontend
  - [x] Próximo: QA

**✅ Status**: PRONTO

---

### 4️⃣ Frontend Agent

**Estrutura de Prompting**: SoT + CoT + Plan & Execute

- [x] `.prompt.md` existe
- [x] **Técnica 1 - SoT (Skeleton of Thought)**
  - [x] 7 seções estruturais
  - [x] 1. Setup Inicial (Module, Forms, RxJS)
  - [x] 2. Serviços HTTP
  - [x] 3. Componentes Smart
  - [x] 4. Componentes Dumb (UI)
  - [x] 5. Guards & Interceptors
  - [x] 6. Tests (80%+)
  - [x] 7. Documentation

- [x] **Técnica 2 - CoT (Chain of Thought)**
  - [x] Detalhes com código TypeScript
  - [x] Explica "Por quê" cada seção
  - [x] Reactive Forms obrigatório
  - [x] RxJS operators explicados

- [x] **Técnica 3 - Plan & Execute**
  - [x] 6 fases com cronograma
  - [x] Validação por fase

- [x] **Validação**
  - [x] Build sucesso
  - [x] Tests 80%+ coverage
  - [x] E2E tests
  - [x] Accessibility check

- [x] **Exemplo Concreto**
  - [x] Login UI completa
  - [x] Smart component + Dumb components
  - [x] HTTP + Guard + Interceptor

- [x] **Documentação**
  - [x] Paralelo com Backend
  - [x] Próximo: QA

**✅ Status**: PRONTO

---

### 5️⃣ QA Agent

**Estrutura de Prompting**: CoT + Self Correction + Reflections

- [x] `.prompt.md` existe
- [x] **Técnica 1 - CoT (Chain of Thought)**
  - [x] 5 passos de análise
  - [x] Passo 1: Escopo de Testes
  - [x] Passo 2: Coverage Atual
  - [x] Passo 3: Plano de Testes
  - [x] Passo 4: Validação Segurança
  - [x] Passo 5: Performance

- [x] **Técnica 2 - Self Correction**
  - [x] 8 critérios de validação
  - [x] ☐ Completude
  - [x] ☐ Correção
  - [x] ☐ Isolação
  - [x] ☐ Setup
  - [x] ☐ Assertions
  - [x] ☐ Coverage (80%+)
  - [x] ☐ BDD (Gherkin)
  - [x] ☐ Security (OWASP)

- [x] **Técnica 3 - Reflections (Avançada)**
  - [x] Premissas sobre cobertura
  - [x] Viés (foco em happy path?)
  - [x] Limites (scope real?)
  - [x] Impacto (um bug = qual problema?)
  - [x] Alternativas (poderia testar diferente?)

- [x] **Tipos de Testes Documentados**
  - [x] Unit (80%+)
  - [x] Integration
  - [x] BDD (Gherkin scenarios)
  - [x] Security (OWASP)
  - [x] Performance (SLA)

- [x] **QA Gate Checklist**
  - [x] ☐ Unit coverage >= 80%
  - [x] ☐ Integration tests passing
  - [x] ☐ E2E tests passing
  - [x] ☐ BDD scenarios passing
  - [x] ☐ Security scanning clean
  - [x] ☐ Performance benchmarks OK

- [x] **Exemplo Concreto**
  - [x] Frontend + Backend validação
  - [x] Teste happy path + sad path + edge

- [x] **Documentação**
  - [x] Recebe de: Backend + Frontend
  - [x] Retorna: ✅ Approved ou Feedback
  - [x] Próximo: DevOps

**✅ Status**: PRONTO

---

### 6️⃣ DevOps Agent

**Estrutura de Prompting**: Plan & Execute + ReAct + CoT

- [x] `.prompt.md` existe
- [x] **Técnica 1 - Plan & Execute**
  - [x] PLAN: 4 fases
  - [x] Fase 1: Pre-flight Check
  - [x] Fase 2: Deploy Staging
  - [x] Fase 3: Deploy Produção
  - [x] Fase 4: Post-deployment
  
  - [x] EXECUTE: Cada fase com:
    - [x] Container build + push
    - [x] DB migrations
    - [x] Health checks
    - [x] Smoke tests

  - [x] VALIDATE: Checklist de pós-deploy

- [x] **Técnica 2 - ReAct (Reason + Act)**
  - [x] Se erro detectado
  - [x] REASON: Análise do problema
  - [x] ACTION: Ação corretiva (canary → gradual rollout)
  - [x] OBSERVATION: Monitoramento após ação

- [x] **Técnica 3 - CoT (Raciocínio)**
  - [x] Raciocínio sobre pipeline
  - [x] Por quê cada passo
  - [x] Trade-offs entre velocidade e segurança

- [x] **Deployment Strategy**
  - [x] Canary: 10% traffic por 5 min
  - [x] Gradual: 10% → 25% → 50% → 100%
  - [x] Monitoring: Erro rate, latência, CPU
  - [x] Rollback: Plan documentado

- [x] **Exemplo Concreto**
  - [x] Feature login v1.0.0 para produção
  - [x] Pre-flight → Staging → Produção → Post-deploy
  - [x] Kubernetes YAML incluído
  - [x] Monitoring setup documentado

- [x] **Documentação**
  - [x] Recebe de: QA ✅
  - [x] Entrega: 🚀 LIVE
  - [x] Próximo: Retrospectiva

**✅ Status**: PRONTO

---

## 📊 Matriz de Cobertura

| Agent | Primária | Secundária | Avançada | `.prompt.md` | Status |
|-------|----------|-----------|----------|-------------|--------|
| Discovery | Active Prompt | CoT | ReAct | ✅ | ✅ |
| Architect | ToT | Self Correction | Reflections | ✅ | ✅ |
| Backend | SoT | CoT | Plan & Execute | ✅ | ✅ |
| Frontend | SoT | CoT | Plan & Execute | ✅ | ✅ |
| QA | CoT | Self Correction | Reflections | ✅ | ✅ |
| DevOps | Plan & Execute | ReAct | CoT | ✅ | ✅ |

**Total**: 6/6 agents com prompt engineering estruturado ✅

---

## 📚 Documentação Suporte

| Documento | Arquivo | Leitura |
|-----------|---------|---------|
| Técnicas | PROMPT-ENGINEERING-TECHNIQUES.md | 5 min |
| Integração | AGENT-PROMPTING-STRATEGY.md | 10 min |
| Novo Agent | META-PROMPT-NEW-AGENTS.md | 10 min |
| Quick Ref | PROMPT-ENGINEERING-QUICK-REFERENCE.md | 2 min |

---

## 🎯 Próximas Ações

### Imediatas
- [ ] Leia PROMPT-ENGINEERING-QUICK-REFERENCE.md (2 min)
- [ ] Explore discovery-agent/.prompt.md (5 min)
- [ ] Execute uma feature completa Discovery → DevOps

### Curto Prazo
- [ ] Crie novo agent usando META-PROMPT-NEW-AGENTS.md
- [ ] Customize `.prompt.md` para seu domínio
- [ ] Documente padrões que funcionam bem

### Médio Prazo
- [ ] Monitore qualidade de prompts
- [ ] Refine técnicas baseado em feedback
- [ ] Expanda para mais agents especializados

---

## ✅ Validação Final

**Checklist de Produção**:
- [x] 6 agents com `.prompt.md` estruturado
- [x] 9 técnicas de prompting documentadas
- [x] 4 documentos de referência criados
- [x] Exemplos concretos em cada agent
- [x] Templates executáveis prontos
- [x] Meta Prompt para novos agents
- [x] Integração com workflow SDD completa
- [x] README/MANIFEST/INDEX atualizados

**Status**: ✅ **PRODUCTION READY - Todos os Agentes Estruturados**

---

## 🔗 Navegação Rápida

- **Comece aqui**: docs/PROMPT-ENGINEERING-QUICK-REFERENCE.md
- **Técnicas**: docs/PROMPT-ENGINEERING-TECHNIQUES.md
- **Integração**: docs/AGENT-PROMPTING-STRATEGY.md
- **Novo Agent**: docs/META-PROMPT-NEW-AGENTS.md
- **Agente X**: agents/[agent-name]/.prompt.md

---

**Data de Implementação**: 7 Junho 2026  
**Status**: ✅ Completo e Validado  
**Mantenedor**: GitHub Copilot  
**Próxima Revisão**: Recomendado após 3 features piloto
