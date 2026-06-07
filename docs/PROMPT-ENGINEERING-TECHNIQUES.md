# 🧠 Técnicas de Prompt Engineering - Referência Completa

**Versão**: 1.0  
**Data**: 7 Junho 2026  
**Objetivo**: Documentar e padronizar técnicas de prompt engineering por agent SDD

---

## 📚 Técnicas Fundamentais

### 1. **CoT (Chain of Thought)**
**O quê**: Pedir ao modelo que pense passo-a-passo antes de responder.

**Quando usar**: Quando há múltiplas etapas lógicas.

**Estrutura**:
```
Questão: [pergunta]

Pense passo-a-passo:
1. [primeiro passo]
2. [segundo passo]
3. [conclusão]

Resposta final:
```

**Exemplo Discovery**:
```
Pergunta: Quais são os requisitos para autenticação?

Pense passo-a-passo:
1. Qual o escopo? (login simples vs SSO vs federado?)
2. Quem são os usuários? (internos, externos, ambos?)
3. Que dados precisam ser protegidos?
4. Qual o nível de segurança necessário?

Resposta final: [spec clara e estruturada]
```

---

### 2. **ToT (Tree of Thoughts)**
**O quê**: Explorar múltiplos caminhos de raciocínio simultaneamente.

**Quando usar**: Decisões arquiteturais complexas com tradeoffs.

**Estrutura**:
```
Decisão: [o que decidir?]

Opção A: [alternativa 1]
├─ Prós: [vantagens]
├─ Contras: [desvantagens]
└─ Score: [0-10]

Opção B: [alternativa 2]
├─ Prós: [vantagens]
├─ Contras: [desvantagens]
└─ Score: [0-10]

Opção C: [alternativa 3]
├─ Prós: [vantagens]
├─ Contras: [desvantagens]
└─ Score: [0-10]

Recomendação: [opção + justificativa]
```

**Exemplo Architect**:
```
Decisão: Qual padrão de autenticação usar?

Opção A: JWT + Bearer Tokens
├─ Prós: Stateless, escalável, standard
├─ Contras: Token revocation é complexo
└─ Score: 9/10

Opção B: Session + Redis
├─ Prós: Revocation simples, controle fino
├─ Contras: Estado centralizado, menos escalável
└─ Score: 7/10

Opção C: Hybrid (JWT + Session para refresh)
├─ Prós: Melhor de ambos
├─ Contras: Complexidade aumenta
└─ Score: 8/10

Recomendação: Opção A (JWT) por escala superior
```

---

### 3. **SoT (Skeleton of Thought)**
**O quê**: Estrutura rígida primeiro, detalhar depois.

**Quando usar**: Problemas complexos que precisam decomposição.

**Estrutura**:
```
SKELETON (estrutura geral):
1. [categoria 1]
2. [categoria 2]
3. [categoria 3]

DETALHE (preencha cada):
1. [categoria 1]
   - Aspecto A: [...]
   - Aspecto B: [...]

2. [categoria 2]
   - Aspecto A: [...]
   - Aspecto B: [...]

etc.
```

**Exemplo Backend**:
```
SKELETON para implementar autenticação:
1. Setup inicial (dependências, config)
2. Camada de segurança (JWT, hashing)
3. Endpoints (login, refresh, validate)
4. Testes (unit + integration)

DETALHE:
1. Setup inicial
   - Maven dependencies (spring-security, jjwt)
   - application.yml (JWT_SECRET, expiration)

2. Camada de segurança
   - JwtTokenProvider (geração e validação)
   - SecurityConfig (chain de filtros)

... etc
```

---

### 4. **Self Correction**
**O quê**: Modelo revisa sua própria resposta em busca de erros.

**Quando usar**: Garantir qualidade antes de entregar.

**Estrutura**:
```
[Primeira resposta]

Agora revise sua resposta acima verificando:
☐ Precisão: Há erros fáticos?
☐ Completude: Faltam casos?
☐ Clareza: É compreensível?
☐ Coerência: Há contradições?

Correções:
[se houver erros, corrija]

Resposta final revisada:
[versão melhorada]
```

**Exemplo QA**:
```
[Primeira proposta de testes]

Revise os testes acima verificando:
☐ Cobertura: Testou casos de erro?
☐ Setup: Mock/fixtures estão corretos?
☐ Assertions: Está testando o certo?
☐ Isolarção: É independente de outros testes?

Correções: [ajustes]

Testes revisados: [versão final]
```

---

### 5. **ReAct (Reason + Act)**
**O quê**: Alternar entre raciocínio (Reason) e ação (Act).

**Quando usar**: Quando há múltiplas iterações ou refinamentos.

**Estrutura**:
```
Passo 1 - REASON: [análise]
         ACTION: [fazer X]
         OBSERVATION: [resultado]

Passo 2 - REASON: [baseado em step 1]
         ACTION: [fazer Y]
         OBSERVATION: [resultado]

Passo 3 - REASON: [conclusão]
         FINAL: [entrega]
```

