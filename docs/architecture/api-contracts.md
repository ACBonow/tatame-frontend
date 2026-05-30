# Contratos de API

## Formato Padrão de Response

```typescript
// Sucesso (2xx)
{
  success: true,
  data: T,
  message?: string
}

// Erro (4xx / 5xx)
{
  success: false,
  error: string,        // Mensagem legível
  code?: string,        // Código de erro interno
  details?: unknown     // Detalhes extras (dev only)
}
```

## Autenticação

### POST `/auth/login`
```typescript
// Request
{ username: string, senha: string }

// Response 200
{
  success: true,
  data: {
    token: string,       // JWT 24h
    usuario: {
      id: string,
      username: string,
      pessoaId: string,
      roles: string[],
      permissoes: string[]
    }
  }
}

// Erros
// 401 — credenciais inválidas
// 423 — conta bloqueada (com bloqueado_ate)
// 403 — forcar_troca_senha = true
```

### POST `/auth/setup-master`
```typescript
// Request: sem body
// Response 201 — cria usuário master padrão (apenas se não existir)
// 409 — master já existe
```

### GET `/auth/perfil`
```typescript
// Header: Authorization: Bearer <token>
// Response 200
{
  success: true,
  data: {
    id: string,
    username: string,
    pessoa: PessoaDTO,
    permissoes: string[],
    ultimoLogin: string | null
  }
}
```

### PUT `/auth/trocar-senha`
```typescript
// Request
{ senhaAtual: string, novaSenha: string }
// Response 200 — senha alterada
// 400 — senha fraca (min 8 chars, maiúscula, minúscula, número, especial)
// 401 — senha atual incorreta
```

## Pessoas

### GET `/api/pessoas`
```typescript
// Query: ?page=1&limit=20&status=ativo&role=aluno
// Response 200
{
  success: true,
  data: {
    items: PessoaDTO[],
    total: number,
    page: number,
    limit: number
  }
}
```

### POST `/api/pessoas`
```typescript
// Request
{
  nome: string,           // min 2 chars
  sobrenome: string,      // min 2 chars
  email: string,          // válido
  dataNascimento: string, // ISO date, não futuro
  sexo: 'M' | 'F',
  academiaId: string,
  status: 'ativo' | 'inativo' | 'suspenso' | 'trancado',
  // opcionais:
  telefone?: string,
  cpf?: string,
  peso?: number,          // 10-300 kg
  altura?: number,        // 50-250 cm
  roles?: RoleInput[]
}

// Response 201
{ success: true, data: PessoaDTO }

// Erros
// 400 — dados inválidos (com lista de campos)
// 409 — email ou CPF já cadastrado
```

### GET `/api/pessoas/:id`
```typescript
// Response 200: { success: true, data: PessoaDTO }
// 404 — não encontrada
```

### PUT `/api/pessoas/:id`
```typescript
// Request: Partial<PessoaInput> (campos a atualizar)
// Response 200: { success: true, data: PessoaDTO }
// 404 — não encontrada
```

## IBJJF

### POST `/api/ibjjf/categorizar`
```typescript
// Request
{
  idade: number,
  sexo: 'M' | 'F',
  peso: number,
  comKimono?: boolean  // default true
}

// Response 200
{
  success: true,
  data: {
    faixaEtaria: string,
    codigoFaixaEtaria: string,
    categoriaPeso: string,
    codigoCategoriaPeso: string,
    sexo: string,
    idade: number,
    peso: number,
    tipoKimono: string
  }
}
```

### GET `/api/ibjjf/faixas-etarias`
```typescript
// Response 200: lista de todas as faixas etárias IBJJF
```

### GET `/api/ibjjf/graduacoes/:tipo`
```typescript
// :tipo = 'adulto' | 'crianca'
// Response 200: mapa de graduações com ordem e graus permitidos
```

## DTOs Comuns

### PessoaDTO
```typescript
{
  id: string,
  nome: string,
  sobrenome: string,
  nomeCompleto: string,
  email: string,
  dataNascimento: string,
  idade: number,
  sexo: 'M' | 'F',
  status: string,
  roles: RoleDTO[],
  academiaId: string,
  isAtivo: boolean,
  isAluno: boolean,
  isProfessor: boolean,
  imc: number | null,
  createdAt: string,
  updatedAt: string
}
```

### RoleDTO
```typescript
{
  tipo: 'aluno' | 'professor' | 'funcionario' | 'administrador',
  status: 'ativo' | 'inativo' | 'suspenso' | 'pausado',
  dataInicio: string,
  dataFim?: string,
  dadosEspecificos: DadosAluno | DadosProfessor | DadosFuncionario | DadosAdministrador
}
```

## Códigos de Erro

| Code | HTTP | Descrição |
|------|------|-----------|
| `INVALID_CREDENTIALS` | 401 | Username/senha incorretos |
| `ACCOUNT_LOCKED` | 423 | Muitas tentativas, conta bloqueada |
| `TOKEN_EXPIRED` | 401 | JWT expirado |
| `TOKEN_INVALID` | 401 | JWT malformado ou inválido |
| `FORBIDDEN` | 403 | Sem permissão para este recurso |
| `FORCE_PASSWORD_CHANGE` | 403 | Deve trocar senha antes de continuar |
| `NOT_FOUND` | 404 | Recurso não encontrado |
| `CONFLICT` | 409 | Recurso já existe (email, cpf, username) |
| `VALIDATION_ERROR` | 400 | Dados de entrada inválidos |
| `INTERNAL_ERROR` | 500 | Erro interno (log no servidor) |
