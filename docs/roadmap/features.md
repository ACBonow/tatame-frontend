# Roadmap de Features

## Legenda

| Status | Símbolo |
|--------|---------|
| Concluído | ✅ |
| Em desenvolvimento | 🔄 |
| Planejado (próximo) | 📋 |
| Planejado (futuro) | 🔮 |
| Ideia / backlog | 💡 |

---

## Fase 1 — MVP (Foundation)

### Backend
- ✅ Autenticação JWT com brute force protection
- ✅ Models: Pessoa, Aluno, Professor, Academia, Graduacao
- ✅ Sistema IBJJF (faixas etárias + categorias de peso)
- ✅ Deploy Vercel + Supabase
- 📋 Migration V4: tabela pessoas
- 📋 Migration V4.1: tabela academias
- 📋 Migration V5: tabela alunos/matrículas
- 📋 API CRUD alunos
- 📋 API CRUD professores
- 📋 Endpoint promoção de faixa
- 📋 Testes unitários (Vitest) — models + services
- 📋 Testes de integração — endpoints auth + pessoas

### Frontend
- 📋 Setup Next.js + Tailwind + shadcn/ui
- 📋 Autenticação (login, logout, troca de senha)
- 📋 Dashboard home (resumo)
- 📋 Lista e cadastro de alunos
- 📋 Perfil do aluno + histórico de faixas
- 📋 Calculadora IBJJF
- 📋 Lista de professores
- 📋 Perfil da academia

---

## Fase 2 — Gestão Operacional

### Frequência
- 🔮 Controle de presença por aula
- 🔮 Registro de aulas (modalidade, professor, data, participantes)
- 🔮 Relatório de frequência por aluno
- 🔮 Alerta de baixa frequência

### Planos e Mensalidades
- 🔮 Cadastro de planos (mensal, trimestral, anual)
- 🔮 Vínculo aluno ↔ plano
- 🔮 Controle de vencimento de mensalidades
- 🔮 Dashboard financeiro (receita, inadimplência)

### Cronograma
- 🔮 Grade de aulas por academia (dia + horário + professor)
- 🔮 Visualização semanal de agenda

---

## Fase 3 — Analytics e Relatórios

- 🔮 Relatório de evolução de alunos (tempo em cada faixa)
- 🔮 Relatório de graduações realizadas
- 🔮 Dashboard de retention (alunos ativos vs. cancelamentos)
- 🔮 Exportação para CSV/PDF
- 🔮 Comparativo mensal de matrículas

---

## Fase 4 — Features Avançadas

### Multi-tenant
- 💡 Suporte a múltiplas academias numa instalação
- 💡 Painel de rede de academias

### Comunicação
- 💡 Notificações por email (aniversário de graduação, vencimento de plano)
- 💡 Integração WhatsApp Business (alertas de mensalidade)

### Competições
- 💡 Registro de competições (IBJJF, regionais)
- 💡 Inscrição de alunos em torneios
- 💡 Histórico de resultados

### App Mobile
- 💡 App React Native para professores
- 💡 Chamada de presença via QR Code
- 💡 Notificações push

### Integração IBJJF
- 💡 Importar calendário oficial de eventos
- 💡 Verificar eligibilidade de graduação para competição

---

## Decisões de Produto Pendentes

| Questão | Opções | Decisão |
|---------|--------|---------|
| Multi-tenant | Sim (rede) vs Não (1 academia) | Pendente |
| Pagamentos | Integração (Stripe, Asaas) vs manual | Pendente |
| Mobile | React Native vs PWA vs nenhum | Pendente |
| Open Source | Público vs privado | Pendente |
