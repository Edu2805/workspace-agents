# 📝 Exemplos de Prompts SDD - Guia Prático

**Versão**: 1.0  
**Última Atualização**: 2026-05-31

---

## 🎯 Como Comunicar com Os Agentes

Este documento mostra exemplos **reais** de prompts que funcionam bem com cada agente SDD.

---

## 🔍 Discovery Agent - Prompts Iniciais

### ✅ Bom: Requisito Vago (Ideal para Discovery)

```markdown
@discovery-agent

Precisamos de um sistema de dismissão de funcionário.

A empresa quer desligar pessoas de forma mais estruturada.
Atualmente fazem tudo manualmente em planilha.

Pode ajudar a definir como fazer isso?
```

**Por que funciona**: Vago propositalmente. Discovery vai fazer perguntas.

---

### ✅ Bom: Requisito com Contexto

```markdown
@discovery-agent

Feature: Workflow de aprovação de férias

Context:
- Empresa tem 500 funcionários
- Múltiplos departamentos
- Gestor aprova, RH valida, CEO aprova (se > 5 dias)

Questions to explore:
- Qual é o fluxo de aprovação?
- Quantos níveis de aprovação?
- Pode cancelar após aprovado?
- Integra com sistema de ponto?

Pode elicitar os requisitos?
```

**Por que funciona**: Dá contexto, mas deixa claro que precisa de discovery.

---

### ✅ Bom: Feedback Após Discovery

```markdown
@discovery-agent

Revi as perguntas que você fez sobre [Feature].

Respostas de [Stakeholder]:
- Pode recontratar: Sim, após 6 meses
- Integra payroll: Sim, bloqueia salário futuro
- Soft delete: Sim, auditar dados
- Eventos: Assíncronos (RabbitMQ)

Com essas respostas, qual é a confiança agora?
Pode gerar business spec draft?
```

**Por que funciona**: Fornece respostas, pede atualização de confiança e spec.

---

### ❌ Ruim: Ja Quer Código

```markdown
@discovery-agent

Cria um endpoint POST /dismiss para desligar funcionário
```

**Por que não funciona**: Pulou discovery! Deve ir para backend-agent após spec.

---

### ❌ Ruim: Ambíguo Sem Contexto

```markdown
@discovery-agent

Como fazer um sistema de funcionários melhor?
```

**Por que não funciona**: Muito vago. Precisa de requisito + contexto inicial.

---

## 📊 Business Spec - Prompts

### ✅ Bom: Pedir Review de Spec Draft

```markdown
@discovery-agent ou @po

Criei draft da business spec para "Dismissão de Funcionário":
specs/business/dismissal-workflow.md

Pode revisar?

Principalmente:
1. As regras de negócio fazem sentido?
2. Todos os critérios de aceite estão claros?
3. Falta alguma pergunta respondida?
4. Confiança deve ser 90% para passar para tech spec?
```

**Por que funciona**: Pede feedback específico, referencia arquivo.

---

### ✅ Bom: Aprovar Business Spec

```markdown
@po @tech-lead @architect

Business Spec está pronto: specs/business/dismissal-workflow.md

Checklist:
✅ Regras de negócio claras
✅ Casos de uso completos
✅ Critérios de aceite (BDD)
✅ Perguntas respondidas
✅ Riscos identificados
✅ Confiança: 88%

Vocês aprovam para próxima fase (technical spec)?
```

**Por que funciona**: Claro, referencia checklist, pede aprovação explícita.

---

## 🏗️ Technical Spec - Prompts

### ✅ Bom: Iniciar Technical Spec

```markdown
@architect-agent

Business spec aprovada: specs/business/dismissal-workflow.md

Preciso de:
1. Decisões arquiteturais (crie ADRs)
2. Technical spec com:
   - APIs REST
   - Database schema
   - Eventos RabbitMQ
   - Integrações
   - Security plan

Qual é a confiança técnica?
Pode iniciar?
```

**Por que funciona**: Referencia spec anterior, lista o que precisa.

---

### ✅ Bom: ADR para Decisão

```markdown
@architect-agent

Para feature de dismissão, preciso decidir:

Soft Delete vs Hard Delete?

Contexto:
- Auditoria precisa dos dados
- Pode recontratar
- Integra com payroll
- LGPD permite retenção 5 anos

Pode criar ADR-X-soft-delete.md?
Inclua alternativas + rationale + consequences
```

**Por que funciona**: Claro, dá contexto, pede ADR explícitamente.

---

### ✅ Bom: Revisar Technical Spec

