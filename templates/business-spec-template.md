# Business Specification Template

**Feature**: [Nome da Feature]  
**Data**: [YYYY-MM-DD]  
**Status**: [Draft | In Review | Approved | Rejected]  
**Confidence**: [XX%]

---

## 1. Objetivo Executivo

[Descrição concisa do valor que a feature entrega]

---

## 2. Regras de Negócio

- [ ] Regra 1
- [ ] Regra 2
- [ ] Regra 3

---

## 3. Casos de Uso

### UC-1: [Nome do Caso de Uso]

**Ator**: [Quem faz]  
**Precondição**: [Estado inicial]  
**Fluxo Principal**:
1. Ator faz X
2. Sistema faz Y
3. Ator recebe Z

**Fluxo Alternativo**:
- Se Z não ocorrer, então...

**Pós-condição**: [Estado final]

---

## 4. Critérios de Aceite

```gherkin
Feature: [Nome]

Scenario: [Cenário 1]
  Given [contexto]
  When [ação]
  Then [resultado esperado]

Scenario: [Cenário 2]
  Given [contexto]
  When [ação]
  Then [resultado esperado]
```

---

## 5. Perguntas Respondidas

| ID | Pergunta | Resposta | Respondido por |
|----|----------|----------|-----------------|
| Q1 | ? | Resposta | Stakeholder |
| Q2 | ? | Resposta | Stakeholder |

---

## 6. Decisões Tomadas

| ID | Decisão | Rationale | ADR |
|----|---------|-----------|-----|
| D1 | Escolha X | Porque Y | ADR-XXX |

---

## 7. Riscos

| ID | Risco | Impacto | Mitigação | Proprietário |
|----|-------|---------|-----------|--------------|
| R1 | Risco X | Alto | Fazer Y | Pessoa |

---

## 8. Dependências

- [ ] Dep 1
- [ ] Dep 2

---

## 9. Aprovação

- [ ] PO
- [ ] Tech Lead
- [ ] Arquiteto

---

## Notas

[Anotações adicionais]
