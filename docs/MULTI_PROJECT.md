# 🏢 Configuração Multi-Projeto VS Code

## 🎯 O Que é `.code-workspace`?

O arquivo `workspace-agents.code-workspace` permite que você **abra vários projetos na mesma janela do VS Code**.

Ao invés de:
```
❌ Projeto 1 em uma janela
❌ Projeto 2 em outra janela  
❌ Projeto 3 em outra janela
❌ Alternando entre 3 janelas
```

Você tem:
```
✅ Todos os projetos na MESMA janela
✅ Sidebar mostra todos os projetos
✅ Navega entre projetos com um clique
✅ Configurações compartilhadas
```

---

## 🚀 Como Abrir a Workspace Multi-Projeto

### Opção 1: Via Arquivo (RECOMENDADO)

1. Abra VS Code
2. Menu: **File** → **Open Workspace from File**
3. Navegue até: `/Users/eduardo/Documents/Programacao/Projetos/IA/workspace-agents/workspace-agents.code-workspace`
4. Clique em **Open**

**Resultado**: VS Code abre com todos os 4 projetos carregados! 🎉

---

### Opção 2: Linha de Comando

```bash
# Abra VS Code com a workspace
code workspace-agents.code-workspace

# Ou, se estiver na pasta correta:
code . --new-window
```

---

## 📂 Estrutura de Projetos Disponíveis

No arquivo `.code-workspace`, você tem:

```json
"folders": [
  {
    "path": ".",
    "name": "🏢 Workspace Principal"    // Raiz (documentação, etc)
  },
  {
    "path": "projects/backend-api",
    "name": "🔧 Backend API"           // Path do seu projeto backend
  },
  {
    "path": "projects/frontend-app",
    "name": "🎨 Frontend App"          // Path do seu projeto frontend
  }
]
```

---

## 📋 O Que Cada Projeto Contém

### 1. 🏢 Workspace Principal (`.`)
**Contém**: Toda a documentação e configuração
```
├── README.md              (Como começar)
├── QUICK_START.md         (5 minutos)
├── AGENTS.md              (27 skills)
├── docs/                  (Guias)
├── agents/                (3 Agents)
└── .code-workspace        (Este arquivo)
```

**Para quê**: Ler documentação, consultar agents, acessar memory

---

### 2. 🔧 Backend API (`seu_backend/backend`)
**Contém**: Projeto Spring Boot completo
```
├── pom.xml                (Maven)
├── src/main/java/
│   └── com/example/
│       ├── produtos/      (Bounded Context)
│       ├── usuarios/      (Bounded Context)
│       └── pedidos/       (Bounded Context)
└── src/test/java/         (Testes)
```

**Para quê**: Desenvolver APIs REST, microserviços, banco de dados

---

### 3. 🎨 Frontend App (`seu_frontend/frontend`)
**Contém**: Projeto Angular completo (será criado)
```
├── angular.json           (Angular config)
├── src/app/
│   ├── core/              (Singleton services)
│   ├── shared/            (Componentes reutilizáveis)
│   ├── features/          (Módulos de feature)
│   └── layouts/           (Layouts)
└── package.json           (Dependencies)
```

**Para quê**: Desenvolver interfaces, componentes, serviços HTTP

Lembrando que você pode abrir mais de um projeto backend ou frontend

---

## 🔧 Configurações Aplicadas

O arquivo `.code-workspace` também configura:

### 1. **Formatação de Código**
```json
"[java]": {
  "editor.defaultFormatter": "redhat.java",
  "editor.formatOnSave": true,
  "editor.tabSize": 4
}
```
→ Java automaticamente formatado ao salvar

```json
"[typescript]": {
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.tabSize": 2
}
```
→ TypeScript automaticamente formatado

### 2. **Exclusões de Busca**
```json
"search.exclude": {
  "**/node_modules": true,   // Não busca em node_modules
  "**/target": true,         // Não busca em target (Maven)
  "**/.angular": true        // Não busca em .angular
}
```
→ Busca mais rápida

