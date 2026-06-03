# 🚦 ROUTER-GUIDE - Guia Prático de Roteamento

**Versão**: 2.0  
**Data**: 2 de junho de 2026  
**Propósito**: Exemplos práticos de como o router automático funciona

---

## 📊 Diagrama: Fluxo de Roteamento

```
┌─────────────────────────────────────────────────────────┐
│  TAREFA / REQUISIÇÃO DO USUÁRIO                         │
└────────────────────────┬────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│  ROUTER INTELIGENTE                                     │
│  Identifica: Fase, contexto, pré-requisitos             │
└────────────────────────┬────────────────────────────────┘
                         ↓
        ┌────────────────┼────────────────┐
        ↓                ↓                ↓
   Discovery       Architecture      Implementation
   (Sonnet)        (Sonnet)          (Backend/Frontend)
        ↓                ↓                ↓
     [Q&A]           [ADRs]         (Haiku: Code)
        ↓                ↓                ↓
   Confidence       Decisions         Code + Tests
   > 80%?           + ADRs?           + Coverage?
        ↓                ↓                ↓
    Business Spec   Technical Spec    QA Ready
```

---

## 🔄 4 Ciclos de Roteamento Práticos

### Ciclo 1: Feature Nova (0 → Delivery)

#### Dia 1: Discovery (Router + Sonnet)

```
Entrada:
┌──────────────────────────────────────────┐
│ @router-agent discovery                  │
│                                          │
│ Feature: Sistema de Reembolso            │
│ Context: RH com 300 funcionários         │
│          ~50 reembolsos/mês              │
│          Hoje é tudo manual              │
│                                          │
│ Pode elicitar requisitos?                │
└──────────────────────────────────────────┘

Router Detecta:
  ✅ Fase: discovery
  ✅ Agente: discovery-agent
  ✅ Modelo: claude-sonnet
  ✅ Check: Sonnet disponível? SIM

Executa com Sonnet:
  1. Faz 12 perguntas estruturadas
  2. Você responde
  3. Calculas confiança: 78%
  4. ⚠️ "Confiança < 80%. Continue respondendo"
  
  5. Faz mais 5 perguntas
  6. Você responde
  7. Calcula confiança: 87%
  8. ✅ "Confiança alcançada!"

Output:
  📄 Business Spec gerada (12 páginas)
  📊 state/progress.json atualizado
  📝 state/open_questions.json = []
```

---

#### Dia 2: Architecture (Router + Sonnet)

```
Entrada:
┌──────────────────────────────────────────┐
│ @router-agent architecture               │
│                                          │
│ Feature: Sistema de Reembolso            │
│ Business Spec: ✅ Aprovada               │
│                                          │
│ ADRs necessários:                        │
│ - Como armazenar comprovantes?           │
│ - Como integrar com contador?            │
│ - Como notificar funcionário?            │
│                                          │
│ Pode criar?                              │
└──────────────────────────────────────────┘

Router Detecta:
  ✅ Fase: architecture
  ✅ Agente: architect-agent
  ✅ Modelo: claude-sonnet
  ✅ Check: Business spec? SIM (validado)

Executa com Sonnet:
  1. Analisa 3 ADRs necessárias
  
  ADR-1: Armazenamento de Comprovantes
    - Context: 50 reembolsos/mês, 2-5 arquivos cada
    - Options:
      A) S3 (AWS) - Escalável, mas depende cloud
      B) Servidor NAS - On-premise, seguro
      C) SharePoint - Integração Office
    - Decision: S3 (escalável, seguro, integração fácil)
    - Consequences: Custo ~$5/mês, GDPR compliant
  
  ADR-2: Integração Contador
    - Context: Contador usa software X
    - Options:
      A) API fornecedor
      B) EDI/X12
      C) Import manual Excel
    - Decision: API fornecedor (melhor integração)
    - Consequences: Contrato com vendor, 30 dias setup
  
  ADR-3: Notificações
    - Context: Funcionário precisa saber status
    - Options:
      A) Email + SMS
      B) Push notification
      C) Portal web
    - Decision: Email + Portal (custo-benefício)
    - Consequences: Menos imediato que SMS

Output:
  📄 ADR-1, ADR-2, ADR-3 documentadas
  📊 state/decisions.json atualizado
  ✅ Design Review ready
```

---

#### Dia 3: Backend Implementation (Router + Haiku)

