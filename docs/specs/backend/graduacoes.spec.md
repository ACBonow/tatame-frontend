# Graduações — Spec

**Status:** Implementado  
**Módulo:** `src/models/Graduacao.ts`, `src/services/IBJJFRepository.ts`

## Visão Geral

Sistema de faixas do Jiu-Jitsu baseado nas regras da IBJJF. Adultos e crianças têm sistemas de faixas distintos. Os dados de referência (faixas válidas, graus permitidos, tempos mínimos) ficam no banco e são consultados via `IBJJFRepository`.

## Sistemas de Faixas

### Adultos (>= 16 anos)
| Faixa | Código | Graus Máximos |
|-------|--------|---------------|
| Branca | BRANCA | 4 |
| Azul | AZUL | 4 |
| Roxa | ROXA | 4 |
| Marrom | MARROM | 4 |
| Preta | PRETA | 6 |
| Coral | CORAL | 0 |
| Vermelha | VERMELHA | 0 |

### Crianças (< 16 anos)
| Faixa | Código |
|-------|--------|
| Branca | BRANCA |
| Cinza-Branca | CINZA_BRANCA |
| Cinza | CINZA |
| ... (13 faixas no total) | |
| Verde-Preta | VERDE_PRETA |

## Tempos Mínimos IBJJF (Adultos)

| Faixa Atual | Tempo Mínimo para Próxima |
|-------------|--------------------------|
| Branca | 24 meses |
| Azul | 24 meses |
| Roxa | 18 meses |
| Marrom | 12 meses |
| Preta (entre graus) | 36 meses |

Crianças: 4 meses entre graduações.

## Regras de Negócio

1. `Graduacao.initialize(client)` deve ser chamado antes de qualquer operação async
2. Validação de faixa/grau requer consulta ao banco
3. Não é possível comparar graduações de tipos diferentes (adulto vs criança)
4. `podeSerPromovidoPorTempo()` funciona sem banco (apenas data + regra local)
5. Tempo mínimo é uma recomendação — o professor pode promover antes

## Comportamentos (Given/When/Then)

### Construção da graduação
```
Given: { faixa: 'AZUL', graus: 2, tipoAluno: 'adulto', dataGraduacao }
When:  new Graduacao(dados)
Then:  instância criada com as propriedades corretas
       graus defaults para 0 quando não informado
```

### Tempo mínimo — adulto
```
Given: faixa = 'BRANCA', tipoAluno = adulto
When:  Graduacao.getTempoMinimoProximaGraduacao('BRANCA', TipoAluno.ADULTO)
Then:  24 (meses)
```

### Tempo mínimo — criança
```
Given: qualquer faixa, tipoAluno = crianca
When:  Graduacao.getTempoMinimoProximaGraduacao('CINZA', TipoAluno.CRIANCA)
Then:  4 (meses)
```

### podeSerPromovidoPorTempo() — tempo suficiente
```
Given: faixa AZUL adulto, dataUltimaGraduacao = 25 meses atrás
When:  graduacao.podeSerPromovidoPorTempo(dataUltimaGraduacao)
Then:  true
```

### podeSerPromovidoPorTempo() — tempo insuficiente
```
Given: faixa AZUL adulto, dataUltimaGraduacao = 12 meses atrás
When:  graduacao.podeSerPromovidoPorTempo(dataUltimaGraduacao)
Then:  false
```

### podeSerPromovidoPorTempo() — sem data anterior
```
Given: qualquer graduação, sem dataUltimaGraduacao
When:  graduacao.podeSerPromovidoPorTempo(undefined)
Then:  true (sem referência, não bloqueia)
```

### toJSON()
```
Given: graduação com todos os campos
When:  graduacao.toJSON()
Then:  objeto com faixa, graus, tipoAluno, dataGraduacao, professorResponsavel
```

### Validação com banco (mock) — faixa inválida
```
Given: repository mockado retornando null para 'FAIXA_INVALIDA'
When:  Graduacao.validarGraduacao('FAIXA_INVALIDA', 0, TipoAluno.ADULTO)
Then:  { valido: false, erro: 'Faixa inválida para este tipo de aluno' }
```

### Sem inicialização
```
Given: Graduacao não inicializado (sem chamar initialize())
When:  Graduacao.validarGraduacao(...)
Then:  Error('Graduacao não foi inicializada. Chame initialize() primeiro.')
```

## Testes Requeridos

### Unitários (Graduacao model — sem banco)
- [ ] Construtor cria instância corretamente
- [ ] Construtor define graus=0 quando não informado
- [ ] `getTempoMinimoProximaGraduacao()` retorna 24 para BRANCA adulto
- [ ] `getTempoMinimoProximaGraduacao()` retorna 24 para AZUL adulto
- [ ] `getTempoMinimoProximaGraduacao()` retorna 18 para ROXA adulto
- [ ] `getTempoMinimoProximaGraduacao()` retorna 12 para MARROM adulto
- [ ] `getTempoMinimoProximaGraduacao()` retorna 36 para PRETA adulto
- [ ] `getTempoMinimoProximaGraduacao()` retorna 4 para qualquer faixa criança
- [ ] `podeSerPromovidoPorTempo()` retorna true sem data anterior
- [ ] `podeSerPromovidoPorTempo()` retorna true com tempo suficiente
- [ ] `podeSerPromovidoPorTempo()` retorna false com tempo insuficiente
- [ ] `toJSON()` serializa todos os campos corretamente
- [ ] `isInitialized()` retorna false antes do initialize

### Unitários com mock do banco
- [ ] `validarGraduacao()` retorna { valido: true } para faixa válida
- [ ] `validarGraduacao()` retorna { valido: false } para faixa inválida
- [ ] `validarGraduacao()` retorna { valido: false } para grau inválido
- [ ] `validarGraduacao()` lança erro sem initialize()
- [ ] `getProximaGraduacao()` retorna próximo grau quando disponível
- [ ] `getProximaGraduacao()` retorna próxima faixa quando no grau máximo
- [ ] `getProximaGraduacao()` retorna null na graduação máxima
