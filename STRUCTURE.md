# 🏗️ Estrutura Completa do Workspace

Mapa visual de tudo que está disponível.

---

## 📂 Árvore de Pastas

```
workspace-agents/
│
├── 📄 GETTING-STARTED.md ⭐ START HERE (2 min)
├── 📄 PROMPTS-QUICK-REFERENCE.md (prompts prontos)
├── 📄 PROMPT-EXAMPLES.md (30+ exemplos)
├── 📄 INDEX-DOCS.md (navegação completa)
│
├── 📋 WORKFLOW-SDD.md (fluxo 8 passos)
├── 📋 README-SDD.md (quick start)
├── 📋 copilot-instructions.md (regras + Guard Rails)
├── 📋 README.md (overview geral)
│
├── 🤖 agents/
│   ├── discovery-agent/
│   │   ├── .agent.md (600+ linhas)
│   │   └── .instructions.md (comportamento)
│   ├── backend-agent/
│   │   ├── .agent.md (stack Spring Boot)
│   │   └── .instructions.md
│   ├── frontend-agent/
│   │   ├── .agent.md (stack Angular)
│   │   └── .instructions.md
│   ├── qa-agent/
│   │   ├── .agent.md (testes)
│   │   └── .instructions.md
│   └── architect-agent/
│       ├── .agent.md (ADRs)
│       └── .instructions.md
│
├── 📐 templates/
│   ├── business-spec-template.md
│   ├── technical-spec-template.md
│   ├── qa-spec-template.md
│   ├── release-spec-template.md
│   └── adr-template.md
│
├── 💾 state/
│   ├── progress.json (fase atual)
│   ├── open_questions.json (perguntas abertas)
│   ├── decisions.json (decisões tomadas)
│   ├── assumptions.json (assumptions)
│   └── context_summary.md (L1 context)
│
├── 📚 docs/
│   ├── GUIA_COMPLETO.md (português)
│   ├── STACK_CONCEPTS.md (Spring/Angular)
│   └── MULTI_PROJECT.md (múltiplos projetos)
│
└── 📁 projects/
    └── [seus projetos aqui]
```

---

## 📖 Documentação por Tipo

### 🚀 Começar Novo Projeto
```
1. GETTING-STARTED.md (2 min)
2. PROMPTS-QUICK-REFERENCE.md (copie prompt discovery)
3. Use: @discovery-agent
```

### 📚 Entender Tudo
```
1. WORKFLOW-SDD.md (fluxo completo)
2. INDEX-DOCS.md (mapa de docs)
3. README-SDD.md (quick start)
4. copilot-instructions.md (regras)
```

### 💬 Prompts & Exemplos
```
1. PROMPTS-QUICK-REFERENCE.md ⭐ (COMECE AQUI!)
   - Templates prontos
   - Anti-patterns
   - Atalhos

2. PROMPT-EXAMPLES.md (30+ exemplos)
   - Bom vs Ruim
   - Ciclo completo
   - Cada fase
```

### 🤖 Usar Agents
```
Arquivo: agents/[agent-name]/.agent.md
Leia: Comportamento esperado
Use: @[agent-name]
```

### 📝 Criar Specs
```
Arquivo: templates/[spec-type]-template.md
Preencha: Conforme template
Aprove: Com stakeholders relevantes
```

### 💾 Gerenciar Estado
```
State files: state/*.json
Consulte: Sempre no início
Atualize: Conforme progride
```

---

## 🎯 Arquivos Críticos

**SEMPRE começar lendo (em ordem):**

1. [GETTING-STARTED.md](GETTING-STARTED.md) - Setup inicial (2 min)
2. [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md) - Prompts prontos ⭐
3. [INDEX-DOCS.md](INDEX-DOCS.md) - Navegação completa
4. [copilot-instructions.md](copilot-instructions.md) - Guard Rails

**Se precisar aprofundar:**

5. [WORKFLOW-SDD.md](WORKFLOW-SDD.md) - Entender fluxo
6. [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) - Mais exemplos
7. [README-SDD.md](README-SDD.md) - Quick reference