```
Entrada:
┌──────────────────────────────────────────┐
│ @router-agent backend                    │
│                                          │
│ Feature: Sistema de Reembolso            │
│ Business Spec: ✅                        │
│ Technical Spec: ✅                       │
│ ADRs: ✅ (S3, API Counter, Email)        │
│ open_questions: 0                        │
│                                          │
│ Implementar:                             │
│ 1. Entity Reembolso + Item               │
│ 2. S3 Service                            │
│ 3. Email Service                         │
│ 4. APIs (POST, GET, PATCH)               │
│ 5. Testes (80%+)                         │
│                                          │
│ Pode começar?                            │
└──────────────────────────────────────────┘

Router Detecta:
  ✅ Fase: backend-implementation
  ✅ Agente: backend-agent
  ✅ Modelo: claude-haiku (suficiente)
  ✅ Check: Haiku disponível? SIM

Executa com Haiku:
  1. Valida pré-requisitos
     ✅ Business spec? SIM
     ✅ Technical spec? SIM
     ✅ ADRs? SIM (3)
     ✅ open_questions? 0
     ✅ Pode começar!
  
  2. Gera estrutura Spring Boot
     📁 entities/Reembolso.java
     📁 repositories/ReembolsoRepository.java
     📁 services/ReembolsoService.java
     📁 services/S3Service.java
     📁 services/EmailService.java
     📁 controllers/ReembolsoController.java
  
  3. Implementa APIs
     POST /api/v1/reembolsos (criar)
     GET /api/v1/reembolsos (listar)
     GET /api/v1/reembolsos/{id} (detalhe)
     PATCH /api/v1/reembolsos/{id}/status (aprovar/rejeitar)
  
  4. Escreve testes
     ✅ ReembolsoServiceTest (12 cenários)
     ✅ S3ServiceTest (5 cenários)
     ✅ EmailServiceTest (3 cenários)
     ✅ ReembolsoControllerTest (8 cenários)
     Coverage: 84% ✅

Output:
  📦 Backend pronto + testes
  📊 state/progress.json atualizado
  ✅ Code review ready
```

---

#### Dia 4: Frontend Implementation (Router + Haiku)

```
Entrada:
┌──────────────────────────────────────────┐
│ @router-agent frontend                   │
│                                          │
│ Backend: ✅ Pronto                       │
│ APIs validadas                           │
│                                          │
│ Implementar:                             │
│ 1. Service ReembolsoService (HttpClient) │
│ 2. Component ListaReembolsos             │
│ 3. Form CriarReembolso                   │
│ 4. Component DetalhesReembolso           │
│ 5. Testes (80%+)                         │
│                                          │
│ Pode começar?                            │
└──────────────────────────────────────────┘

Router Detecta:
  ✅ Fase: frontend-implementation
  ✅ Agente: frontend-agent
  ✅ Modelo: claude-haiku
  ✅ Check: Backend pronto? SIM

Executa com Haiku:
  1. Gera estrutura Angular
     📁 services/reembolso.service.ts
     📁 components/lista/lista.component.ts
     📁 components/criar/criar.component.ts
     📁 components/detalhe/detalhe.component.ts
  
  2. Implementa componentes
     ✅ ListaReembolsos (table, filtro, paginação)
     ✅ CriarReembolso (form reativo, upload arquivo)
     ✅ DetalhesReembolso (exibir + editar status)
  
  3. Escreve testes
     ✅ ReembolsoService.spec (6 cenários)
     ✅ ListaComponent.spec (8 cenários)
     ✅ FormComponent.spec (10 cenários)
     Coverage: 82% ✅

Output:
  💻 Frontend pronto + testes
  📊 state/progress.json atualizado
  ✅ Code review ready
```

---

#### Dia 5: QA (Router + Haiku)

```
Entrada:
┌──────────────────────────────────────────┐
│ @router-agent qa                         │
│                                          │
│ Backend: ✅ Code reviewed                │
│ Frontend: ✅ Code reviewed               │
│                                          │
│ Validar:                                 │
│ - Funcionalidade (BDD)                   │
│ - Performance (< 500ms)                  │
│ - Security (OWASP)                       │
│ - Coverage (80%+)                        │
│                                          │
│ Pronto?                                  │
└──────────────────────────────────────────┘

Router Detecta:
  ✅ Fase: qa
  ✅ Agente: qa-agent
  ✅ Modelo: claude-haiku

Executa com Haiku:
  1. Valida cobertura de testes
     ✅ Backend: 84%
     ✅ Frontend: 82%
     ✅ Média: 83% (OK, >= 80%)
  
  2. BDD Scenarios (Cucumber)
     Scenario: Usuário cria reembolso
       Given: Usuário logado
       When: Preenche form + anexa arquivo
       Then: Reembolso criado com status "Aguardando Análise"
       And: Email enviado para gerente
     
     [+5 cenários BDD]
  
  3. Performance Test
     ✅ GET /reembolsos: 120ms (OK, < 500ms)
     ✅ POST /reembolsos: 250ms (OK)
     ✅ PATCH /reembolsos/{id}/status: 180ms (OK)
  
  4. Security Scan
     ✅ SQL Injection: OK (parameterized queries)
     ✅ CSRF: OK (tokens)
     ✅ XSS: OK (sanitized)
     ✅ Auth: OK (JWT, role-based)

Output:
  ✅ QA Approved
  📊 Relatório de testes
  ✅ Ready for release
```

