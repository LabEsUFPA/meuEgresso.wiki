# Branches

### Model:

> [tipo] / [objetivo_da_tarefa]
> 

### Exemplo:

> docs/create_branch_pattern
> 

# Pull Requests

O título do PR é quase como o padrão de mensagem de commit:


- **tipo** da modificação do código
- **escopo** mostrando onde a modificação foi feita
- **objetivo da tarefa** deve ser objetivo e claro

### Exemplo:

> [tipo] (escopo): [objetivo da tarefa]
> 

> feat(services.controller): add new user creation endpoint
> 

### Sempre vincule a tarefa no Notion na descrição do PR e vice-versa

# Mensagens de commit

Uma mensagem de commit do Git adequadamente formatada deve sempre ser capaz de completar a seguinte frase:

### Exemplo:

> [tipo] (escopo): [mensagem]
> 

## Tipos

- **fix**: um commit do tipo fix corrige um bug em sua base de código.
- **feat**: um commit do tipo feat introduz uma nova funcionalidade na base de código.
- **BREAKING CHANGE**: um commit com um rodapé BREAKING CHANGE: ou anexa um "!" após o tipo/escopo, introduz uma mudança de API quebrada (correlacionando com MAJOR no Versionamento Semântico). Uma mudança quebrada pode ser parte de commits de qualquer tipo.
- **chore**: chore: mudanças no processo de construção ou ferramentas auxiliares
- **ci**: mudanças relacionadas ao CI
- **docs**: Apenas mudanças na documentação
- **style**: marcação, espaços em branco, formatação, ponto e vírgula ausentes.
- **refactor**: Uma mudança de código que não corrige um bug nem adiciona uma funcionalidade
- **test**: ADição, remoção ou refatoração de testes

## Escopo

A scope may be provided to a commit’s type, to provide additional contextual information and is contained within parenthesis, e.g., feat(parser): add the ability to parse arrays.

## Mensagem

The message contains a succinct description of the change:

Use the imperative, present tense: "change" not "changed" nor "changes"
No dot (.) at the end.

### Example:

> [feat] (products.builders): create sub-products build method
> 

## The 7 rules of an excellent commit message:

1. Use the message to explain what and why vs. how
2. Limit the message to 50 characters
3. Summary in the present tense. Not capitalized.
4. Do not end the message with a period
5. Use the imperative mood in the message