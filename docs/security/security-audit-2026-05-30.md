# Relatório de Auditoria de Segurança

**Data:** 2026-05-30  
**Escopo:** tatame-backend — análise estática do código-fonte  
**Método:** Revisão manual + análise de fluxo de dados  
**Analista:** Claude Code (Sonnet 4.6)

---

## Resumo Executivo

Foram identificadas **8 vulnerabilidades confirmadas** com confiança ≥ 80% de exploitabilidade real. Três são de severidade **Crítica** e devem ser corrigidas antes de qualquer deploy em produção.

| Severidade | Quantidade |
|-----------|-----------|
| Crítica   | 3 |
| Alta      | 5 |
| Total     | 8 |

---

## Vulnerabilidades Críticas

### VULN-001 — Credenciais do Master Expostas em Endpoint Público
**Arquivo:** `src/routes/index.ts:119-123`  
**Severidade:** Crítica  
**Confiança:** 10/10

**Descrição:** O endpoint `GET /api/docs` é público (sem `requireAuth`) e retorna o username e senha do usuário master em texto plano no corpo da resposta JSON.

**Código vulnerável:**
```typescript
masterUser: {
  username: 'master',
  password: 'master@2025',   // ← exposto publicamente
  note: 'Troca de senha obrigatória no primeiro login'
}
```

**Cenário de Exploração:**
1. Atacante faz `GET /api/docs` sem nenhuma autenticação
2. Recebe `{ "username": "master", "password": "master@2025" }`
3. Faz login com as credenciais antes do administrador legítimo
4. Obtém acesso administrativo completo ao sistema

**Correção:**
```typescript
// Remover completamente a senha do response
masterUser: {
  username: 'master',
  note: 'Credenciais definidas durante setup. Troca obrigatória no primeiro login.'
}
```

---

### VULN-002 — Endpoint de Setup Retorna Senha em Texto Plano sem Autenticação
**Arquivo:** `src/routes/usuarios.ts:137-176`  
**Severidade:** Crítica  
**Confiança:** 10/10

**Descrição:** O endpoint `POST /auth/setup-master` não exige autenticação e retorna a senha do master `'master@2025'` em texto plano no corpo da resposta HTTP. Adicionalmente, não há verificação se o setup já foi executado antes.

**Código vulnerável:**
```typescript
res.status(201).json({
  success: true,
  usuario: {
    username: 'master',
    senha: 'master@2025',   // ← retorna senha em texto plano
    forcarTrocaSenha: true
  }
});
```

**Cenário de Exploração:**
1. Atacante descobre a URL `/auth/setup-master`
2. Faz `POST /auth/setup-master` com qualquer `academiaId`
3. Recebe a senha do master na resposta
4. Obtém acesso administrativo ao sistema

**Correção:**
```typescript
// 1. Nunca retornar a senha no response
res.status(201).json({
  success: true,
  message: 'Usuário master criado. Acesse com as credenciais configuradas.',
  usuario: { username: 'master', forcarTrocaSenha: true }
});

// 2. Adicionar proteção para execução única
const masterExistente = await this.usuarioService.buscarPorUsername('master');
if (masterExistente) {
  res.status(409).json({ error: 'Setup já executado', code: 'ALREADY_SETUP' });
  return;
}
```

---

### VULN-003 — Senha do Master Hardcoded no Código-Fonte
**Arquivo:** `src/models/Usuario.ts:141-148`  
**Severidade:** Crítica  
**Confiança:** 10/10

**Descrição:** A senha inicial do usuário master `'master@2025'` está embutida diretamente no código-fonte. Qualquer pessoa com acesso ao repositório conhece as credenciais de administrador de todas as instâncias do sistema.

**Código vulnerável:**
```typescript
static async criarUsuarioMaster(pessoaId: string): Promise<Usuario> {
  return await this.criar({
    username: 'master',
    senha: 'master@2025',   // ← hardcoded em código-fonte público
    pessoaId,
    forcarTrocaSenha: true
  });
}
```

**Cenário de Exploração:**
1. Atacante lê o código-fonte (GitHub público, vazamento, ex-funcionário)
2. Acessa o sistema com `master` / `master@2025` antes da troca obrigatória
3. Acesso completo ao sistema

**Correção:**
```typescript
static async criarUsuarioMaster(pessoaId: string, senha?: string): Promise<Usuario> {
  const senhaInicial = senha || process.env.MASTER_INITIAL_PASSWORD;
  if (!senhaInicial) {
    throw new Error('MASTER_INITIAL_PASSWORD env var é obrigatória');
  }
  return await this.criar({
    username: 'master',
    senha: senhaInicial,
    pessoaId,
    forcarTrocaSenha: true
  });
}
```

---

## Vulnerabilidades Altas

### VULN-004 — JWT_SECRET com Fallbacks Diferentes em Arquivos Distintos
**Arquivos:** `src/middleware/auth.ts:18`, `src/models/Usuario.ts:264,273`  
**Severidade:** Alta  
**Confiança:** 9/10