```markdown
@tech-lead @architect

Technical spec concluído: specs/technical/dismissal-workflow.md

ADRs criados:
- ADR-001-soft-delete.md ✅
- ADR-002-async-events.md ✅
- ADR-003-jwt-auth.md ✅

Pode revisar?

Checklist:
- [ ] APIs estão claras?
- [ ] Database schema está correto?
- [ ] Eventos bem definidos?
- [ ] Security OK?
- [ ] Performance SLOs definidos?
```

**Por que funciona**: Referencia tudo, pede review estruturado.

---

## 🔧 Backend Agent - Prompts

### ✅ Bom: Começar Implementação

```markdown
@backend-agent

Specs aprovados:
- Business: specs/business/dismissal-workflow.md ✅
- Technical: specs/technical/dismissal-workflow.md ✅
- Design Review: ✅ Passou
- open_questions: [] ✅

Preciso implementar:

Backend:
1. Entity Employee (soft delete)
2. Service EmployeeDismissalService
3. API POST /api/v1/employees/{id}/dismiss
4. Migrations (Flyway)
5. Eventos RabbitMQ (EmployeeDismissedEvent)
6. Testes (JUnit5 + Testcontainers)

Conforme technical spec.

Pode começar?
```

**Por que funciona**: Mostra pré-requisitos atendidos, referencia tudo, claro.

---

### ✅ Bom: Validar Implementação

```markdown
@backend-agent

Implementação completa em branch feature/dismissal

Checklist:
- [ ] Entity + Service + API + Migrations
- [ ] 92% test coverage
- [ ] Testes passando (mvn test)
- [ ] Migrations testadas
- [ ] Logs estruturados
- [ ] Métricas adicionadas
- [ ] Security review OK

Pode revisar PR?
```

**Por que funciona**: Claro, pede validação específica.

---

### ❌ Ruim: Começar Sem Spec

```markdown
@backend-agent

Cria uma API para dismissão de funcionário
```

**Por que não funciona**: Sem specs aprovadas, sem pré-requisitos, vago.

---

## 🎨 Frontend Agent - Prompts

### ✅ Bom: Começar Componente

```markdown
@frontend-agent

Specs aprovados:
- Business: specs/business/dismissal-workflow.md ✅
- Technical: specs/technical/dismissal-workflow.md ✅
- Design Review: ✅ Passou
- Backend API: Completo ✅

Preciso implementar:

Frontend:
1. Service EmployeeDismissalService (chama POST /dismiss)
2. Componente ConfirmDismissalDialog
3. Integração com EmployeeListComponent
4. Testes (Jasmine)

Conforme technical spec (endpoints descritos).

Pode começar?
```

**Por que funciona**: Mostra tudo pronto, referencia spec, claro.

---

### ✅ Bom: Contrato com Backend

```markdown
@frontend-agent

Antes de começar, preciso confirmar contrato com backend:

Endpoint: POST /api/v1/employees/{id}/dismiss

Request:
```json
{
  "reason": "string",
  "dismissalType": "normal|layoff",
  "lastWorkingDay": "2026-06-30"
}
```

Response:
```json
{
  "id": "uuid",
  "status": "dismissed",
  "dismissalDate": "2026-06-30"
}
```

Isso bate com technical spec?
Pode implementar serviço + componente?
```

**Por que funciona**: Valida contrato, deixa claro o que espera.

---

## ✅ QA Agent - Prompts

### ✅ Bom: Começar Testes

```markdown
@qa-agent

Implementação pronta para QA:

Backend:
- Code: ✅ Completo (92% coverage)
- Testes unitários: ✅ Passando
- Code review: ✅ Aprovado

Frontend:
- Code: ✅ Completo (88% coverage)
- Testes unitários: ✅ Passando
- Code review: ✅ Aprovado

Preciso de:
1. Validar vs. Business Spec (critérios de aceite)
2. Testes de integração (frontend + backend)
3. Validar performance (SLOs em technical spec)
4. Security review
5. Relatório QA

Pode começar?
```

**Por que funciona**: Mostra pré-requisitos, lista o que precisa.

---

### ✅ Bom: Revisar Relatório QA

```markdown
@qa-lead

Relatório QA concluído: specs/qa/dismissal-workflow.md

Resumo:
- Funcionalidade: ✅ 100% dos critérios de aceite
- Cobertura: 92% (backend) + 88% (frontend)
- Performance: ✅ SLOs atingidos
- Security: ✅ Sem vulnerabilidades críticas
- Regressão: ✅ OK

Bugs encontrados: 0 críticos

Aprova para release?
```

