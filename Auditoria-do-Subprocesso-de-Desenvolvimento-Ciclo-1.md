## 1 Identificadores da Auditoria

### 1.1 Auditor
Fabíola Malta Fleury

### 1.2 Data da Auditoria
16/04/2018

### 1.3 Lista das técnicas utilizadas durante a auditoria, assim como apresentação dos templates correspondentes de cada uma.

* [Entrevista](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Template-Entrevista)


## 2 Resultados da Auditoria

Observando os [critérios de avaliação](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#subprocesso-desenvolvimento) é possível afirmar que a equipe de desenvolvimento não segue o que foi descrito para o subprocesso de desenvolvimento


## 3 Técnicas


### Entrevista

Entrevistados: Jeferson Alves e Renata Francelino

|Pergunta| Resposta |
|:---:|:---:|
|Ocorreu uma reunião com a equipe para o planejamento da Sprint?| Não |
|O Backlog da Sprint foi priorizado no planejamento da Sprint?| Não houve planejamento de sprint|
|Teve algum registro dos participantes presentes no planejamento da Sprint?| Não houve planejamento de sprint |
| O código gerado durante a etapa de desenvolvimento foi testado?|  Há ambiente de testes, porém não existem testes implementados |
|O Daily Meeting foi realizado, em caso positivo, com que frequência?| Não foi realizado|
|Teve algum registro dos participantes presentes no Daily Meeting?| Não foram realizadas Daily Meetings |
|Houve retrospectiva da Sprint?| Não foi realizado, a comunicação do andamento do projeto ocorreu apenas via telegram  |
|A retrospectiva da Sprint foi realizada com os membros da equipe?| Não foi realizada Retrospectiva|

Foi observado pelos entrevistados que a comunicação dos membros da equipe se dá apenas por meio de telegram e foca-se nos requisitos que foram colocados como objetivos para a Release 1 do projeto.

## 4 Não conformidades
Observando os [critérios de avaliação](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Crit%C3%A9rios-de-Avalia%C3%A7%C3%A3o-e-T%C3%A9cnicas-de-Auditoria#subprocesso-desenvolvimento) é possível afirmar que a equipe de desenvolvimento não segue o que foi descrito para o subprocesso de desenvolvimento, assim, faz-se necessária a documentação das seguintes não conformidades:

## [NC 01 Não realização do Planejamento da Sprint](https://github.com/UnbFeelings/unb-feelings-docs/issues/15)

|||
|:-------------|:-------------|
| **Título** | Não realização do Planejamento da Sprint |
| **Descrição** | A reunião de Planejamento da Sprint não foi realizada |
| **Data da Identificação** | 16/04/2018 |
| **Autor** | Fabíola Malta Fleury|
| **Tipo** | Desenvolvimento |
| **Complexidade** | Com base na Política de Não Conformidades utilizando a matriz GUT, obteve-se uma pontuação de 80 pontos, o que se encaixa em problema crítico, assim o prazo para resolução da Não conformidade é de 1 dia |
| **Recomendações** | Realização da reunião durante o perído da aula (na terça ou na quinta as 14hrs) que é um horário em que todo grupo estará disponível e a maioria presente. O scrum master deve ser responsável por organização da reunião |
| **Prazo** | Realizar o planejamento na sprint seguida |


|Pergunta| Gravidade |Urgência |Tendência|GUT|
|:---:|:---:|:---:|:---:|:---:|
| NC 01 | 4 | 4 | 5 | 80 |

## [NC 02 Não realização da Daily Meeting](https://github.com/UnbFeelings/unb-feelings-docs/issues/16)

|||
|:-------------|:-------------|
| **Título** | Não realização da Daily Meeting |
| **Descrição** | A reunião de Daily Meeting não foi realizada nenhuma vez |
| **Data da Identificação** | 16/04/2018 |
| **Autor** | Fabíola Malta Fleury|
| **Tipo** | Desenvolvimento |
| **Complexidade** | Com base na Política de Não Conformidades utilizando a matriz GUT, obteve-se uma pontuação de 8 pontos, o que se encaixa em problema simples, assim o prazo para resolução da Não conformidade é de 5 dias |
| **Recomendações** | Reavaliar no processo se é realmente necessário a realização de reuniões de daily meeting já que a equipe já faz essa comunicação rapidamente via telegram. |
| **Prazo** | 22/04/2018 |


|Pergunta| Gravidade |Urgência |Tendência|GUT|
|:---:|:---:|:---:|:---:|:---:|
| NC 02 | 2 | 2 | 2 | 8 |

## [NC 03 Não realização de testes no desenvolvimento](https://github.com/UnbFeelings/unb-feelings-docs/issues/17)

|||
|:-------------|:-------------|
| **Título** | Não realização de testes no desenvolvimento |
| **Descrição** | Apesar do ambiente de testes está organizado, tanto no backend quanto no frontend, em nenhum dos dois foram realizados testes, porém também foi observado que nenhuma feature ainda foi entregue. |
| **Data da Identificação** | 16/04/2018 |
| **Autor** | Fabíola Malta Fleury|
| **Tipo** | Desenvolvimento |
| **Complexidade** | Com base na Política de Não Conformidades utilizando a matriz GUT, obteve-se uma pontuação de 125 pontos, o que se encaixa em problema crítico, assim o prazo para resolução da Não conformidade é de 1 dia |
| **Recomendações** | Aceitação de pull requests apenas que possuam testes relacionados as features. |
| **Prazo** | 21/04/2018* A definir |

|Pergunta| Gravidade |Urgência |Tendência|GUT|
|:---:|:---:|:---:|:---:|:---:|
| NC 03 | 5 | 5 | 5 | 125 |

## [NC 04 Não realização de reuniões de retrospectiva da sprint](https://github.com/UnbFeelings/unb-feelings-docs/issues/11)

|||
|:-------------|:-------------|
| **Título** | Não realização de reuniões de retrospectiva da sprint |
| **Descrição** | A reunião de retrospectiva da sprint não foi realizada |
| **Data da Identificação** | 16/04/2018 |
| **Autor** | Fabíola Malta Fleury|
| **Tipo** | Desenvolvimento |
| **Complexidade** | Com base na Política de Não Conformidades utilizando a matriz GUT, obteve-se uma pontuação de 125 pontos, o que se encaixa em problema crítico, assim o prazo para resolução da Não conformidade é de 1 dia |
| **Recomendações** | A reunião de retrospectiva da sprint é fundamental para diagnóstico do processo, sendo assim, recomenda-se a realização da reunião durante o perído da aula (na terça ou na quinta as 14hrs) que é um horário que todo grupo estará disponível e a maioria presente. O scrum master deve ser responsável por organização da reunião  |
| **Prazo** | Visualizar na [issue](https://github.com/UnbFeelings/unb-feelings-docs/issues/11) |

|Pergunta| Gravidade |Urgência |Tendência|GUT|
|:---:|:---:|:---:|:---:|:---:|
| NC 04 | 5 | 5 | 5 | 125 |
