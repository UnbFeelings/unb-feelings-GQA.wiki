## 1 - Identificadores da Auditoria

### 1.1 - Auditor Responsável

|Auditor|Matheus Figueiredo|
|:---:|:---:|

### 1.2 - Data da Auditoria

|Data|16/04/2018|
|:---:|:---:|

### 1.3 - Técnicas Utilizadas

Para a auditoria em questão foi utilizada as seguintes técnicas seguindo o _template_ pré-definido, adaptando ao contexto requerido:

* [Entrevista](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Template-Entrevista)

## 2 - Resultados da Auditoria

### 2.1 - Resultado das Técnicas Utilizadas

Entrevista realizada pelo *Telegram* com o Gerente de Projeto do time de Desenvolvimento [@eliseuegewarth](https://github.com/eliseuegewarth)

#### 2.1.1 - Perguntas Subjetiva

| Ordem de Apresentação | Pergunta | Resposta |
|:---:|---|---|
| 1º| Em qual Sprint vocês estão? | Sprint 1 (desde que o processo começou a valer) |
| 5º| Qual é a Branch funcional do projeto? | [```master```](https://github.com/UnbFeelings/unb-feelings-api/tree/master) (API) e [```master```](https://github.com/UnbFeelings/unb-feelings-web-app/tree/master) (WebApp) |

#### 2.1.2 - Perguntas Objetivas

| Ordem de Apresentação | Pergunta | Sim | Não | Observação |
|:---:|---|:---:|:---:|:---:|
| 2º| A Sprint atual foi planejada? | | X | |
| 3º| O Planejamento está descrito na Wiki? | | X | |
| 4º| As estórias da Sprint passada foram todas concluídas? | | X | |
| 6º| As estórias feitas estão na Branch funcional? | | X | A resposta do entrevistado foi ```Não Sei```, logo por padrão o *Não* é atribuído à resposta. |
| 7º| As funcionalidades estão integradas (integração contínua)? | | X | A resposta do entrevistado foi ```Parcialmente (CI em um dos projetos)``` por isso a resposta *Não*. |

### 2.2 - Não Conformidades Encontradas


|||
|------|------|
|**Título**|Não Realização do Incremento de Software|
|**Descrição**|Os incrementos de Software, realizados idealmente ao final de cada Sprint, não está sendo feito, e, com isso, a metodologia não está sendo seguido e o produto não está sendo entregue.|
|**Data da Identificação**|16/04/2018|
|**Autor**|Matheus Figueiredo|
|**Tipo**|Desenvolvimento|
|**Complexidade**|Seguindo o padrão GUT descrito abaixo e especificado [aqui](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Pol%C3%ADticas-de-N%C3%A3o-Conformidades#matriz-gut) a complexidade desta Não Conformidade é de *100*|
|**Recomendações**|Para que o [processo metodológico](https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo) descrito seja seguido, é necessário que incrementos de Software sejam integrados para que assim funcionalidades do produto sejam implementadas assim que acabadas.|
|**Prazo**| 1 dias (18/04/2018)|

|               Não Conformidade |           Gravidade           |       Urgência      |   Tendência     | GUT |
|:---------------------------------:|:-------------------------:|:-----------------:|:-----------------:|:-----------------:|
| Não Realização do Incremento de Software  | 4 | 5 | 5 | *100* |