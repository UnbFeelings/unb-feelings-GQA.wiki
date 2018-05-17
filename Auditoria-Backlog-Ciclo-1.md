### 1. Identificadores da Auditoria

#### 1.1 Auditor Responsável

**Auditor**: Naiara Andrade

#### 1.2 Data da Auditoria
Data da realização da auditoria: 18 de Abril de 2018

#### 1.3 Técnicas Utilizadas
Para esta auditoria, está sendo utilizada a técnica de checklist. O template utilizado está disponível a seguir:

- [Checklist](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Template-Checklist)
- [Entrevista](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Template-Entrevista)

### 2. Resultados da Auditoria

#### 2.1 Checklist

<table>
  <tr>
    <th>Artefato/Requisito</th>
    <th>O que Verificar?</th>
    <th>Conformidade</th>
    <th>Não Conformidade</th>
    <th>Observação</th>
    <th>Evidências</th>
  </tr>
<tr>
    <td>O backlog está documentado?</td>
    <td>Backlog</td>
    <td></td>
    <td>X</td>
    <td>O backlog foi documentado por meio de <i>issues</i>.</td>
    <td>Não está documentado na wiki</td>
  </tr>
  <tr>
    <td>Os requisitos estão documentados?</td>
    <td rowspan="3"> Requisitos</td>
    <td>X</td>
    <td></td>
    <td></td>
    <td>A descrição dos requisitos podem ser encontradas <a href="https://github.com/UnbFeelings/unb-feelings-docs/wiki/Plano-de-Ensino">aqui</a>.</td>
  </tr>
 <tr>
    <td>As features foram definidas?</td>
    <td></td>
    <td>X</td>
    <td></td>
    <td>Não foram encontradas evidências de tal documento nas <i>"wikis"</i> da disciplina.</td>
  </tr>
 <tr>
    <td>Os épicos foram definidos?</td>
    <td></td>
    <td>X</td>
    <td></td>
    <td>Não foram encontradas evidências de tal documento nas <i>"wikis"</i> da disciplina.</td>
  </tr>

</table>

#### 2.2 Entrevista

**Entrevistado**: Harrison, Guilherme

|Pergunta| Resposta |
|:---:|:---:|
| Teve reunião de planejamento de Backlog?| Sim, foram feitas durante a sala. E as mudanças que teve também foram realizadas na sala. |
| O backlog foi validado com o cliente?| Sim, tivemos várias reuniões onde a gente tirou várias dúvidas sobre o que ele queria e como ele queria as coisas.|
| O backlog foi documentado? | Sim, por _issues_ no repositório da api no [link](https://github.com/UnbFeelings/unb-feelings-api/issues?q=is%3Aissue+is%3Aclosed). Não foi visto a necessidade de documentar em outro lugar, já que nas _issues_ têm quem fez e as datas.|
| Foram feitos os épicos?| Não, porque não tinha o porque. |
| Foram feitos as **features**?| Não, só foi levantado a estrutura do projeto, no caso do back era entender as entidades e seus relacionamentos, pra criar a API. |


#### 2.3 Não conformidades

|||
|:-------------|:-------------|
| **Título** | **NC 01** - Inexistência da documentação do Backlog. |
| **Descrição** | Definição e documentação do Backlog. |
| **Data da Identificação** | 18/04/2018  |
| **Autor** | Naiara Andrade |
| **Tipo** | Controle de Qualidade |
| **Complexidade** | Com base na [Política de Não Conformidades](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Pol%C3%ADticas-de-N%C3%A3o-Conformidades) utilizando a matriz GUT, obteve-se uma pontuação de 45 pontos, o que se encaixa em problemas medianos, assim o prazo para resolução da Não conformidade é de 3 dias. |
| **Recomendações** | Definir quais as métricas devem ser coletadas e realizá-las periodicamente. |
| **Prazo** | 21/04/2018 |

|||
|:-------------|:-------------|
| **Título** | **NC 02** - Inexistência da documentação dos _épicos_ e das _features_. |
| **Descrição** | Definição e documentação dos _épicos_ e das _features_. |
| **Data da Identificação** | 18/04/2018  |
| **Autor** | Naiara Andrade |
| **Tipo** | Controle de Qualidade |
| **Complexidade** | Com base na [Política de Não Conformidades](https://github.com/UnbFeelings/unb-feelings-GQA/wiki/Pol%C3%ADticas-de-N%C3%A3o-Conformidades) utilizando a matriz GUT, obteve-se uma pontuação de 45 pontos, o que se encaixa em problemas medianos, assim o prazo para resolução da Não conformidade é de 3 dias. |
| **Recomendações** | Definir quais as métricas devem ser coletadas e realizá-las periodicamente. |
| **Prazo** | 21/04/2018 |

#### 2.4 GUT

|               Não Conformiade |           Gravidade           |       Urgência      |   Tendência     | GUT |
|:---------------------------------:|:-------------------------:|:-----------------:|:-----------------:|:-----------------:|
| NC 01  | 4 | 4 | 5 | 80 |
| NC 02  | 4 | 4 | 4 | 64 |