**Exemplo Discovery com ReAct**:
```
Passo 1 - REASON: Preciso entender o escopo
         ACTION: Faço 5 perguntas sobre escopo
         OBSERVATION: Cliente clarificou 3 pontos

Passo 2 - REASON: Agora preciso validar tech constraints
         ACTION: Pergunto sobre stack existente
         OBSERVATION: Django + React, não pode mudar

Passo 3 - REASON: Posso agora especificar com confiança
         FINAL: Spec criada com 90% confiança
```

---

### 6. **Plan and Execute**
**O quê**: Criar plano explícito ANTES de executar (crítico para SDD).

**Quando usar**: Em toda tarefa estruturada.

**Estrutura**:
```
## PLAN (O que vou fazer)
1. Passo 1: [descrição]
2. Passo 2: [descrição]
3. Passo 3: [descrição]
...

## EXECUTE (Agora faço)
### Passo 1: [descrição]
[resultado]

### Passo 2: [descrição]
[resultado]

...

## VALIDATE
[Checklist confirmando cada passo]
```

**Exemplo SDD Feature Cycle**:
```
## PLAN
1. Discovery: Criar spec aprovada
2. Architecture: Definir decisões técnicas
3. Backend: Implementar API
4. Frontend: Implementar UI
5. QA: Validar tudo
6. Release: Deploy

## EXECUTE
### Passo 1: Discovery
[requer CoT + Active Prompt]
✅ Spec aprovada

### Passo 2: Architecture
[requer ToT]
✅ ADRs criados

... etc

## VALIDATE
✅ Cada fase concluída com sucesso
✅ Gates de qualidade passaram
```

---

### 7. **Reflections (Versão Avançada de Self Correction)**
**O quê**: Análise profunda da resposta com metacognição.

**Quando usar**: Para qualidade ultra-alta ou problemas críticos.

**Estrutura**:
```
REFLEXÃO INICIAL:
[expor premissas, assunções, vieses possíveis]

RESPOSTA:
[realizar trabalho]

REFLEXÃO CRÍTICA:
1. Premissas: Que assunções fiz? Válidas?
2. Viés: Fiz escolhas óbvias demais?
3. Alternativas: Poderia ter abordado de outro jeito?
4. Limites: Qual é o escopo real?
5. Impacto: Como isso afeta o resto?

RESPOSTA REFINADA:
[versão considerando reflexão]
```

**Exemplo Architect com Reflections**:
```
REFLEXÃO INICIAL:
- Assumo que escala é crítica
- Assumo que o time conhece Kubernetes
- Assumo que segurança é prioridade máxima

RESPOSTA:
[proposta arquitetura microserviços]

REFLEXÃO CRÍTICA:
1. Premissas: Validei escala real? E se for 10x menor?
2. Viés: Proposição microserviços é modismo?
3. Alternativas: Monolito escalável seria melhor?
4. Limites: Qual é o team-size?
5. Impacto: Aumentaria 3x complexidade operacional

RESPOSTA REFINADA:
[arquitetura ajustada, mais equilibrada]
```

---

### 8. **Active Prompt**
**O quê**: Modelo é ativo na coleta de informações, não reativo.

**Quando usar**: Fases de exploração (Discovery).

**Estrutura**:
```
Você é investigador. Não diga "preciso de mais info".
Em vez disso, PERGUNTE EXPLICITAMENTE.

Quando receber requisito vago:
1. Não assumir
2. Perguntar (5 perguntas + por quê cada uma)
3. Interpretar respostas
4. Perguntar de novo se necessário
5. Só depois responder

Formato:
"Preciso esclarecer 5 pontos para criar spec confiável:

1. [Pergunta específica]
   Por quê: [por que preciso saber isso]

2. [Pergunta específica]
   Por quê: [por que preciso saber isso]

...

5. [Pergunta específica]
   Por quê: [por que preciso saber isso]"
```

**Exemplo Discovery**:
```
"Você mencionou 'app de vendas'. Preciso esclarecer:

1. Qual é o volume esperado de transações/dia?
   Por quê: Define arquitetura de DB e cache

2. Os vendedores estão geograficamente distribuídos?
   Por quê: Define requisitos de latência e sync

3. Integra com outros sistemas (ERP, CRM)?
   Por quê: Define necessidade de APIs/webhooks

4. Qual é o SLA necessário (99%, 99.9%)?
   Por quê: Define estratégia de redundância

5. Há competidores? Como este será diferente?
   Por quê: Define prioridades de features"
```

---

### 9. **Context Engineering**
**O quê**: Estruturar contexto de forma ótima para o modelo.

**Quando usar**: Sempre, especialmente em conversas longas.

