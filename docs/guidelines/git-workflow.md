# Git Workflow

## Branches

### Modelo: Feature Branch + Main

```
main ─────────────────────────────────────────► produção
  │
  ├── feature/auth-sistema-v3
  ├── feature/cadastro-alunos
  ├── fix/bug-bloqueio-conta
  ├── chore/update-dependencies
  └── docs/spec-graduacoes
```

### Tipos de Branch

| Prefixo | Uso | Exemplo |
|---------|-----|---------|
| `feature/` | Nova funcionalidade | `feature/modulo-financeiro` |
| `fix/` | Correção de bug | `fix/calculo-imc-nulo` |
| `chore/` | Manutenção, deps, config | `chore/upgrade-typescript` |
| `docs/` | Documentação | `docs/spec-academias` |
| `test/` | Adição/correção de testes | `test/cobertura-models` |
| `refactor/` | Refatoração sem mudança de comportamento | `refactor/extrair-validacoes` |

### Regras
- Nunca commite direto em `main`
- Branches saem de `main` e fazem merge de volta via PR
- Delete branches após merge

## Commits

### Formato Conventional Commits

```
<tipo>(<escopo>): <descrição>

[corpo opcional]

[rodapé opcional]
```

### Tipos

| Tipo | Quando usar |
|------|-------------|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Apenas documentação |
| `test` | Adição/correção de testes |
| `refactor` | Refatoração (sem feat/fix) |
| `chore` | Tarefas de manutenção |
| `perf` | Melhoria de performance |
| `ci` | Mudanças em CI/CD |

### Escopos

```
auth, pessoa, aluno, professor, academia, graduacao, ibjjf, 
middleware, config, deps, db, api
```

### Exemplos

```bash
feat(aluno): adicionar cálculo de IMC

fix(auth): corrigir bloqueio de conta não sendo liberado após expiração

test(pessoa): adicionar testes para validação de CPF

docs(spec): criar spec do módulo de graduações

chore(deps): atualizar typescript para 5.9.3
```

### Regras de Commit
- Descrição no imperativo, presente: "adicionar" não "adicionado"
- Máximo 72 caracteres na primeira linha
- Corpo separado por linha em branco
- Referências a issues no rodapé: `Closes #42`

## Pull Requests

### Template

```markdown
## O que faz
Descrição clara do que foi implementado/corrigido.

## Por que
Contexto ou link para a spec/issue relacionada.

## Como testar
1. Passo a passo para verificar o comportamento

## Checklist
- [ ] Testes passando (`npm test`)
- [ ] Sem erros TypeScript (`npm run build:check`)
- [ ] Spec atualizada se necessário
- [ ] Sem console.log esquecido
```

### Regras de PR
- Pelo menos 1 aprovação antes de fazer merge
- CI deve estar verde (quando configurado)
- Branch deve estar atualizada com main antes do merge
- Squash e merge para features, merge commit para releases

## Tags e Releases

```
v1.0.0 — lançamento inicial
v1.1.0 — novas features (minor)
v1.1.1 — bugfix (patch)
v2.0.0 — breaking changes (major)
```

Siga Semantic Versioning (semver.org).
