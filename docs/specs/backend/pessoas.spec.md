# Pessoas — Spec

**Status:** Implementado  
**Módulo:** `src/models/Pessoa.ts`, `src/services/PessoaService.ts`

## Visão Geral

`Pessoa` é a entidade central do sistema. Representa qualquer indivíduo cadastrado na academia — pode ter múltiplos papéis simultâneos (aluno, professor, funcionário, administrador). A mesma pessoa pode ser aluno e professor ao mesmo tempo.

## Regras de Negócio

1. Nome e sobrenome: mínimo 2 caracteres
2. Email único no sistema, formato válido
3. CPF único (quando fornecido)
4. Data de nascimento não pode ser no futuro
5. Peso válido: 10–300 kg; altura válida: 50–250 cm
6. Uma pessoa pode ter múltiplos roles, mas não dois ativos do mesmo tipo
7. Roles não são deletados — são inativados (dataFim preenchida)
8. Status: `ativo`, `inativo`, `suspenso`, `trancado`
9. Todos os membros pertencem a uma `academia`

## Tipos de Role

| Role | Tipo | Dados Específicos |
|------|------|-------------------|
| `aluno` | TipoRole.ALUNO | DadosAluno (matrícula, graduação, professor) |
| `professor` | TipoRole.PROFESSOR | DadosProfessor (faixa, especialidades, horários) |
| `funcionario` | TipoRole.FUNCIONARIO | DadosFuncionario (cargo, departamento) |
| `administrador` | TipoRole.ADMINISTRADOR | DadosAdministrador (nível, permissões) |

## Comportamentos (Given/When/Then)

### Criação válida
```
Given: dados válidos (nome, email, dataNascimento, sexo, academiaId, status)
When:  new Pessoa(dados)
Then:  instância criada sem erros
```

### Validação de nome
```
Given: nome com 1 caractere
When:  new Pessoa({ nome: 'A', ... })
Then:  Error('Nome deve ter pelo menos 2 caracteres')
```

### Adição de role
```
Given: pessoa sem role de professor
When:  pessoa.adicionarRole(roleProfessor)
Then:  role adicionado, updatedAt atualizado
```

### Duplicação de role
```
Given: pessoa com role de aluno ativo
When:  pessoa.adicionarRole(outroRoleAluno)
Then:  Error('Pessoa já possui o papel aluno ativo')
```

### Remoção de role
```
Given: pessoa com role de aluno ativo
When:  pessoa.removerRole(TipoRole.ALUNO)
Then:  role.status = INATIVO, role.dataFim = now()
```

### Promoção para administrador
```
Given: pessoa sem role de administrador
When:  pessoa.promoverParaAdministrador('admin')
Then:  role ADMINISTRADOR adicionado com permissões de admin
       permissoes inclui: gerenciar_academia, gerenciar_usuarios, gerenciar_alunos, gerenciar_professores
```

### Promoção master
```
Given: pessoa sem role de administrador
When:  pessoa.promoverParaAdministrador('master')
Then:  permissoes inclui: sistema_completo + todas as demais
       sistemaCompleto = true
```

### Cálculo de IMC
```
Given: pessoa com peso=80kg e altura=175cm
When:  pessoa.getIMC()
Then:  26.12

Given: pessoa sem altura
When:  pessoa.getIMC()
Then:  null
```

### Tipo de aluno por idade
```
Given: pessoa com 15 anos
When:  pessoa.getTipoAluno()
Then:  TipoAluno.CRIANCA

Given: pessoa com 16 anos
When:  pessoa.getTipoAluno()
Then:  TipoAluno.ADULTO
```

### Verificação de menor de idade
```
Given: pessoa com 17 anos
When:  pessoa.isMenorIdade()
Then:  true

Given: pessoa com 18 anos
When:  pessoa.isMenorIdade()
Then:  false
```

### Atualização de peso inválido
```
Given: qualquer pessoa
When:  pessoa.atualizarPeso(5)   // menor que 10
Then:  Error('Peso deve estar entre 10kg e 300kg')
```

## Permissões por Role

| Ação | Aluno | Professor | Funcionário | Admin (gerente) | Admin (admin/master) |
|------|-------|-----------|-------------|-----------------|----------------------|
| Ver próprios dados | ✓ | ✓ | ✓ | ✓ | ✓ |
| Ver dados de alunos | ✗ | ✓ | ✗ | ✓ | ✓ |
| Editar dados de alunos | ✗ | ✓ | ✗ | ✓ | ✓ |
| Gerenciar academia | ✗ | ✗ | ✗ | ✗ | ✓ |
| Gerenciar usuários | ✗ | ✗ | ✗ | ✗ | ✓ |

## Testes Requeridos

### Unitários (Pessoa model)
- [ ] Construtor aceita dados válidos
- [ ] Construtor lança erro para nome < 2 chars
- [ ] Construtor lança erro para email inválido
- [ ] Construtor lança erro para dataNascimento no futuro
- [ ] Construtor lança erro para peso < 10 ou > 300
- [ ] Construtor lança erro para altura < 50 ou > 250
- [ ] `getIdade()` calcula corretamente antes e depois do aniversário
- [ ] `getNomeCompleto()` retorna "nome sobrenome"
- [ ] `getTipoAluno()` retorna CRIANCA para < 16, ADULTO para >= 16
- [ ] `isMenorIdade()` retorna true para < 18
- [ ] `getIMC()` calcula corretamente (peso / altura²)
- [ ] `getIMC()` retorna null sem peso ou altura
- [ ] `isAtivo()` reflete status
- [ ] `temRole()` detecta role ativo
- [ ] `adicionarRole()` adiciona novo role
- [ ] `adicionarRole()` lança erro ao duplicar role ativo
- [ ] `removerRole()` inativa role existente
- [ ] `promoverParaAdministrador('master')` inclui sistema_completo
- [ ] `promoverParaAdministrador('gerente')` inclui apenas gerenciar_alunos/professores
- [ ] `podeGerenciarAcademia()` exige permissão gerenciar_academia
- [ ] `podeGerenciarAlunos()` retorna true para admin ou professor
