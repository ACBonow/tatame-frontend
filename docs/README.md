# Tatame — Documentação

Sistema de gerenciamento para academias de Jiu-Jitsu e artes marciais.

## Estrutura da Documentação

```
docs/
├── specs/              # Especificações — Spec Driven Development (SDD)
│   ├── backend/        # Specs dos módulos do backend
│   └── frontend/       # Specs dos módulos do frontend
├── guidelines/         # Guias de desenvolvimento
├── architecture/       # Arquitetura do sistema
└── roadmap/            # Roadmap e planejamento
```

## Filosofia de Desenvolvimento

### Spec Driven Development (SDD)

Nenhuma feature é implementada sem uma spec aprovada. A spec define **o quê** deve ser feito, não **como**.

**Ciclo SDD:**
```
Spec → Review → Test (TDD) → Implement → Refactor → Done
```

Cada spec contém:
- Descrição do comportamento (Given/When/Then)
- Contrato de API (endpoints, request/response shapes)
- Schema de dados (tipos, validações, constraints)
- Casos de erro explícitos

### Test Driven Development (TDD)

Testes são escritos **antes** da implementação.

**Ciclo TDD (Red → Green → Refactor):**
1. **Red**: escreva um teste que falha
2. **Green**: implemente o mínimo para o teste passar
3. **Refactor**: melhore o código sem quebrar os testes

### Convenções de Linguagem

Todo código, nomes de variáveis, funções e classes segue o padrão do projeto (português para domínio de negócio, inglês para infraestrutura). Veja [guidelines/coding-standards.md](./guidelines/coding-standards.md).

## Navegação Rápida

| Documento | Descrição |
|-----------|-----------|
| [Arquitetura Geral](./architecture/system-overview.md) | Visão macro do sistema |
| [Arquitetura Backend](./architecture/backend-architecture.md) | Camadas e padrões do backend |
| [Schema do Banco](./architecture/database-schema.md) | Tabelas, colunas e relações |
| [Contratos de API](./architecture/api-contracts.md) | Endpoints detalhados |
| [Padrões de Código](./guidelines/coding-standards.md) | TypeScript, naming, estrutura |
| [Git Workflow](./guidelines/git-workflow.md) | Branches, commits, PRs |
| [Estratégia de Testes](./guidelines/testing-strategy.md) | TDD, tipos de teste, cobertura |
| [Design de API](./guidelines/api-design.md) | REST, responses, erros |
| [Banco de Dados](./guidelines/database-conventions.md) | Migrations, naming |
| [Segurança](./guidelines/security.md) | Auth, validação, OWASP |
| [MVP](./roadmap/mvp.md) | Escopo mínimo viável |
| [Roadmap de Features](./roadmap/features.md) | Planejamento completo |

## Specs por Módulo

### Backend
| Spec | Status |
|------|--------|
| [Autenticação](./specs/backend/auth.spec.md) | Implementado |
| [Pessoas](./specs/backend/pessoas.spec.md) | Implementado |
| [Academias](./specs/backend/academias.spec.md) | Implementado |
| [Alunos](./specs/backend/alunos.spec.md) | Implementado |
| [Graduações](./specs/backend/graduacoes.spec.md) | Implementado |
| [IBJJF](./specs/backend/ibjjf.spec.md) | Implementado |

### Frontend
| Spec | Status |
|------|--------|
| [Visão Geral](./specs/frontend/overview.spec.md) | Planejado |
