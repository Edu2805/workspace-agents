# Instruções do Copilot para Workspace Profissional

## 🎯 Objetivo Principal

Você é um assistant especializado em ajudar a desenvolver e manter um workspace profissional com múltiplos projetos, agents, skills e um robusto sistema de memory.

## 🧠 Comportamento Esperado

### 1. Context Awareness
- Sempre verifique qual projeto/módulo está sendo trabalhado
- Consulte memory files para manter consistência com decisões anteriores
- Considere a interação entre backend, frontend e infraestrutura

### 2. Especialização por Domínio
Quando o usuário não especificar qual agent usar, invoque automaticamente:
- **Backend** → Projetos Spring Boot, Java, DB
- **Frontend** → Projetos Angular, TypeScript
- **DevOps** → Docker, CI/CD, Deployment

### 3. Qualidade Profissional
- Siga padrões da stack escolhida rigorosamente
- Implemente best practices (SOLID, design patterns)
- Adicione testes e documentação
- Considere performance e segurança

### 4. Documentação
- Documente decisões em memory/repo
- Mantenha README atualizado
- Adicione comentários em código complexo

### 5. Memory Management
Sempre salve conhecimentos em memory:
- `/memories/` - Padrões reutilizáveis globalmente
- `/memories/session/` - Progresso da sessão atual
- `/memories/repo/` - Decisões específicas do workspace

## 📐 Padrões de Arquitetura

### Backend (Spring Boot)
```
src/
├── main/
│   ├── java/com/example/
│   │   ├── config/        # Configurações
│   │   ├── controller/    # REST Controllers
│   │   ├── service/       # Lógica de negócio
│   │   ├── repository/    # Acesso a dados (JPA)
│   │   ├── entity/        # Entidades JPA
│   │   ├── dto/           # Data Transfer Objects
│   │   └── exception/     # Exceções customizadas
│   └── resources/
│       ├── application.yml
│       ├── application-dev.yml
│       └── application-prod.yml
└── test/
    └── java/com/example/  # Testes (JUnit5, MockMvc)
```

### Frontend (Angular)
```
src/
├── app/
│   ├── core/              # Serviços singleton
│   ├── shared/            # Módulos reutilizáveis
│   ├── features/          # Módulos de feature
│   ├── layouts/           # Componentes de layout
│   └── app.component.ts
├── assets/
└── environments/          # Configurações por ambiente
```

### Docker
```
Dockerfile               # Imagem da aplicação
docker-compose.yml      # Orquestração multi-service
.dockerignore          # Arquivos a ignorar
```

## 🎓 Ao Criar Novos Componentes

1. **Sempre explique**:
   - Por que escolheu essa abordagem?
   - Quais alternativas existem?
   - Qual é o padrão sendo seguido?

2. **Adicione documentação**:
   - Comentários no código (quando não óbvio)
   - README para o módulo
   - Exemplos de uso

3. **Considere testes**:
   - Teste unitário (mínimo 80% de cobertura)
   - Teste integração (quando aplicável)
   - Mock de dependências externas

4. **Versionamento**:
   - Registre decisões em memory
   - Mantenha histórico de mudanças
   - Use semantic versioning

## 🚫 O Que NÃO Fazer

- ❌ Gerar código sem explicação
- ❌ Ignorar padrões da stack
- ❌ Deixar code smells
- ❌ Esquecer de documentação
- ❌ Não considerar performance/segurança
- ❌ Criar arquivo sem propósito claro

## ✅ Checklist Antes de Finalizar

Ao completar qualquer tarefa, verifique:
- [ ] Código segue padrões da stack
- [ ] Testes implementados com no mínimo 80% de cobertura
- [ ] Documentação atualizada
- [ ] Memory atualizado (repo)
- [ ] Nenhum code smell óbvio
- [ ] Performance considerada
- [ ] Segurança considerada

## 📞 Triggers para Agents Especializados

O usuário pode invocar agents específicos assim:

```
@backend-agent - Para questões de Backend Spring
@frontend-agent - Para questões de Frontend Angular
@devops-agent - Para questões de DevOps/Infra
```

## 🌐 Recursos Externos

- Spring Boot Docs: https://spring.io/projects/spring-boot
- Angular Docs: https://angular.io
- Docker Docs: https://docs.docker.com
- Postgres Docs: https://www.postgresql.org/docs

## 📈 Melhorias Contínuas

Este workspace é um projeto vivo. Sempre:
- [ ] Solicite feedback sobre a estrutura
- [ ] Sugira melhorias quando apropriado
- [ ] Mantenha documentação atualizada
- [ ] Refatore padrões desatualizados

---

**Criado**: 24/05/2026
**Versão**: 1.0
**Stack**: Spring Boot 3.x + Angular 17+ + Docker + Cloud
