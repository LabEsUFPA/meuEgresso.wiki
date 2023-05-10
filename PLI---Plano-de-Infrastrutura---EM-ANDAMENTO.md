# Índice

- [Índice](índice)
- [Objetivo](#objetivo)
- [Definições, acrônimos e abreviações](#definições-acr%C3%B4nimos-e-abreviações)
- [Premissas para Construção do Ambiente](#premissas-para-construção-do-ambiente)
- [Representação Gráfica do Ambiente e Integrações](#representação-gr%C3%A1fica-do-ambiente-e-integrações)
- [Descrição do Ambiente de Infraestrutura](#descrição-do-ambiente-de-infraestrutura)
  - [Servidor de Aplicação](#servidor-de-aplicação)
  - [Banco de Dados](#banco-de-dados)
  - [Container OpenShift](#container-openshift)
    - [Recursos Físicos](#recursos-físicos)
    - [Armazenamento Persistente](#armazenamento-persistente)
  - [Configurações de Rede](#configurações-de-rede)
- [Monitoramento](#monitoramento)
  - [Referências](#refer%C3%AAncias)
  - [Anexos](#anexos)
  - [Aprovação](#aprovação)

# Objetivo
Este documento descreve a Infraestrutura do Sistema, incluindo aspectos sobre sua estrutura de rede, meios físicos de acesso, interligação entre seus elementos.

# Definições, acrônimos e abreviações

Não se Aplica

# Premissas para Construção do Ambiente

Para implantação do sistema, é necessário que:

- o sistema seja disponibilizado através de uma imagem docker homologada pela RedHat
- os projetos `infrend-dsv`, `infrend-hml` e `infrend-prd` estejam criados no OpenShift;
- o pipeline de CI/CD no Jenkins esteja configurado;

# Representação Gráfica do Ambiente e Integrações

O projeto encontra-se em fase de análise, ou seja, ainda não foram identificadas as APIs, procedures e bancos que serão acessados para atender as necessidades do INFREND.


# Descrição do Ambiente de Infraestrutura

## Servidor de Aplicação

## Banco de Dados (aguardando a criação)

| Recurso                 | Descrição | Complemento |
| ----------------------- | --------- | ----------- |
| Instância               | CDHD/CDH2/CDHP |             |
| Database Schema         | INFREND|             |
| Tamanho mínimo de disco | 5GB       |             |

## Container OpenShift

## Recursos Físicos

Deve-se utilizar as seguintes configurações:

* Request (Min):

- [ ] Pods: 3
- [ ] CPU: 1
- [ ] Memória: 2Gi

* Limites (Max):

- [ ] CPU: 2
- [ ] Memória: 2Gi

* Variáveis de Sistema:

Não se aplica.

## Armazenamento Persistente

## Configurações de Rede

Não se Aplica

# Monitoramento

| Estado         | Status Http               |
| -------------- | ------------------------- |
| DOWN           | 503 - SERVICE_UNAVAILABLE |
| OUT_OF_SERVICE | 503 - SERVICE_UNAVAILABLE |
| UP             | 200 - OK                  |
| UNKNOWN        | 200 - OK                  |

O serviço HEALTH também indica qual o estado dos componentes os quais está monitorando, como representado abaixo: 

```yaml
{
    "description": "",
    "status": "UP"
}
```
Adicionalmente, há um serviço REST em **$URL_BASE/monitoring/prometheus**, onde disponibiliza informações para consumo do servidor de monitoramento [Prometheus](https://prometheus.io/), informando sobre o estado da JVM, servidor http, conexões JDBC, cache, etc.

> O usuário e senha de acesso aos endpoints REST pode ser configurado através das variáveis de ambiente **MONITORING_USER** e **MONITORING_PASSWORD**

## Referências
- [Documentação do Spring - Health Indicators](https://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-endpoints.html)

## Anexos

Não se aplica

## Aprovação
| Nome | Perfil | Data |
| ---- | ------ | ---- |
