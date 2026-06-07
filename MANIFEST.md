# 📋 MANIFEST - Workspace SDD v2.0

**Data**: 31 de maio de 2026  
**Versão**: 2.0  
**Status**: ✅ Production-Ready - SDD Completo

---

## 📦 Conteúdo Completo

### 🎯 Entrada do Workspace (Navegação)

```
✅ START.md                      (Bem-vindo + navegação)
✅ GETTING-STARTED.md            (Setup 2 minutos)
✅ PROMPTS-QUICK-REFERENCE.md    (⭐ Templates prontos)
✅ PROMPT-EXAMPLES.md            (30+ exemplos reais)
✅ STRUCTURE.md                  (Mapa visual)
✅ INDEX-DOCS.md                 (Índice completo)
```

### 📚 Documentação Raiz

```
✅ README.md                     (Apresentação + exemplos)
✅ SUMMARY.md                    (Resumo de implementação)
✅ MANIFEST.md                   (Este arquivo)
✅ QUICK_START.md                (Quick start 5 minutos)
✅ ARCHITECTURE.md               (SDD arquitetura + design)
✅ MODEL-ROUTING.md              (🆕 Sistema de roteamento inteligente)
✅ ROUTER-GUIDE.md               (🆕 Guia prático de roteamento)
✅ copilot-instructions.md       (Guard Rails + regras)
✅ AGENTS.md                     (Agentes disponíveis)
✅ README-SDD.md                 (Quick reference SDD)
✅ WORKFLOW-SDD.md               (Fluxo 8 passos detalhado)
```

### ⚙️ Configuração (NEW)

```
✅ model-router.json             (Configuração global de roteamento)
```

### 🤖 Agentes Especializados (agents/)

```
✅ agents/discovery-agent/
   ├── .agent.md                (600+ linhas, nunca gera código)
   ├── .instructions.md         (Comportamento + workflow)
   ├── .prompt.md               (🆕 Active Prompt + CoT estruturado)
   └── model.json               (Config: Sonnet preferido)

✅ agents/backend-agent/
   ├── .agent.md                (Spring Boot 3.x, Java 21)
   ├── .instructions.md         (Padrões + guard rails)
   ├── .prompt.md               (🆕 SoT + CoT + Plan & Execute estruturado)
   └── model.json               (Config: Haiku suficiente)

✅ agents/frontend-agent/
   ├── .agent.md                (Angular 17+, TypeScript)
   ├── .instructions.md         (Padrões + guard rails)
   ├── .prompt.md               (🆕 SoT + CoT + Plan & Execute estruturado)
   └── model.json               (Config: Haiku suficiente)

✅ agents/qa-agent/
   ├── .agent.md                (Testes, validação, 80%+)
   ├── .instructions.md         (Checklist QA)
   ├── .prompt.md               (🆕 CoT + Self Correction + Reflections estruturado)
   └── model.json               (Config: Haiku suficiente)

✅ agents/architect-agent/
   ├── .agent.md                (ADRs, decisões)
   ├── .instructions.md         (Quando criar ADR)
   ├── .prompt.md               (🆕 ToT + Self Correction + Reflections estruturado)
   └── model.json               (Config: Sonnet preferido)

✅ agents/devops-agent/
   ├── .agent.md                (Docker, CI/CD, deploy)
   ├── .prompt.md               (🆕 Plan & Execute + ReAct estruturado)
   └── model.json               (Config: Haiku suficiente)
```

### 📐 Templates (templates/)

```
✅ business-spec-template.md     (Objetivo, regras, UCs, critérios)
✅ technical-spec-template.md    (APIs, DB schema, security)
✅ qa-spec-template.md           (Estratégia, BDD, performance)
✅ release-spec-template.md      (Deploy, rollback, monitoring)
✅ adr-template.md               (Context, decision, rationale)
```

### 💾 State Management (state/)

```
✅ progress.json                 (Fase, blockers, completeness)
✅ open_questions.json           (Perguntas abertas - bloqueio se > 0)
✅ decisions.json                (Decisões documentadas)
✅ assumptions.json              (Assumptions validadas)
✅ context_summary.md            (L1 layer - mini resumo)
```

### 📚 Documentação Complementar (docs/)

**Prompt Engineering (NEW)**:
```
✅ PROMPT-ENGINEERING-TECHNIQUES.md     (9 técnicas: CoT, ToT, SoT, Self Correction, ReAct, Plan & Execute, Reflections, Active Prompt, Context Engineering)
✅ AGENT-PROMPTING-STRATEGY.md          (Como técnicas se integram em cada agente + fluxo SDD completo)
✅ META-PROMPT-NEW-AGENTS.md            (Como criar novo agent usando Meta Prompt)
✅ PROMPT-ENGINEERING-QUICK-REFERENCE.md (Referência rápida 2 minutos)
```

