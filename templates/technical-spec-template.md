# Technical Specification Template

**Feature**: [Nome da Feature]  
**Data**: [YYYY-MM-DD]  
**Status**: [Draft | In Review | Approved]  
**Tech Lead**: [Nome]

---

## 1. Visão Técnica

[Descrição da solução técnica]

---

## 2. Arquitetura

### Diagrama C4

[ASCII ou referência para diagrama]

### Componentes

| Componente | Responsabilidade | Stack |
|------------|------------------|-------|
| API | [O quê] | [Stack] |
| Database | [O quê] | [Stack] |
| Service | [O quê] | [Stack] |

---

## 3. Endpoints/APIs

### POST /resource

```http
POST /api/v1/resource
Content-Type: application/json
Authorization: Bearer {token}

{
  "field": "value"
}

200 OK
{
  "id": "uuid",
  "field": "value"
}
```

### GET /resource/{id}

[Especificação]

---

## 4. Banco de Dados

### Schema

```sql
CREATE TABLE resource (
  id UUID PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Migrations

[Arquivo de migração referência]

---

## 5. Eventos

### Events Publicados

| Evento | Schema | Consumer |
|--------|--------|----------|
| ResourceCreated | [schema] | [Quem consome] |

### Events Consumidos

| Evento | Origem | Ação |
|--------|--------|------|
| UserCreated | Auth Service | [O quê fazer] |

---

## 6. Integrações

| Sistema | Endpoint | Tipo | Retry |
|---------|----------|------|-------|
| Externo | [URL] | [REST/gRPC] | [Sim/Não] |

---

## 7. Observabilidade

### Logs

```json
{
  "level": "INFO",
  "timestamp": "2026-05-31T10:00:00Z",
  "service": "api",
  "action": "resource_created",
  "resource_id": "uuid",
  "duration_ms": 150,
  "user_id": "uuid"
}
```

### Métricas

- `resource_create_duration_ms`
- `resource_create_total`
- `resource_create_errors_total`

### Traces

[Correlation IDs, distributed tracing]

---

## 8. Segurança

### Autenticação

- [ ] JWT
- [ ] OAuth2
- [ ] API Key

### Autorização

| Recurso | Role | Permissão |
|---------|------|-----------|
| POST /resource | admin | Permitido |
| GET /resource/{id} | user | Permitido (próprio) |

### Validação

- [ ] Input validation
- [ ] Rate limiting
- [ ] CORS

---

## 9. Rollback

### Plano de Rollback

1. [Passo 1]
2. [Passo 2]
3. [Verificação]

### Fallback

[Comportamento em caso de falha]

---

## 10. Performance

### SLOs

- Latência P99: [XXX]ms
- Throughput: [XXX] req/s
- Disponibilidade: [XX.X]%

### Otimizações

- [ ] Caching
- [ ] Indexação
- [ ] Assincronia

---

## Aprovação

- [ ] Tech Lead
- [ ] Arquiteto
- [ ] Database Admin

---

## Referências

- Business Spec: [link]
- ADRs: [links]
