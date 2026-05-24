# 🚀 Guia de Início Rápido (5 minutos)

## ⏱️ Próximos 5 Minutos

Siga este guia para começar AGORA.

---

## Minuto 1️⃣ : Entenda o Conceito

Este workspace tem **3 Agents especializados**:

```
┌─────────────┐  ┌─────────────┐  ┌──────────────┐
│  Backend    │  │  Frontend   │  │   DevOps     │
│  Agent 🔧   │  │  Agent 🎨   │  │   Agent 🚀   │
└─────────────┘  └─────────────┘  └──────────────┘
 Spring Boot     Angular 17+       Docker/CI-CD
 Java 17/21      TypeScript 5      Cloud Deploy
 PostgreSQL      RxJS 7            Kubernetes
```

Cada agent tem **9 skills** (componentes reutilizáveis).

---

## Minuto 2️⃣ : Abra o Workspace

1. Abra VS Code
2. Abra a pasta: `/Users/eduardo/Documents/Programacao/Projetos/IA/workspace-agents`
3. VS Code deve reconhecer `.agent.md` e `copilot-instructions.md`

**Resultado esperado**: Copilot Sidebar deve aparecer com contexto do workspace.

---

## Minuto 3️⃣ : Invoque Seu Primeiro Agent

### Opção A: Criar Backend (Recomendado para começar)

Abra o **Copilot Chat** (Cmd+Shift+I) e escreva:

```
@backend-agent crie uma simples API REST com endpoint GET /hello que retorna JSON {"message": "Hello World"}
```

**O que esperar:**
- Agent entende que é Backend
- Cria estrutura Spring Boot 3.x
- Gera código exemplo
- Explica o que foi feito

---

### Opção B: Criar Frontend

```
@frontend-agent crie um componente Angular simples que exibe um contador (+ e -)
```

**O que esperar:**
- Agent cria componente standalone
- Template com incrementar/decrementar
- TypeScript tipado
- Teste Jasmine

---

### Opção C: Dockerizar

```
@devops-agent crie um Docker Compose local com Spring API + Postgres + Redis
```

**O que esperar:**
- Agent cria docker-compose.yml
- Serviços configurados corretamente
- Volumes e networks
- Pronto para rodar

---

## Minuto 4️⃣ : Explore Documentação

Abra estes arquivos para entender melhor:

| Arquivo | Para | Tempo |
|---------|------|-------|
| `README.md` | Visão geral | 2 min |
| `AGENTS.md` | Ver todos os 27 skills | 5 min |
| `docs/GUIA_COMPLETO.md` | Entender tudo | 15 min |
| `agents/backend-agent/.agent.md` | Conhecer backend | 5 min |
| `agents/frontend-agent/.agent.md` | Conhecer frontend | 5 min |
| `agents/devops-agent/.agent.md` | Conhecer devops | 5 min |

---

## Minuto 5️⃣ : Use Skills

Se quiser ser mais específico, use skills:

### Backend Skills
```
@backend-agent use skill: setup-spring-boot com nome "meu-projeto"

@backend-agent use skill: jpa-entity-generator para Produto com campos (nome, preco, descricao)

@backend-agent use skill: rest-api-scaffold para Produto

@backend-agent use skill: security-setup com JWT
```

### Frontend Skills
```
@frontend-agent use skill: setup-angular com nome "meu-app"

@frontend-agent use skill: component-scaffold para ListaProdutos

@frontend-agent use skill: service-scaffold para ProdutoService consumindo /api/produtos

@frontend-agent use skill: form-builder para CriarProduto
```

### DevOps Skills
```
@devops-agent use skill: docker-setup para aplicação Spring Boot

@devops-agent use skill: compose-multi-service para [API, Postgres, Redis, RabbitMQ]

@devops-agent use skill: github-actions para build-test-deploy

@devops-agent use skill: azure-deploy para ambiente produção
```

---

## 🎯 3 Cenários Recomendados para Começar

### Cenário 1: "Quero criar um projeto Backend" (25 min)

```bash
# Passo 1: Criar projeto
@backend-agent use skill: setup-spring-boot com nome "meu-backend"

# Passo 2: Criar entidade
@backend-agent use skill: jpa-entity-generator para Usuario com campos (nome, email, senha)

# Passo 3: Criar API
@backend-agent use skill: rest-api-scaffold para Usuario

# Passo 4: Adicionar segurança
@backend-agent use skill: security-setup com JWT

# Passo 5: Escrever teste
@backend-agent use skill: test-unit para UsuarioService
```

**Aprendizado**: Como estruturar backend profissional com Spring Boot.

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
