# Padrões de Código

## TypeScript

### Regras Gerais
- `strict: true` sempre ativado
- Sem `any` explícito — use `unknown` e faça narrowing
- Prefira `interface` a `type` para shapes de objeto
- Use `enum` para valores de domínio fixos (StatusAluno, TipoRole, etc.)
- `readonly` em propriedades que não devem mudar após construção

### Nomenclatura

| Artefato | Convenção | Exemplo |
|----------|-----------|---------|
| Classes | PascalCase | `AuthService`, `Pessoa` |
| Interfaces | PascalCase | `DadosAluno`, `RolePessoa` |
| Enums | PascalCase | `StatusPessoa`, `TipoRole` |
| Enum values | SCREAMING_SNAKE | `StatusPessoa.ATIVO` |
| Funções/métodos | camelCase | `getIdade()`, `isAtivo()` |
| Variáveis | camelCase | `novaGraduacao`, `usuarioAtual` |
| Constantes | SCREAMING_SNAKE | `MAX_LOGIN_ATTEMPTS` |
| Arquivos | PascalCase para classes | `AuthService.ts`, `Pessoa.ts` |
| Arquivos | camelCase para utils/config | `database.js`, `errorHandler.js` |

### Idioma no Código
- **Domínio de negócio**: português (Academia, Aluno, Graduacao, getIdade, promoverAluno)
- **Infraestrutura**: inglês (router, middleware, handler, client, repository)
- **Comentários**: português
- Nunca misture no mesmo identificador: `getAlunos()` ✓, `getStudents()` ✗ neste projeto

### Imports
```typescript
// 1. Node built-ins
import { readFile } from 'fs/promises';

// 2. Dependências externas
import express from 'express';
import jwt from 'jsonwebtoken';

// 3. Internos (ordem: config > types > models > services > utils)
import { supabase } from '../config/supabase.js';
import { TipoAluno, Sexo } from '../types/ibjjf.js';
import { Graduacao } from '../models/Graduacao.js';
import { AuthService } from '../services/AuthService.js';
```

Sempre com extensão `.js` em imports internos (ESM).

## Estrutura de Classes (Models)

```typescript
export class MinhaEntidade {
  // 1. Propriedades públicas (readonly primeiro, depois mutáveis)
  public readonly id?: string;
  public nome: string;

  // 2. Propriedades privadas
  private _cache?: any;

  // 3. Construtor
  constructor(dados: DadosMinhaEntidade) {
    // assign + validar
    this.validarDados();
  }

  // 4. Validação privada
  private validarDados(): void { ... }

  // 5. Getters/computed
  getIdade(): number { ... }
  isAtivo(): boolean { ... }

  // 6. Métodos de negócio
  promover(graduacao: Graduacao): void { ... }

  // 7. Atualização de estado
  atualizarStatus(novoStatus: Status): void { ... }

  // 8. Serialização
  toJSON(): Record<string, any> { ... }
}
```

## Express Controllers

```typescript
export class MeuController {
  static async metodo(req: Request, res: Response, next: NextFunction): Promise<void> {
    try {
      const { campo } = req.body;
      const resultado = await MeuService.operacao(campo);
      res.status(200).json({ success: true, data: resultado });
    } catch (error) {
      next(error);
    }
  }
}
```

## Services

- Sem acesso direto ao Express (sem req/res)
- Recebem e retornam tipos de domínio
- Lançam erros com mensagens claras
- Testáveis de forma isolada (injeção de dependência quando necessário)

## Validações

- Validação de input de usuário acontece nos Models (construtor)
- Validação de regras de negócio acontece nos Services
- Nunca confie em input externo sem validar

## Formatação

- 2 espaços de indentação
- Aspas simples para strings
- Ponto e vírgula obrigatório
- Trailing commas em objetos/arrays multiline
- Linha máxima: 120 caracteres