**Por que funciona**: Claro, referencia arquivo, pede aprovação explícita.

---

### ❌ Ruim: Testar Sem Implementação

```markdown
@qa-agent

Testa a feature de dismissão
```

**Por que não funciona**: Sem implementação pronta, sem spec, vago.

---

## 🏗️ Architect Agent - Prompts

### ✅ Bom: Decisão Arquitetural

```markdown
@architect-agent

Para dismissão de funcionário, preciso decidir:

QUESTÃO: Síncrono vs. Assíncrono para eventos?

Context:
- Dismissão precisa notificar:
  - RH (email)
  - Payroll (bloquear salário)
  - System logs (auditoria)
- Latência aceitável: até 5 segundos
- Falhas em notificação: não devem bloquear dismissão

Alternativas:
A) Síncrono (tudo direto, falha bloqueia)
B) Assíncrono (RabbitMQ, retry automático)

Qual é melhor? Pode criar ADR?
```

**Por que funciona**: Claro, dá contexto, lista alternativas.

---

### ✅ Bom: Redecisão (Novo ADR)

```markdown
@architect-agent

Preciso reconsiderar decisão anterior:

QUESTÃO: PostgreSQL → Migrar para MongoDB?

Context:
- Projeto cresceu
- Queries getting complex
- Precisa de mais flexibilidade

Alternativas:
A) Continuar PostgreSQL (add denormalization)
B) Adicionar MongoDB (polyglot persistence)
C) Mudar completamente para MongoDB

Pode criar ADR-X-database-reconsideration.md?

Nota: Se aprovado, isso vai bloquear implementação de
outras features até migração estar pronta.
```

**Por que funciona**: Claro, admite que está reconsiderando, explica impacto.

---

### ✅ Bom: Consultar Decisão Já Tomada

```markdown
@architect-agent

Para feature X, estava pensando em usar RabbitMQ.

Vejo que em decisions.json já tem:
"messaging": "rabbitmq"

ADR: ADR-003-rabbitmq.md

Posso usar o mesmo padrão ou precisa de algo diferente?
```

**Por que funciona**: Verifica antes de rediscutir, respeita decisão.

---

### ❌ Ruim: Sem Contexto

```markdown
@architect-agent

Qual é melhor, PostgreSQL ou MongoDB?
```

**Por que não funciona**: Sem contexto. Sem alternativas. Sem impacto.

---

## 🔄 Ciclo Completo: Exemplo Real

### 1️⃣ Discovery (Dia 1)

```markdown
**PO/Cliente**:

@discovery-agent

Feature: "Automação de folha de pagamento"

Contexto:
- 500 funcionários
- Múltiplas filiais
- Folha é manual hoje (Excel)
- Integra com banco para TED

Pode elicitar os requisitos?
```

---

### 2️⃣ Discovery Faz Perguntas

```markdown
**discovery-agent output**:

Perguntas Críticas:

NEGÓCIO:
1. Qual é a frequência de folha? (mensal/quinzenal?)
2. Quem aprova antes de enviar banco?
3. Pode cancelar folha após gerada?

TÉCNICO:
4. Integra com qual sistema de banco?
5. Formato de TED: CNAB? API? SFTP?

IMPACTO:
6. Falha em TED: retenta automático ou manual?
7. Auditoria: quanto tempo manter dados?
```

---

### 3️⃣ PO Responde

```markdown
**PO**:

@discovery-agent

Respostas:

NEGÓCIO:
1. Mensal
2. Gerente de RH aprova, Diretor valida
3. Pode cancelar até 2h antes envio

TÉCNICO:
4. Banco do Brasil (API)
5. CNAB 240

IMPACTO:
6. Retenta 3x automático, depois aviso manual
7. 7 anos (fiscal)

Com essas respostas, qual é a confiança?
Pode gerar business spec?
```

---

### 4️⃣ Discovery Cria Spec

```markdown
**discovery-agent output**:

Confiança: 89% ✅

Business Spec criada: specs/business/payroll-automation.md

Contém:
- Regras de negócio
- Casos de uso
- Critérios de aceite (BDD)
- Perguntas respondidas
- Riscos

Pronto para design review (technical spec).
```

---

### 5️⃣ Tech Spec com ADRs

```markdown
**architect-agent + tech-lead**:

@architect-agent

Business spec aprovada.

Preciso decidir:
1. Quando enviar TED? (schedule job?)
2. Retry automático ou fila?
3. Qual DB para armazenar folhas geradas?

Pode criar ADRs?
```

