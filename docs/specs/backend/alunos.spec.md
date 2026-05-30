# Alunos — Spec

**Status:** Implementado  
**Módulo:** `src/models/Aluno.ts`

## Visão Geral

`Aluno` representa um estudante matriculado na academia. Herda as validações básicas de pessoa e adiciona comportamentos específicos como histórico de graduações, classificação IBJJF, e cálculo de tempo na academia.

## Regras de Negócio

1. Herda todas as validações de Pessoa (nome, email, dataNascimento, peso, altura)
2. `dataMatricula` é obrigatória e não pode ser futura além de hoje
3. Status: `ativo`, `inativo`, `suspenso`, `trancado`
4. Graduação atual é opcional — aluno pode estar matriculado sem faixa ainda atribuída
5. Ao promover, a graduação atual vai para o histórico antes de ser substituída
6. Tipo de aluno: `adulto` (>= 16 anos) ou `crianca` (< 16 anos) — determina sistema de faixas
7. IMC calculado apenas quando peso E altura estão presentes
8. Classificação IBJJF requer peso informado
9. Tempo na academia calculado em meses desde a matrícula

## Comportamentos (Given/When/Then)

### Tipo de aluno por idade
```
Given: aluno com 15 anos
When:  aluno.getTipoAluno()
Then:  TipoAluno.CRIANCA

Given: aluno com 16 anos
When:  aluno.getTipoAluno()
Then:  TipoAluno.ADULTO
```

### Promoção de faixa
```
Given: aluno com graduacaoAtual = faixaBranca, historicoGraduacoes = []
When:  aluno.promover(faixaAzul)
Then:  graduacaoAtual = faixaAzul
       historicoGraduacoes = [faixaBranca]
       updatedAt atualizado
```

### Promoção sem graduação anterior
```
Given: aluno sem graduacaoAtual
When:  aluno.promover(faixaBranca)
Then:  graduacaoAtual = faixaBranca
       historicoGraduacoes = [] (nada para mover)
```

### Cálculo de IMC
```
Given: aluno com peso=80, altura=175
When:  aluno.getIMC()
Then:  26.12

Given: aluno sem peso
When:  aluno.getIMC()
Then:  null
```

### Tempo na academia
```
Given: aluno matriculado há 6 meses (aprox 180 dias)
When:  aluno.getTempoNaAcademia()
Then:  6 (em meses, Math.floor)
```

### getUltimaGraduacao()
```
Given: aluno com graduacaoAtual = faixaAzul
When:  aluno.getUltimaGraduacao()
Then:  faixaAzul

Given: aluno sem graduacaoAtual mas com histórico
When:  aluno.getUltimaGraduacao()
Then:  última do histórico

Given: aluno sem graduação alguma
When:  aluno.getUltimaGraduacao()
Then:  null
```

### Atualização de peso inválido
```
Given: qualquer aluno
When:  aluno.atualizarPeso(400)
Then:  Error('Peso deve estar entre 10kg e 300kg')
```

### Atualização de altura inválida
```
Given: qualquer aluno
When:  aluno.atualizarAltura(30)
Then:  Error('Altura deve estar entre 50cm e 250cm')
```

### Status ativo
```
Given: aluno com status ATIVO
When:  aluno.isAtivo()
Then:  true

Given: aluno com status SUSPENSO
When:  aluno.isAtivo()
Then:  false
```

### Menor de idade
```
Given: aluno com 17 anos
When:  aluno.isMenorIdade()
Then:  true
```

## Schema de Dados

| Campo | Tipo | Regras |
|-------|------|--------|
| nome | string | min 2 chars |
| sobrenome | string | min 2 chars |
| email | string | formato válido |
| dataNascimento | Date | não futuro |
| sexo | 'M' \| 'F' | obrigatório |
| academiaId | string | obrigatório |
| dataMatricula | Date | obrigatório |
| status | StatusAluno | ativo/inativo/suspenso/trancado |
| peso | number? | 10-300 kg |
| altura | number? | 50-250 cm |
| graduacaoAtual | Graduacao? | opcional |
| historicoGraduacoes | Graduacao[] | default [] |

## Testes Requeridos

### Unitários (Aluno model)
- [ ] Construtor aceita dados mínimos válidos
- [ ] Construtor lança erro para nome inválido
- [ ] Construtor lança erro para email inválido
- [ ] Construtor lança erro para dataNascimento futura
- [ ] Construtor lança erro para peso fora do range
- [ ] Construtor lança erro para altura fora do range
- [ ] `getTipoAluno()` retorna CRIANCA para < 16
- [ ] `getTipoAluno()` retorna ADULTO para >= 16
- [ ] `getIdade()` calcula corretamente
- [ ] `getIMC()` calcula corretamente para peso e altura presentes
- [ ] `getIMC()` retorna null sem peso
- [ ] `getIMC()` retorna null sem altura
- [ ] `isAtivo()` reflete status
- [ ] `isMenorIdade()` retorna true para < 18
- [ ] `promover()` move graduação atual para histórico
- [ ] `promover()` define nova graduação como atual
- [ ] `promover()` sem graduação anterior não quebra
- [ ] `getUltimaGraduacao()` retorna atual quando existe
- [ ] `getUltimaGraduacao()` retorna último do histórico quando sem atual
- [ ] `getUltimaGraduacao()` retorna null sem nenhuma graduação
- [ ] `getTempoNaAcademia()` calcula meses corretamente
- [ ] `atualizarPeso()` valida range
- [ ] `atualizarAltura()` valida range
- [ ] `atualizarStatus()` atualiza e registra updatedAt
