# 1. Introdução

Este documento descreve como as **Não Conformidades - NC** encontradas em auditorias devem ser interpretadas, registradas, comunicadas a equipe e monitoradas até a sua solução.

## 1 - Não conformidades
Uma não conformidade é o não atendimento de um requisito pré-estabelecido. Isso pode acontecer devido ao não seguimento ou até mesmo a utilização de maneira errônea do processo. Uma NC também pode ser influenciada tanto por fatores internos quanto externos, pois é necessário que tudo ocorra como o que foi planejado para o processo e isso não é algo que está totalmente sobre o controle da empresa. O não atendimento de uma demanda do cliente pode ser também caracterizado como uma NC, pois isso impacta em todo o processo de desenvolvimento da empresa.

## 2 - Complexidade de uma não conformidade
Existem diferentes tipos de não conformidade e não é descrito na ISO 12507 como definir a complexidade de uma NC, por este motivo o grupo de GQA decidiu adotar uma metodologia muito utilizado em empresas para definir qual é a complexidade de uma falha ou erro. 

Será utilizado a matriz de GUT, são os acrônimos para gravidade, urgência e tendência. Esta técnica foi desenvolvida por Charles H. Kepner e Benjamin B. Torgoe em 1981, o principal objetivo desta técnica de qualidade é definir prioridades para executar o que deve ser feito primeiro. O time de qualidade irá utilizar uma matriz GUT adaptada para poder decidir qual será o tempo necessário para a correção de uma NC. A utilização desta técnica é para tornar mais objetiva e racional a determinação do tempo de correção de uma NC.

A forma de utilização desta técnica é simples e objetiva. Existiram três colunas onde o auditor colocará valores de 1 a 5 dependendo de como foi a NC encontrada na auditoria. Para se obter o resultado do GUT é necessário multiplicar todas as colunas. Com esse valor calculado será possível definir qual NC corrigir primeiro e em quanto tempo deverá ser realizado sua correção. No próximo tópico será explicado melhor como será definido o tempo de correção de uma NC. 

### Gravidade
Representa o possível impacto ou prejuízo que pode acontecer devido a uma situação. Ele é analisado considerando o impacto que um problema pode ocasionar caso ele aconteça.

|               Valor |           Descrição           |       Significado      |
|:---------------------------------:|:-------------------------:|:-----------------:|
| 1 |   Sem gravidade  | Possui um impacto mínimo na empresa|
| 2 |   Pouco grave  | Possui impacto leve na empresa|
| 3 |   Grave  | Possui um impacto mediano na empresa|
| 4 |   Muito grave  | Possui um impacto grande na empresa|
| 5 |   Extremamente grave  | Possui um impacto extremo na empresa|


### Urgência
Refere-se a questão do tempo que existe para resolver uma problema. Deve ser analisado pelo impacto que o tempo ocasiona no problema, definindo os prazos para a resolução do problema. Quanto maior a urgência, menor será o prazo disponível para resolução.

|               Valor |           Descrição           |       Significado      |
|:---------------------------------:|:-------------------------:|:-----------------:|
| 1 |   Nenhuma  | Deve ser resolvida, mas não há pressa|
| 2 |   Pouca  | Deve ser resolvido, mas pode aguardar|
| 3 |   Mediana  | Deve ser resolvido assim que possível|
| 4 |   Rapidamente  | Deve ser resolvido o mais rápido possível|
| 5 |   Imediatamente  | Deve ser resolvido imediatamente|


### Tendência
Representa o potencial de crescimento do problema e sua probabilidade de ficar mais complexo com o decorrer do tempo. É necessário avaliar a tendência de evolução da situação problemática no decorrer do tempo. 

|               Valor |           Descrição           |       Significado      |
|:---------------------------------:|:-------------------------:|:-----------------:|
| 1 |   Desaparece  | Com o passar do tempo não tem impacto, pode até desaparecer|
| 2 |   Reduz  | Com o passar do tempo tende a aumentar em longo prazo|
| 3 |   Permanece  | Com o passar do tempo tende a aumentar em médio prazo|
| 4 |   Aumenta  | Com o passar do tempo aumenta o impacto|
| 5 |   Piora  | Com o passar do tempo piora muito o impacto|


### Matriz GUT
Representa o potencial de crescimento do problema e sua probabilidade de ficar mais complexo com o decorrer do tempo. É necessário avaliar a tendência de evolução da situação problemática no decorrer do tempo. 

|               Não Conformidade |           Gravidade           |       Urgência      |   Tendência     | GUT |
|:---------------------------------:|:-------------------------:|:-----------------:|:-----------------:|:-----------------:|
| NC 01  | 5    | 5 | 5 | 125 |


  
## 3 - Tempo para resolução de uma não conformidade
O tempo de resolução de uma NC será derivado do valor que foi obtido do GUT da mesma. Segue abaixo a tabela representando quantos dias serão necessário para resolução.


|               Pontuação GUT |           Descrição           |       Dias para Resoluçao      |
|:---------------------------------:|:-------------------------:|:-----------------:|
| 80 - 125 |   Problemas graves que são de grande impactos e devem ser resolvidos urgentes | 1 dia |
| 31 - 79 |   Problemas medianos que devem que causam impactos, mas podem posuem um prazo maior para serem resolvidos  | 3 dias|
| 1 - 30 |   Problemas simples que não tem grande impacto na empresa e podem ser resolvidos em um prazo maior  | 5 dias|



## 4 - Sugestão de melhoria da não conformidade

Ao serem identificadas NC's, o auditor ou o resposável pela sua identificação, deverão ou poderão propor as devidas medidas a serem tomadas para que a NC possa ser resolvida da melhor forma possível. É importante destacar que apesar da sugestão proposta, a equipe poderá se utilizar de outros meios para resolvê-la, desde que estejam adequadas ao processo e as políticas da empresa.

## 5 - Forma de comunicação da não conformidade

Após a identificação e detalhamento da Não Conformidade, preenchendo o Template de Não Conformidade, deve ser realizada sua comunicação à equipe responsável por solucioná-la.

Para isso deverá ser criada uma ````issue```` no repositório daquela equipe, e descrevê-la da seguinte maneira:

- O título da ````issue```` deve possuir o mesmo título da Não Conformidade
- A descrição deve ser composta pelo detalhamento da issue
- Adicionar a label ````Não Conformidade````
- Atribuir o responsável por resolver a NC
- Atribuir um ou mais revisores, que acompanharão a resolução da NC
- Atribuir a complexidade da NC no campo **Estimate** (Visível apenas pelo ZenHub)