# 📖 Guia Completo - Workspace Profissional com Agents

## 📚 Índice
1. [O Que é Este Workspace?](#o-que-é)
2. [Arquitetura](#arquitetura)
3. [Stack Detalhada](#stack)
4. [Agents Explicados](#agents)
5. [Memory System](#memory)
6. [Como Começar](#como-começar)
7. [Exemplos Práticos](#exemplos)

---

## O Que é Este Workspace? {#o-que-é}

Este é um **workspace profissional** que demonstra:

✅ Como usar **Copilot Agents** para automatizar desenvolvimento
✅ Como criar **Skills reutilizáveis** entre projetos
✅ Como manter **Memory** de aprendizados e decisões
✅ Como arquitetar uma **stack completa** (Backend + Frontend + DevOps)
✅ Como implementar **best practices** em cada camada

### Objetivo
Ser um **portfolio profissional** que você possa:
- Compartilhar com a comunidade
- Usar como referência em projetos reais
- Evoluir continuamente

---

## Arquitetura {#arquitetura}

### Estrutura Visual

```
┌─────────────────────────────────────────────────────────┐
│         Copilot Agents (Especialização)                 │
├──────────────┬──────────────────┬──────────────────────┤
│   Backend    │    Frontend      │      DevOps          │
│   Agent      │    Agent         │      Agent           │
└──────────────┴──────────────────┴──────────────────────┘
       ↓              ↓                      ↓
┌─────────────────────────────────────────────────────────┐
│           Skills (Componentes Reutilizáveis)            │
│ setup-spring-boot | component-scaffold | docker-setup  │
│ jpa-entity | service-scaffold | github-actions         │
└─────────────────────────────────────────────────────────┘
       ↓              ↓                      ↓
┌─────────────────────────────────────────────────────────┐
│         Projetos de Exemplo (Implementações)            │
│  backend-api  |  frontend-app  |  docker-compose       │
└─────────────────────────────────────────────────────────┘
       ↓              ↓                      ↓
┌─────────────────────────────────────────────────────────┐
│              Memory System (Persistência)               │
│ user/ | session/ | repo/                               │
└─────────────────────────────────────────────────────────┘
```

### Fluxo de Desenvolvimento

```
1. Usuário descreve tarefa
                ↓
2. Agent raiz avalia e roteia para agent especializado
                ↓
3. Agent especializado seleciona skill apropriada
                ↓
4. Skill executa a tarefa (com exemplos de /projects/)
                ↓
5. Resultado é documentado em /memories/repo/
                ↓
6. Próximas invocações aprendem com memory
```

---

## Stack Detalhada {#stack}

### Backend - Spring Boot 3.x

```yaml
Framework: Spring Boot 3.x
Java: 17 ou 21
Build: Maven
Database: 
  - PostgreSQL (Primary)
  - SQL Server (Optional)
  - Oracle (Optional)
Cache: Redis
Messaging:
  - RabbitMQ
  - Apache Kafka
Testing:
  - JUnit 5
  - Mockito
  - TestContainers
Docs: Springdoc OpenAPI (Swagger)
```

**Por que?**
- Spring Boot 3.x é LTS e production-ready
- Java 21 é LTS (virtual threads)
- PostgreSQL é open-source, confiável
- RabbitMQ e Kafka são industry standard

---

### Frontend - Angular 17+

```yaml
Framework: Angular 17+
Language: TypeScript 5
Reactivity: RxJS 7+
Forms: Reactive Forms
HTTP: HttpClient
Styling: SCSS + Angular Material
State: RxJS Subjects (não precisa NgRx para começar)
Testing:
  - Jasmine
  - Karma
  - Angular Testing Utilities
Build: Angular CLI + Webpack
```

**Por que?**
- Angular 17+ tem standalone components
- TypeScript 5 melhora type safety
- RxJS é poderoso para programação reativa
- Angular Material para UI pronta

---

### DevOps & Infraestrutura

```yaml
Containerização: Docker
Orquestração Local: Docker Compose
CI/CD:
  - GitHub Actions
  - GitLab CI
Cloud:
  - Azure (AppService, SQL Database, KeyVault)
  - AWS (EC2, RDS, S3, CloudFront)
Databases:
  - Azure SQL Database
  - AWS RDS for PostgreSQL
Cache:
  - Azure Cache for Redis
  - AWS ElastiCache
Monitoring:
  - Application Insights (Azure)
  - CloudWatch (AWS)
```

---

## Agents Explicados {#agents}

### 1. Backend Agent

**Propósito**: Ajudar com arquitetura, código e deploy de Spring Boot

**Responsabilidades**:
```
✅ Criar estrutura de novo projeto Spring
✅ Gerar entidades JPA com validações
✅ Implementar REST APIs
✅ Configurar segurança (JWT, OAuth)
✅ Escrever testes unitários/integração
✅ Configurar banco de dados (migrations)
✅ Setup de RabbitMQ/Kafka
✅ Optimizações de performance
✅ Code review de código Java/Spring
```

**Invocação**:
```
@backend-agent crie uma API REST para gerenciar produtos

@backend-agent configure autenticação JWT com Spring Security

@backend-agent escreva teste unitário para UsuarioService
```

---

### 2. Frontend Agent

**Propósito**: Ajudar com componentes, serviços e UX do Angular

**Responsabilidades**:
```
✅ Criar estrutura Angular
✅ Gerar componentes com template/style
✅ Implementar serviços HTTP
✅ Formulários reativos
✅ Gerenciar estado com RxJS
✅ Interceptadores HTTP
✅ Testes de componentes
✅ Styling e responsividade
✅ Performance (lazy loading, CD strategy)
```

**Invocação**:
```
@frontend-agent crie componente de tabela com paginação

@frontend-agent implemente serviço para consumir API de produtos

@frontend-agent configure interceptador para adicionar JWT no header
```

---

### 3. DevOps Agent

**Propósito**: Ajudar com infraestrutura, deployment e CI/CD

**Responsabilidades**:
```
✅ Criar Dockerfile otimizado
✅ Docker Compose multi-service
✅ GitHub Actions workflows
✅ GitLab CI pipelines
✅ Deployment em Azure
✅ Deployment em AWS
✅ Gerenciar variáveis de ambiente
✅ Setup de monitoramento/logs
✅ Security scanning
```

**Invocação**:
```
@devops-agent crie Docker Compose com API, Postgres e Redis

@devops-agent configure GitHub Actions para CI/CD

@devops-agent faça deploy da aplicação em Azure
```

---

## Memory System {#memory}

### 1. User Memory (`/memories/`)

**Propósito**: Notas globais que persistem entre conversas

**Exemplos**:
```markdown
# patterns.md
- Sempre usar lombok @Getter @Setter em entities
- Usar @Service para lógica de negócio
- Preferir constructor injection ao @Autowired

# performance-tips.md
- Usar índices em campos frequentemente buscados
- Implementar caching para queries custosas
- Usar lazy loading em relacionamentos N:M
```

**Quando atualizar**: Quando descobrir um padrão reutilizável

---

### 2. Session Memory (`/memories/session/`)

**Propósito**: Notas da sessão atual (limpas ao final)

**Exemplos**:
```markdown
# plano_workspace_profissional.md
- Fase 1: Estrutura base ✅
- Fase 2: Agents (em progresso)
- Fase 3: Skills
- Fase 4: Exemplos
```

**Quando atualizar**: Durante o desenvolvimento

---

### 3. Repository Memory (`/memories/repo/`)

**Propósito**: Decisões específicas do workspace

**Exemplos**:
```markdown
# workspace-conventions.md
- Usar Maven para backend
- Usar Angular CLI para frontend
- Docker Compose para local dev
- GitHub Actions para CI/CD

# stack-decisions.md
- Spring Boot 3.3.0 por ser LTS
- Java 21 para virtual threads
- Angular 17 por standalone components
- Postgres por ser open-source
```

**Quando atualizar**: Quando fizer decisões arquiteturais

---

## Como Começar {#como-começar}

### Passo 1: Entenda a Estrutura
```bash
cd /Users/eduardo/Documents/Programacao/Projetos/IA/workspace-agents

# Leia os arquivos principais
cat .agent.md
cat copilot-instructions.md
cat AGENTS.md
cat docs/GUIA_COMPLETO.md
```

### Passo 2: Conheça os Agents
Abra `AGENTS.md` e estude:
- O que cada agent faz
- Quais skills tem
- Exemplos de uso

### Passo 3: Explore Exemplos
Veja os projetos em `/projects/`:
```
projects/
├── backend-api/          # Spring Boot exemplo
├── frontend-app/         # Angular exemplo
└── docker-compose/       # Docker Compose exemplo
```

### Passo 4: Use os Agents

Tente invocar um agent:

```
@backend-agent crie um simples "Hello World" REST API em Spring Boot
```

Ou:

```
@frontend-agent crie um componente de contador simples em Angular
```

---

## Exemplos Práticos {#exemplos}

### Exemplo 1: Criar API CRUD Completa

**Passo 1 - Setup Backend**
```
@backend-agent use skill: setup-spring-boot
```

**Passo 2 - Criar Entidades**
```
@backend-agent use skill: jpa-entity-generator para [Produto, Categoria]
```

**Passo 3 - Criar APIs**
```
@backend-agent use skill: rest-api-scaffold para Produto
```

**Passo 4 - Adicionar Segurança**
```
@backend-agent use skill: security-setup com JWT
```

**Passo 5 - Adicionar Testes**
```
@backend-agent use skill: test-unit para ProdutoController
```

---

### Exemplo 2: Criar Frontend Consumindo API

**Passo 1 - Setup Frontend**
```
@frontend-agent use skill: setup-angular
```

**Passo 2 - Criar Serviço**
```
@frontend-agent use skill: service-scaffold para ProdutoService consumindo /api/produtos
```

**Passo 3 - Criar Componente Lista**
```
@frontend-agent use skill: component-scaffold para ListaProdutos com table e filtro
```

**Passo 4 - Criar Formulário**
```
@frontend-agent use skill: form-builder para CriarProduto com validações
```

**Passo 5 - Interceptador JWT**
```
@frontend-agent use skill: http-interceptor para adicionar token JWT
```

---

### Exemplo 3: Dockerizar e Deploiar

**Passo 1 - Dockerizar Backend**
```
@devops-agent use skill: docker-setup para aplicação Spring
```

**Passo 2 - Dockerizar Frontend**
```
@devops-agent use skill: docker-setup para aplicação Angular
```

**Passo 3 - Orquestração Local**
```
@devops-agent use skill: compose-multi-service para [API, Frontend, Postgres, Redis, RabbitMQ]
```

**Passo 4 - CI/CD Pipeline**
```
@devops-agent use skill: github-actions para construir, testar e fazer build
```

**Passo 5 - Deploy em Azure**
```
@devops-agent use skill: azure-deploy para produção
```

---

## 📚 Próximos Passos

1. ✅ Entenda a stack (leia este guia)
2. ⏳ Crie os agents especializados (Fase 2)
3. ⏳ Implemente skills (Fase 3)
4. ⏳ Crie projetos exemplo (Fase 4)
5. ⏳ Documente tudo (Fase 5)

---

**Criado**: 24/05/2026
**Versão**: 1.0
**Autor**: Eduardo (Learning & Portfolio)
