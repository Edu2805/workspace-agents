# 📑 Índice Completo - Workspace SDD

## 🎯 Escolha Seu Caminho

### 🏃 Tenho 2 minutos?
→ [GETTING-STARTED.md](GETTING-STARTED.md) | [START.md](START.md) | [docs/PROMPT-ENGINEERING-QUICK-REFERENCE.md](docs/PROMPT-ENGINEERING-QUICK-REFERENCE.md)

### 💬 Quero copiar um prompt?
→ **[PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md)** ⭐

### 🧠 Quero aprender Prompt Engineering estruturado?
→ [docs/PROMPT-ENGINEERING-TECHNIQUES.md](docs/PROMPT-ENGINEERING-TECHNIQUES.md) - 9 técnicas (CoT, ToT, SoT, etc)  
→ [docs/AGENT-PROMPTING-STRATEGY.md](docs/AGENT-PROMPTING-STRATEGY.md) - Como integrar em cada agente  
→ [docs/META-PROMPT-NEW-AGENTS.md](docs/META-PROMPT-NEW-AGENTS.md) - Criar novo agente

### 📖 Quero entender tudo?
→ [README.md](README.md) → [WORKFLOW-SDD.md](WORKFLOW-SDD.md)

### 🗺️ Quero navegar pela documentação?
→ [INDEX-DOCS.md](INDEX-DOCS.md) | [STRUCTURE.md](STRUCTURE.md)

---

## 📂 Estrutura de Arquivos

### 🎯 Entrada (Escolha uma)
```
START.md ⭐
├─ Bem-vindo + navegação

GETTING-STARTED.md
├─ Setup 2 minutos

PROMPTS-QUICK-REFERENCE.md ⭐⭐⭐ RECOMENDADO
├─ Templates prontos por fase
└─ Copie & adapte para seu projeto
```

### 📚 Documentação Principal
```
README.md - Apresentação SDD + arquitetura
SUMMARY.md - O que foi entregue (v2.0)
MANIFEST.md - Conteúdo completo + estrutura
QUICK_START.md - Quick start 5 minutos
ARCHITECTURE.md - SDD design + 8 passos
INDEX.md - Este arquivo
```

### 🎓 Aprofundamento
```
WORKFLOW-SDD.md - Fluxo completo (8 passos)
README-SDD.md - Quick reference SDD
MODEL-ROUTING.md - 🆕 Sistema de roteamento inteligente
ROUTER-GUIDE.md - 🆕 Exemplos práticos de roteamento
PROMPT-EXAMPLES.md - 30+ exemplos reais
STRUCTURE.md - Mapa visual
INDEX-DOCS.md - Índice completo com matriz
```

### 📖 Documentação Geral
```
copilot-instructions.md - Guard Rails + regras
AGENTS.md - Agentes disponíveis
docs/GUIA_COMPLETO.md - Guia educacional
docs/STACK_CONCEPTS.md - Stack (Spring Boot, Angular)
```

---

## 🤖 Agentes & Documentação

### discovery-agent
- **Localização**: `agents/discovery-agent/.agent.md`
- **Propósito**: Elicita requisitos (NUNCA gera código)
- **Quando**: Novo projeto / feature
- **Exemplo**: "@discovery-agent Feature: X. Pode elicitar?"

### backend-agent
- **Localização**: `agents/backend-agent/.agent.md`
- **Propósito**: Implementação (Spring Boot 3.x, Java 21)
- **Quando**: Após business spec aprovada
- **Exemplo**: "@backend-agent Specs ✅. Implementar: [...]. Pode começar?"

### frontend-agent
- **Localização**: `agents/frontend-agent/.agent.md`
- **Propósito**: Implementação UI (Angular 17+, TypeScript)
- **Quando**: Após business spec aprovada
- **Exemplo**: "@frontend-agent Backend ✅. Implementar: [...]. Pode começar?"

### qa-agent
- **Localização**: `agents/qa-agent/.agent.md`
- **Propósito**: Validação & testes (80%+ obrigatório)
- **Quando**: Após implementação completa
- **Exemplo**: "@qa-agent Code ✅. Validar: [...]. Relatório?"

### architect-agent
- **Localização**: `agents/architect-agent/.agent.md`
- **Propósito**: Decisões & ADRs (sem rediscussão)
- **Quando**: Decisão arquitetural
- **Exemplo**: "@architect-agent Questão: [...]. ADR?"

