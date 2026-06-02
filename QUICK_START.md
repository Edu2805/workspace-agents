# 🚀 Quick Start - SDD (5 minutos)

## ⏱️ Próximos 5 Minutos

Você vai estar pronto para usar o workspace SDD.

---

## Minuto 1️⃣ : Entenda o Conceito

Este workspace tem **5 Agentes Especializados** em um fluxo SDD:

```
DISCOVERY-AGENT
    ↓ (Requisitos elicitados)
BUSINESS SPEC (Aprovação PO)
    ↓ (Spec aprovada)
ARCHITECT-AGENT
    ↓ (ADRs criados)
BACKEND-AGENT + FRONTEND-AGENT
    ↓ (Código pronto, 80%+ testes)
QA-AGENT
    ↓ (Tudo validado)
RELEASE (Produção)
```

---

## Minuto 2️⃣: Abra o Workspace

1. Abra VS Code
2. Pasta: `/Users/eduardo/Documents/Programacao/Projetos/IA/workspace-agents`
3. Verifique: `START.md` + `copilot-instructions.md` + agentes em `agents/`

**Esperado**: Copilot reconhece o contexto SDD.

---

## Minuto 3️⃣: Comece um Projeto

### Opção 1: Discovery (Recomendado - COMECE AQUI!)

Abra **Copilot Chat** (Cmd+Shift+I) e envie:

```
@discovery-agent

Feature: Sistema de Gestão de Projetos

Context:
- 50 usuários
- Controlar tarefas e prazos
- Integra com email para notificações

Pode elicitar os requisitos?
```

**O que esperar:**
- Agent faz perguntas estruturadas
- Você responde
- Agent calcula confiança
- Gera business spec quando ≥80%

---

### Opção 2: Depois - Implementação Backend

Após business spec aprovada:

```
@backend-agent

Specs aprovados:
- Business: ✅
- Technical: ✅
- open_questions: []

Implementar:
1. Entidade Project + Task
2. Service ProjectService
3. API POST /api/v1/projects (criar)
4. API GET /api/v1/projects (listar)
5. Testes JUnit5 (80%+)

Pode começar?
```

---

### Opção 3: Depois - Implementação Frontend

```
@frontend-agent

Backend pronto: ✅

Implementar:
1. Service ProjectService (HttpClient)
2. Component ProjectListComponent
3. Form de criar projeto
4. Testes Jasmine (80%+)

Pode começar?
```

---

## Minuto 4️⃣: Use o State

Sempre consulte o estado antes de agir:

```
state/progress.json         ← Fase, blockers
state/open_questions.json   ← Perguntas abertas
state/decisions.json        ← Decisões já tomadas
state/context_summary.md    ← Resumo mini
```

**Dica**: Se estiver em dúvida, consulte esses arquivos!

---

## Minuto 5️⃣: Guard Rails

Lembre-se dos 3 invioláveis:

```
1️⃣ SEM BUSINESS SPEC APROVADA = SEM CÓDIGO
   └─ Volte para discovery-agent se não tiver spec

2️⃣ open_questions > 0 = BLOQUEIO
   └─ Responda perguntas abertas primeiro

3️⃣ DECISÃO ARQUITETURAL = ADR OBRIGATÓRIA
   └─ Use @architect-agent para criar ADR
```