**Descrição:** Dois arquivos distintos definem o fallback do `JWT_SECRET` com valores diferentes. Se a variável de ambiente não estiver configurada, tokens gerados por `Usuario.ts` (`'tatame-secret-key'`) não serão validados por `auth.ts` (`'default_secret'`), e vice-versa. Ambos os valores são previsíveis e públicos.

**Código vulnerável:**
```typescript
// src/middleware/auth.ts:18
const JWT_SECRET = process.env.JWT_SECRET || 'default_secret';

// src/models/Usuario.ts:264 e 273
const secret = process.env.JWT_SECRET || 'tatame-secret-key';
```

**Cenário de Exploração:**
1. `JWT_SECRET` não configurado no ambiente de deploy
2. Atacante conhece `'tatame-secret-key'` pelo código-fonte
3. Forja JWT: `{ "userId": "admin-uuid", "roles": ["administrador"], "permissoes": ["sistema_completo"] }`
4. Assina com `'tatame-secret-key'` e usa no endpoint correto
5. Acesso como administrador

**Correção:**
```typescript
// src/config/jwt.ts — fonte única da verdade
if (!process.env.JWT_SECRET) {
  throw new Error('JWT_SECRET environment variable é obrigatória');
}
export const JWT_SECRET = process.env.JWT_SECRET;
export const JWT_EXPIRES_IN = process.env.JWT_EXPIRES_IN || '24h';
```
Substituir todas as referências a `process.env.JWT_SECRET || '...'` pela importação centralizada.

---

### VULN-005 — Rotas de Pessoa Sem Verificação de Role
**Arquivo:** `src/routes/pessoa.ts:9-13`  
**Severidade:** Alta  
**Confiança:** 10/10

**Descrição:** Todas as rotas `/api/pessoas` usam apenas `requireAuth` (verifica que existe um token válido) sem qualquer verificação de role ou permissão. Qualquer usuário autenticado — incluindo alunos — pode listar, criar, editar e deletar qualquer pessoa do sistema.

**Código vulnerável:**
```typescript
router.get('/',    requireAuth, (req, res) => pessoaController.getAll(req, res));
router.post('/',   requireAuth, (req, res) => pessoaController.create(req, res));
router.put('/:id', requireAuth, (req, res) => pessoaController.update(req, res));
router.delete('/:id', requireAuth, (req, res) => pessoaController.delete(req, res));
```

**Cenário de Exploração:**
1. Aluno autenticado faz `GET /api/pessoas` → recebe dados pessoais (CPF, RG, endereço, telefone) de todos os alunos e professores
2. Faz `DELETE /api/pessoas/{professor-id}` → remove professor do sistema
3. Faz `PUT /api/pessoas/{admin-id}` com `{ "roles": [...] }` → altera roles do administrador

**Correção:**
```typescript
router.get('/',    requireAuth, requireRole(['administrador', 'professor']), pessoaController.getAll);
router.post('/',   requireAuth, requireRole(['administrador']), pessoaController.create);
router.put('/:id', requireAuth, verificarProprioOuAdmin, pessoaController.update);
router.delete('/:id', requireAuth, requireRole(['administrador']), pessoaController.delete);
```

---

### VULN-006 — PessoaService.getAll() Retorna Dados de Todas as Academias
**Arquivo:** `src/services/PessoaService.ts:22-25`  
**Severidade:** Alta  
**Confiança:** 10/10

**Descrição:** A query de listagem de pessoas não filtra por `academia_id`. Em um ambiente com múltiplas academias, um usuário autenticado de uma academia obtém dados de todas as outras academias do sistema.

**Código vulnerável:**
```typescript
async getAll(): Promise<DadosPessoa[]> {
  const result = await sql`SELECT * FROM pessoas ORDER BY created_at DESC;`;
  // ↑ sem WHERE academia_id = ?
  return result.map((row: any) => this.mapPessoa(row));
}
```

**Correção:**
```typescript
async getAll(academiaId: string): Promise<DadosPessoa[]> {
  const result = await sql`
    SELECT * FROM pessoas 
    WHERE academia_id = ${academiaId}
    ORDER BY created_at DESC;
  `;
  return result.map((row: any) => this.mapPessoa(row));
}
```
O `academiaId` deve ser extraído do token JWT do usuário autenticado (`req.usuario.academiaId`), nunca do body da requisição.

---

### VULN-007 — PessoaService.update() Sem Verificação de Proprietário
**Arquivo:** `src/services/PessoaService.ts:33-56` + `src/controllers/PessoaController.ts:39-46`  
**Severidade:** Alta  
**Confiança:** 10/10