**Documentação Técnica**:
```
✅ docs/GUIA_COMPLETO.md         (Guia completo em português)
✅ docs/STACK_CONCEPTS.md        (Conceitos Spring Boot + Angular)
✅ docs/MULTI_PROJECT.md         (Gerenciar múltiplos projetos)
```

### 💾 Memory System

```
✅ /memories/repo/sdd-workspace-conventions.md
   └─ Convenções, agentes, guard rails, stack, prompts
```

---

## 🎯 Estrutura de Pastas (Atual)

```
workspace-agents/
│
├── 📄 Ponto de Entrada
│   ├── START.md ⭐
│   ├── GETTING-STARTED.md
│   └── PROMPTS-QUICK-REFERENCE.md
│
├── 📋 Documentação
│   ├── README.md (arquitetura SDD)
│   ├── SUMMARY.md (o que foi entregue)
│   ├── MANIFEST.md (este arquivo)
│   ├── README-SDD.md (quick reference)
│   ├── WORKFLOW-SDD.md (fluxo 8 passos)
│   ├── copilot-instructions.md (guard rails)
│   └── AGENTS.md (agentes)
│
├── 🤖 agents/ (5 agentes SDD-compliant)
│   ├── discovery-agent/.agent.md
│   ├── discovery-agent/.instructions.md
│   ├── backend-agent/.agent.md
│   ├── backend-agent/.instructions.md
│   ├── frontend-agent/.agent.md
│   ├── frontend-agent/.instructions.md
│   ├── qa-agent/.agent.md
│   ├── qa-agent/.instructions.md
│   ├── architect-agent/.agent.md
│   └── architect-agent/.instructions.md
│
├── 📐 templates/ (5 templates)
│   ├── business-spec-template.md
│   ├── technical-spec-template.md
│   ├── qa-spec-template.md
│   ├── release-spec-template.md
│   └── adr-template.md
│
├── 💾 state/ (State Management L0→L3)
│   ├── progress.json
│   ├── open_questions.json
│   ├── decisions.json
│   ├── assumptions.json
│   └── context_summary.md
│
├── 📚 docs/ (Documentação Extra)
│   ├── GUIA_COMPLETO.md
│   ├── STACK_CONCEPTS.md
│   └── MULTI_PROJECT.md
│
└── 📁 projects/ (Exemplos de código - futuro)
```

---

## 📊 Estatísticas Completas

| Categoria | Número |
|-----------|--------|
| **Documentação (.md)** | 15 |
| **Agentes** | 5 |
| **Arquivos de Agentes** | 11 (.agent.md + .instructions.md) |
| **Templates** | 5 |
| **State Files** | 5 |
| **Prompts de Exemplo** | 30+ |
| **Guard Rails** | 3 |
| **Linhas de Documentação** | ~25.000+ |

---

## 🎯 O Que Cada Documento Faz

