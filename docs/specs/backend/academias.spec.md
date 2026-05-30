# Academias — Spec

**Status:** Implementado  
**Módulo:** `src/models/Academia.ts`

## Visão Geral

Representa uma academia de Jiu-Jitsu ou artes marciais. É a entidade raiz do sistema — toda pessoa pertence a uma academia. Contém informações cadastrais, de funcionamento e infraestrutura.

## Regras de Negócio

1. Nome mínimo: 2 caracteres
2. Email válido, obrigatório
3. Telefone: mínimo 10 dígitos
4. Endereço obrigatório: CEP e cidade no mínimo
5. CNPJ: quando fornecido, deve ser válido (algoritmo de validação)
6. Modalidades: pelo menos 1 obrigatória
7. Status: `ativa`, `inativa`, `suspenso`, `pendente`
8. Horário de funcionamento: por dia da semana, com flag `fechado`

## Comportamentos (Given/When/Then)

### Criação válida
```
Given: dados mínimos válidos (nome, email, telefone, endereço, modalidades)
When:  new Academia(dados)
Then:  instância criada com status e modalidades corretos
```

### CNPJ inválido
```
Given: CNPJ com formato incorreto ou dígitos verificadores errados
When:  new Academia({ cnpj: '00.000.000/0000-00', ... })
Then:  Error('CNPJ inválido')
```

### CNPJ sem modalidade
```
Given: modalidades = []
When:  new Academia({ modalidades: [], ... })
Then:  Error('Academia deve ter pelo menos uma modalidade')
```

### isAtiva()
```
Given: academia com status ATIVA
When:  academia.isAtiva()
Then:  true

Given: academia com status INATIVA
When:  academia.isAtiva()
Then:  false
```

### isAbertaAgora() — sem horário configurado
```
Given: academia sem horarioFuncionamento
When:  academia.isAbertaAgora()
Then:  true (assume aberta por padrão)
```

### isAbertaAgora() — dia fechado
```
Given: academia com horarioFuncionamento, hoje marcado como fechado=true
When:  academia.isAbertaAgora()
Then:  false
```

### isAbertaAgora() — dentro do horário
```
Given: academia com abertura 08:00 e fechamento 22:00
       hora atual = 14:30
When:  academia.isAbertaAgora()
Then:  true
```

### getTempoFuncionamento()
```
Given: academia fundada há 3 anos
When:  academia.getTempoFuncionamento()
Then:  3

Given: academia sem dataFundacao
When:  academia.getTempoFuncionamento()
Then:  null
```

### adicionarModalidade()
```
Given: academia com modalidades = ['Jiu-Jitsu']
When:  academia.adicionarModalidade('Muay Thai')
Then:  modalidades = ['Jiu-Jitsu', 'Muay Thai']
```

### adicionarModalidade() duplicada
```
Given: academia com modalidades = ['Jiu-Jitsu']
When:  academia.adicionarModalidade('Jiu-Jitsu')
Then:  modalidades ainda = ['Jiu-Jitsu'] (sem duplicata)
```

### getEnderecoCompleto()
```
Given: academia com endereço preenchido
When:  academia.getEnderecoCompleto()
Then:  string formatada "Rua X, 100, Bairro, Cidade - UF, CEP: 00000-000"
```

## Schema de Dados

| Campo | Tipo | Regras |
|-------|------|--------|
| nome | string | min 2 chars |
| email | string | formato válido |
| telefone | string | min 10 dígitos |
| cnpj | string? | formato 00.000.000/0000-00, algoritmo válido |
| endereco.cep | string | obrigatório |
| endereco.cidade | string | obrigatório |
| modalidades | string[] | mínimo 1 |
| status | StatusAcademia | ativa/inativa/suspenso/pendente |
| horarioFuncionamento | Record<string, {abertura, fechamento, fechado?}> | opcional |

## Testes Requeridos

### Unitários (Academia model)
- [ ] Construtor aceita dados mínimos válidos
- [ ] Construtor lança erro para nome < 2 chars
- [ ] Construtor lança erro para email inválido
- [ ] Construtor lança erro para telefone < 10 dígitos
- [ ] Construtor lança erro para endereço sem CEP
- [ ] Construtor lança erro para CNPJ inválido
- [ ] Construtor lança erro para modalidades vazia
- [ ] `isAtiva()` reflete status corretamente
- [ ] `isAbertaAgora()` retorna true sem horário configurado
- [ ] `isAbertaAgora()` retorna false quando fechado=true
- [ ] `isAbertaAgora()` retorna true dentro do horário
- [ ] `isAbertaAgora()` retorna false fora do horário
- [ ] `getTempoFuncionamento()` calcula anos desde fundação
- [ ] `getTempoFuncionamento()` retorna null sem dataFundacao
- [ ] `adicionarModalidade()` adiciona nova modalidade
- [ ] `adicionarModalidade()` não duplica modalidade existente
- [ ] `removerModalidade()` remove modalidade existente
- [ ] `getEnderecoCompleto()` formata endereço corretamente
- [ ] `adicionarCertificacao()` não duplica certificações
