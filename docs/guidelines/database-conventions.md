# Convenções de Banco de Dados

## Naming Conventions

### Tabelas
- `snake_case`, plural, português (domínio de negócio)
- Exemplos: `pessoas`, `academias`, `usuarios`, `logs_login`, `categorias_peso`

### Colunas
- `snake_case`, singular
- Exemplos: `data_nascimento`, `senha_hash`, `academia_id`

### PKs
- Sempre `id UUID DEFAULT gen_random_uuid()`

### FKs
- Padrão: `{tabela_referenciada_singular}_id`
- Exemplos: `academia_id`, `pessoa_id`, `professor_id`

### Índices
- Prefixo `idx_`: `idx_usuarios_username`, `idx_pessoas_email`
- Prefixo `uq_` para unique: `uq_pessoas_cpf`
- Prefixo `fk_` para foreign keys: `fk_usuarios_pessoa_id`

### Views
- Prefixo `vw_`: `vw_usuarios_completos`

### Funções/Triggers
- Funções: `fn_nome_acao`: `fn_update_updated_at`
- Triggers: `trg_tabela_evento`: `trg_usuarios_update`

## Migrações (Flyway)

### Nomenclatura
```
V{major}.{minor}__{descricao_snake_case}.sql
```

Exemplos:
```
V1.0__Create_users_table.sql
V2.0__Create_IBJJF_categories_tables.sql
V2.1__Insert_IBJJF_weight_categories.sql
V3.0__Create_usuarios_table.sql
V3.1__Insert_initial_user_data.sql
V4.0__Create_pessoas_table.sql       ← próxima
V4.1__Create_academias_table.sql
V5.0__Create_alunos_planos_table.sql
```

### Regras de Migração

1. **Nunca altere uma migração existente** após ela ter sido aplicada em qualquer ambiente.
2. Cada migração deve ser **atômica** — transação única quando possível.
3. Migrações devem ser **idempotentes** quando usam `IF NOT EXISTS` / `IF EXISTS`.
4. Sempre inclua o **rollback** como comentário no arquivo (o Flyway community não suporta, mas documenta).
5. Dados de seed ficam em migrations separadas (V{x}.1, V{x}.2).

### Template de Migration
```sql
-- V4.0__Create_pessoas_table.sql
-- Cria tabela principal de pessoas (alunos, professores, admin)
-- Rollback: DROP TABLE IF EXISTS pessoas;

BEGIN;

CREATE TABLE IF NOT EXISTS pessoas (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  nome VARCHAR(100) NOT NULL,
  sobrenome VARCHAR(100) NOT NULL,
  email VARCHAR(255) NOT NULL,
  -- ... demais colunas
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX IF NOT EXISTS uq_pessoas_email ON pessoas(email);
CREATE INDEX IF NOT EXISTS idx_pessoas_academia_id ON pessoas(academia_id);

-- Trigger para updated_at automático
CREATE TRIGGER trg_pessoas_update
  BEFORE UPDATE ON pessoas
  FOR EACH ROW
  EXECUTE FUNCTION fn_update_updated_at();

COMMIT;
```

## Boas Práticas

### Tipos de Dados
| Dado | Tipo PostgreSQL |
|------|----------------|
| IDs | UUID |
| Textos curtos | VARCHAR(n) |
| Textos longos | TEXT |
| Dinheiro | DECIMAL(10,2) — nunca FLOAT |
| Datas | DATE |
| Timestamps | TIMESTAMPTZ (com timezone) |
| Booleanos | BOOLEAN |
| Arrays | TEXT[] ou JSONB |
| JSON complexo | JSONB |
| Enum | VARCHAR + CHECK constraint |

### Constraints
- Sempre defina `NOT NULL` onde o campo é obrigatório
- Use `CHECK` para validações de domínio no banco
- Defina `DEFAULT` quando há valor padrão óbvio
- Use `UNIQUE` para campos únicos (email, cpf, username)

### Performance
- Índice em toda coluna FK
- Índice em colunas usadas frequentemente em `WHERE` e `ORDER BY`
- `EXPLAIN ANALYZE` antes de queries complexas
- Evite `SELECT *` — especifique colunas

### Segurança
- Nunca armazene senhas em texto plano
- Use `senha_hash` (bcrypt) para senhas
- Informações sensíveis (CPF, documentos) devem ter acesso controlado