---

## 📋 Templates (Use Quando Precisar)

| Template | Uso | Localização |
|----------|-----|------------|
| **Business Spec** | Documentar requisitos aprovados | `templates/business-spec-template.md` |
| **Technical Spec** | Documentar design aprovado | `templates/technical-spec-template.md` |
| **QA Spec** | Documentar estratégia de testes | `templates/qa-spec-template.md` |
| **Release Spec** | Documentar deploy & rollback | `templates/release-spec-template.md` |
| **ADR** | Documentar decisão arquitetural | `templates/adr-template.md` |

---

## 💾 State Management

| Arquivo | Propósito | Consulte |
|---------|-----------|----------|
| `state/progress.json` | Fase atual, blockers, completeness | Sempre (L0) |
| `state/context_summary.md` | Resumo mini | Se L0 não esclarecer (L1) |
| `state/open_questions.json` | Perguntas abertas (bloqueio se > 0) | Sempre |
| `state/decisions.json` | Decisões (sem rediscussão) | Quando em dúvida |
| `state/assumptions.json` | Assumptions validadas | Se precisar validar |

---

## 🎯 Por Situação

### "Não sei por onde começar"
```
1. START.md (30s)
2. GETTING-STARTED.md (2 min)
3. Copie prompt de PROMPTS-QUICK-REFERENCE.md
4. Use com @discovery-agent
```

### "Qual é o status do projeto?"
```
→ Consulte: state/progress.json
```

### "Já decidimos algo sobre isso?"
```
→ Consulte: state/decisions.json
```

### "Quais perguntas ainda estão abertas?"
```
→ Consulte: state/open_questions.json
```

### "Qual é o contexto completo?"
```
→ Leia: state/context_summary.md
```

### "Quero ver exemplos de prompts"
```
1. PROMPTS-QUICK-REFERENCE.md (templates)
2. PROMPT-EXAMPLES.md (30+ exemplos)
```

### "Qual é o workflow SDD?"
```
→ WORKFLOW-SDD.md (fluxo 8 passos detalhado)
```

### "Como funciona guardrail?"
```
→ copilot-instructions.md (Guard Rails em ação)
```

---

## 📊 Matriz: Qual Documento Ler?

| Necessidade | Arquivo | Tempo |
|-----------|---------|-------|
| Começar | START.md | 30s |
| Setup rápido | GETTING-STARTED.md | 2 min |
| Prompts prontos | PROMPTS-QUICK-REFERENCE.md | 5 min |
| Exemplos | PROMPT-EXAMPLES.md | 20 min |
| Entender tudo | README.md | 10 min |
| Fluxo completo | WORKFLOW-SDD.md | 15 min |
| Guard Rails | copilot-instructions.md | 10 min |
| Agentes | AGENTS.md | 10 min |
| Estrutura visual | STRUCTURE.md | 10 min |
| Stack | docs/STACK_CONCEPTS.md | 15 min |
| Mapa navegação | INDEX-DOCS.md | 10 min |
| O que foi entregue | SUMMARY.md | 10 min |
| Conteúdo completo | MANIFEST.md | 10 min |

---

## 🔗 Links Rápidos por Role

### Para Developer
1. [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md) - Prompts prontos
2. [README.md](README.md) - Entender arquitetura
3. `agents/[agent]/.agent.md` - Comportamento do agent
4. [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) - Ver padrões

### Para Tech Lead
1. [README.md](README.md) - Arquitetura completa
2. [WORKFLOW-SDD.md](WORKFLOW-SDD.md) - Fluxo de 8 passos
3. [SUMMARY.md](SUMMARY.md) - O que foi entregue
4. [copilot-instructions.md](copilot-instructions.md) - Guard Rails

### Para Arquiteto
1. [WORKFLOW-SDD.md](WORKFLOW-SDD.md) - Fluxo
2. `agents/architect-agent/.agent.md` - Como criar ADRs
3. `templates/adr-template.md` - Template ADR
4. `state/decisions.json` - Decisões existentes

### Para QA/Tester
1. `agents/qa-agent/.agent.md` - Responsabilidades
2. `templates/qa-spec-template.md` - Plano de testes
3. [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) - Seção QA

### Para Product Owner
1. [README.md](README.md) - Overview
2. [WORKFLOW-SDD.md](WORKFLOW-SDD.md) - Fluxo
3. `templates/business-spec-template.md` - Criar specs
4. [SUMMARY.md](SUMMARY.md) - O que foi feito

