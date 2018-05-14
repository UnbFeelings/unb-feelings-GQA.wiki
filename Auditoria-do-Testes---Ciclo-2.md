## 1 - Identificadores da Auditoria

### 1.1 - Auditor Responsável

|Auditor|Mariana de Souza Mendes|
|:---:|:---:|

### 1.2 - Data da Auditoria

|Data|12/05/2018|
|:---:|:---:|

### 1.3 - Técnicas Utilizadas

Para a auditoria em questão foi utilizada as seguintes técnicas seguindo o _template_ pré-definido, adaptando ao contexto requerido:

* [Checklist](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Template-Checklist)

## 2 - Resultados da Auditoria

### 2.1 - Resultado das Técnicas Utilizadas

|Artefato/Requisito|O quê verificar? (Sugestões)| Conforme | Não-Conforme | Observação | Evidências
| :---: | :---: | :---: | :---: | :---: | :---: |
| Deve haver o desenvolvimento de testes no repositório do Github. <td rowspan = 2>Repositório de Desenvolvimento | X | ||[Arquivo de Testes](https://github.com/UnbFeelings/unb-feelings-web-app/tree/master/src/__tests__)|
| A realização dos testes têm que ser feito juntamente com o desenvolvimento. | X | | | [Commit de Testes](https://github.com/UnbFeelings/unb-feelings-web-app/commit/f26e5e063eb43ff23f953df279c8d29c493c1829)|
| A cobertura de testes deve estar conforme definido no Plano de Medição. <td rowspan = 2>Plano de Medição | | X| Não tem como verificar se está conforme o Plano de Medição pois este artefato não existe|[Plano de Medição](https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo-de-Garantia-da-Qualidade)|
| Deve ser mostrado no repositório de desenvolvimento a porcentagem de cobertura de testes feita. ||X|A cobertura nãom está sendo coletada nem monitorada.|[Plano de Medição](https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo-de-Garantia-da-Qualidade)

### 2.2 - Não Conformidades Encontradas

|||
|------|------|
|**Título**|Inexistência do Plano de Medição|
|**Descrição**|O Plano de Medição descreve aquilo que será testado, como será testado, por quem será testado e quando os testes têm que ser feitos. Além da porcentagem de cobertura de testes aceita. Porém, tal documento não existe.|
|**Data da Identificação**|16/04/2018|
|**Autor**|Matheus Figueiredo|
|**Tipo**|Qualidade|
|**Complexidade**|Seguindo o padrão GUT descrito abaixo e especificado [aqui](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Pol%C3%ADticas-de-N%C3%A3o-Conformidades#matriz-gut) a complexidade desta Não Conformidade é de *48*|
|**Recomendações**|Baseando-se no processo de medição, um plano de medição deve ser criado para que a equipe de desenvolvimento possa realizar seus testes de acordo com o mesmo e, assim, obter a qualidade desejada.|
|**Prazo**| 3 dias (19/04/2018)|

|               Não Conformidade |           Gravidade           |       Urgência      |   Tendência     | GUT |
|:---------------------------------:|:-------------------------:|:-----------------:|:-----------------:|:-----------------:|
| Inexistência do Plano de Medição  | 4 | 4 | 3 | *48* |
