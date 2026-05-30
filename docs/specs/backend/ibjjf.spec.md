# IBJJF — Spec

**Status:** Implementado  
**Módulo:** `src/models/CategorizadorIBJJF.ts`, `src/services/IBJJFRepository.ts`

## Visão Geral

O sistema IBJJF (International Brazilian Jiu-Jitsu Federation) categoriza atletas para competições. A categorização é baseada em: idade (faixa etária), sexo, peso (categoria de peso), e tipo de kimono. Todos os dados de referência são armazenados no banco e consultados via `IBJJFRepository`.

## Faixas Etárias (15 categorias)

| Código | Nome | Idade |
|--------|------|-------|
| INFANTIL_A | Infantil A | 4-5 |
| INFANTIL_B | Infantil B | 6-7 |
| INFANTIL_C | Infantil C | 8-9 |
| INFANTO_JUVENIL_A | Infanto-Juvenil A | 10-11 |
| INFANTO_JUVENIL_B | Infanto-Juvenil B | 12-13 |
| INFANTO_JUVENIL_C | Infanto-Juvenil C | 14-15 |
| JUVENIL | Juvenil | 16-17 |
| ADULTO | Adulto | 18-29 |
| MASTER_1 | Master 1 | 30-35 |
| MASTER_2 | Master 2 | 36-40 |
| MASTER_3 | Master 3 | 41-45 |
| MASTER_4 | Master 4 | 46-50 |
| MASTER_5 | Master 5 | 51-55 |
| MASTER_6 | Master 6 | 56-60 |
| MASTER_7 | Master 7 | 61+ |

## Categorias de Peso Adulto Masculino (Com Kimono)

| Código | Categoria | Até (kg) |
|--------|-----------|----------|
| GALO | Galo | 57.5 |
| PLUMA | Pluma | 64 |
| PENA | Pena | 70 |
| LEVE | Leve | 76 |
| MEIO_MÉDIO | Meio-Médio | 82.3 |
| MÉDIO | Médio | 88.3 |
| MEIO_PESADO | Meio-Pesado | 94.3 |
| PESADO | Pesado | 100.5 |
| SUPER_PESADO | Super-Pesado | 107 |
| PESADISSIMO | Pesadíssimo | Sem limite |

## Regras de Negócio

1. `CategorizadorIBJJF.initialize(client)` deve ser chamado na inicialização
2. Atletas menores de 16 anos são classificados como "Infantil" — peso varia por evento
3. Sem peso informado, a categoria de peso não pode ser determinada
4. Sexo é obrigatório para determinar categoria de peso
5. Resultado sempre inclui: faixaEtaria, categoriaPeso, sexo, idade, peso, tipoKimono

## Comportamentos (Given/When/Then)

### Categorização completa — adulto masculino
```
Given: idade=25, sexo='M', peso=83, comKimono=true
When:  CategorizadorIBJJF.obterCategoriaCompleta({ idade, sexo, peso }, true)
Then:  {
         faixaEtaria: 'Adulto',
         codigoFaixaEtaria: 'ADULTO',
         categoriaPeso: 'Meio-Pesado',
         sexo: 'Masculino',
         tipoKimono: 'Com Kimono (Gi)'
       }
```

### Categorização — atleta infantil
```
Given: idade=10, sexo='M', peso=40, comKimono=true
When:  CategorizadorIBJJF.determinarCategoriaPeso(40, 'M', 10, true)
Then:  { categoria: 'Infantil', observacao: 'Categorias infantis variam por evento' }
```

### Categorização sem peso
```
Given: { idade: 25, sexo: 'M' } — sem peso
When:  CategorizadorIBJJF.obterCategoriaCompleta({ idade: 25, sexo: 'M' })
Then:  {
         faixaEtaria: 'Adulto',
         categoriaPeso: 'Não definida',
         peso: 'Não informado',
         ...
       }
```

### Faixa etária por idade
```
Given: idade = 32
When:  CategorizadorIBJJF.determinarFaixaEtaria(32)
Then:  { faixaEtaria: 'Master 1', codigo: 'MASTER_1' }

Given: idade = 18
When:  CategorizadorIBJJF.determinarFaixaEtaria(18)
Then:  { faixaEtaria: 'Adulto', codigo: 'ADULTO' }
```

### No-Gi (sem kimono)
```
Given: idade=25, sexo='M', peso=83, comKimono=false
When:  CategorizadorIBJJF.obterCategoriaCompleta({ idade, sexo, peso }, false)
Then:  tipoKimono: 'Sem Kimono (No-Gi)'
       (categorias de peso podem diferir)
```

### Sem inicialização
```
Given: CategorizadorIBJJF não inicializado
When:  CategorizadorIBJJF.determinarFaixaEtaria(25)
Then:  Error('CategorizadorIBJJF não foi inicializado. Chame initialize() primeiro.')
```

## Contrato de API

### POST `/api/ibjjf/categorizar`
```json
// Request
{
  "idade": 25,
  "sexo": "M",
  "peso": 83,
  "comKimono": true
}

// Response 200
{
  "success": true,
  "data": {
    "faixaEtaria": "Adulto",
    "codigoFaixaEtaria": "ADULTO",
    "categoriaPeso": "Meio-Pesado",
    "codigoCategoriaPeso": "MEIO_PESADO",
    "sexo": "Masculino",
    "idade": 25,
    "peso": 83,
    "tipoKimono": "Com Kimono (Gi)"
  }
}
```

## Testes Requeridos

### Unitários com mock do banco
- [ ] `obterCategoriaCompleta()` retorna categorização completa para adulto masculino
- [ ] `obterCategoriaCompleta()` retorna categorização completa para adulta feminina
- [ ] `obterCategoriaCompleta()` retorna 'Não definida' para peso ausente
- [ ] `obterCategoriaCompleta()` retorna null para idade/sexo ausentes
- [ ] `determinarFaixaEtaria()` mapeia idade 25 para ADULTO
- [ ] `determinarFaixaEtaria()` mapeia idade 32 para MASTER_1
- [ ] `determinarFaixaEtaria()` mapeia idade 10 para INFANTO_JUVENIL_A
- [ ] `determinarCategoriaPeso()` retorna 'Infantil' para idade < 16
- [ ] `determinarCategoriaPeso()` retorna categoria correta para adulto 83kg M
- [ ] `isInitialized()` retorna false sem initialize()
- [ ] Lança erro para qualquer operação async sem initialize()

### Integração (com banco real)
- [ ] `POST /api/ibjjf/categorizar` — retorna categorização completa
- [ ] `GET /api/ibjjf/faixas-etarias` — lista todas as 15 faixas
- [ ] `GET /api/ibjjf/graduacoes/adulto` — lista faixas de adultos
- [ ] `GET /api/ibjjf/graduacoes/crianca` — lista faixas de crianças