---

## 🛡️ Guard Rails (Sempre Respeite)

```
Guard Rail 1: SEM BUSINESS SPEC = SEM CÓDIGO
Guard Rail 2: open_questions > 0 = BLOQUEIO
Guard Rail 3: DECISÃO = ADR OBRIGATÓRIA
```

Ver detalhes em: [copilot-instructions.md](copilot-instructions.md#-guard-rails-em-ação)

---

## 📊 Estatísticas

- **15** arquivos de documentação
- **5** agentes especializados
- **11** arquivos de agentes (.agent.md + .instructions.md)
- **5** templates de specs
- **5** files de state management
- **30+** prompts de exemplo
- **3** guard rails invioláveis

---

## 🚀 Começar Agora

**Passo 1**: Abra [START.md](START.md) (30 segundos)

**Passo 2**: Copie um prompt de [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md) (5 minutos)

**Passo 3**: Use com `@discovery-agent` ou outro agent (2 minutos)

**Pronto!** Siga o workflow SDD conforme guiado.

---

**Última Atualização**: 31 de maio de 2026

### 🎨 "Quero usar o Frontend Agent"
1. Leia: [agents/frontend-agent/.agent.md](./agents/frontend-agent/.agent.md)
2. Estude: Padrões de código naquele arquivo
3. Use: Skills específicas para sua tarefa
4. Referência: [docs/STACK_CONCEPTS.md](./docs/STACK_CONCEPTS.md#frontend---angular)

**Skills Disponíveis**:
- `setup-angular` - Novo projeto
- `component-scaffold` - Componentes
- `service-scaffold` - Serviços HTTP
- `form-builder` - Formulários reativos
- `http-interceptor` - Autenticação
- `module-scaffold` - Lazy loading
- `test-component` - Testes Jasmine
- `styling-setup` - Styling responsivo
- `code-review-frontend` - Code review

---

### 🚀 "Quero usar o DevOps Agent"
1. Leia: [agents/devops-agent/.agent.md](./agents/devops-agent/.agent.md)
2. Estude: Padrões de código naquele arquivo
3. Use: Skills específicas para sua tarefa
4. Referência: [docs/STACK_CONCEPTS.md](./docs/STACK_CONCEPTS.md#devops--cloud)

**Skills Disponíveis**:
- `docker-setup` - Dockerfile otimizado
- `compose-multi-service` - Docker Compose
- `github-actions` - GitHub Actions CI/CD
- `gitlab-ci` - GitLab CI
- `azure-deploy` - Deploy em Azure
- `aws-deploy` - Deploy em AWS
- `env-management` - Variáveis de ambiente
- `monitoring-setup` - Prometheus/ELK
- `security-scanning` - SonarQube/Trivy

---

## 📊 Matriz de Conteúdo

| Arquivo | Tipo | Tamanho | Público | Tempo |
|---------|------|--------|--------|-------|
| README.md | Visão geral | 5KB | ⭐⭐⭐ | 5 min |
| QUICK_START.md | Guia prático | 4KB | ⭐⭐⭐ | 5 min |
| SUMMARY.md | Sumário | 3KB | ⭐⭐ | 5 min |
| AGENTS.md | Catálogo | 8KB | ⭐⭐⭐ | 10 min |
| docs/GUIA_COMPLETO.md | Educação | 12KB | ⭐⭐⭐ | 30 min |
| docs/STACK_CONCEPTS.md | Técnico | 10KB | ⭐⭐ | 30 min |
| .agent.md (raiz) | Configuração | 6KB | ⭐ | - |
| copilot-instructions.md | Instrução | 5KB | ⭐ | - |
| agents/backend-agent/.agent.md | Especialista | 8KB | ⭐⭐⭐ | 15 min |
| agents/frontend-agent/.agent.md | Especialista | 8KB | ⭐⭐⭐ | 15 min |
| agents/devops-agent/.agent.md | Especialista | 10KB | ⭐⭐⭐ | 15 min |

---

## 🎯 Fluxos Recomendados

### Fluxo 1: Iniciante (1 hora)
```
QUICK_START.md (5 min)
    ↓
Invoque 1 agent (10 min)
    ↓
README.md (10 min)
    ↓
AGENTS.md (10 min)
    ↓
Invoque outro agent (15 min)
    ↓
Pronto para criar!
```

---

### Fluxo 2: Aprendiz (3 horas)
```
README.md (10 min)
    ↓
docs/GUIA_COMPLETO.md (30 min)
    ↓
agents/backend-agent/.agent.md (15 min)
    ↓
agents/frontend-agent/.agent.md (15 min)
    ↓
agents/devops-agent/.agent.md (15 min)
    ↓
docs/STACK_CONCEPTS.md (30 min)
    ↓
Invoque agents com skills (1 hora)
    ↓
Criar projeto exemplo (30 min)
```

---

### Fluxo 3: Especialista (30 min)
```
AGENTS.md (5 min)
    ↓
Agent específico.agent.md (10 min)
    ↓
Use skill apropriada (10 min)
    ↓
Code review + refine (5 min)
```

---

## 🔗 Links Internos

### De README.md
- [Agents](./AGENTS.md) - Catálogo completo
- [Guia](./docs/GUIA_COMPLETO.md) - Aprender profundo
- [Quick Start](./QUICK_START.md) - Começar agora
- [Backend Agent](./agents/backend-agent/.agent.md) - Especialista Spring
- [Frontend Agent](./agents/frontend-agent/.agent.md) - Especialista Angular
- [DevOps Agent](./agents/devops-agent/.agent.md) - Especialista Docker

### De AGENTS.md
- [Backend Skills](#) - 9 skills documentadas
- [Frontend Skills](#) - 9 skills documentadas
- [DevOps Skills](#) - 9 skills documentadas
- [Agent detalhados](#) - Links para cada agent

### De QUICK_START.md
- [Backend Agent](./ agents/backend-agent/.agent.md)
- [Frontend Agent](./agents/frontend-agent/.agent.md)
- [DevOps Agent](./agents/devops-agent/.agent.md)
- [Guia Completo](./docs/GUIA_COMPLETO.md)

---

## 💾 Sistema de Memory

Documentação sobre arquitetura e convenções:

```
/memories/repo/
├── workspace_conventions.md     (Padrões, nomes, estrutura)
└── architecture_decisions.md    (Decisões técnicas, ADRs)
```

Rastreamento de sessão:

```
/memories/session/
└── plano_workspace_profissional.md  (Progresso desta sessão)
```

---

## 🎓 Stack Explicada

Se quiser entender **por que** cada tecnologia:

→ Leia [docs/STACK_CONCEPTS.md](./docs/STACK_CONCEPTS.md)

Contém:
- ✅ Por que Spring Boot 3.x
- ✅ Por que Angular 17+
- ✅ Por que PostgreSQL
- ✅ Por que Docker
- ✅ Fluxo completo de requisição
- ✅ Recursos externos

---

## 🚀 Como Começar de Verdade

### Opção 1: Rápido (5 min)
```bash
# Abra QUICK_START.md
cat QUICK_START.md

# Abra VS Code
# Invoque: @backend-agent crie uma API hello world
```

### Opção 2: Metódico (1-2 horas)
```bash
# Leia na ordem
cat README.md
cat docs/GUIA_COMPLETO.md
cat AGENTS.md
cat agents/backend-agent/.agent.md
cat agents/frontend-agent/.agent.md
cat agents/devops-agent/.agent.md
```

### Opção 3: Objetivo (30 min)
```bash
# Vá direto ao seu agent
cat agents/backend-agent/.agent.md
# Ou
cat agents/frontend-agent/.agent.md
# Ou
cat agents/devops-agent/.agent.md

# Invoque a skill que precisa
```

---

## 📞 Busca Rápida

**Preciso aprender...**

| Conceito | Arquivo |
|----------|---------|
| Spring Boot | docs/STACK_CONCEPTS.md#backend |
| Angular | docs/STACK_CONCEPTS.md#frontend |
| Docker | docs/STACK_CONCEPTS.md#devops |
| RxJS | docs/STACK_CONCEPTS.md#frontend |
| PostgreSQL | docs/STACK_CONCEPTS.md#databases |
| JWT | agents/backend-agent/.agent.md |
| Reactive Forms | agents/frontend-agent/.agent.md |
| CI/CD | agents/devops-agent/.agent.md |
| Padrões | copilot-instructions.md |
| Conventions | /memories/repo/workspace_conventions.md |

---

**Status**: ✅ Workspace pronto para uso  
**Versão**: 1.0  
**Criado**: 24/05/2026

---

**Próximo**: Abra VS Code e comece a usar os agents! 🚀
