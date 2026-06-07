---
name: Prompt Engineering - Quick Reference
version: "1.0"
date: "7 Junho 2026"
---

# ⚡ Referência Rápida - Prompt Engineering

**Tempo de leitura**: 2 minutos

---

## 🎯 Qual Técnica Usar?

| Situação | Técnica | Agent | Exemplo |
|----------|---------|-------|---------|
| Exploração com múltiplas opções | **ToT** | Architect | "Qual arquitetura: Monolito vs Microserviços vs Serverless?" |
| Investigação ativa (discovery) | **Active Prompt** | Discovery | "Quais são as 5 perguntas críticas?" |
| Estruturação antes de detalhes | **SoT** | Backend/Frontend | "Skeleton: 6 seções, depois detalha cada" |
| Raciocínio linear passo-a-passo | **CoT** | Discovery, QA, DevOps | "Passo 1 → Passo 2 → Passo 3 → Conclusão" |
| Validação da própria resposta | **Self Correction** | Architect, QA, Code Review | "Revisei? Faltou algo? Precisa corrigir?" |
| Pensamento iterativo (tentativa+erro) | **ReAct** | DevOps, Discovery | "Tentei X, resultado foi Y, próximo tente Z" |
| Planejamento explícito antes | **Plan & Execute** | Backend, Frontend, DevOps | "Plano das 6 fases → Executa → Valida" |
| Metacognição profunda | **Reflections** | Architect, QA | "Minhas assunções são válidas? Há viés?" |
| Contexto estruturado | **Context Eng** | Todo agent | "Histórico → Presente → Futuro + Restrições" |

---

## 📊 Matriz Agentes × Técnicas

```
AGENT                PRIMÁRIA           SECUNDÁRIA              AVANÇADA
─────────────────────────────────────────────────────────────────────
Discovery            Active Prompt      Chain of Thought        ReAct
Architect            Tree of Thoughts   Self Correction         Reflections
Backend              Skeleton of Thought Chain of Thought        Plan & Execute
Frontend             Skeleton of Thought Chain of Thought        Plan & Execute
QA                   Chain of Thought    Self Correction         Reflections
DevOps               Plan & Execute      ReAct                   Chain of Thought
Code Review          Self Correction     Reflections             —
Novo Agent           Meta Prompt         —                       Plan & Execute
```

---

## 🚀 Fluxo: Do Zero ao Deploy

```
1. DISCOVERY (Active Prompt + CoT)
   Input:  "Quero um sistema de login"
   Output: SPEC-001 (confiança 85%) ✅

2. ARCHITECT (ToT + Self Correction)
   Input:  SPEC-001
   Output: ADR-001 (JWT) ✅

3. BACKEND + FRONTEND (SoT + CoT + Plan & Execute)
   Input:  ADR-001
   Output: Code (82% + 81% coverage) ✅

4. QA (CoT + Self Correction + Reflections)
   Input:  Code
   Output: ✅ Approved (zero críticos) ✅

5. DEVOPS (Plan & Execute + ReAct)
   Input:  QA ✅
   Output: 🚀 LIVE em produção ✅
```

---

## 💡 Template Ultra-Rápido

### Para Discovery
```
🔍 5 perguntas investigativas:
1. [Pergunta] → Por quê: [motivo]
2. [Pergunta] → Por quê: [motivo]
... (3 mais)

✅ Spec com confiança 80%+
```

### Para Architect
```
🌳 3+ opções com score:
├─ Opção A: Prós [X] / Contras [Y] → Score 8/10
├─ Opção B: Prós [X] / Contras [Y] → Score 7/10
└─ Opção C: Prós [X] / Contras [Y] → Score 9/10

✅ Recomendação: Opção C (score maior)
```

### Para Backend/Frontend
```
🦴 Skeleton (6 seções):
1. Setup
2. Domain/Services
3. Presentation
4. Integration
5. Tests (80%+)
6. Documentation

📝 Detalhe cada um com CoT
✅ Pronto para QA
```

