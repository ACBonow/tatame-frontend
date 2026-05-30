# MVP — Produto Mínimo Viável

## Definição

O MVP do Tatame permite que uma academia gerencie seus alunos e professores, controle o sistema de graduações e consulte categorias IBJJF. É funcional e utilizável sem features avançadas como financeiro, relatórios ou múltiplas academias.

## Escopo do MVP

### Backend (Em desenvolvimento)

#### Concluído
- [x] Sistema de autenticação JWT com bcrypt
- [x] Proteção contra brute force (bloqueio automático)
- [x] Modelo de dados de Pessoa (roles múltiplos)
- [x] Modelo de Aluno com cálculos (IMC, idade, tipo IBJJF)
- [x] Modelo de Academia com validação de CNPJ
- [x] Sistema de Graduações (adulto e criança)
- [x] Categorização IBJJF (faixas etárias + peso)
- [x] Migrations Flyway (V1–V3)
- [x] Deploy Vercel configurado

#### Pendente para MVP
- [ ] Migration V4: tabela `pessoas` no banco
- [ ] Migration V4.1: tabela `academias` no banco  
- [ ] Migration V5: tabela `alunos` com planos
- [ ] CRUD completo de alunos via API
- [ ] CRUD completo de professores via API
- [ ] Endpoint de promoção de faixa
- [ ] Testes automatizados (unit + integration)

### Frontend (Não iniciado)

#### Necessário para MVP
- [ ] Setup Next.js + Tailwind + shadcn/ui
- [ ] Tela de login
- [ ] Dashboard com resumo
- [ ] Lista e cadastro de alunos
- [ ] Perfil do aluno com histórico de faixas
- [ ] Calculadora IBJJF
- [ ] Lista de professores
- [ ] Perfil da academia

## Critérios de Aceitação do MVP

1. Um administrador consegue fazer login no sistema
2. É possível cadastrar um aluno com nome, contato e faixa atual
3. É possível promover um aluno para a próxima faixa
4. É possível consultar a categoria IBJJF de qualquer atleta
5. O sistema funciona em produção no Vercel com banco Supabase

## O que NÃO está no MVP

- Módulo financeiro (mensalidades, cobranças)
- Controle de frequência / chamada
- Planos de aula e cronograma
- Relatórios e analytics avançados
- Múltiplas academias (multi-tenant)
- App mobile
- Notificações por email/WhatsApp
- Integração com sistema IBJJF oficial

## Timeline Estimada

| Marco | Estimativa |
|-------|-----------|
| Migrations V4-V5 + CRUD alunos | 1 semana |
| Testes backend (unit + integration) | 1 semana |
| Setup frontend + autenticação | 1 semana |
| Dashboard + CRUD alunos frontend | 2 semanas |
| Testes E2E + QA | 1 semana |
| **MVP completo** | **~6 semanas** |
