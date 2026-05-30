# Design de API

## Princípios

1. **RESTful**: recursos como substantivos, verbos HTTP para ações
2. **Consistente**: mesmo formato de response em todos os endpoints
3. **Previsível**: nomes de campos em camelCase, erros com código
4. **Seguro**: autenticação em todos os endpoints não públicos
5. **Documentado**: cada endpoint deve ter uma spec correspondente

## URLs e Recursos

### Convenções de URL
```
/api/{recurso}           # coleção
/api/{recurso}/:id       # item específico
/api/{recurso}/:id/{sub} # sub-recurso
```

### Exemplos
```
GET    /api/pessoas              # Lista pessoas
POST   /api/pessoas              # Cria pessoa
GET    /api/pessoas/:id          # Busca por ID
PUT    /api/pessoas/:id          # Atualiza completo
PATCH  /api/pessoas/:id          # Atualiza parcial
DELETE /api/pessoas/:id          # Remove

# Sub-recursos
GET    /api/pessoas/:id/graduacoes     # Histórico de faixas
POST   /api/pessoas/:id/promover       # Promover para admin/professor
```

### Regras
- URLs sempre em minúsculas e kebab-case
- Substantivos no plural para coleções
- Português para domínio de negócio: `/api/pessoas`, `/api/academias`, `/api/graduacoes`

## Métodos HTTP

| Método | Uso | Body | Idempotente |
|--------|-----|------|-------------|
| GET | Leitura | Não | Sim |
| POST | Criação | Sim | Não |
| PUT | Atualização completa | Sim | Sim |
| PATCH | Atualização parcial | Sim | Não |
| DELETE | Remoção | Não | Sim |

## Response Format

### Sucesso
```json
{
  "success": true,
  "data": { ... },
  "message": "Operação realizada com sucesso"
}
```

### Lista Paginada
```json
{
  "success": true,
  "data": {
    "items": [...],
    "total": 150,
    "page": 1,
    "limit": 20,
    "totalPages": 8
  }
}
```

### Erro
```json
{
  "success": false,
  "error": "Mensagem legível para o usuário",
  "code": "VALIDATION_ERROR",
  "details": [
    { "field": "email", "message": "Email inválido" }
  ]
}
```

## Códigos HTTP

| Status | Quando usar |
|--------|-------------|
| 200 OK | Sucesso (GET, PUT, PATCH) |
| 201 Created | Recurso criado com sucesso (POST) |
| 204 No Content | Sucesso sem retorno (DELETE) |
| 400 Bad Request | Input inválido, erro de validação |
| 401 Unauthorized | Não autenticado (token ausente/inválido) |
| 403 Forbidden | Autenticado mas sem permissão |
| 404 Not Found | Recurso não encontrado |
| 409 Conflict | Recurso já existe (email duplicado, etc.) |
| 422 Unprocessable | Dados válidos mas regra de negócio violada |
| 423 Locked | Conta bloqueada |
| 500 Internal Server Error | Erro inesperado no servidor |

## Paginação

Use query params:
```
GET /api/pessoas?page=1&limit=20&order=nome&dir=asc
```

Parâmetros padrão:
- `page`: 1 (baseado em 1)
- `limit`: 20 (máximo 100)
- `order`: `createdAt`
- `dir`: `desc`

## Filtros

```
GET /api/pessoas?status=ativo&role=aluno&academiaId=xxx
```

## Autenticação

Todos os endpoints protegidos requerem:
```
Authorization: Bearer <jwt_token>
```

Endpoints públicos:
- `POST /auth/login`
- `POST /auth/setup-master`
- `GET /health`

## Versionamento

Atualmente sem versionamento de URL. Quando necessário:
```
/api/v2/pessoas
```

Por agora, breaking changes são tratadas através de deprecation com aviso antecipado.

## Headers

### Request
```
Content-Type: application/json
Authorization: Bearer <token>
```

### Response
```
Content-Type: application/json
X-Request-Id: <uuid>    (futuro)
```

## Tratamento de Erros no Controller

```typescript
static async criar(req: Request, res: Response, next: NextFunction) {
  try {
    const dados = req.body;
    const pessoa = await PessoaService.criar(dados);
    res.status(201).json({ success: true, data: pessoa });
  } catch (error) {
    if (error instanceof ValidationError) {
      res.status(400).json({
        success: false,
        error: error.message,
        code: 'VALIDATION_ERROR',
        details: error.details
      });
      return;
    }
    next(error); // handler centralizado
  }
}
```
