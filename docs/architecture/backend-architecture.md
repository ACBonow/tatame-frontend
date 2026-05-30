# Arquitetura do Backend

## Estrutura de Diretórios

```
tatame-backend/
├── api/
│   └── index.ts              # Entry point Vercel (serverless)
├── src/
│   ├── config/               # Configuração de banco e serviços
│   ├── controllers/          # Handlers HTTP (parse req/res)
│   ├── middleware/           # JWT auth, roles, error handling
│   ├── models/               # Entidades de domínio com validação
│   ├── routes/               # Definição de rotas Express
│   ├── services/             # Lógica de negócio + repositórios
│   ├── types/                # TypeScript interfaces e enums
│   ├── utils/                # Utilitários (health, error handler)
│   └── index.ts              # Entry point local dev
├── sql/
│   └── migrations/           # Flyway migrations (V{n}.{n}__descricao.sql)
├── src/__tests__/            # Testes (unit + integration)
└── postman/                  # Collections para testes manuais
```

## Camadas da Aplicação

### 1. Routes (`src/routes/`)
Define endpoints e aplica middleware. **Sem lógica de negócio**.

```typescript
// Padrão
router.post('/login', AuthController.login);
router.get('/perfil', requireAuth, AuthController.perfil);
```

### 2. Middleware (`src/middleware/`)
- `requireAuth`: verifica JWT e injeta `req.user`
- `optionalAuth`: injeta `req.user` se token presente
- Role checks: `requireRole('administrador')`

### 3. Controllers (`src/controllers/`)
- Parse e validação básica de `req.body` / `req.params`
- Chama service correspondente
- Formata e retorna `res.json()`
- **Não contém regras de negócio**

```typescript
async login(req: Request, res: Response) {
  const { username, senha } = req.body;
  const result = await AuthService.login(username, senha);
  return res.json(result);
}
```

### 4. Services (`src/services/`)
Toda a lógica de negócio fica aqui. Services são testáveis de forma isolada.

- `AuthService` — login, tokens, senhas
- `UsuarioService` — CRUD de usuários, permissões
- `PessoaService` — CRUD de pessoas, roles
- `IBJJFRepository` — queries de categorização

### 5. Models (`src/models/`)
Entidades de domínio com:
- Construtor com validação
- Métodos de negócio (getIdade, isAtivo, etc.)
- Não fazem acesso direto ao banco

```
Academia, Aluno, Professor, Pessoa, Usuario, Graduacao, CategorizadorIBJJF
```

### 6. Types (`src/types/`)
Interfaces TypeScript puras — sem lógica, apenas tipagem.

## Padrão de Response

Todas as respostas seguem o mesmo formato (veja [api-design.md](./api-design.md)):

```json
// Sucesso
{ "success": true, "data": { ... }, "message": "..." }

// Erro
{ "success": false, "error": "...", "code": "ERROR_CODE" }
```

## Inicialização

```
src/index.ts (dev local)          api/index.ts (Vercel)
     │                                   │
     └─────────────── Express App ───────┘
                            │
                     DatabaseInitializer
                            │
                     Graduacao.initialize(client)
                     CategorizadorIBJJF.initialize(client)
```

Os modelos `Graduacao` e `CategorizadorIBJJF` precisam ser inicializados com um `pg.Client` antes de uso — isso acontece em `DatabaseInitializer.ts`.

## Tratamento de Erros

Todos os erros passam pelo `errorHandler.js` centralizado. Controllers devem usar `try/catch` e repassar para `next(error)`.

```typescript
try {
  const result = await service.method();
  res.json({ success: true, data: result });
} catch (error) {
  next(error);
}
```
