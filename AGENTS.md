# 🤖 Agents e Skills - Workspace Profissional

## 📋 Overview

Este documento lista todos os agents e skills disponíveis no workspace.

---

## 🎯 Agents Especializados

### 1. Backend Agent 🔧
**Localização**: `.agents/backend-agent/.agent.md`

**Foco**: Desenvolvimento Spring Boot, arquitetura, banco de dados.

**Skills Disponíveis**:
- `setup-spring-boot` - Criar novo projeto Spring Boot 3.x
- `jpa-entity-generator` - Gerar entidades JPA com validações
- `rest-api-scaffold` - Criar REST API com padrão
- `database-migration` - Criar migrations (Flyway/Liquibase)
- `test-unit` - Escrever testes unitários (JUnit5)
- `test-integration` - Escrever testes integração
- `security-setup` - Configurar Spring Security com JWT
- `message-queue-setup` - Configurar RabbitMQ/Kafka
- `code-review-backend` - Review de código Spring

**Quando Usar**:
- Criar novas APIs
- Implementar lógica de negócio
- Configurar banco de dados
- Setup de autenticação/autorização
- Testes e qualidade

**Exemplo de Uso**:
```
@backend-agent quero criar uma entidade JPA com validações para um produto com nome, descrição e preço
```

---

### 2. Frontend Agent 🎨
**Localização**: `.agents/frontend-agent/.agent.md`

**Foco**: Desenvolvimento Angular, TypeScript, componentes, RxJS.

**Skills Disponíveis**:
- `setup-angular` - Criar novo projeto Angular 17+
- `component-scaffold` - Gerar componente com template/style
- `service-scaffold` - Gerar serviço com RxJS
- `module-scaffold` - Criar módulo feature
- `form-builder` - Criar formulários reativos
- `http-interceptor` - Configurar interceptadores HTTP
- `test-component` - Testes de componentes (Jasmine)
- `styling-setup` - Configurar estilos (Angular Material, SCSS)
- `code-review-frontend` - Review de código Angular

**Quando Usar**:
- Criar componentes reutilizáveis
- Implementar serviços HTTP
- Gerenciar estado com RxJS
- Criar formulários
- Testes de componentes

**Exemplo de Uso**:
```
@frontend-agent crie um componente de tabela paginada com filtro reutilizável
```

---

### 3. DevOps Agent 🚀
**Localização**: `.agents/devops-agent/.agent.md`

**Foco**: Docker, CI/CD, deployment, infraestrutura.

**Skills Disponíveis**:
- `docker-setup` - Criar Dockerfile otimizado
- `compose-multi-service` - Docker Compose com múltiplos serviços
- `github-actions` - Criar workflows GitHub Actions
- `gitlab-ci` - Criar pipelines GitLab CI
- `azure-deploy` - Deploy em Azure (AppService, Database)
- `aws-deploy` - Deploy em AWS (EC2, RDS, S3)
- `env-management` - Gerenciar variáveis de ambiente
- `monitoring-setup` - Configurar monitoramento/logs
- `security-scanning` - Setup de scanning de segurança

**Quando Usar**:
- Containerizar aplicações
- Automatizar builds e testes
- Deploy em produção
- Configurar ambientes
- Monitoramento e logs

**Exemplo de Uso**:
```
@devops-agent crie um Docker Compose que rode a API Spring, banco Postgres e Redis
```

---

## 🛠️ Skills Reutilizáveis (Fase 2)

### Backend Skills
```yaml
setup-spring-boot:
  descricao: Cria novo projeto Spring Boot 3.x com estrutura padrão
  tecnologias: [Spring Boot 3.x, Maven, Java 17/21]
  
jpa-entity-generator:
  descricao: Gera entidades JPA com validações automaticamente
  tecnologias: [JPA, Hibernate, Javax.validation]
  
rest-api-scaffold:
  descricao: Cria REST API com padrão (Controller -> Service -> Repository)
  tecnologias: [Spring Web, Spring Data JPA]
  
security-setup:
  descricao: Configura autenticação JWT e Spring Security
  tecnologias: [Spring Security, JWT, BCrypt]
  
database-migration:
  descricao: Cria scripts de migração com Flyway/Liquibase
  tecnologias: [Flyway, Liquibase, SQL]
```

