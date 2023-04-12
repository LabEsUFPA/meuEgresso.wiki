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
- **test**: Adição, remoção ou refatoração de testes

## Escopo

Um escopo pode ser fornecido para o tipo de commit para fornecer informações contextuais adicionais e é contido entre parênteses, por exemplo, feat(parser): adicionar a capacidade de analisar arrays.


## Mensagem

A mensagem contém uma descrição sucinta da mudança:

Use the imperative, present tense: "change" not "changed" nor "changes"
Não use ponto ( . ) no final.

### Exemplo:

> [feat] (products.builders): create sub-products build method
> 

## As 7 regras de uma mensagem excelente de commit:

1. Use a mensagem para explicar o quê e porquê vs. como
2. Limite a mensagem a 50 caracteres
3. Resuma no presente. Não use letras maiúsculas.
4. Não termina a mensagem com um ponto.
5. USe o modo imperativo na mensagem.