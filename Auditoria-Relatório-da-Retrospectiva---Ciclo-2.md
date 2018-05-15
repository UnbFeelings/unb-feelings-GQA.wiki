### 1. Identificadores da Auditoria

#### 1.1 Auditor Responsável

**Auditor**: Renata Francelino

#### 1.2 Data da Auditoria
Data da realização da auditoria: 15 de Maio de 2018

#### 1.3 Técnicas Utilizadas

A técnica de checklist foi utilizada para a auditoria do Relatório da Retrospectiva. Esta técnica foi escolhida porque o documento, por si só, deve conter todas as características necessárias para que seja percebido se a equipe de desenvolvimento seguiu ou não o processo definido. O template para o checklist está descrito no seguinte [link][checklist]. Os critérios utilizados para este artefato podem ser encontrados [aqui][criterios].

## Resultado da auditoria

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
    <td>A sprint foi finalizada?</td>
    <td>O Backlog da Sprint, Issues, Kanban</td>
    <td></td>
    <td>X</td>
    <td>Existe um backlog de planejamento da sprint, entretanto, à partir da observação dos registros das issues do repositório do backend e do frontend, nota-se o desenvolvimento de funcionalidades que ainda não foram concluidas por completo. O Kanban do repositório da api indica que uma funcionalidade está aguardando para ser revisada.</td>
      <td><li>[Link de registro da issues da api](https://github.com/UnbFeelings/unb-feelings-api/issues)</li>       
      <li>[Link de registro da issues do frontend](https://github.com/UnbFeelings/unb-feelings-web-app/issues)</li>   
        <li>[Kanban do desenvolvimento da api](https://github.com/UnbFeelings/unb-feelings-api/issues#boards?repos=125415509)</li>
          <li>[Kanban do desenvolvimento do frontend](https://github.com/UnbFeelings/unb-feelings-web-app/issues#boards?repos=125416175)</li>
         <br/> 
      </td>
  </tr>
  <tr>
    <td>A revisão foi finalizada?</td>
    <td>O Backlog da Sprint, Issues, Wiki</td>
    <td></td>
    <td>X</td>
    <td> Nas issues e na wiki não existe nenhum indício de revisão realizada. </td>
    <td>Inexistentes</td>
  </tr>
  <tr>
    <td>O relatório da retrospectiva existe?</td>
    <td>Relatório da Retrospectiva</td>
    <td></td>
    <td>X</td>
    <td>O artefato não existe. </td>
    <td>Inexistentes</td>
  </tr>
</table>

## Não conformidades

|||
|:-------------|:-------------|
| **Título** | Sprint não foi finalizada |
| **Descrição** | Existe o indicativo no Backlog da Sprint sobre a duração de uma sprint. Porém ainda não houve o a evidência dos rituais que marcam o fim da sprint: revisão e retrospectiva|
| **Data da Identificação** | 15/05/2018 |
| **Autor** | Renata Francelino de Souza |
| **Tipo** | Processo de Desenvolvimento, atividade [Revisar][revisar] |
| **Complexidade** | -- |
| **Recomendações** | A documentação das issues estão boas. Pode melhorar a utilização do kanban pra controle de atividades finalizadas. É importante registrar a revisão e retrospectiva da sprint para apoiar o desempenho da equipe. |
| **Prazo** | --- |

---

|||
|:-------------|:-------------|
| **Título** | Revisão não realizada |
| **Descrição** | Não existe indícios claros revisão realizada. |
| **Data da Identificação** | 15/05/2018 |
| **Autor** | Renata Francelino de Souza |
| **Tipo** | Processo de Desenvolvimento, atividade [Revisar][revisar] |
| **Complexidade** | -- |
| **Recomendações** | Documentar melhor as sprints quanto sua finalização. Documentar a realização da revisão juntamente com as sprints. |
| **Prazo** | --- |

---

|||
|:-------------|:-------------|
| **Título** | O relatório da retrospectiva não existe |
| **Descrição** | Não existe indícios claros de que a retrospectiva foi realizada. |
| **Data da Identificação** | 15/05/2018 |
| **Autor** | Renata Francelino de Souza |
| **Tipo** | Processo de Desenvolvimento, atividade [Realizar Retrospectiva][retrospectiva] |
| **Complexidade** | -- |
| **Recomendações** | Documentar a retrospectiva de cada sprint, indicando o que foi bom e o que foi ruim nas iterações. |
| **Prazo** | --- |

[checklist]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Template-Checklist
[criterios]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#relat%C3%B3rio-da-retrospectiva
[retrospectiva]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo#2115-realizar-retrospectiva-
[revisar]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo#2114-revisar