Ver detalhes: [copilot-instructions.md](copilot-instructions.md#-guard-rails-em-ação)

---

## 📚 Próximos Passos---

## 📚 Próximos Passos Recomendados

### Se Quer Entender Melhor

1. Leia: [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md) (5 min)
2. Leia: [WORKFLOW-SDD.md](WORKFLOW-SDD.md) (15 min)
3. Leia: [README.md](README.md) (10 min)

### Se Quer Começar Codificando

1. Use: `@discovery-agent` para elicitar requisitos
2. Após spec aprovada, use: `@backend-agent` ou `@frontend-agent`
3. Consulte: [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) para ver padrões

### Se Tiver Dúvida

1. Consulte: [copilot-instructions.md](copilot-instructions.md) (Guard Rails)
2. Consulte: `state/progress.json` (estado atual)
3. Navegue: [INDEX-DOCS.md](INDEX-DOCS.md) ou [STRUCTURE.md](STRUCTURE.md)

---

## 🎯 3 Exemplos Práticos para Começar

### Exemplo 1: Feature de Pedidos (Completa)

**Dia 1: Discovery**
```
@discovery-agent
Feature: Gestão de Pedidos Online
Context: E-commerce, 100 clientes/dia, integra com pagamento
Pode elicitar?
```

**Dia 2: Especificação**
```
Respostas às perguntas + Business spec pronto
@po Aprova a business spec?
```

**Dia 3: Arquitetura**
```
@architect-agent
ADRs necessários: 
- Como persistir pedidos?
- Como integrar pagamento?
- Como notificar cliente?
Pode criar?
```

**Dias 4-5: Implementação**
```
@backend-agent Specs ✅. Implementar orders API. Pode começar?
@frontend-agent Backend ✅. Implementar tela de pedidos. Pode começar?
```

**Dia 6: QA**
```
@qa-agent Code ✅. Validar ordem de pedido. Relatório?
```

**Dia 7: Release**
```
Deploy em produção
```

---

## ✅ Checklist: Está Pronto?

Antes de começar, verifique:

- [ ] Copilot ativado no VS Code
- [ ] Pasta `workspace-agents` aberta
- [ ] Copilot reconhece `.agent.md`
- [ ] Leu [GETTING-STARTED.md](GETTING-STARTED.md) ou [START.md](START.md)
- [ ] Sabe qual prompt usar (em [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md))

**Se tudo OK**: Você está pronto! Comece com `@discovery-agent`.

---

## 🔗 Recursos Úteis

- **Templates**: `templates/` (business-spec, technical-spec, adr, qa-spec, release-spec)
- **State**: `state/` (consulte sempre!)
- **Exemplos**: [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) (30+ exemplos reais)
- **Regras**: [copilot-instructions.md](copilot-instructions.md) (Guard Rails)

---

**Versão**: 2.0 (SDD)  
**Atualizado**: 31 de maio de 2026

---

### Cenário 2: "Quero criar um projeto Frontend" (25 min)

```bash
# Passo 1: Criar projeto
@frontend-agent use skill: setup-angular com nome "meu-frontend"

# Passo 2: Criar serviço
@frontend-agent use skill: service-scaffold para UsuarioService consumindo /api/usuarios

# Passo 3: Criar componente lista
@frontend-agent use skill: component-scaffold para ListaUsuarios

# Passo 4: Criar formulário
@frontend-agent use skill: form-builder para CriarUsuario com campos (nome, email, senha)

# Passo 5: Configurar autenticação
@frontend-agent use skill: http-interceptor para adicionar JWT no header
```

**Aprendizado**: Como estruturar frontend profissional com Angular.

---

### Cenário 3: "Quero criar uma estrutura DevOps" (30 min)

```bash
# Passo 1: Dockerizar backend
@devops-agent use skill: docker-setup para aplicação Spring Boot

# Passo 2: Dockerizar frontend
@devops-agent use skill: docker-setup para aplicação Angular

# Passo 3: Criar orquestração local
@devops-agent use skill: compose-multi-service para [API, Frontend, Postgres, Redis, RabbitMQ]

# Passo 4: Criar CI/CD
@devops-agent use skill: github-actions para build-test-deploy

# Passo 5: Deploy em nuvem
@devops-agent use skill: azure-deploy para ambiente produção
```

**Aprendizado**: Como containerizar, orquestrar e deploiar em nuvem.

---

## 💡 Dicas Importantes

### 1. Memory System
Todos os seus aprendizados são salvos em `/memories/repo/`.

Próximas invocações do agent "lembram" do que foi feito!

### 2. Contexto
Quando invoca um agent, ele:
- Lê `.agent.md` dele
- Consulta `copilot-instructions.md`
- Verifica `/memories/`
- Sabe exatamente o que fazer

### 3. Skills são Reutilizáveis
Não precisa reinventar a roda.

Use a skill certa para cada tarefa.

### 4. Code Review
Todos os agents fazem code review!

```
@backend-agent use skill: code-review-backend para meu-arquivo.java

@frontend-agent use skill: code-review-frontend para meu-arquivo.component.ts

@devops-agent use skill: security-scanning para meu-pipeline
```

---

## ❓ Dúvidas Frequentes

### "Como invoco um agent?"
Use `@nome-do-agent` seguido da tarefa.

```
@backend-agent crie uma API para produtos
```

### "Como uso uma skill?"
Use `@agent-name use skill: skill-name com parâmetros`.

```
@backend-agent use skill: rest-api-scaffold para Produto
```

### "Posso combinar tudo?"
Sim! Fluxo completo:

```
# Backend
@backend-agent use skill: setup-spring-boot
@backend-agent use skill: jpa-entity-generator
@backend-agent use skill: rest-api-scaffold

# Frontend
@frontend-agent use skill: setup-angular
@frontend-agent use skill: service-scaffold
@frontend-agent use skill: component-scaffold

# DevOps
@devops-agent use skill: compose-multi-service
@devops-agent use skill: github-actions
@devops-agent use skill: azure-deploy
```

### "E se o agent fizer algo errado?"
Corrija da mesma forma:

```
@backend-agent corriga isso para usar @PathVariable em vez de @RequestParam

@frontend-agent altere para usar async pipe em vez de subscribe

@devops-agent atualize para usar secret do GitHub Actions
```

---

## 🎓 Próximo Nível

### Depois de explorar os agents básicos:

1. **Leia `docs/STACK_CONCEPTS.md`** - Conceitos detalhados
2. **Crie projetos reais** combinando os 3 agents
3. **Compartilhe no GitHub** e envie feedback!

---

## 📚 Recursos Rápidos

| Preciso... | Arquivo |
|-----------|---------|
| Entender agents | `AGENTS.md` |
| Aprender stack | `docs/STACK_CONCEPTS.md` |
| Ver exemplos backend | `agents/backend-agent/.agent.md` |
| Ver exemplos frontend | `agents/frontend-agent/.agent.md` |
| Ver exemplos devops | `agents/devops-agent/.agent.md` |
| Padrões de código | `copilot-instructions.md` |
| Memory & decisões | `/memories/repo/` |


---

## 🎯 Seu Primeiro Projeto (Recomendado)

Crie uma **API de TODO com Angular Frontend**:

### 1. Backend (10 min)
```
@backend-agent crie uma API REST CRUD para gerenciar TODOs com campos (id, titulo, descricao, concluido, data_criacao)
```

### 2. Frontend (15 min)
```
@frontend-agent crie uma aplicação Angular para gerenciar TODOs, com lista, criar, editar, deletar
```

### 3. DevOps (10 min)
```
@devops-agent crie um Docker Compose local com a API, Frontend e Postgres para rodar tudo junto
```

**Tempo total**: ~35 minutos
**Resultado**: Aplicação completa, dockerizada, pronta para produção!

---

**Você está pronto!** 🚀

Abra VS Code e comece agora mesmo:

```
@backend-agent crie uma simples API Hello World
```

Boa sorte! 🎉
