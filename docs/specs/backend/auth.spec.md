# Autenticação — Spec

**Status:** Implementado  
**Módulo:** `src/services/AuthService.ts`, `src/controllers/AuthController.ts`

## Visão Geral

O sistema de autenticação controla o acesso à API. Usa JWT para sessões stateless e bcrypt para armazenamento seguro de senhas. Protege contra brute force com bloqueio automático de contas.

## Regras de Negócio

1. Credenciais válidas (username + senha) devolvem um JWT com validade de 24h
2. Após 5 tentativas falhas consecutivas, a conta é bloqueada por 30 minutos
3. Senhas devem ter: mínimo 8 chars, 1 maiúscula, 1 minúscula, 1 número, 1 especial
4. O usuário master inicial tem username `master` e deve trocar a senha no primeiro login
5. Apenas um usuário master pode existir
6. Toda tentativa de login é registrada em `logs_login` (IP, user agent, resultado)
7. O token não pode ser revogado antes da expiração (stateless)

## Comportamentos (Given/When/Then)

### Login com sucesso
```
Given: usuário existe, está ativo, não está bloqueado
When:  POST /auth/login com username e senha corretos
Then:  200 OK com token JWT e dados do usuário
       tentativas_login resetadas para 0
       ultimo_login atualizado
       log_login inserido com sucesso=true
```

### Login com senha errada
```
Given: usuário existe, está ativo, tentativas_login = 3
When:  POST /auth/login com senha incorreta
Then:  401 Unauthorized
       tentativas_login incrementado para 4
       log_login inserido com sucesso=false
```

### Bloqueio automático
```
Given: usuário com tentativas_login = 4
When:  POST /auth/login com senha incorreta
Then:  401 Unauthorized
       tentativas_login = 5
       bloqueado_ate = now() + 30 minutos
       log_login inserido com sucesso=false
```

### Acesso com conta bloqueada
```
Given: usuário com bloqueado_ate no futuro
When:  POST /auth/login (qualquer senha)
Then:  423 Locked com informação de quando desbloqueia
```

### Desbloqueio automático por tempo
```
Given: usuário com bloqueado_ate no passado
When:  POST /auth/login com senha correta
Then:  200 OK (bloqueo expirado, acesso permitido)
       tentativas_login resetadas para 0
       bloqueado_ate = null
```

### Troca de senha obrigatória
```
Given: usuário com forcar_troca_senha = true
When:  POST /auth/login com credenciais corretas
Then:  403 Forbidden com code FORCE_PASSWORD_CHANGE
       usuário deve usar PUT /auth/trocar-senha antes de continuar
```

### Setup do master
```
Given: tabela usuarios vazia
When:  POST /auth/setup-master
Then:  201 Created com usuário master criado
       forcar_troca_senha = true no master criado
```

```
Given: master já existe
When:  POST /auth/setup-master
Then:  409 Conflict
```

### Validação de senha fraca
```
Given: qualquer contexto de criação/troca de senha
When:  senha não atende os requisitos mínimos
Then:  400 Bad Request com mensagem descrevendo o requisito violado
```

## Contrato de API

Ver [api-contracts.md](../../architecture/api-contracts.md#autenticação)

## Schema de Dados

### usuarios (tabela)
| Campo | Tipo | Regras |
|-------|------|--------|
| username | VARCHAR(50) | Único, 3+ chars, `/^[a-zA-Z0-9._-]+$/` |
| senha_hash | VARCHAR(255) | bcrypt 12 rounds |
| tentativas_login | INTEGER | 0-5, reset no sucesso |
| bloqueado_ate | TIMESTAMPTZ | NULL = liberado |
| forcar_troca_senha | BOOLEAN | true = login bloqueado após auth |

## Testes Requeridos

### Unitários (AuthService)
- [ ] `login()` retorna token para credenciais válidas
- [ ] `login()` lança erro para senha incorreta
- [ ] `login()` lança erro para usuário inativo
- [ ] `login()` lança erro para conta bloqueada (bloqueado_ate futuro)
- [ ] `login()` permite acesso quando bloqueado_ate está no passado
- [ ] `incrementarTentativasFalhas()` bloqueia após 5 tentativas
- [ ] `validarForcaSenha()` aceita senhas fortes
- [ ] `validarForcaSenha()` rejeita senha sem maiúscula
- [ ] `validarForcaSenha()` rejeita senha sem número
- [ ] `validarForcaSenha()` rejeita senha curta
- [ ] `gerarToken()` retorna JWT válido com payload correto
- [ ] `verificarToken()` retorna payload para token válido
- [ ] `verificarToken()` lança erro para token expirado

### Integração
- [ ] `POST /auth/login` — fluxo completo com banco real
- [ ] `POST /auth/setup-master` — cria master e rejeita duplicata
- [ ] `GET /auth/perfil` — retorna dados do usuário autenticado
- [ ] `PUT /auth/trocar-senha` — altera senha com validação
