### 1. Identificadores da Auditoria

#### 1.1 Auditor Responsável

**Auditor**: Roger Lenke

#### 1.2 Data da Auditoria
Data da realização da auditoria: 15 de Abril de 2018

#### 1.3 Técnicas Utilizadas

A técnica utilizada para a auditoria do Relatório da Retrospectiva foram os checklists. Esta técnica foi escolhida porque o documento, por si só, deve conter todas as características necessárias para que seja percebido se a equipe de desenvolvimento seguiu ou não o processo definido. O tempalte para o checklist está descrito no seguinte [link][checklist]. Os critérios utilizados para este artefato podem ser encontrados [aqui][criterios].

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
    <td>O Backlog da Sprint, Issues</td>
    <td></td>
    <td>X</td>
    <td>O processo não exige a criação de uma documentação para o planejamento da sprint, e tampouco há um backlog bem definido. Ao se analizar as issues do projeto no repositório da api e do webapp, no momento da auditoria, o autor da auditoria acredita que alguma sprint já foi finalizada, porém não há clara definição de qual sprint está acontecendo, qual já foi finalizada, e nem quais são as histórias de cada sprint. </td>
    <td>Inexistentes</td>
  </tr>
  <tr>
    <td>A revisão foi finalizada?</td>
    <td>O Backlog da Sprint, Issues, Wiki</td>
    <td></td>
    <td>X</td>
    <td>O processo não deixa clara se é necessária a criação de um documento para a revisão da sprint. Nas issues e na wiki não existe nenhum resquício de revisão realizada, tampouco definição de o que é uma sprint. </td>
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
| **Descrição** | Não existe indícios claros de quando uma sprint acabou |
| **Data da Identificação** | 15/04/2018 |
| **Autor** | Roger da Silva Lenke |
| **Tipo** | Processo de Desenvolvimento, atividade [Revisar][revisar] |
| **Complexidade** | -- |
| **Recomendações** | Documentar melhor as sprints, tanto em planejamento quanto em finalização. Um documento físico seria melhor, porém a documentação pode ser feita nas próprias issues. |
| **Prazo** | --- |

---

|||
|:-------------|:-------------|
| **Título** | Revisão não realizada |
| **Descrição** | Não existe indícios claros de quando uma sprint acabou, nem se houve uma revisão realizada. |
| **Data da Identificação** | 16/04/2018 |
| **Autor** | Roger da Silva Lenke |
| **Tipo** | Processo de Desenvolvimento, atividade [Revisar][revisar] |
| **Complexidade** | -- |
| **Recomendações** | Documentar melhor as sprints, tanto em planejamento quanto em finalização. Documentar a realização da revisão juntamente com as sprints. |
| **Prazo** | --- |

---

|||
|:-------------|:-------------|
| **Título** | O relatório da retrospectiva não existe |
| **Descrição** | Não existe indícios claros de a retrospectiva foi realizada. |
| **Data da Identificação** | 16/04/2018 |
| **Autor** | Roger da Silva Lenke |
| **Tipo** | Processo de Desenvolvimento, atividade [Realizar Retrospectiva][retrospectiva] |
| **Complexidade** | -- |
| **Recomendações** | Documentar a retrospectiva de cada sprint, indicando o que foi bom e o que foi ruim nas iterçaões. |
| **Prazo** | --- |

[checklist]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Template-Checklist
[criterios]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#relat%C3%B3rio-da-retrospectiva
[retrospectiva]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo#2115-realizar-retrospectiva-
[revisar]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo#2114-revisar