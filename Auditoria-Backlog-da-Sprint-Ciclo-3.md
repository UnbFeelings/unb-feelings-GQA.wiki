## 1 Identificadores da Auditoria

### 1.1 Auditor
Daniel Teles

### 1.2 Data da Auditoria
30/06/2018

### 1.3 Lista das técnicas utilizadas durante a auditoria, assim como apresentação dos templates correspondentes de cada uma.

* Checklist

## 2 Resultados da Auditoria
A partir da técnica de checklist foi possível observar que o planejamento da sprint foi feito corretamente, já a sua execução foi parcial pois estava previsto o desenvolvimento de testes o que não foi realizado.
## 3 Técnicas

### Checklist

<table>
  <tr>
    <th>Artefato/Requisito</th>
    <th>O que Verificar? (Sugestões)</th>
    <th>Conformidade</th>
    <th>Não Conformidade</th>
    <th>Observação</th>
    <th>Evidências</th>
  </tr>
  <tr>
    <td>O backlog da release existe?</td>
    <td rowspan="12">X</td>
    <td>X</td>
    <td></td>
    <td></td>
    <td><a href="https://github.com/UnbFeelings/unb-feelings-docs/wiki/Backlog-da-Release-3">Backlog da Release</a></td>
  </tr>
  <tr>
    <td>O backlog da sprint existe?</td>
    <td>X</td>
    <td></td>
    <td>Apesar do link aqui referenciar apenas a Sprint 1 o backlog da sprint 2 também foi feito</td>
    <td><a href="https://github.com/UnbFeelings/unb-feelings-docs/wiki/Planejamento-Sprint-1-Release-3">Backlog da sprint</a></td>
  </tr>
  <tr>
    <td>O backlog da sprint contem as US em questão?</td>
    <td>X</td>
    <td></td>
    <td></td>
    <td><a href="https://github.com/UnbFeelings/unb-feelings-web-app/issues?q=is%3Aissue+is%3Aopen+label%3A%22sprint+01%22">Sprint 1</a></td>
  </tr>
  <tr>
    <td>As histórias foram escritas da forma correta?</td>
    <td>X</td>
    <td></td>
    <td></td>
    <td rowspan="5"><a href="https://github.com/UnbFeelings/unb-feelings-web-app/issues/62">FT01 US01</a></td>
  </tr>
  <tr>
    <td>As histórias possuem critérios de aceitação?</td>
    <td>X</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>As histórias foram pontuadas?</td>
    <td>X</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>As histórias referem-se a features levantadas?</td>
    <td>X</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>As histórias foram alocadas entre integrantes do time?</td>
    <td>X</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Foram desenvolvidos testes?</td>
    <td></td>
    <td rowspan="3">X</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>A cobertura de testes está de acordo com o que foi definido no plano de medição?</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Os testes foram feitos paralelamente ao desenvolvimeto das funcionalidades?</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Existe uma indicação da % de cobertura de testes no repositório?</td>
    <td>X</td>
    <td></td>
    <td></td>
    <td><a href="https://coveralls.io/github/UnbFeelings/unb-feelings-web-app?branch=master">Cobertura de testes</a></td>
  </tr>
</table>

### Não Conformidades

|||
|:-------------|:-------------|
| **Título** | Propostas de melhorias não identificadas |
| **Descrição** | Para as sprints subsequentes é necessário ter uma atenção especial com a parte de testes. |
| **Data da Identificação** | 30/06/2018 |
| **Autor** | Daniel Teles |
| **Tipo** | Processo de Desenvolvimento, Desenvolvimento de testes |
| **Complexidade** | 3 na matriz GUT |
| **Recomendações** | Elaborar um plano de testes e adicionar testes nos critérios de aceitação de cada US. |
| **Prazo** | -- |