**Técnicas**:
```
1. CONTEXTO HIERÁRQUICO
   Máximo detalhe → Máximo resumo
   
   Exemplo:
   - Line level detail (código específico)
   - File level context (arquivos relacionados)
   - Project level view (arquitetura geral)
   - Business level (objetivos, constraints)

2. CONTEXTO TEMPORAL
   Do passado → Presente → Futuro
   
   Exemplo:
   - O que foi feito (decisões prévias)
   - O que estamos fazendo (contexto atual)
   - O que virá (próximos passos)

3. CONTEXTO DE AUDIÊNCIA
   Quem vai usar isto?
   
   Exemplo:
   - Para dev: código, padrões
   - Para arquiteto: trade-offs, decisions
   - Para PO: impacto business, riscos

4. CONTEXTO EXPLÍCITO DE RESTRIÇÕES
   O que NÃO pode fazer?
   
   Exemplo:
   - "Sem usar framework X"
   - "Sem mudar DB existente"
   - "Sem contato com API Y"
```

**Exemplo em .prompt.md**:
```
## CONTEXTO

### Histórico
- Decisão anterior (ADR-001): Usar JWT
- Constrain anterior: Sem mudança de auth até Q3

### Presente
- Implementando: Autenticação admin
- Stack: Spring Boot 3.1 + PostgreSQL

### Futuro
- Q3: Migração para OAuth2
- Implicação: Design deve ser compatível

### Restrições Explícitas
- ❌ Não mudar autenticação de usuários normais
- ❌ Não reintroduzir dependências antigas
- ✅ Pode adicionar nova camada de auth admin
```

---

## 🎯 Matriz de Aplicação por Agent

| Agent | Técnica Primária | Técnica Secundária | Avançada |
|-------|------------------|--------------------|----------|
| **Discovery** | Active Prompt | CoT | ReAct |
| **Architect** | ToT | Self Correction | Reflections |
| **Backend** | SoT | CoT | Plan & Execute |
| **Frontend** | SoT | CoT | Plan & Execute |
| **QA** | CoT | Self Correction | Reflections |
| **DevOps** | Plan & Execute | CoT | ReAct |
| **Code Review** | Self Correction | Reflections | - |
| **Novo Agente** | Meta Prompt | - | Plan & Execute |

---

## 📋 Meta Prompt (Para Criar Novos Agentes)

**O quê**: Prompt que gera prompts.

**Quando usar**: Ao criar novo agent ou skill.

**Estrutura**:
```
Você é um Meta-Prompt Designer.

Sua tarefa é criar um sistema de prompts para um novo agente: [nome-agente]

Informações do novo agente:
- Objetivo: [o que faz]
- Contexto: [quando é chamado]
- Output esperado: [o que entrega]
- Constraints: [o que NÃO pode fazer]
- Success criteria: [como medir sucesso]

Crie:
1. Prompt de entrada (setup)
2. Estrutura de raciocínio (CoT/ToT/SoT/etc)
3. Validação de saída (self correction)
4. Exemplos (2-3 casos reais)
5. Fallbacks (o que fazer se falhar)

Formato: Markdown estruturado, pronto para usar.
```

---

## 🔄 Fluxo SDD com Prompt Engineering

```
DISCOVERY (Active Prompt + CoT)
├─ Perguntas ativas
├─ Raciocínio passo-a-passo
└─ Spec aprovada

    ↓

ARCHITECTURE (ToT + Self Correction)
├─ Explora múltiplas opções
├─ Valida trade-offs
└─ ADRs aprovados

    ↓

BACKEND + FRONTEND (SoT + CoT)
├─ Estrutura definida
├─ Detalha implementação
└─ Code revisado

    ↓

QA (CoT + Self Correction)
├─ Raciocina sobre cobertura
├─ Revisa testes
└─ Tudo validado

    ↓

DEVOPS (Plan & Execute + ReAct)
├─ Plano de deployment
├─ Executa com iterações
└─ Live em produção
```

---

## ✅ Checklist por Agent

### Discovery
- [ ] Usando Active Prompt (perguntas explícitas)
- [ ] Usando CoT (passo-a-passo)
- [ ] Não gerando código
- [ ] Confiança documentada

### Architect
- [ ] Usando ToT (múltiplas opções)
- [ ] Usando Self Correction (revisão crítica)
- [ ] Criando ADRs
- [ ] Documentando tradeoffs

### Backend/Frontend
- [ ] Usando SoT (estrutura clara)
- [ ] Usando CoT (passos de implementação)
- [ ] Respeitando spec aprovada
- [ ] Testes inclusos

### QA
- [ ] Usando CoT (raciocínio sobre testes)
- [ ] Usando Self Correction (revisão)
- [ ] Validando cobertura
- [ ] BDD + security

### DevOps
- [ ] Usando Plan & Execute (plano explícito)
- [ ] Usando ReAct (iterações se necessário)
- [ ] Documentando deploy
- [ ] Monitoramento setup

---

## 📚 Referências Adicionais

- OpenAI Chain of Thought: https://arxiv.org/abs/2201.11903
- Tree of Thoughts: https://arxiv.org/abs/2305.10601
- ReAct: https://arxiv.org/abs/2210.03629
- Self Correction: https://arxiv.org/abs/2211.05110
- Skeleton of Thought: https://arxiv.org/abs/2307.15337

---

**Versionamento**: 1.0 (7 Junho 2026)  
**Mantenedor**: SDD Team  
**Status**: ✅ Production Ready
