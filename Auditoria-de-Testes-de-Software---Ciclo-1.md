## 1 - Identificadores da Auditoria

### 1.1 - Auditor Responsável

|Auditor|Matheus Figueiredo|
|:---:|:---:|

### 1.2 - Data da Auditoria

|Data|16/04/2018|
|:---:|:---:|

### 1.3 - Técnicas Utilizadas

Para a auditoria em questão foi utilizada as seguintes técnicas seguindo o _template_ pré-definido, adaptando ao contexto requerido:

* [Checklist](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Template-Checklist)

## 2 - Resultados da Auditoria

### 2.1 - Resultado das Técnicas Utilizadas

|Artefato/Requisito|O quê verificar? (Sugestões)| Conformidade | Não-Conformidade | Observação | Evidências
| :---: | :---: | :---: | :---: | :---: | :---: |
| Deve haver o desenvolvimento de testes no repositório do Github. <td rowspan = 2>Repositório de Desenvolvimento | X | ||[Arquivo de Testes](https://github.com/UnbFeelings/unb-feelings-api/blob/devel/api/tests.py)|
| A realização dos testes têm que ser feito juntamente com o desenvolvimento. | X | | | [Commit de Testes](https://github.com/UnbFeelings/unb-feelings-api/commit/f1908c25f105e48e215637b2eccad136cdccf93a)|
| A cobertura de testes deve estar conforme definido no Plano de Medição. <td rowspan = 2>Plano de Medição | | X| Não tem como verificar se está conforme o Plano de Medição pois este artefato não existe|[Plano de Medição](https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo-de-Garantia-da-Qualidade)|
| Deve ser mostrado no repositório de desenvolvimento a porcentagem de cobertura de testes feita. ||X|A cobertura nãom está sendo coletada nem monitorada.|[Plano de Medição](https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo-de-Garantia-da-Qualidade)

### 2.2 - Não Conformidades Encontradas