### Para QA
```
🧠 CoT (5 passos):
Passo 1: Escopo
Passo 2: Coverage atual
Passo 3: Plano testes
Passo 4: Segurança
Passo 5: Performance

🔍 Self Correction (8 critérios)
✅ Aprovado ou feedback específico
```

### Para DevOps
```
📋 Plan (4 fases):
1. Pre-flight
2. Staging
3. Production
4. Post-deployment

✅ Execute cada fase
🚀 LIVE
```

---

## 📁 Onde Encontrar

| Arquivo | Conteúdo | Tamanho |
|---------|----------|--------|
| [PROMPT-ENGINEERING-TECHNIQUES.md](docs/PROMPT-ENGINEERING-TECHNIQUES.md) | Todas técnicas explicadas | 12 KB |
| [AGENT-PROMPTING-STRATEGY.md](docs/AGENT-PROMPTING-STRATEGY.md) | Integração completa | 15 KB |
| [META-PROMPT-NEW-AGENTS.md](docs/META-PROMPT-NEW-AGENTS.md) | Como criar novo agent | 10 KB |
| [agents/discovery-agent/.prompt.md](agents/discovery-agent/.prompt.md) | Discovery estruturado | 8 KB |
| [agents/architect-agent/.prompt.md](agents/architect-agent/.prompt.md) | Architect estruturado | 12 KB |
| [agents/backend-agent/.prompt.md](agents/backend-agent/.prompt.md) | Backend estruturado | 14 KB |
| [agents/frontend-agent/.prompt.md](agents/frontend-agent/.prompt.md) | Frontend estruturado | 14 KB |
| [agents/qa-agent/.prompt.md](agents/qa-agent/.prompt.md) | QA estruturada | 10 KB |
| [agents/devops-agent/.prompt.md](agents/devops-agent/.prompt.md) | DevOps estruturado | 16 KB |

---

## ✅ Meu Agente Tem Estrutura?

**Checklist Rápido**:

- [ ] `.prompt.md` existe?
- [ ] Técnicas explicitadas (primária, secundária, avançada)?
- [ ] Exemplos concretos inclusos (3+)?
- [ ] Template executável documentado?
- [ ] Integração SDD clara?
- [ ] Auto-validação (Self Correction) incluída?
- [ ] `.instructions.md` referencia `.prompt.md`?

Se não → Use [META-PROMPT-NEW-AGENTS.md](docs/META-PROMPT-NEW-AGENTS.md) para criar!

---

## 🎓 Aprenda Rápido

**5 minutos**: Leia esta Quick Reference (você está aqui!)  
**10 minutos**: Leia [AGENT-PROMPTING-STRATEGY.md](docs/AGENT-PROMPTING-STRATEGY.md)  
**15 minutos**: Explore um `.prompt.md` de seu interesse  
**30 minutos**: Execute feature completa (Discovery → DevOps)  

**Tempo Total**: ~1 hora para dominar

---

## 🆘 Troubleshooting

| Problema | Solução |
|----------|---------|
| "Meu agente gera resposta genérica" | Use **ToT** ou **Active Prompt** para exploração |
| "Código não passa QA" | Implementar **SoT** + **Plan & Execute** antes de coding |
| "Muitos bugs chegando em produção" | Reforçar **Self Correction** + **Reflections** em QA |
| "Não sei como integrar técnica X" | Ver `.prompt.md` do agente correspondente |
| "Quero criar novo agent" | Ler [META-PROMPT-NEW-AGENTS.md](docs/META-PROMPT-NEW-AGENTS.md) |

---

## 📞 Referências Rápidas

- **Técnica mais poderosa**: ToT (explora múltiplos caminhos)
- **Técnica mais rápida**: CoT (linear)
- **Técnica mais segura**: Plan & Execute (evita surpresas)
- **Técnica mais profunda**: Reflections (metacognição)
- **Técnica mais estruturada**: SoT (skeleton first)

---

**Versão**: 1.0  
**Status**: ✅ Ready  
**Leia depois**: PROMPT-ENGINEERING-TECHNIQUES.md (referência completa)
