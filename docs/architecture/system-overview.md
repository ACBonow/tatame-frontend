# Arquitetura do Sistema — Visão Geral

## Diagrama de Alto Nível

```
┌─────────────────────────────────────────────────────────┐
│                     TATAME SYSTEM                       │
│                                                         │
│   ┌──────────────┐         ┌──────────────────────┐    │
│   │   Frontend   │ ──────► │   Backend API         │    │
│   │  (Next.js)   │  HTTPS  │  (Node/Express/TS)    │    │
│   └──────────────┘         └──────────┬───────────┘    │
│                                        │                │
│                             ┌──────────▼───────────┐    │
│                             │   Supabase / Postgres │    │
│                             │   (PostgreSQL + Auth) │    │
│                             └──────────────────────┘    │
└─────────────────────────────────────────────────────────┘

Deploy: Vercel (Frontend + Backend serverless functions)
```

## Componentes

### Frontend (tatame-frontend)
- **Framework**: Next.js (a definir — App Router)
- **Deploy**: Vercel (static + SSR)
- **Responsabilidade**: Interface do usuário, dashboards, formulários

### Backend (tatame-backend)
- **Framework**: Express.js + TypeScript
- **Deploy**: Vercel serverless functions (`api/index.ts`)
- **Responsabilidade**: Lógica de negócio, autenticação, acesso ao banco

### Banco de Dados
- **Plataforma**: Supabase (PostgreSQL gerenciado)
- **Migrações**: Flyway (versionadas em `sql/migrations/`)
- **Autenticação**: JWT próprio (não Supabase Auth)

## Princípios de Arquitetura

### 1. Separação de Responsabilidades
```
Request → Route → Middleware → Controller → Service → Repository → DB
```
- **Routes**: apenas definição de endpoints e middleware chain
- **Controllers**: parse request/response, delegam para services
- **Services**: lógica de negócio pura
- **Repository**: acesso ao banco (queries SQL)
- **Models**: entidades com validação e comportamento de domínio

### 2. Stateless
O backend não mantém estado em memória. Cada request é independente. Estado fica no banco.

### 3. Security First
- JWT para autenticação (24h de expiração)
- bcrypt (12 rounds) para senhas
- Helmet para headers HTTP
- CORS configurado explicitamente
- Input validation em todas as entradas externas

### 4. Domain-Driven
Modelos refletem o domínio real (academia, aluno, professor, faixa). Termos em português para o domínio, inglês para infraestrutura.

## Fluxo de Autenticação

```
Cliente → POST /auth/login (username + senha)
       ← JWT token (24h)

Cliente → GET /api/recurso (Authorization: Bearer <token>)
Backend → valida JWT → extrai userId + roles
       → verifica permissões → executa lógica
       ← response
```

## Ambientes

| Ambiente | Backend | Frontend | Banco |
|----------|---------|----------|-------|
| Development | localhost:3000 | localhost:3001 | Supabase (dev project) |
| Preview | Vercel preview URL | Vercel preview URL | Supabase (dev project) |
| Production | Vercel prod | Vercel prod | Supabase (prod project) |
