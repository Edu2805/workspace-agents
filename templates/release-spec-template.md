# Release Specification Template

**Feature**: [Nome da Feature]  
**Versão**: [X.Y.Z]  
**Data de Release**: [YYYY-MM-DD]  
**Release Manager**: [Nome]

---

## 1. Escopo da Release

[O que está sendo entregue]

---

## 2. Checklist Pré-Release

- [ ] Business Spec aprovada
- [ ] Technical Spec aprovada
- [ ] Code Review 100%
- [ ] Testes QA passando
- [ ] Documentação atualizada
- [ ] Performance SLOs validados
- [ ] Security review completado
- [ ] Database migrations testadas
- [ ] Rollback plan documentado e testado
- [ ] Runbook criado

---

## 3. Plano de Deployment

### Ambiente

| Ambiente | Data | Hora | Owner |
|----------|------|------|-------|
| Staging | [Data] | [Hora] | [Pessoa] |
| Produção | [Data] | [Hora] | [Pessoa] |

### Estratégia

- [ ] Blue-Green
- [ ] Canary
- [ ] Progressive Rollout
- [ ] Feature Flags

### Passos

1. [Passo 1]
2. [Passo 2]
3. [Verificação]

---

## 4. Monitoramento Pós-Release

### Métricas Críticas

| Métrica | Baseline | Alerta |
|---------|----------|--------|
| Error Rate | < 0.1% | > 0.5% |
| Latência P99 | < 200ms | > 500ms |

### Alertas Configurados

- [ ] Error rate
- [ ] Latência
- [ ] Database
- [ ] Message queue

---

## 5. Runbook

### Comandos de Verificação

```bash
# Health check
curl https://api.example.com/health

# Logs
kubectl logs -f deployment/api
```

### Rollback Automático

[Critério para rollback automático]

### Rollback Manual

```bash
# Passo 1
# Passo 2
# Verificação
```

---

## 6. Comunicação

- [ ] Notificação ao time
- [ ] Comunicado ao suporte
- [ ] Status page atualizado
- [ ] Clientes informados

---

## 7. Pós-Release (24h)

- [ ] Métricas estáveis
- [ ] Nenhum erro crítico
- [ ] Rollback reversado (se necessário)
- [ ] Retrospectiva agendada

---

## Aprovação

- [ ] Tech Lead
- [ ] Release Manager
- [ ] PO
- [ ] Operations

---

## Notas

[Anotações importantes]