| Arquivo | Propósito | Tempo | Leitor |
|---------|-----------|-------|--------|
| **START.md** | Navegação inicial | 30s | Todos |
| **PROMPTS-QUICK-REFERENCE.md** ⭐ | Templates prontos | 5 min | Devs |
| **GETTING-STARTED.md** | Setup 2 minutos | 2 min | Novatos |
| **README.md** | Apresentação SDD | 10 min | Todos |
| **WORKFLOW-SDD.md** | Fluxo completo | 15 min | Arquitetos |
| **PROMPT-EXAMPLES.md** | 30+ exemplos | 20 min | Devs |
| **copilot-instructions.md** | Guard Rails + regras | 10 min | Todos |
| **AGENTS.md** | Agentes disponíveis | 10 min | Tech Lead |
| **templates/** | Criar specs | Sob demanda | Todos |
| **state/** | Consultar estado | Sempre | Todos |

---

## 🔄 Workflow SDD (8 Passos)

```
1. REQUISITO
   └─ Entrada do projeto
   
2. DISCOVERY (discovery-agent)
   └─ Elicita requisitos, calcula confiança (≥80%)
   
3. BUSINESS SPEC
   └─ PO + Tech Lead aprovam
   
4. TECHNICAL SPEC (architect-agent cria ADRs)
   └─ Design review aprova
   
5. IMPLEMENTATION
   └─ backend-agent + frontend-agent codificam
   
6. CODE REVIEW
   └─ 80%+ tests obrigatório
   
7. QA (qa-agent valida)
   └─ Testes funcionam, performance OK, security OK
   
8. RELEASE
   └─ Deploy em produção
```

---

## 🛡️ 3 Guard Rails Invioláveis

```
Guard Rail 1:
  🛑 SEM BUSINESS SPEC APROVADA = SEM CÓDIGO
     └─ Especificações governam, não opinião

Guard Rail 2:
  🛑 open_questions > 0 = BLOQUEIO DE IMPLEMENTAÇÃO
     └─ Perguntas abertas precisam resposta

Guard Rail 3:
  🛑 DECISÃO ARQUITETURAL = ADR OBRIGATÓRIA
     └─ Documento TUDO em ADR, nenhuma rediscussão
```

Ver exemplos em: [copilot-instructions.md](copilot-instructions.md)

---

## 💬 Exemplos de Prompts por Fase

| Fase | Exemplo |
|------|---------|
| **Discovery** | "@discovery-agent Feature: X. Context: Y. Pode elicitar?" |
| **Business Spec** | "@po Business spec pronta. Aprova?" |
| **Technical Spec** | "@architect-agent ADR para: [...]. Pode criar?" |
| **Backend** | "@backend-agent Specs ✅. Implementar: [...]. Pode começar?" |
| **Frontend** | "@frontend-agent Backend ✅. Implementar: [...]. Pode começar?" |
| **QA** | "@qa-agent Code ✅. Validar: [...]. Relatório?" |

**Mais exemplos**: [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md)

---

## ⚡ Stack Padrão

- **Backend**: Spring Boot 3.x, Java 21, PostgreSQL, RabbitMQ, Maven, JUnit5
- **Frontend**: Angular 17+, TypeScript, RxJS, Reactive Forms, Jasmine
- **DevOps**: Docker, Docker Compose, GitHub Actions
- **Quality**: 80%+ code coverage obrigatório

---

## 🚀 Próximas Melhorias (Futuro)

- [ ] Criar `projects/` com exemplos práticos (Spring + Angular + Docker)
- [ ] Adicionar `.github/workflows/` com CI/CD pronto
- [ ] Criar vídeos tutoriais
- [ ] Publicar no GitHub público

---

## 📝 Versão History

| Versão | Data | O Que Mudou |
|--------|------|-----------|
| 1.0 | 24/05/2026 | Workspace profissional com 3 agents |
| 2.0 | 31/05/2026 | SDD completo: 5 agents, state management, guard rails, 30+ prompts |

---

**Status**: ✅ Production-Ready  
**Atualizado**: 31 de maio de 2026  
**Mantido por**: GitHub Copilot
- Visão geral do workspace
- Stack tecnológica
- 3 agents + descrição
- Como começar (3 passos)
- Casos de uso
- Estrutura de projeto

**Tempo**: 5 minutos

---

### QUICK_START.md (⭐⭐⭐ Essencial)
**Para**: Começar em 5 minutos  
**Contém**:
- 5 minutos de tutorial
- Como invocar agents
- Skills básicas
- 3 cenários recomendados
- Dicas importantes
- FAQ rápidas

**Tempo**: 5 minutos

---

### AGENTS.md (⭐⭐⭐ Importante)
**Para**: Catálogo completo  
**Contém**:
- Descrição dos 3 agents
- Lista de 27 skills
- Matriz de quando usar qual
- Exemplos de composição
- Sintaxe de invocação

**Tempo**: 10 minutos

---

### docs/GUIA_COMPLETO.md (⭐⭐⭐ Educacional)
**Para**: Aprender em profundidade  
**Contém**:
- Índice completo
- Explicação do workspace
- Arquitetura em detalhes
- Stack detalhada
- Explicação de cada agent
- Memory system
- Exemplos práticos
- Próximos passos

**Tempo**: 30 minutos

---

### docs/STACK_CONCEPTS.md (⭐⭐ Técnico)
**Para**: Entender os conceitos  
**Contém**:
- O que é Spring Boot (com exemplos)
- O que é Angular (com exemplos)
- RxJS patterns
- PostgreSQL design
- RabbitMQ vs Kafka
- Docker e CI/CD
- Fluxo completo de requisição
- Recursos externos

**Tempo**: 30 minutos

---

### .agent.md (Raiz) (⭐ Interno)
**Para**: Configuração do agent principal  
**Contém**:
- Propósito do workspace
- Stack completa
- Descrição dos 3 agents
- Memory integration
- Documentação
- Padrões
- Checklist de qualidade

---

### copilot-instructions.md (⭐ Interno)
**Para**: Instruções do Copilot neste workspace  
**Contém**:
- Comportamento esperado
- Context awareness
- Especialização por domínio
- Padrões de arquitetura
- Triggers para agents
- Checklist de qualidade

---

### agents/backend-agent/.agent.md (⭐⭐⭐ Especialista)
**Para**: Desenvolvimento backend  
**Contém**:
- Propósito do agent
- Tecnologias especializadas
- Estrutura padrão de projeto
- Padrões de código (Entity, Repository, Service, Controller)
- 9 Skills detalhadas
- Checklist de qualidade
- Segurança (validações, JWT)
- Performance (índices, caching)

**Tempo**: 15 minutos

---

### agents/frontend-agent/.agent.md (⭐⭐⭐ Especialista)
**Para**: Desenvolvimento frontend  
**Contém**:
- Propósito do agent
- Tecnologias especializadas
- Estrutura padrão (Angular 17+ standalone)
- Padrões de código (Component, Service, Interceptor)
- 9 Skills detalhadas
- RxJS patterns
- Change detection strategy
- Segurança frontend
- Performance (lazy loading, etc)

**Tempo**: 15 minutos

---

### agents/devops-agent/.agent.md (⭐⭐⭐ Especialista)
**Para**: DevOps e infraestrutura  
**Contém**:
- Propósito do agent
- Tecnologias especializadas
- Estrutura padrão
- Padrões Docker, Docker Compose, GitHub Actions
- 9 Skills detalhadas
- Deployment strategies
- Security best practices
- Monitoramento
- Exemplos Azure e AWS

**Tempo**: 15 minutos

---

### SUMMARY.md (⭐⭐ Informativo)
**Para**: Ver o que foi entregue  
**Contém**:
- Resumo da Fase 1 & 2
- Estatísticas
- Skills de cada agent
- Como usar
- Exemplos de fluxos
- Próximas fases

---

### INDEX.md (⭐⭐ Navegação)
**Para**: Navegar pelo workspace  
**Contém**:
- Estrutura visual de arquivos
- Guias de leitura por objetivo
- Matriz de conteúdo
- Fluxos recomendados
- Links internos
- Busca rápida

---

## 🎯 Como Usar Este Workspace

### Para Iniciantes
```
1. Leia README.md (5 min)
2. Leia QUICK_START.md (5 min)
3. Invoque um agent (10 min)
4. Explore documentação conforme necessário
```

### Para Aprendizes
```
1. Leia docs/GUIA_COMPLETO.md (30 min)
2. Estude agents específicos (15-45 min)
3. Crie um projeto exemplo (30-60 min)
4. Aprenda da documentação conforme faz
```

### Para Profissionais
```
1. Consulte AGENTS.md para skills (5 min)
2. Vá direto ao agent apropriado (5 min)
3. Use a skill que precisa (5 min)
4. Código pronto em minutos
```

---

## ✅ Checkpoints de Qualidade

Todos os arquivos foram criados seguindo:

- ✅ **Português Brasil** - Linguagem acessível
- ✅ **Markdown profissional** - Bem formatado
- ✅ **Exemplos de código** - Cada conceito
- ✅ **Referências claras** - Links internos
- ✅ **Estrutura consistente** - Fácil navegar
- ✅ **Best practices** - Padrões industry
- ✅ **Documentação completa** - Nada faltando
- ✅ **Pronto para produção** - Portfolio-ready

---

## 🚀 Próximas Fases (Opcional)

### Fase 4: Projetos de Exemplo
```
projects/backend-api/          → Spring Boot CRUD API
projects/frontend-app/         → Angular consumindo API
projects/docker-compose/       → Full stack local
projects/github-actions/       → CI/CD completo
```

### Fase 5: Refinamentos
```
- Publicar no GitHub
- Coletar feedback da comunidade
- Melhorias contínuas
- Tutoriais em vídeo (opcional)
```

---

## 📞 Contato & Feedback

Este é um **projeto de aprendizado e portfólio**.

- 💡 Ideias de melhorias?
- 🐛 Encontrou um erro?
- 📝 Sugestões de conteúdo?

Deixe um comentário ou issue!

---

## 🎁 O Que Você Tem Agora

✅ Workspace profissional estruturado  
✅ 3 Agents especializados (Backend, Frontend, DevOps)  
✅ 27 Skills documentadas e prontas  
✅ Documentação educacional completa  
✅ Exemplos de código para cada conceito  
✅ Memory system para aprendizado contínuo  
✅ Pronto para usar, aprender e compartilhar  

---

## 📈 Próximo Passo

**Recomendação**: Abra VS Code agora e invoque um agent!

```bash
# No Copilot Chat, escreva:
@backend-agent crie uma API REST "Hello World" em Spring Boot

# Ou
@frontend-agent crie um componente contador em Angular

# Ou
@devops-agent crie um Docker Compose local
```

---

**Versão**: 1.0  
**Criado**: 24/05/2026  
**Status**: ✅ Pronto para Uso

---

🎉 **Parabéns! Seu workspace está pronto!**
