# Especificações — Spec Driven Development

## O que é uma Spec?

Uma spec (especificação) é um documento que descreve o comportamento esperado de um módulo **antes** da implementação. Serve como contrato entre os desenvolvedores e como fonte da verdade para os testes.

## Template de Spec

```markdown
# [Nome do Módulo] — Spec

## Visão Geral
Descrição de alto nível do que o módulo faz e por quê existe.

## Regras de Negócio
Lista das regras que governam o comportamento.

## Comportamentos (Given/When/Then)
Cenários descritos no formato BDD.

## Contrato de API
Endpoints, request/response shapes, headers.

## Schema de Dados
Tipos, validações, constraints.

## Casos de Erro
Erros esperados e seus códigos HTTP.

## Testes Requeridos
Checklist dos testes que devem existir.
```

## Status dos Specs

| Status | Descrição |
|--------|-----------|
| `Rascunho` | Em elaboração, ainda não revisado |
| `Em Review` | Aguardando aprovação do time |
| `Aprovado` | Pronto para implementação |
| `Implementado` | Código e testes existem |
| `Deprecado` | Não é mais válido |

## Processo de Aprovação

1. Autor cria o spec e abre PR
2. Tech Lead e pelo menos 1 dev revisam
3. Após aprovação, testes TDD são escritos
4. Implementação começa somente após testes Red (falhando)
