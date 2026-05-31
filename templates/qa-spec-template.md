# QA Specification Template

**Feature**: [Nome da Feature]  
**Data**: [YYYY-MM-DD]  
**QA Lead**: [Nome]

---

## 1. Estratégia de Teste

[Abordagem geral de testes]

---

## 2. Matriz de Testes

### Testes Unitários

| Unidade | Cenários | Cobertura |
|---------|----------|-----------|
| Service X | 5 | 85% |
| Repository Y | 3 | 90% |

---

## 3. Testes de Integração

### Integração de Componentes

```
API → Database
API → Message Queue
API → External Service
```

### Casos de Teste

| ID | Descrição | Precondição | Esperado | Resultado |
|----|-----------|-------------|----------|-----------|
| IT-1 | [Cenário] | [Setup] | [O quê] | [ ] |

---

## 4. Testes de Aceitação (BDD)

```gherkin
Feature: [Nome]

Scenario: Fluxo Feliz
  Given [setup]
  When [ação]
  Then [resultado]

Scenario: Erro Esperado
  Given [setup]
  When [ação inválida]
  Then [erro esperado]
```

---

## 5. Testes de Performance

| Teste | Target | Threshold | Status |
|-------|--------|-----------|--------|
| Load 100 users | P99 < 200ms | [ ] Pass |
| Throughput | 1000 req/s | [ ] Pass |

---

## 6. Testes de Segurança

- [ ] SQL Injection
- [ ] XSS
- [ ] CSRF
- [ ] Authentication bypass
- [ ] Authorization bypass

---

## 7. Testes de Regressão

[Casos que precisam ser validados em release]

---

## 8. Plano de Rollback

[Testes pós-rollback]

---

## 9. Cobertura

- Unitária: [XX%]
- Integração: [XX%]
- E2E: [Cenários críticos]

---

## Aprovação

- [ ] QA Lead
- [ ] Tech Lead
