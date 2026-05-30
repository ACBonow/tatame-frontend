# Diretrizes de Segurança

## Autenticação

### JWT
- Expiração: **24 horas**
- Segredo via variável de ambiente (`JWT_SECRET`) — nunca hardcoded
- Payload mínimo: `{ userId, username, roles, permissions }`
- Renovação: o cliente deve fazer novo login ao expirar

```typescript
// Geração
const token = jwt.sign(payload, process.env.JWT_SECRET!, { expiresIn: '24h' });

// Verificação — sempre em middleware, nunca inline
const decoded = jwt.verify(token, process.env.JWT_SECRET!);
```

### Senhas (bcrypt)
- Custo mínimo: **12 rounds**
- Nunca logue ou exponha senhas
- Requisitos mínimos de senha:
  - Mínimo 8 caracteres
  - Pelo menos 1 maiúscula
  - Pelo menos 1 minúscula
  - Pelo menos 1 número
  - Pelo menos 1 caractere especial

```typescript
const BCRYPT_ROUNDS = 12;
const hash = await bcrypt.hash(senha, BCRYPT_ROUNDS);
```

### Proteção contra Brute Force
- Após **5 tentativas falhas**: bloquear conta por **30 minutos**
- Registrar todas as tentativas em `logs_login` (IP, user agent, resultado)
- Incrementar `tentativas_login` em falha; resetar no sucesso

## Autorização

### Middleware de Auth
Todo endpoint protegido deve usar `requireAuth` primeiro:

```typescript
router.get('/dados-sensiveis', requireAuth, requireRole('administrador'), handler);
```

### Roles e Permissões
```
sistema_completo     — acesso total (apenas master)
gerenciar_academia   — editar dados da academia
gerenciar_usuarios   — criar/editar usuários
gerenciar_alunos     — gerenciar alunos
gerenciar_professores — gerenciar professores
```

### Regras de Acesso
- Aluno: apenas próprios dados
- Professor: próprios dados + dados dos alunos atribuídos
- Funcionário: dados do seu departamento
- Administrador: escopo baseado no nível (gerente/admin/master)

## Validação de Input

### Princípio: nunca confie no cliente

Toda entrada externa deve ser validada **antes** de usar:

```typescript
// Validação no Model (construtor)
if (!this.nome || this.nome.trim().length < 2) {
  throw new Error('Nome deve ter pelo menos 2 caracteres');
}

// Validação de email
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
if (!emailRegex.test(email)) throw new Error('Email inválido');
```

### Sanitização
- Nunca use input do usuário diretamente em queries SQL — use prepared statements / query params
- Remova whitespace com `.trim()`
- Normalize emails para lowercase

### SQL Injection
```typescript
// ERRADO ❌
const query = `SELECT * FROM usuarios WHERE username = '${username}'`;

// CORRETO ✓
const query = 'SELECT * FROM usuarios WHERE username = $1';
const result = await client.query(query, [username]);
```

## Headers HTTP (Helmet)

O Helmet está configurado e aplica automaticamente:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Strict-Transport-Security` (HSTS)
- `X-XSS-Protection`
- `Content-Security-Policy`

## CORS

```typescript
// Apenas origens explicitamente listadas
const corsOptions = {
  origin: process.env.CORS_ORIGINS?.split(',') || ['http://localhost:3001'],
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
  allowedHeaders: ['Content-Type', 'Authorization'],
};
```

## Variáveis de Ambiente

Nunca commite:
- `.env` (somente `.env.example`)
- Chaves de API, secrets, tokens
- Credenciais de banco

Variáveis obrigatórias de segurança:
```
JWT_SECRET         — mínimo 32 caracteres aleatórios
SUPABASE_KEY       — chave service role (não anon)
DATABASE_URL       — com senha forte
```

## Logging

### O que logar
- Tentativas de login (sucesso e falha)
- Operações administrativas (criar/deletar usuários)
- Erros de servidor (500)

### O que **nunca** logar
- Senhas ou hashes
- Tokens JWT completos
- CPF, números de documentos
- Dados de cartão de crédito

```typescript
// ERRADO ❌
console.log('Login:', username, senha);

// CORRETO ✓
console.log('Tentativa de login para:', username, '— resultado:', sucesso);
```

## Checklist de Segurança por Feature

Antes de qualquer deploy, verifique:
- [ ] Input validado e sanitizado
- [ ] Queries usam prepared statements
- [ ] Endpoints protegidos têm `requireAuth`
- [ ] Dados sensíveis não aparecem em logs
- [ ] Sem secrets no código
- [ ] CORS configurado para origens corretas
- [ ] Erros de servidor não expõem stack trace para o cliente
