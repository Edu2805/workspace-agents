# 🎯 Workspace SDD - Specification-Driven Development

Este workspace implementa um fluxo SDD (Specification-Driven Development) com agentes especializados, gerenciamento de estado e templates para specs.

Propósito: Fluxo Requisito → Spec → Implementação → QA → Release.

## O que o workspace oferece

- Agentes especializados: discovery, backend, frontend, qa, architect, devops
- Router de modelos configurado via `model-router.json`
- Gerenciamento de estado em `state/` (progress, decisions, open_questions)
- Templates em `templates/` (business, technical, qa, release, adr)
- Documentação consolidada em `docs/`

## Como começar

- Navegue pela documentação em: [docs/](docs/)
- Inspecione os agentes em: `agents/`
- Verifique o roteamento em: `model-router.json`
- Estados e progresso: `state/progress.json`

## Estrutura principal

```
workspace-agents/
├── README.md
├── agents/         # agentes e seus prompts/configs
├── templates/      # templates de spec e ADR
├── state/          # progresso, decisões e contexto
├── docs/           # documentação do projeto
└── model-router.json
```

## Documentação e referências

- Docs principais: [docs/](docs/)
- Stack e conceitos: [docs/STACK_CONCEPTS.md](docs/STACK_CONCEPTS.md)
- Para prompts e técnicas, veja `docs/` (vários arquivos)

---

Criado em 2026 — mantenha a documentação em `docs/` atualizada se arquivos forem movidos.
