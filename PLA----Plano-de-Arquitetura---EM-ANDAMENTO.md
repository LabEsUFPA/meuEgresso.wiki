 # Índice

- [Índice](índice)
- [Descrição da Solução](#descrição-da-solução)
  - [Escopo](#escopo)
  - [Observações](#observa%C3%A7ões)
  - [Especificação Suplementar de Padrões e Requisitos](#especificação-suplementar-de-padrões-e-requisitos)
- [Restrições, Exceções e/ou Tecnologias Desatualizadas](#restri%C3%A7ões-exce%C3%A7ões-eou-tecnologias-desatualizadas)
- [Funcionamento da Solução](#funcionamento-da-solução)
  - [Tecnologias Utilizadas](#tecnologias-utilizadas)
  - [Dependências Principais](#dependências-principais)
  - [Padrões](#padrões)
  - [Segurança](#seguran%C3%A7a)
  - [Log e Monitoramento de Erro](#log-e-monitoramento-de-erro)
  - [Especificação Suplementar de Padrões e Requisitos](#especificação-suplementar-de-padrões-e-requisitos-1)
- [Representação Gráfica da Arquitetura](#representação-gr%C3%A1fica-da-arquitetura)
- [Referências](#referências)
- [Anexos](#anexos)
- [Aprovação](#aprovação)

# Descrição da Solução
Tem por objetivo descrever informações relevantes para uma visão geral da arquitetura inicial do sistema Meu Egresso, bem como padrões adotados no seu desenvolvimento. 

## Escopo
A arquitetura é composta por uma aplicação back-end, onde se usa Java e na parte WEB se usa Vue.js.

## Observações
N/A

# Restrições, Exceções e/ou Tecnologias Desatualizadas
N/A

# Funcionamento da Solução
N/A

## Tecnologias Utilizadas

| Tecnologia               | Tipo                       | Versão   |
| ------------------------ | -------------------------- | -------- |
| Linguagem de programação | Java                       | 17       |
| Banco de Dados           | Postgre                    | -        |
| Framework                | Vue.js                     | 3.0      |
| Aplicação                | -                          | -        |
| Plataforma               | -                          | -        |

## Padrões
GIT para controle de versões;
Gitlab CI para integração;
SONAR para validação de código;
Container com imagem docker Java;

## Segurança
N/A

## Log e Monitoramento de Erro
N/A

## Especificação Suplementar de Padrões e Requisitos

O código-fonte do projeto é armazenado no servidor Git, onde cada repositório Git contém apenas um único projeto que, por sua vez, contém três principais branches:

1. **develop-*** (Desenvolvimento): utilizada para desenvolvimento ativo do projeto, representa uma funcionalidade para ser testada em modo de desenvolvimento e pode ser criado pela equipe quando for necessário;
2. **release-*** (Homologação): eleita ao final de cada ciclo de desenvolvimento de branches de features do projeto, os quais compõem a versão de homologação do sistema;
3. **main** (Produção): branch padrão gerada pelo Git quando um novo repositório é criado, a qual é atualizada a partir da branch aprovada de homologação.

O versionamento do projeto segue o padrão numérico “major.minor.patch” (xx.yy.zzz), onde:
1. **Major Version**: Seu incremento indica que mudanças significativas estão sendo introduzidas no software. Estas mudanças normalmente são substanciais para alterar grande parte de seus módulos, interfaces com o usuário e possivelmente impossibilitando compatibilidade retroativa com as versões anteriores. O seu incremento deve ser manual;
2. **Minor Version**: Seu incremento indica que uma nova e pequena funcionalidade foi introduzida no software ou um conjunto de funcionalidades menores foram introduzidas. O seu incremento deve ser manual;
3. **Patch**: seu incremento indica que uma nova build foi gerada e disponibilizada externamente. Normalmente ocorre para correção de bugs e afins. O seu incremento pode ser automatizado.

# Representação Gráfica da Arquitetura
N/A

# Referências
N/A

# Anexos

Não se aplica

# Aprovação

| Nome | Perfil | Data |
| ---- | ------ | ---- |
|  |  |  |