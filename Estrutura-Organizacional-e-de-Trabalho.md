## Issue: [#1](https://github.com/UnbFeelings/unb-feelings-GQA/issues/1)

# **Histórico de edição**
| Autor | Data |   
| ----- | ----- |
| Roger Lenke | 20/03 |

# 1. Introdução

Este documento tem como objetivo explicitar a forma pela qual a equipe GQA utilizará o repositório, suas metodologias de gerenciamento e a localização dos artefatos produzidos.

# 2. Controle de Atividades

# 2.1 Milestones

# 2.2 Kanban

A equipe GQA irá realizar o controle de suas atividades por meio do Kanban. O Kanban é uma metodologia criada na década de 1940 pela Toyota com o objetivo de otimizar a sua produção, diminuindo o desperdício e controlando o fluxo de peças produzidas. Em software, o Kanban é utilizado para visualizar e padronizar o fluxo de trabalho dentro da equipe.

O Kanban da equipe GQA pode ser encontrado com a utilização da ferramenta [Zenhub](https://www.zenhub.com/). O Zenhub é um plugin para navegadores que adiciona novas funcionalidades ao Github, como as _boards_, que é onde o Kanban estará localizado.

# 2.1.1 Processo de Uso do Kanban

Este quadro contém quatro colunas. Cada uma delas representa um possível estado de um dos itens de trabalho, que serão representados pelas [issues](https://github.com/UnbFeelings/unb-feelings-GQA/issues) do Github.:

* To-Do: O item de trabalho não está sendo produzido.
* Doing: Algum membro da equipe está trabalhando neste item.
* Review: O item foi finalizado e está arguardando revisão por algum outro mebrmo da equipe.
* Done: O item foi finalizado e aprovado.

Os itens de trabalho podem ser a **atividade de produção de um artefato, ou atividades genéricas** a serem feitas, como análises de uma auditoria ou decisões a serem tomadas. No caso de discussões ou decisões, **a própria issue deve ser utilizada como ferramenta de registrar a comunicação entre a equipe**.

Quando um item de trabalho começa a ser produzido, ele deve ser movido da coluna **To-Do** para a coluna **Doing**. Ao ser finalizado, ele deve ser movido para a coluna **Review**, onde outro membro deve revisá-lo (no caso de um artefato). Após essa revisão, o item deve ser movido para a coluna **Done** e a issue que o representa deve ser fechada.

A produção de artefatos deve ser realizada **diretamente no github**, na wiki do repositório. A página do artefato deve conter um **link** em seu cabeçalho apontando para a **issue** correspondente a produção deste. De maneira análoga, a **issue** deve conter um **link** para a página do artefato.

# 3. Referências
  Kanban - A brief introduction. Disponível em: https://www.atlassian.com/agile/kanban.