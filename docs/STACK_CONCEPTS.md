# 📚 Conceitos da Stack

## Introdução

Este documento explica os **conceitos fundamentais** de cada tecnologia na stack e por que foram escolhidas.

## Índice

1. [Backend - Spring Boot](#backend)
2. [Frontend - Angular](#frontend)
3. [Bancos de Dados](#databases)
4. [Mensageria](#messaging)
5. [DevOps & Cloud](#devops)

---

## Backend - Spring Boot {#backend}

### O Que é Spring Boot?

Spring Boot é um **framework Java** que simplifica a criação de aplicações Spring prontas para produção.

```
Spring Framework (complexo)
        ↓
Spring Boot (simplificado)
        ↓
Pronto para produção em minutos
```

### Por Que Spring Boot 3.x?

| Versão | Status | Por Que |
|--------|--------|--------|
| Spring Boot 3.3 | ✅ LTS (2027) | **Recomendado para produção** |
| Spring Boot 2.x | ⚠️ Mantença | Legado, use 3.x para novo código |

### Java 17 vs 21

```yaml
Java 17:
  Lançamento: Setembro 2021
  LTS até: Setembro 2026
  Características: Records, Pattern Matching básico
  Recomendação: Base sólida

Java 21:
  Lançamento: Setembro 2023
  LTS até: Setembro 2031
  Características: Virtual Threads, Pattern Matching avançado
  Recomendação: Para novo código, melhor performance
```

**Qual escolher?**
- 🟢 **Projeto novo**: Java 21
- 🟡 **Legado**: Java 17 ou 11
- 🔵 **Conservador**: Java 17 (mais estável)

### Arquitetura Spring Boot

```
REST Controller  (Recebe requisições HTTP)
       ↓
Service Layer   (Lógica de negócio)
       ↓
Repository      (Acesso a dados - JPA)
       ↓
Entity          (Modelagem de dados)
       ↓
Database        (PostgreSQL, SQL Server, Oracle)
```

### Core Components

#### 1. Spring Web (REST APIs)
```java
@RestController
@RequestMapping("/api/produtos")
public class ProdutoController {
    @GetMapping
    public List<Produto> listar() { ... }
    
    @PostMapping
    public Produto criar(@RequestBody Produto p) { ... }
}
```

#### 2. Spring Data JPA (Database)
```java
@Entity
public class Produto {
    @Id @GeneratedValue
    private Long id;
    
    @Column(nullable = false)
    private String nome;
    
    private BigDecimal preco;
}

@Repository
public interface ProdutoRepository extends JpaRepository<Produto, Long> {
    List<Produto> findByNomeContaining(String nome);
}
```

#### 3. Spring Security (Autenticação)
```java
@Configuration
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) {
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())
            .build();
    }
}
```

### Design Patterns em Spring

| Pattern | Descrição | Exemplo |
|---------|-----------|---------|
| **Dependency Injection** | Spring gerencia dependências | `@Autowired`, `@Inject` |
| **Aspect Oriented Programming** | Cross-cutting concerns | `@Aspect`, `@Transactional` |
| **Data Access Object** | Abstração de dados | `@Repository` |
| **Service Locator** | Encontrar beans | `ApplicationContext` |

---

## Frontend - Angular {#frontend}

### O Que é Angular?

Angular é um **framework TypeScript** completo para construir Single Page Applications (SPAs).

```
HTML + CSS + JavaScript
        ↓
TypeScript (segurança de tipos)
        ↓
Angular Framework (estrutura)
        ↓
SPA moderna e reativa
```

### Por Que Angular 17+?

```
Angular 12-16  (Tradicional)
        ↓
Angular 17+    (Standalone, moderno)
        ↓
Melhor performance, menos boilerplate
```

**Standalone Components (Angular 17+)**

Antes (Angular 16):
```typescript
@NgModule({
  declarations: [MyComponent],
  imports: [CommonModule]
})
export class FeatureModule { }
```

Agora (Angular 17):
```typescript
@Component({
  selector: 'app-my',
  standalone: true,
  imports: [CommonModule]
})
export class MyComponent { }
```

### Arquitetura Angular

```
AppComponent (Root)
    ↓
Modules/Components
    ├── Core         (Singleton services)
    ├── Shared       (Componentes reutilizáveis)
    └── Features     (Módulos de negócio)
         ├── Produtos
         ├── Usuários
         └── Vendas
```

### TypeScript - Tipos Estáticos

TypeScript adiciona **type safety** ao JavaScript:

```typescript
// ❌ JavaScript (sem tipos)
function somar(a, b) {
  return a + b;
}
somar("5", 3);  // "53" (string!)

// ✅ TypeScript (com tipos)
function somar(a: number, b: number): number {
  return a + b;
}
somar("5", 3);  // ❌ ERRO em tempo de compilação!
```

### RxJS - Programação Reativa

RxJS permite trabalhar com **streams de dados**:

```typescript
// Exemplo: Buscar produtos e filtrar
this.searchTerm$.pipe(
  debounceTime(300),           // Espera 300ms sem digitação
  distinctUntilChanged(),       // Só processa se mudou
  switchMap(termo =>           // Nova requisição cancela anterior
    this.api.buscar(termo)
  ),
  map(produtos =>              // Transforma resultado
    produtos.filter(p => p.preco > 0)
  )
).subscribe(produtos => {
  this.produtos = produtos;
});
```

### Componentes & Templates

```typescript
@Component({
  selector: 'app-lista-produtos',
  template: `
    <div *ngFor="let produto of produtos">
      <h3>{{ produto.nome }}</h3>
      <p>R$ {{ produto.preco | currency:'BRL' }}</p>
      <button (click)="deletar(produto.id)">Deletar</button>
    </div>
  `,
  styles: [`
    div { padding: 10px; border: 1px solid #ddd; }
  `]
})
export class ListaProdutosComponent implements OnInit {
  produtos: Produto[] = [];
  
  constructor(private api: ProdutoService) { }
  
  ngOnInit() {
    this.carregarProdutos();
  }
  
  carregarProdutos() {
    this.api.listar().subscribe(
      dados => this.produtos = dados,
      erro => console.error(erro)
    );
  }
  
  deletar(id: number) {
    this.api.deletar(id).subscribe(
      () => this.carregarProdutos()
    );
  }
}
```

### Serviços HTTP

```typescript
@Injectable({providedIn: 'root'})
export class ProdutoService {
  private baseUrl = 'http://localhost:8080/api/produtos';
  
  constructor(private http: HttpClient) { }
  
  listar(): Observable<Produto[]> {
    return this.http.get<Produto[]>(this.baseUrl);
  }
  
  criar(produto: Produto): Observable<Produto> {
    return this.http.post<Produto>(this.baseUrl, produto);
  }
  
  atualizar(id: number, produto: Produto): Observable<Produto> {
    return this.http.put<Produto>(`${this.baseUrl}/${id}`, produto);
  }
  
  deletar(id: number): Observable<void> {
    return this.http.delete<void>(`${this.baseUrl}/${id}`);
  }
}
```

---

## Bancos de Dados {#databases}

### PostgreSQL (Recomendado)

**Por que PostgreSQL?**
- ✅ Open source (sem custo)
- ✅ Altamente confiável
- ✅ Excelente para transações ACID
- ✅ Funciona bem com Spring Data JPA
- ✅ Suporta JSON, arrays, etc

```sql
-- Exemplo: Tabela de Produtos
CREATE TABLE produtos (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    descricao TEXT,
    preco NUMERIC(10, 2) NOT NULL,
    categoria_id INTEGER REFERENCES categorias(id),
    ativo BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Índice para buscas rápidas
CREATE INDEX idx_produtos_nome ON produtos(nome);
```

### SQL Server (Alternativa)

Para ambientes **Enterprise Microsoft**:
- ✅ Integração com ecosystem Microsoft
- ✅ Azure SQL Database
- ⚠️ Licença paga
- ✅ Excelente performance

### Oracle (Legado)

Para sistemas **legacy** ou **enterprise grandes**:
- ✅ Altissima segurança e performance
- ⚠️ Muito caro
- ⚠️ Complexo de manter

---

## Mensageria {#messaging}

### RabbitMQ

```
Produtor          Queue          Consumidor
  ↓               ↓              ↓
Envia           Armazena      Processa
mensagem        temporária    mensagem
```

**Casos de uso**:
- 📧 Enviar emails assincronamente
- 📱 Notificações push
- 📊 Processar relatórios
- 💰 Transações financeiras

**Exemplo Spring Boot**:
```java
@Component
public class RabbitProducer {
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    public void enviarPedido(Pedido pedido) {
        rabbitTemplate.convertAndSend("fila.pedidos", pedido);
    }
}

@Component
public class RabbitConsumer {
    @RabbitListener(queues = "fila.pedidos")
    public void processar(Pedido pedido) {
        System.out.println("Processando: " + pedido.getId());
    }
}
```

### Apache Kafka

```
Produtor      Broker 1, 2, 3      Consumidor
  ↓              ↓ ↓ ↓              ↓
Publica      Topic replicado    Consome
mensagem    em múltiplos nós    mensagem
```

**Quando usar Kafka?**
- 📊 **Big Data** - Milhões de mensagens/segundo
- 📈 **Stream Processing** - Análise em tempo real
- 🏛️ **Event Sourcing** - Histórico completo de eventos
- 🔄 **Microsserviços** - Comunicação entre serviços

**Comparação**:

| Aspecto | RabbitMQ | Kafka |
|---------|----------|-------|
| **Throughput** | Alto | Ultra-alto |
| **Latência** | Baixa | Média |
| **Persistência** | Opcional | Obrigatória |
| **Complexidade** | Simples | Complexa |
| **Recomendação** | Pequeno-médio | Médio-grande |

---

## DevOps & Cloud {#devops}

### Docker - Containerização

```
Seu Código + Dependências + Runtime
            ↓
        Container (imagem)
            ↓
    Executa igual em qualquer lugar
```

**Exemplo Dockerfile (Spring Boot)**:

```dockerfile
# Stage 1: Build
FROM maven:3.8-openjdk-21 as builder
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

# Stage 2: Runtime (menor)
FROM openjdk:21-slim
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Docker Compose - Orquestração Local

```yaml
version: '3.8'
services:
  api:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      DB_HOST: postgres
      REDIS_HOST: redis
    depends_on:
      - postgres
      - redis
      
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: myapp_db
      POSTGRES_PASSWORD: secret
    volumes:
      - postgres_data:/var/lib/postgresql/data
      
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
      
  frontend:
    build: ./frontend
    ports:
      - "4200:80"
    depends_on:
      - api

volumes:
  postgres_data:
```

### CI/CD - GitHub Actions

```yaml
name: Build & Deploy

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up JDK 21
        uses: actions/setup-java@v3
        with:
          java-version: '21'
          
      - name: Build with Maven
        run: mvn clean package
        
      - name: Run tests
        run: mvn test
        
      - name: Deploy to Azure
        run: |
          az login --service-principal -u ${{ secrets.AZURE_CLIENT_ID }}
          az webapp deployment source config-zip --name myapp --resource-group mygroup --src dist/app.zip
```

### Ambientes Cloud

#### Azure

```
Azure App Service     (hospedagem da aplicação)
    ↓
Azure SQL Database    (banco de dados)
    ↓
Azure Cache Redis     (cache)
    ↓
Azure Key Vault       (segredos)
```

#### AWS

```
EC2                   (VM)
    ↓
RDS for PostgreSQL    (banco de dados gerenciado)
    ↓
ElastiCache          (Redis gerenciado)
    ↓
S3                   (armazenamento)
    ↓
CloudFront           (CDN)
```

---

## 🎓 Fluxo Completo de Requisição

Exemplo: Usuário lista produtos

```
1. Navegador → GET /produtos

2. Angular Component
   - Chama ProdutoService
   
3. RxJS Observable
   - HttpClient.get('/api/produtos')
   - Interceptador adiciona JWT

4. Network → Spring Boot API
   - GET /api/produtos
   - Security valida JWT
   
5. Spring Controller
   - ProdutoController.listar()
   
6. Service Layer
   - ProdutoService.listar()
   - Valida permissões
   
7. Repository (JPA)
   - ProdutoRepository.findAll()
   
8. Database (PostgreSQL)
   - SELECT * FROM produtos
   
9. JPA converte para Entidades

10. Service retorna DTOs

11. Controller retorna JSON
    [{ id: 1, nome: "Produto A", preco: 99.90 }, ...]

12. Network volta para Angular

13. Service Observable emite dados

14. Component recebe dados

15. Template renderiza com *ngFor
    <div *ngFor="let p of produtos">
      {{ p.nome }} - {{ p.preco }}
    </div>

16. Browser exibe na tela
```

---

## 📚 Recursos

### Spring Boot
- [Spring.io Documentation](https://spring.io)
- [Spring Boot Guides](https://spring.io/guides)
- [Baeldung Spring Tutorials](https://www.baeldung.com)

### Angular
- [Angular Official Docs](https://angular.io)
- [Angular Blog](https://blog.angular.io)
- [Angular University](https://angular-university.io)

### Docker
- [Docker Documentation](https://docs.docker.com)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices)

### PostgreSQL
- [PostgreSQL Documentation](https://www.postgresql.org/docs)

### TypeScript
- [TypeScript Handbook](https://www.typescriptlang.org/docs)

---

**Criado**: 24/05/2026  
**Versão**: 1.0
