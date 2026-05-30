# Schema do Banco de Dados

## Visão Geral das Tabelas

```
usuarios ──────────► pessoas
    │                    │
    │               ┌────┴────────────┐
    │           academias         (roles: aluno/professor/admin)
    │
logs_login

faixas_etarias
categorias_peso
graduacoes (tabela de referência IBJJF)
```

## Tabelas Principais

### `pessoas`
Entidade base para todos os atores do sistema.

| Coluna | Tipo | Constraints | Descrição |
|--------|------|-------------|-----------|
| id | UUID | PK, default gen_random_uuid() | |
| nome | VARCHAR(100) | NOT NULL | |
| sobrenome | VARCHAR(100) | NOT NULL | |
| email | VARCHAR(255) | NOT NULL, UNIQUE | |
| telefone | VARCHAR(20) | | |
| cpf | VARCHAR(14) | UNIQUE | Formato: 000.000.000-00 |
| rg | VARCHAR(20) | | |
| data_nascimento | DATE | NOT NULL | |
| sexo | CHAR(1) | CHECK ('M','F') | |
| peso | DECIMAL(5,2) | CHECK (10-300) | kg |
| altura | INTEGER | CHECK (50-250) | cm |
| status | VARCHAR(20) | NOT NULL | ativo/inativo/suspenso/trancado |
| roles | JSONB | NOT NULL, default '[]' | Array de RolePessoa |
| academia_id | UUID | FK academias.id | |
| created_at | TIMESTAMPTZ | default now() | |
| updated_at | TIMESTAMPTZ | default now() | |

### `usuarios`
Credenciais de acesso ao sistema.

| Coluna | Tipo | Constraints | Descrição |
|--------|------|-------------|-----------|
| id | UUID | PK | |
| username | VARCHAR(50) | NOT NULL, UNIQUE | 3+ chars, alfanumerico + ._- |
| senha_hash | VARCHAR(255) | NOT NULL | bcrypt 12 rounds |
| pessoa_id | UUID | FK pessoas.id | |
| is_ativo | BOOLEAN | default true | |
| ultimo_login | TIMESTAMPTZ | | |
| tentativas_login | INTEGER | default 0 | Reset no login com sucesso |
| bloqueado_ate | TIMESTAMPTZ | | NULL = não bloqueado |
| forcar_troca_senha | BOOLEAN | default false | |
| created_at | TIMESTAMPTZ | default now() | |
| updated_at | TIMESTAMPTZ | default now() | |

**Regra de Bloqueio**: 5 tentativas falhas → bloqueio de 30 minutos.

### `academias`

| Coluna | Tipo | Constraints | Descrição |
|--------|------|-------------|-----------|
| id | UUID | PK | |
| nome | VARCHAR(200) | NOT NULL | |
| razao_social | VARCHAR(200) | | |
| cnpj | VARCHAR(18) | UNIQUE | Formato: 00.000.000/0000-00 |
| email | VARCHAR(255) | NOT NULL | |
| telefone | VARCHAR(20) | NOT NULL | |
| cep | VARCHAR(9) | NOT NULL | |
| cidade | VARCHAR(100) | NOT NULL | |
| estado | CHAR(2) | NOT NULL | |
| modalidades | TEXT[] | NOT NULL | Mínimo 1 |
| status | VARCHAR(20) | NOT NULL | ativa/inativa/suspenso/pendente |
| data_fundacao | DATE | | |
| created_at | TIMESTAMPTZ | default now() | |
| updated_at | TIMESTAMPTZ | default now() | |

### `logs_login`
Trilha de auditoria de autenticações.

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| id | UUID | PK |
| usuario_id | UUID | FK usuarios.id |
| ip | VARCHAR(45) | IPv4 ou IPv6 |
| user_agent | TEXT | |
| sucesso | BOOLEAN | |
| motivo_falha | VARCHAR(100) | NULL se sucesso |
| created_at | TIMESTAMPTZ | |

## Tabelas IBJJF (Referência)

### `faixas_etarias`

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| id | INTEGER | PK |
| codigo | VARCHAR(20) | Ex: INFANTIL_A |
| nome | VARCHAR(100) | Ex: Infantil A |
| idade_min | INTEGER | |
| idade_max | INTEGER | |

**15 categorias**: Infantil A/B/C, Infanto-Juvenil A/B/C, Juvenil, Adulto, Master 1-7.

### `categorias_peso`

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| id | INTEGER | PK |
| codigo | VARCHAR(20) | Ex: GALO, PLUMA |
| categoria | VARCHAR(100) | Nome legível |
| sexo | CHAR(1) | M/F |
| faixa_etaria_id | INTEGER | FK faixas_etarias.id |
| com_kimono | BOOLEAN | |
| peso_min | DECIMAL(5,2) | kg |
| peso_max | DECIMAL(5,2) | kg |

### `graduacoes` (Referência)

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| id | INTEGER | PK |
| faixa | VARCHAR(50) | BRANCA, AZUL, etc. |
| cor | VARCHAR(50) | Nome da cor em PT |
| ordem | INTEGER | Ordem de progressão |
| tipo_aluno | VARCHAR(10) | adulto / crianca |
| graus | INTEGER[] | Graus permitidos [0,1,2,3,4] |

## Views

### `vw_usuarios_completos`
Join de `usuarios` com `pessoas` para consulta facilitada de usuários com dados pessoais.

## Migrations (Flyway)

| Versão | Arquivo | Descrição |
|--------|---------|-----------|
| V1.0 | V1.0__Create_users_table.sql | Tabela users inicial (legado) |
| V2.0 | V2.0__Create_IBJJF_categories_tables.sql | Tabelas IBJJF |
| V2.1 | V2.1__Insert_IBJJF_weight_categories.sql | Dados IBJJF |
| V3.0 | V3.0__Create_usuarios_table.sql | Sistema de usuários v3 |
| V3.1 | V3.1__Insert_initial_user_data.sql | Dados iniciais |

Próximas migrations: V4.0 (pessoas), V4.1 (academias), V5.0 (alunos/professores).
