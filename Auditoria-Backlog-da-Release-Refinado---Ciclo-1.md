### 1. Identificadores da Auditoria

#### 1.1 Auditor Responsável

**Auditor**: Roger Lenke

#### 1.2 Data da Auditoria
Data da realização da auditoria: 15 de Abril de 2018

#### 1.3 Técnicas Utilizadas

A técnica utilizada para a auditoria do Backlog da Release Refinado foi o uso de checklists. Esta técnica foi escolhida porque o documento, por si só, deve conter todas as características necessárias para que seja percebido se a equipe de desenvolvimento seguiu ou não o processo definido. O tempalte para o checklist está descrito no seguinte [link][checklist]. Os critérios utilizados para este artefato podem ser encontrados [aqui][criterios].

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
    <td>As histórias que foram concluídas estão identificadas e documentadas?</td>
    <td>Documento de Histórias Concluídas, Backlog da Release Refinado, Issues</td>
    <td></td>
    <td>X</td>
    <td>O artefato objeto desta auditoria não existe e/ou não pôde ser identificado. Há um conjunto de issues fechadas no Kanban do projeto, o que indica que as histórias foram terminadas, porém não há maneira de saber de qual sprint elas são, tampouco se foram concluídas no prazo.</td>
    <td>Inexistentes</td>
  </tr>
  <tr>
    <td>As histórias que não foram concluídas foram identificadas e documentadas?</td>
    <td>Documento de Histórias Concluídas, Backlog da Release Refinado, Issues</td>
    <td></td>
    <td>X</td>
    <td>O artefato objeto desta auditoria não existe e/ou não pôde ser identificado, de maneira que não há como identificar evidências da realização deste critério. Há um conjunto de issues fechadas no Kanban do projeto, no entanto, não há maneira de saber a qual sprint as issues pertencem, tampouco maneiras de perceber se elas passaram por algum processo de revisão. Também não há maneira de saber quais issues não foram concluídas no prazo.</td>
    <td>Inexistentes</td>
  </tr>
  <tr>
    <td> Os motivos pelos quais uma história não foi concluída foram documentados?</td>
    <td> Documento de histórias Concluídas, Backlog da Release Refinado, Issues </td>
    <td></td>
    <td>X</td>
    <td>O artefato objeto desta auditoria não existe e/ou não pôde ser identificado, de maneira que não há como identificar evidências da realização deste critério. Há um conjunto de issues fechadas no Kanban do projeto, no entanto, não há maneira de saber a qual sprint as issues pertencem, tampouco maneiras de perceber se elas passaram por algum processo de revisão. Também não há maneira de saber quais issues não foram concluídas no prazo, nem seus motivos.</td>
    <td>Inexistentes</td>
  </tr>
  <tr>
    <td> As dívidas para próximas sprints foram identificadas e documentadas</td>
    <td> Documento de histórias Concluídas, Backlog da Release Refinado, Issues </td>
    <td></td>
    <td>X</td>
    <td>O artefato objeto desta auditoria não existe e/ou não pôde ser identificado, de maneira que não há como identificar evidências da realização deste critério. Não há maneiras de saber se as issues abertas nos repositórios de desenvolvimento são dívidas ou se são novas funcionalidades, nem em que sprint serão realizadas.</td>
    <td>Inexistentes</td>
  </tr>
  <tr>
    <td> Os bugs conhecidos foram identificados e documentados</td>
    <td> Documento de histórias Concluídas, Backlog da Release Refinado </td>
    <td></td>
    <td>X</td>
    <td>O artefato objeto desta auditoria não existe e/ou não pôde ser identificado, de maneira que não há como identificar evidências da realização deste critério. Não há maneira de saber se algum bug foi identificado.</td>
    <td>Inexistentes</td>
  </tr>
  <tr>
    <td> O Backlog da release deve ser replanejado/repriorizado</td>
    <td> Backlog da Release </td>
    <td></td>
    <td>X</td>
    <td>Este artefato, no momento da auditoria, está em branco.</td>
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

----

|||
|:-------------|:-------------|
| **Título** | Histórias finalizadas não documentadas |
| **Descrição** | Não existe indícios claros de quando uma sprint acabou, tampouco quais são as histórias de cada sprint. |
| **Data da Identificação** | 15/04/2018 |
| **Autor** | Roger da Silva Lenke |
| **Tipo** | Processo de Desenvolvimento, atividade [Revisar][revisar] |
| **Complexidade** | -- |
| **Recomendações** | Documentar melhor as sprints, tanto em planejamento quanto em finalização. Indicar nas issues de qual sprint elas são. |
| **Prazo** | --- |

