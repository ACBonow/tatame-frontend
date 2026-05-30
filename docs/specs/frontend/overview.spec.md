# Frontend — Spec de Visão Geral

**Status:** Planejado  
**Repositório:** `tatame-frontend`

## Visão Geral

Interface web para o sistema Tatame. Consome a API do backend e fornece dashboards, formulários e relatórios para gestão da academia.

## Stack Recomendada

| Tecnologia | Escolha | Justificativa |
|------------|---------|---------------|
| Framework | Next.js 14+ (App Router) | SSR, file-based routing, deploy Vercel nativo |
| Linguagem | TypeScript | Consistência com backend, type safety |
| Estilização | Tailwind CSS + shadcn/ui | Rápido, componentes acessíveis |
| Estado global | Zustand ou Jotai | Leve, sem boilerplate |
| Dados do servidor | TanStack Query (React Query) | Cache, loading states, revalidação |
| Formulários | React Hook Form + Zod | Performance, validação type-safe |
| Testes | Vitest + Testing Library | Unitários; Playwright para E2E |

## Módulos Planejados

### 1. Autenticação
- Página de login
- Logout
- Troca de senha obrigatória (forcar_troca_senha)
- Proteção de rotas (middleware Next.js)

### 2. Dashboard
- Resumo: total de alunos ativos, professores, receita do mês
- Aniversariantes da semana
- Alunos com faixa a renovar
- Aulas de hoje

### 3. Gestão de Alunos
- Lista com filtros (status, faixa, professor)
- Cadastro / edição de aluno
- Perfil do aluno (foto, faixa, histórico de graduações)
- Categorização IBJJF automática
- Ação: promover faixa

### 4. Gestão de Professores
- Lista de professores
- Perfil: faixa, especialidades, horários disponíveis
- Alunos atribuídos

### 5. Academia
- Dados cadastrais da academia
- Horário de funcionamento
- Modalidades e infraestrutura

### 6. IBJJF
- Calculadora de categoria para competição
- Filtro: idade + sexo + peso + kimono
- Resultado: faixa etária + categoria de peso

### 7. Usuários (Admin)
- Lista de usuários do sistema
- Criar usuário / vincular a pessoa
- Ativar / desativar / resetar senha

## Estrutura de Diretórios (Next.js App Router)

```
tatame-frontend/
├── app/
│   ├── (auth)/
│   │   └── login/page.tsx
│   ├── (dashboard)/
│   │   ├── layout.tsx             # Layout autenticado + sidebar
│   │   ├── page.tsx               # Dashboard home
│   │   ├── alunos/
│   │   │   ├── page.tsx           # Lista de alunos
│   │   │   ├── novo/page.tsx      # Cadastro
│   │   │   └── [id]/page.tsx      # Perfil do aluno
│   │   ├── professores/
│   │   ├── academia/
│   │   ├── ibjjf/
│   │   └── usuarios/
│   └── api/                       # Route handlers (proxy para backend)
├── components/
│   ├── ui/                        # shadcn/ui base
│   ├── alunos/                    # Componentes de alunos
│   └── shared/                    # Componentes reutilizáveis
├── lib/
│   ├── api.ts                     # Client HTTP (fetch wrapper)
│   ├── auth.ts                    # Helpers de autenticação
│   └── utils.ts
├── hooks/
│   ├── useAlunos.ts
│   └── useAuth.ts
├── types/
│   └── api.ts                     # Types espelhando backend DTOs
└── middleware.ts                   # Proteção de rotas
```

## Autenticação no Frontend

```typescript
// middleware.ts — protege rotas autenticadas
export function middleware(request: NextRequest) {
  const token = request.cookies.get('tatame-token');
  if (!token && !request.nextUrl.pathname.startsWith('/login')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }
}
```

Token JWT armazenado em cookie httpOnly (set via route handler), não em localStorage.

## Convenções de Testes Frontend

### Unitários (Vitest + Testing Library)
- Componentes renderizam sem crash
- Formulários validam campos obrigatórios
- Hooks retornam estado correto

### E2E (Playwright)
- Login e logout funcionam
- Cadastro de aluno completo
- Promoção de faixa
- Categorização IBJJF

## Próximos Passos

1. Inicializar projeto Next.js: `npx create-next-app@latest tatame-frontend --typescript --tailwind --app`
2. Configurar shadcn/ui
3. Implementar autenticação (spec por módulo)
4. Criar spec detalhada para cada módulo antes de implementar
