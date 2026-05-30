# Estratégia de Testes

## Filosofia TDD

**Red → Green → Refactor**

1. **Red**: Escreva um teste que descreve o comportamento desejado. Ele falha porque o código não existe.
2. **Green**: Escreva o mínimo de código para o teste passar.
3. **Refactor**: Melhore o código mantendo os testes verdes.

> "Se não tem teste, não existe." — Todo comportamento crítico deve ter cobertura.

## Pirâmide de Testes

```
         /\
        /E2E\         ← Poucos, lentos, caros (Playwright)
       /──────\
      /Integração\    ← Médios, testam API + DB real
     /────────────\
    /  Unitários   \  ← Muitos, rápidos, isolados
   /────────────────\
```

## Framework: Vitest

O projeto usa **Vitest** por ser nativo com ESM, compatível com a API do Jest, e integrado com TypeScript sem configuração extra.

```bash
npm run test           # Executa todos os testes
npm run test:watch     # Modo watch (desenvolvimento)
npm run test:coverage  # Com relatório de cobertura
npm run test:unit      # Apenas unit tests
npm run test:int       # Apenas integration tests
```

## Tipos de Teste

### 1. Testes Unitários (`src/__tests__/unit/`)

Testam uma unidade de forma isolada. Dependências externas (banco, serviços externos) são **mockadas**.

**O que testar:**
- Todos os métodos dos Models (getIdade, isAtivo, getIMC, etc.)
- Validações do construtor (campos obrigatórios, formatos)
- Regras de negócio isoladas nos Services
- Funções utilitárias

**Exemplo:**
```typescript
describe('Aluno.getIMC()', () => {
  it('retorna IMC calculado quando peso e altura estão presentes', () => {
    const aluno = criarAluno({ peso: 80, altura: 175 });
    expect(aluno.getIMC()).toBe(26.12);
  });

  it('retorna null quando peso está ausente', () => {
    const aluno = criarAluno({ peso: undefined, altura: 175 });
    expect(aluno.getIMC()).toBeNull();
  });
});
```

### 2. Testes de Integração (`src/__tests__/integration/`)

Testam a interação entre camadas (Controller → Service → DB).  
Usam um banco de dados de teste real (Supabase dev ou SQLite em memória).

**O que testar:**
- Fluxos completos de autenticação
- CRUD de pessoas via API
- Queries de IBJJF contra banco real
- Persistência e leitura de dados

**Exemplo:**
```typescript
describe('POST /auth/login', () => {
  it('retorna token JWT para credenciais válidas', async () => {
    const res = await request(app)
      .post('/auth/login')
      .send({ username: 'master', senha: 'master@2025' });
    
    expect(res.status).toBe(200);
    expect(res.body.data.token).toBeDefined();
  });
});
```

### 3. Testes E2E (`src/__tests__/e2e/`)

Testam fluxos completos do ponto de vista do usuário.  
Usam ambiente próximo ao de produção.

Atualmente planejados para quando o frontend estiver disponível (Playwright).

## Estrutura de Arquivos de Teste

```
src/__tests__/
├── setup.ts                      # Configuração global dos testes
├── helpers/
│   ├── factories.ts              # Funções para criar objetos de teste
│   └── mocks.ts                  # Mocks reutilizáveis
├── unit/
│   ├── models/
│   │   ├── Academia.test.ts
│   │   ├── Aluno.test.ts
│   │   ├── Pessoa.test.ts
│   │   ├── Graduacao.test.ts
│   │   └── CategorizadorIBJJF.test.ts
│   ├── services/
│   │   ├── AuthService.test.ts
│   │   └── UsuarioService.test.ts
│   └── middleware/
│       └── auth.test.ts
└── integration/
    ├── auth.integration.test.ts
    └── pessoas.integration.test.ts
```

## Convenções de Teste

### Nomenclatura
- Arquivo: `NomeDoModulo.test.ts`
- Describe: Nome do módulo e método
- It/Test: Comportamento esperado em português

```typescript
describe('Academia', () => {
  describe('isAtiva()', () => {
    it('retorna true quando status é ATIVA', () => { ... });
    it('retorna false quando status é INATIVA', () => { ... });
  });
});
```

### Padrão AAA (Arrange, Act, Assert)
```typescript
it('calcula IMC corretamente', () => {
  // Arrange
  const aluno = criarAluno({ peso: 80, altura: 175 });

  // Act
  const imc = aluno.getIMC();

  // Assert
  expect(imc).toBe(26.12);
});
```

### Factories
Use factories para criar objetos de teste com defaults razoáveis:

```typescript
// helpers/factories.ts
export function criarAluno(overrides: Partial<DadosAluno> = {}): Aluno {
  return new Aluno({
    nome: 'João',
    sobrenome: 'Silva',
    email: 'joao@test.com',
    dataNascimento: new Date('1990-01-01'),
    sexo: Sexo.MASCULINO,
    academiaId: 'academia-123',
    dataMatricula: new Date('2024-01-01'),
    status: StatusAluno.ATIVO,
    ...overrides
  });
}
```

## Cobertura de Código

### Metas
| Tipo | Meta |
|------|------|
| Models | 90%+ |
| Services | 80%+ |
| Controllers | 70%+ |
| Utils | 80%+ |

### Executar Cobertura
```bash
npm run test:coverage
# Relatório em: coverage/index.html
```

## Mocks

### Mockando o IBJJFRepository
Os modelos `Graduacao` e `CategorizadorIBJJF` dependem do banco via `IBJJFRepository`.  
Em testes unitários, use `vi.mock()`:

```typescript
vi.mock('../../../services/IBJJFRepository.js', () => ({
  IBJJFRepository: vi.fn().mockImplementation(() => ({
    buscarGraduacao: vi.fn().mockResolvedValue({ ... }),
    buscarGraduacoes: vi.fn().mockResolvedValue({ ... }),
  }))
}));
```

## CI Integration

Ao configurar CI (GitHub Actions), os testes devem rodar em:
1. Push para qualquer branch
2. Pull Request para main

```yaml
- name: Run tests
  run: npm test
- name: Type check
  run: npm run build:check
```