**Descrição:** O endpoint `PUT /api/pessoas/:id` aceita qualquer `id` e atualiza o registro correspondente sem verificar se o usuário autenticado tem permissão sobre aquela pessoa. Combinado com VULN-005 (sem role check na rota), qualquer usuário autenticado pode modificar qualquer pessoa do sistema, inclusive alterar `academiaId`.

**Código vulnerável:**
```typescript
// Controller — não verifica ownership
async update(req: Request, res: Response) {
  const pessoa = await this.pessoaService.update(req.params.id, req.body);
  res.json(pessoa);
}

// Service — sem WHERE academia_id
const result = await sql`
  UPDATE pessoas SET ...
  WHERE id = ${id}   -- ← qualquer id, sem verificação
  RETURNING *;
`;
```

**Correção:**
```typescript
// Adicionar academia_id ao WHERE para isolamento
const result = await sql`
  UPDATE pessoas SET ...
  WHERE id = ${id} AND academia_id = ${academiaId}
  RETURNING *;
`;
if (result.rowCount === 0) {
  throw new NotFoundError('Pessoa não encontrada');
}
```

---

### VULN-008 — Escalada de Privilégio Cross-Academia via Promoção de Roles
**Arquivo:** `src/services/UsuarioService.ts:218-261` + `src/routes/usuarios.ts:46-56`  
**Severidade:** Alta  
**Confiança:** 9/10

**Descrição:** As operações `promoverParaAdministrador()` e `promoverParaProfessor()` não validam se a pessoa a ser promovida pertence à mesma academia do usuário que está executando a ação. Um administrador de uma academia pode promover pessoas de outras academias a administradores.

**Código vulnerável:**
```typescript
async promoverParaAdministrador(pessoaId: string, nivel: 'master' | 'admin' | 'gerente'): Promise<void> {
  const pessoa = await this.buscarPessoaPorId(pessoaId);
  // ↑ busca sem filtro de academia_id
  if (!pessoa) throw new Error('Pessoa não encontrada');
  pessoa.promoverParaAdministrador(nivel);
  await this.atualizarPessoa(pessoa);
}
```

**Cenário de Exploração:**
1. Administrador da Academia A conhece o UUID de uma pessoa na Academia B
2. Chama `POST /auth/pessoa/{uuid-academia-b}/promover-admin`
3. Pessoa da Academia B agora tem role de `administrador` na Academia A
4. Ou: cria usuário com esse pessoaId e faz login com privilégios elevados

**Correção:**
```typescript
async promoverParaAdministrador(pessoaId: string, nivel: string, academiaIdDoAdmin: string): Promise<void> {
  const pessoa = await this.buscarPessoaPorId(pessoaId);
  if (!pessoa || pessoa.academiaId !== academiaIdDoAdmin) {
    throw new NotFoundError('Pessoa não encontrada');
  }
  // ...
}
```

---

## Itens Verificados e Não Vulneráveis

| Item | Arquivo | Resultado |
|------|---------|-----------|
| SQL Injection | `src/services/IBJJFRepository.ts` | ✅ Seguro — usa `$1, $2, $3` parameterizados |
| Configuração de banco | `src/config/database.js` | ✅ Usa `process.env.DATABASE_URL`, sem hardcode |
| Configuração Supabase | `src/config/supabase.js` | ✅ Usa `process.env`, lança erro se ausente |
| Error handler | `src/utils/errorHandler.js` | ✅ Não expõe stack trace em respostas HTTP |
| bcrypt rounds | `src/services/AuthService.ts` | ✅ 12 rounds |
| Brute force protection | `src/services/AuthService.ts` | ✅ Lockout após 5 tentativas |

---

## Plano de Remediação

### Prioridade Imediata (antes de qualquer deploy)
1. **VULN-001**: Remover senha do response de `/api/docs`
2. **VULN-002**: Remover senha do response de `/setup-master` e adicionar proteção de idempotência
3. **VULN-003**: Mover senha inicial do master para `MASTER_INITIAL_PASSWORD` env var
4. **VULN-004**: Centralizar `JWT_SECRET` em `src/config/jwt.ts` com throw se ausente

### Prioridade Alta (antes de colocar usuários reais)
5. **VULN-005**: Adicionar verificação de role em todas as rotas de pessoas
6. **VULN-006**: Filtrar `getAll()` por `academiaId` do token JWT
7. **VULN-007**: Adicionar `AND academia_id = ?` no UPDATE de pessoas
8. **VULN-008**: Validar que `pessoaId` pertence à academia do admin que executa a promoção

---

## Variáveis de Ambiente Obrigatórias para Produção

```bash
JWT_SECRET=<mínimo 32 caracteres aleatórios, ex: openssl rand -base64 32>
MASTER_INITIAL_PASSWORD=<senha forte gerada aleatoriamente>
DATABASE_URL=<connection string do banco>
SUPABASE_URL=<url do projeto supabase>
SUPABASE_KEY=<chave anon do supabase>
```

Nenhum desses valores deve aparecer em código-fonte, documentação pública ou respostas de endpoints.
