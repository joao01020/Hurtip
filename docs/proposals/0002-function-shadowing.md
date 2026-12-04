# 0002 — Function Shadowing

- **Status:** Em revisão
- **Data:** 02/12/2026
- **Categoria:** Runtime / Function Resolution
- **Branch:** `feature/console-io`
- **Proposta relacionada:** [0001 — Console I/O](0001-console-io.md)

## 1. Contexto

Antes da implementação desta proposta, as funções internas eram verificadas antes das funções declaradas pelo programador. Como as funções internas não pertencem ao mesmo registro de funções personalizadas, uma declaração com nome coincidente pode ser aceita sem que a função declarada seja selecionada durante uma chamada não qualificada.

Exemplo:

```hurtip
function write(message)
{
    view("Mensagem: " + message)
}

write("Hello")
```

Na implementação inicial de Console I/O, a saída observada para esse tipo de conflito é `Hello`, pois a função interna tinha prioridade.

## 2. Objetivo

Introduzir shadowing de funções, permitindo que funções declaradas pelo programador ocultem funções internas durante a resolução de chamadas não qualificadas.

A mudança busca preservar a liberdade de escolha de nomes, estabelecer uma regra previsível e evitar complexidade arquitetural prematura.

## 3. Decisão proposta

Para chamadas não qualificadas, adotar a seguinte ordem de resolução:

1. Funções do namespace atual, quando aplicável.
2. Funções globais declaradas pelo programador.
3. Funções internas da linguagem (built-ins).
4. Erro de função não encontrada, caso nenhuma correspondência exista.

A resolução deve considerar a existência da função pelo nome. Uma vez selecionada, erros de argumentos ou de execução não devem provocar uma tentativa de chamada à função interna de mesmo nome.

As chamadas qualificadas devem preservar as regras atuais de resolução de módulos e bibliotecas.

O shadowing não permite declarações duplicadas no mesmo registro. A validação existente de duplicidade permanece inalterada.

## 4. Comportamento esperado

### 4.1. Funções internas sem conflito

```hurtip
write("Hello")
```

Saída esperada: `Hello`, sem quebra de linha.

### 4.2. Funções personalizadas com nomes coincidentes

```hurtip
function write(message)
{
    view("Mensagem: " + message)
}

write("Hello")
```

Saída esperada após a implementação:

```text
Mensagem: Hello
```

### 4.3. Funções em módulos

Uma função do namespace atual deve ter prioridade sobre uma função global ou interna de mesmo nome. Chamadas qualificadas devem continuar selecionando a função do namespace indicado.

### 4.4. Recursão

```hurtip
function write(message)
{
    write(message)
}
```

Uma chamada a essa função selecionará novamente a própria função personalizada. O exemplo demonstra resolução recursiva, não um programa destinado à execução sem condição de parada.

## 5. Escopo técnico

A implementação deve concentrar-se na resolução de chamadas no interpretador, reutilizando os registros existentes.

Não estão previstas alterações no lexer, parser, AST, tipos de dados ou mecanismo de declaração de funções. Não será criado um novo registro de built-ins nesta etapa.

A regra abrange as funções internas `view()`, `write()` e `read()`.

## 6. Compatibilidade e limitações

Programas sem conflitos de nomes devem manter seu comportamento atual. Programas que declaram funções com nomes internos poderão apresentar um comportamento diferente, pois a função personalizada passará a ter prioridade.

O shadowing não substitui nem remove a implementação interna: altera apenas a seleção da função durante a chamada.

Nesta proposta, não será introduzido um mecanismo explícito para acessar uma função interna ocultada, como `builtin.write()`. Essa possibilidade poderá ser avaliada futuramente.

A disponibilidade das funções declaradas continuará seguindo as regras atuais de registro e execução. Não será introduzido hoisting de funções.

## 7. Critérios de aceitação

- [x] Funções internas funcionam normalmente na ausência de conflitos.
- [x] Funções globais podem ocultar funções internas.
- [x] Funções do namespace atual têm prioridade sobre funções globais e internas.
- [x] Chamadas qualificadas preservam o comportamento existente.
- [x] Erros de argumentos não provocam fallback para outra função.
- [x] Declarações duplicadas no mesmo registro continuam gerando erro.
- [x] Chamadas recursivas preservam a resolução esperada.
- [x] Funções inexistentes continuam gerando erro.
- [x] Os 197 testes existentes na branch continuam passando.
- [x] Novos testes são executados no Linux e no Windows.
- [x] A documentação da linguagem descreve a nova regra.

## 8. Fora do escopo

- Shadowing de variáveis e alterações nas regras de escopo.
- Sobrecarga de funções por assinatura.
- Registro centralizado de funções internas.
- Namespace explícito para acesso a built-ins ocultadas.
- Alterações no sistema híbrido de bibliotecas.

## 9. Considerações finais

A proposta estabelece uma regra de resolução de funções que favorece a liberdade do programador sem exigir uma refatoração ampla do interpretador.

A implementação deverá ser registrada em commits independentes das funcionalidades de Console I/O, permitindo revisão e validação isoladas. O status da proposta deverá ser atualizado conforme o desenvolvimento e a integração.

## 10. Implementação e validação

A implementação foi realizada na branch `feature/console-io`,
reutilizando os registros de funções existentes no interpretador.

### Commits

- `b0a1422` — Implementação do function shadowing.
- `66b57e3` — Testes automatizados de function shadowing.

### Resultados no Linux

- Testes manuais: 10 de 10 cenários validados.
- Testes específicos automatizados: 10 de 10 aprovados.
- Regressão completa: 207 de 207 testes aprovados.
- Tempo da regressão completa: 7,25 segundos.
- Nenhuma falha identificada nos testes executados.

### Validação complementar de Console I/O

A implementação de `read()` também respeita as regras
de resolução estabelecidas nesta proposta.

Os testes verificam a sobreposição por funções globais,
a resolução dentro de módulos e a ausência de fallback
quando uma função personalizada recebe argumentos inválidos.

- Implementação de `read()`: `8616bf0`.
- Testes complementares: `c202303`.
- Regressão completa no Linux: 226 de 226 testes aprovados.

### Validação multiplataforma

- GitHub Actions — Linux: aprovado.
- GitHub Actions — Windows: aprovado.
- Commit validado: `9fee92a`.

### Pendências


- Integração definitiva à branch principal.