---

## 🔄 Fluxo de Uso Típico

```
USER
  ↓
Lê: GETTING-STARTED.md (2 min)
  ↓
Abre: PROMPTS-QUICK-REFERENCE.md
  ↓
Copia: Um prompt (discovery, backend, etc)
  ↓
Usa: @agent-name [prompt]
  ↓
Consulta: state/progress.json (conforme avança)
  ↓
Referencia: PROMPT-EXAMPLES.md (se tiver dúvida)
  ↓
PROJETO PRONTO!
```

---

## 🎓 Exemplo de Uso Completo

### Dia 1: Discovery
```
1. Copie de PROMPTS-QUICK-REFERENCE.md:
   "Feature: X. Context: Y. Pode elicitar?"

2. Use: @discovery-agent

3. Recebi: Perguntas e feedback

4. Respondo: Com respostas estruturadas

5. Resultado: Business spec pronta
```

### Dia 2: Aprovação
```
1. Po e Tech Lead revisam spec

2. Aprovam: ✅

3. Confiança: > 90%
```

### Dia 3: Arquitetura
```
1. Copie de PROMPTS-QUICK-REFERENCE.md:
   "Questão: [...]. ADR?"

2. Use: @architect-agent

3. Resultado: ADRs criados, decisions.json atualizado
```

### Dias 4-5: Implementação
```
1. Backend:
   @backend-agent "Specs ✅. Implementar: [...]. Pode começar?"

2. Frontend:
   @frontend-agent "Backend ✅. Implementar: [...]. Pode começar?"

3. Código pronto com 80%+ tests
```

### Dia 6: QA
```
1. Use: @qa-agent
2. Validar: Funcionalidade, performance, security
3. Relatório: Tudo OK
```

### Dia 7: Release
```
1. Deploy em staging
2. Validação 24h
3. Deploy em produção
```

---

## 🛠️ Referência Rápida

| Preciso De | Arquivo |
|-----------|---------|
| Começar | [GETTING-STARTED.md](GETTING-STARTED.md) |
| Prompts prontos | [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md) ⭐ |
| Exemplos (30+) | [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md) |
| Entender fluxo | [WORKFLOW-SDD.md](WORKFLOW-SDD.md) |
| Navegar docs | [INDEX-DOCS.md](INDEX-DOCS.md) |
| Regras | [copilot-instructions.md](copilot-instructions.md) |
| Quick start | [README-SDD.md](README-SDD.md) |
| Overview | [README.md](README.md) |
| Template (spec) | [templates/](templates/) |
| Estado projeto | [state/progress.json](state/progress.json) |

---

## 🚫 Anti-Patterns (Não Faça!)

```
❌ Começar código sem spec
❌ Ignorar open_questions
❌ Mudar decisão sem ADR
❌ Implementar com <80% testes
❌ Não consultar state/progress.json
❌ Gerar specs sem discovery
❌ Rediscutir decisões já tomadas
```

**Ver mais em**: [PROMPTS-QUICK-REFERENCE.md - Anti-Patterns](PROMPTS-QUICK-REFERENCE.md#-anti-patterns-não-faça)

---

## 📊 Estatísticas

```
📄 Documentos: 13+
🤖 Agentes: 5
📐 Templates: 5
💾 State files: 4
📝 Prompts de exemplo: 30+
🛡️  Guard Rails: 3
```

---

## 🎯 Resumo

```
✅ 5 Agentes SDD-compliant
✅ Documentação completa
✅ Guard Rails implementados
✅ 30+ prompts de exemplo
✅ 5 templates prontos
✅ State management (L0→L3)
✅ Pronto para produção
```

---

## 🚀 Próximo Passo

👉 **Abra agora**: [GETTING-STARTED.md](GETTING-STARTED.md)

Ou se já sabe o que fazer:

👉 **Copie um prompt**: [PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md)

---

**Versão**: 2.0  
**Status**: ✅ Production-Ready  
**Última Atualização**: 2026-05-31