----

|||
|:-------------|:-------------|
| **Título** | Histórias não finalizadas não documentadas |
| **Descrição** | Não existe indícios claros de quando uma sprint acabou, tampouco quais são as histórias de cada sprint. Também não há como identificar quais histórias foram ou não foram finalizadas no prazo. |
| **Data da Identificação** | 15/04/2018 |
| **Autor** | Roger da Silva Lenke |
| **Tipo** | Processo de Desenvolvimento, atividade [Revisar][revisar] |
| **Complexidade** | -- |
| **Recomendações** | Documentar melhor as sprints, tanto em planejamento quanto em finalização. Indicar nas issues de qual sprint elas são. Indicar, que histórias não foram finalizadas, nas próprias issues. |
| **Prazo** | --- |

----

|||
|:-------------|:-------------|
| **Título** | Os motivos pelos quais uma história não foi concluída não foram documentadas. |
| **Descrição** | Não existe indícios claros de quando uma sprint acabou, tampouco quais são as histórias de cada sprint. Também não há como identificar quais histórias foram ou não foram finalizadas no prazo, nem as razões para tal. |
| **Data da Identificação** | 15/04/2018 |
| **Autor** | Roger da Silva Lenke |
| **Tipo** | Processo de Desenvolvimento, atividade [Revisar][revisar] |
| **Complexidade** | -- |
| **Recomendações** | Documentar melhor as sprints, tanto em planejamento quanto em finalização. Indicar nas issues de qual sprint elas são. Indicar, que histórias não foram finalizadas, nas próprias issues, assim como as razões pelos quais elas não foram concluídas. |
| **Prazo** | --- |

----

|||
|:-------------|:-------------|
| **Título** | As dívidas para próximas sprints não foram identificadas nem documentadas |
| **Descrição** | Não existe indícios claros de quando uma sprint acabou, tampouco quais são as histórias de cada sprint. Também não há como identificar quais histórias foram ou não foram finalizadas no prazo, nem as razões para tal. Também não existe descrição de quais issues são dívidas. |
| **Data da Identificação** | 15/04/2018 |
| **Autor** | Roger da Silva Lenke |
| **Tipo** | Processo de Desenvolvimento, atividade [Revisar][revisar] |
| **Complexidade** | -- |
| **Recomendações** | Documentar melhor as sprints, tanto em planejamento quanto em finalização. Indicar nas issues de qual sprint elas são. Indicar, que histórias não foram finalizadas, nas próprias issues, assim como as razões pelos quais elas não foram concluídas. Diferenciar as issues que são dívidas por meio de labels. |
| **Prazo** | --- |

----

|||
|:-------------|:-------------|
| **Título** | Os bugs conhecidos não foram identificados e documentados |
| **Descrição** | Não existe indícios claros de quando uma sprint acabou, tampouco quais são as histórias de cada sprint. Também não há como identificar quais histórias foram ou não foram finalizadas no prazo, nem as razões para tal. Também não existe descrição de quais issues são dívidas, nem se existem bugs.  |
| **Data da Identificação** | 15/04/2018 |
| **Autor** | Roger da Silva Lenke |
| **Tipo** | Processo de Desenvolvimento, atividade [Revisar][revisar] |
| **Complexidade** | -- |
| **Recomendações** | Documentar melhor as sprints, tanto em planejamento quanto em finalização. Indicar nas issues de qual sprint elas são. Se não existirem bugs, identificar no documento de finalização da sprint que não existem. |
| **Prazo** | --- |

----

|||
|:-------------|:-------------|
| **Título** | O Backlog da release não foi replanejado/repriorizado |
| **Descrição** | O artefato está em branco. |
| **Data da Identificação** | 15/04/2018 |
| **Autor** | Roger da Silva Lenke |
| **Tipo** | Processo de Desenvolvimento, atividade [Revisar][revisar] |
| **Complexidade** | -- |
| **Recomendações** | Criar o artefato, e repriorizá-lo a cada sprint. |
| **Prazo** | --- |

[checklist]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Template-Checklist
[criterios]:https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#backlog-da-sprint-refinado
[revisar]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo#2114-revisar