---

### 6️⃣ Implementation

```markdown
**backend-agent**:

@backend-agent

Specs aprovados:
- Business: ✅
- Technical: ✅
- ADRs: ✅ 3 ADRs criados

Implementar:
1. Entity Payroll + PayrollLine
2. Service PayrollGenerationService
3. API POST /api/v1/payrolls/generate
4. Job scheduled (Quartz)
5. Integration com Banco do Brasil
6. Testes

Pode começar?
```

---

### 7️⃣ QA Valida

```markdown
**qa-agent**:

@qa-agent

Implementação pronta:
- Backend: ✅ 94% coverage
- Frontend: ✅ 90% coverage

Validar:
1. Critérios de aceite
2. Performance (gerar folha 500 pessoas < 30s)
3. Security (dados bancários protegidos?)
4. Retry logic funciona?

Relatório QA?
```

---

### 8️⃣ Release

```markdown
**release-manager**:

@qa-agent / @tech-lead

QA aprovado.

Release plan:
- Deploy staging: sexta-feira
- Validação 24h: sábado
- Deploy produção: segunda-feira 02:00 (fora horário)

Rollback plan: revert código + banco anterior

Tudo OK?
```

---

## 📋 Checklist de Prompts Bons

### Discovery Prompts ✅

- [ ] Tem contexto (quem, o quê, por quê)
- [ ] É vago propositalmente (deixa para discovery perguntar)
- [ ] Referencia stakeholders (PO, usuários, etc)
- [ ] Menciona constraints conhecidas
- [ ] Não pula direto para "como codificar"

### Spec Prompts ✅

- [ ] Referencia arquivo (specs/business/...)
- [ ] Pede review específico (não "tá bom?")
- [ ] Inclui checklist
- [ ] Menciona confiança/status
- [ ] Pede aprovação explícita

### Implementation Prompts ✅

- [ ] Mostra pré-requisitos atendidos (specs, open_questions)
- [ ] Referencia technical spec
- [ ] Lista tarefas claras
- [ ] Não ambíguo
- [ ] Pronto para action

### QA Prompts ✅

- [ ] Mostra código pronto (100% compilado, testes passando)
- [ ] Referencia specs
- [ ] Lista o que validar
- [ ] Pede relatório, não just "tá ok?"

### Architect Prompts ✅

- [ ] Descreve contexto/problema
- [ ] Lista alternativas
- [ ] Explica impacto
- [ ] Pede ADR ou consulta decisions.json
- [ ] Não redisc deliberadamente

---

## 🎯 Anti-Patterns (O Que NÃO Fazer)

| ❌ Ruim | ✅ Bom |
|--------|-------|
| "Cria um app de vendas" | "Feature: Cadastro de clientes. Context: [...]" |
| "Tira spec de ninguém" | "Business spec está em specs/business/X.md. Pode revisar?" |
| "Codifica sem spec" | "Specs aprovados. Backend implementa conforme technical spec" |
| "Testa qualquer coisa" | "QA valida contra critérios de aceite + SLOs + security" |
| "Muda arquitetura sem doc" | "ADR-X documenta decisão. Aprova?" |
| "Rediscute decisão" | "Vejo em decisions.json que usamos X. Usar mesmo padrão?" |

---

## 🚀 Template de Prompt Universal

Use isso como base:

```markdown
@agent-name

CONTEXTO:
[Descreva situação atual]

SPECS RELEVANTES:
- Business: [link ou status]
- Technical: [link ou status]
- [Outros: status]

PRÉ-REQUISITOS:
- [ ] Spec X aprovada
- [ ] open_questions: [número]
- [ ] Decisões: [referência]

TAREFA:
[O que precisa fazer]

ESPERADO:
[Qual é o output esperado]
```

---

## 📚 Quando Usar Cada Agent

| Situação | Agent | Prompt |
|----------|-------|--------|
| "Qual é o requisito de verdade?" | @discovery-agent | "Contexto: [...] Pode elicitar?" |
| "Qual é a melhor arquitetura?" | @architect-agent | "Context: [...] Alternativas: [...] ADR?" |
| "Implementa a API" | @backend-agent | "Specs: [...] Conforme technical spec: [...]" |
| "Implementa componente" | @frontend-agent | "Contrato: [...] Conforme specs: [...]" |
| "Valida tudo" | @qa-agent | "Implementação pronta: [...] Validar [...]" |

---

**Versão**: 1.0  
**Importante**: Prompts claros = resultados melhores. Use exemplos como referência!