### Frontend Skills
```yaml
component-scaffold:
  descricao: Gera componente Angular com template, style e teste
  tecnologias: [Angular 17+, TypeScript, RxJS]
  
service-scaffold:
  descricao: Cria serviço com métodos HTTP e operadores RxJS
  tecnologias: [Angular Services, RxJS, HttpClient]
  
form-builder:
  descricao: Cria formulário reativo com validações
  tecnologias: [Reactive Forms, FormGroup, Validators]
  
http-interceptor:
  descricao: Configura interceptador para headers, autenticação, tratamento de erro
  tecnologias: [HTTP Interceptor, RxJS]
```

### DevOps Skills
```yaml
docker-setup:
  descricao: Cria Dockerfile otimizado (multi-stage)
  tecnologias: [Docker, Docker Best Practices]
  
compose-multi-service:
  descricao: Docker Compose com API, DB, Cache, Messageria
  tecnologias: [Docker Compose, YAML]
  
github-actions:
  descricao: Cria workflow de CI/CD completo
  tecnologias: [GitHub Actions, YAML]
  
azure-deploy:
  descricao: Deploy em Azure (AppService, SQL Database, etc)
  tecnologias: [Azure, ARM Templates, Azure CLI]
  
aws-deploy:
  descricao: Deploy em AWS (EC2, RDS, S3, Lambda)
  tecnologias: [AWS, CloudFormation, AWS CLI]
```

---

## 📚 Como Usar Skills

### Sintaxe
```
@agent-name use skill: skill-name com [parâmetros]
```

### Exemplos

**Backend - Criar API REST**
```
@backend-agent use skill: rest-api-scaffold para Usuário com campos (id, nome, email, data_criacao)
```

**Frontend - Criar Componente**
```
@frontend-agent use skill: component-scaffold para ListaProdutos com ngFor e filtro
```

**DevOps - Docker Compose**
```
@devops-agent use skill: compose-multi-service para API Spring + Postgres + Redis + RabbitMQ
```

---

## 🎯 Matriz: Quando Usar Qual Agent

| Tarefa | Agent | Skill |
|--------|-------|-------|
| Criar API REST | Backend | rest-api-scaffold |
| Criar componente Angular | Frontend | component-scaffold |
| Dockerizar app | DevOps | docker-setup |
| Deploy em Azure | DevOps | azure-deploy |
| Implementar autenticação | Backend | security-setup |
| Criar formulário reativo | Frontend | form-builder |
| CI/CD Pipeline | DevOps | github-actions |
| Validação de dados | Backend | jpa-entity-generator |
| Interceptador HTTP | Frontend | http-interceptor |
| Multi-container local | DevOps | compose-multi-service |

---

## 🔄 Composição de Skills (Exemplos)

### Exemplo 1: App Completa Local
```
@devops-agent use skill: compose-multi-service
  - service: api (Spring Boot)
  - service: frontend (Angular)
  - service: postgres
  - service: redis
  - service: rabbitmq
```

### Exemplo 2: API Completa
```
@backend-agent use skill: setup-spring-boot
@backend-agent use skill: jpa-entity-generator para [Usuário, Produto, Pedido]
@backend-agent use skill: rest-api-scaffold para Usuário
@backend-agent use skill: security-setup com JWT
@backend-agent use skill: test-unit para UsuarioController
```

### Exemplo 3: Deploy Completo
```
@devops-agent use skill: docker-setup para aplicação Spring
@devops-agent use skill: github-actions para CI/CD
@devops-agent use skill: azure-deploy para produção
```

---

## 📖 Documentação dos Agents

- [Backend Agent Detalhado](./agents/backend-agent/.instructions.md)
- [Frontend Agent Detalhado](./agents/frontend-agent/.instructions.md)
- [DevOps Agent Detalhado](./agents/devops-agent/.instructions.md)

---

## 💾 Memory Integration

Cada agent salva conhecimento em memory:

```
/memories/
├── backend-patterns.md      # Padrões Spring/Java
├── frontend-patterns.md     # Padrões Angular
├── devops-patterns.md       # Padrões Docker/CI-CD
└── performance-tips.md      # Otimizações

/memories/repo/
├── workspace-conventions.md # Padrões do workspace
└── stack-decisions.md       # Decisões arquiteturais
```

---

## 🚀 Primeiros Passos

1. **Escolha um agent** baseado na tarefa
2. **Consulte a skill** apropriada
3. **Invoque o agent** com a skill
4. **Learn by doing** - veja exemplos em `/projects/`

---

**Versão**: 1.0
**Atualizado**: 24/05/2026
