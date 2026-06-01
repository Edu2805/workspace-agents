# 🚀 Getting Started (2 minutos)

**Você está aqui?** Leia isto e comece agora.

---

## ⚡ Comece em 3 Passos

### Passo 1: Abra o arquivo de prompts
```
Arquivo: PROMPTS-QUICK-REFERENCE.md
Tempo: 2 minutos
```

### Passo 2: Copie um prompt
Procure pela seção **Discovery Agent** e copie este prompt:

```markdown
@discovery-agent

Feature: [NOME DA SUA FEATURE]

Context:
- [Contexto de negócio]
- [Quem usa isso]
- [Por que precisa]

Pode elicitar os requisitos?
```

### Passo 3: Use com um agent
```
Cole o prompt acima
Substitua [NOME DA SUA FEATURE] pelo seu projeto
Envie!
```

---

## 📚 Próximos Passos

Se precisar entender mais:

- **Workflow completo**: [WORKFLOW-SDD.md](WORKFLOW-SDD.md)
- **Mais exemplos**: [PROMPT-EXAMPLES.md](PROMPT-EXAMPLES.md)
- **Mapa completo**: [INDEX-DOCS.md](INDEX-DOCS.md)
- **Regras críticas**: [copilot-instructions.md](copilot-instructions.md)

---

## ✅ Entendi, e depois?

Após a resposta do discovery-agent, siga este ciclo:

```
1. Discovery Agent → entender requisitos
   ↓
2. Approval (PO) → aprovar business spec
   ↓
3. Architect Agent → criar decisões (ADRs)
   ↓
4. Backend Agent → implementar API
   ↓
5. Frontend Agent → implementar UI
   ↓
6. QA Agent → validar tudo
   ↓
7. Release → deploy em produção
```

---

## 🚫 Guard Rails (Não Ignore!)

```
1️⃣  SEM BUSINESS SPEC = SEM CÓDIGO
2️⃣  Perguntas abertas = BLOQUEADO
3️⃣  Mudança arquitetural = ADR OBRIGATÓRIA
```

---

## 🎯 TL;DR

1. Abra: **PROMPTS-QUICK-REFERENCE.md**
2. Copie prompt de **discovery**
3. Use: **@discovery-agent**
4. Siga o workflow

---

**Pronto?** [→ PROMPTS-QUICK-REFERENCE.md](PROMPTS-QUICK-REFERENCE.md)