### 3. **Extensões Recomendadas**
```json
"extensions": {
  "recommendations": [
    "ms-vscode.extension-pack-for-java",  // Java
    "Angular.ng-template",                 // Angular
    "esbenp.prettier-vscode",              // Formatador
    "ms-azuretools.vscode-docker",         // Docker
    "eamodio.gitlens",                     // Git
    "github.copilot",                      // Copilot
    "github.copilot-chat"                  // Copilot Chat
  ]
}
```
→ VS Code sugere instalar extensões úteis

---

## 🌳 Explorer (Sidebar) com Multi-Projeto

Quando você abre a workspace, a sidebar mostra:

```
EXPLORER
├── 🏢 WORKSPACE PRINCIPAL
│   ├── README.md
│   ├── QUICK_START.md
│   ├── AGENTS.md
│   ├── docs/
│   ├── agents/
│   └── ...
│
├── 🔧 BACKEND API
│   ├── pom.xml
│   ├── src/main/java/
│   ├── src/test/java/
│   └── ...
│
├── 🎨 FRONTEND APP
│   ├── angular.json
│   ├── src/app/
│   ├── package.json
│   └── ...
│
└── 🐳 DOCKER COMPOSE
    ├── docker-compose.yml
    ├── docker/
    └── ...
```

**Clique em qualquer arquivo para abrir** na aba principal!

---

## 📝 Como Adicionar Novo Projeto

Se criar um novo projeto, adicione ao `.code-workspace`:

```json
{
  "path": "projects/seu-novo-projeto",
  "name": "📦 Seu Novo Projeto"
}
```

Exemplo: Adicionar projeto de GraphQL

```json
"folders": [
  // ... projetos existentes ...
  {
    "path": "projects/graphql-api",
    "name": "⚡ GraphQL API"
  }
]
```

Salve o arquivo e recarregue VS Code! (File → Reload Window)

---

## 🎯 Benefícios de Usar Multi-Projeto

| Benefício | Como Funciona |
|-----------|---------------|
| **Context Switching Rápido** | Clica no projeto na sidebar = pronto |
| **Uma Janela** | Não precisa gerenciar 3+ janelas |
| **Configurações Compartilhadas** | Mesmo `.code-workspace` para todos |
| **Busca Global** | Busca em todos os projetos de uma vez |
| **Git Integrado** | Controla todos os repos |
| **Mesmo Terminal** | Um terminal compartilhado |
| **Copy/Paste Entre Projetos** | Arrastar arquivo de um projeto para outro |

---

## 🎓 Exemplo Prático: Seu Primeiro Fluxo

### Hora 1: Setup
```bash
1. code workspace-agents.code-workspace
2. Lê README.md (está em 🏢 WORKSPACE PRINCIPAL)
3. Invoca @backend-agent no Copilot Chat
```

### Hora 2: Backend
```bash
1. Clica em "🔧 Backend API" na sidebar
2. Agent cria estrutura (DDD com Bounded Contexts!)
3. Vê código em src/main/java/com/example/produtos/
```

### Hora 3: Frontend
```bash
1. Clica em "🎨 Frontend App" na sidebar
2. Agent cria componentes
3. Vê código em src/app/features/
```

### Hora 4: DevOps
```bash
1. Clica em "🐳 Docker Compose" na sidebar
2. Agent cria docker-compose.yml
3. Executa: docker-compose up
```

**Tudo na MESMA janela!** 🚀

---

## 📞 Dúvidas Frequentes

**P: Posso abrir outros projetos além desses 4?**
R: Sim! Edite o `.code-workspace` e adicione mais "folders"

**P: O que acontece se deletar um projeto?**
R: Nada! Apenas atualize o `.code-workspace` removendo aquela pasta

**P: Posso ter múltiplos `.code-workspace`?**
R: Sim! Crie `workspace-backend.code-workspace`, `workspace-devops.code-workspace`, etc

**P: Terminal funciona em todos projetos?**
R: Sim! CD automático para o projeto que selecionou

**P: Git funciona normalmente?**
R: Sim! Source Control mostra todos os repos

---

**Arquivo**: `workspace-agents.code-workspace`  
**Versão**: 1.0  
**Criado**: 24/05/2026

---

🎉 **Pronto para usar multi-projeto!**