---

#### Dia 6: Release (Router + Haiku)

```
Entrada:
┌──────────────────────────────────────────┐
│ @router-agent release                    │
│                                          │
│ QA: ✅ Aprovado                          │
│ All tests: ✅ Passing                    │
│                                          │
│ Deploy:                                  │
│ - Staging: Smoke tests                   │
│ - Production: Azure AppService           │
│ - Monitoring: Application Insights       │
│                                          │
│ Pode fazer release?                      │
└──────────────────────────────────────────┘

Router Detecta:
  ✅ Fase: release
  ✅ Agente: devops-agent
  ✅ Modelo: claude-haiku

Executa com Haiku:
  1. Prepara Deployment
     ✅ Docker image build
     ✅ Docker Compose (local testing)
     ✅ GitHub Actions workflow
  
  2. Deploy Staging
     ✅ Smoke tests: PASS
     ✅ Health checks: OK
     ✅ DB migrations: OK
  
  3. Deploy Production
     ✅ Backup DB: OK
     ✅ Deploy new version: OK
     ✅ Health checks: OK
     ✅ Monitoring alerts: OK
  
  4. Monitoring
     ✅ Application Insights: 0 errors (24h)
     ✅ CPU: 15-20% normal
     ✅ Memory: OK
     ✅ Response time: < 500ms

Output:
  ✅ Feature em Produção
  📊 Monitoring ativo
  🎉 Sucesso!
```

---

## 💡 Caso: Fallback em Ação

```
Cenário: Sonnet indisponível durante Discovery

┌──────────────────┐
│ @router-agent    │
│ discovery        │
└────────┬─────────┘
         ↓
Router tenta Sonnet
         ↓
❌ Sonnet UNAVAILABLE
         ↓
✅ Fallback Ativado
         ↓
Usa Haiku em vez
         ↓
Executa com Haiku
  ⚠️ Qualidade: 75% de Sonnet
  ⚠️ Confiança calculada: 72% (vs 85% esperado)
         ↓
Continua Q&A
         ↓
Confiança sobe: 84% ✅
         ↓
Business Spec gerada
         ↓
📊 Métrica: fallback_activation_rate++
```

---

## 🎯 Regras de Roteamento Automático

```
IF (nova tarefa recebida)
   1. Carregar: state/progress.json
   2. Identificar: FASE do projeto
   3. Selecionar: Agente apropriado (tabela acima)
   4. Carregar: agents/[agente]/model.json
   5. Verificar: Modelo preferido disponível?
      IF (SIM)
         ✅ Usar modelo preferido
      ELSE
         ✅ Usar fallbackModel (Haiku)
      END IF
   6. Validar: Pré-requisitos da fase
      IF (OK)
         ✅ EXECUTAR
      ELSE
         ❌ BLOQUEADO (retornar msg de erro)
      END IF
END IF
```

---

## 📊 Matriz de Decisão Rápida

| Pergunta | Resposta | Ação |
|----------|----------|------|
| Requisito vago/novo? | SIM | → discovery-agent (Sonnet) |
| Precisa decidir arquitetura? | SIM | → architect-agent (Sonnet) |
| Tem spec aprovada? | NÃO | → BLOQUEADO, volte para discovery |
| Precisa implementar? | SIM | → backend/frontend-agent (Haiku) |
| Precisa validar/testar? | SIM | → qa-agent (Haiku) |
| Pronto para produção? | SIM | → devops-agent (Haiku) |

---

## 🚀 Próximos Passos

1. **Entender**: Leia [MODEL-ROUTING.md](MODEL-ROUTING.md)
2. **Usar**: Copie um prompt de exemplo acima
3. **Adaptar**: Customize para seu projeto
4. **Monitorar**: Verifique `state/progress.json`

---

**Versão**: 2.0  
**Atualizado**: 2 de junho de 2026
