|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|08/04/2019|1.0|Criação da page |Matheus Toscano|
|08/04/2019|1.1|Adição do INT01 e INT02 |Matheus Toscano|
|10/04/2019|1.2|Adição do INT03 |Matheus Toscano|
|10/04/2019|1.3|Adição imagem rastreabilidade |Matheus Toscano|

##  Sumário

1. [Introdução]()

2. [Metodologia]()

3. [Introspeccões]()

4. [Referências]()


### 1. Introdução
A introspecção consiste em entender quais funcionalidades o sistema deve contar para atingir com sucesso sua execução. Um processo de imaginar caracteristicas dentro do sistema que você, como usuário, iria necessitar para executar alguma funcionalidade. Serve como um ponto de partida para as outras técnicas de elicitação.

### 2. Metodologia
Está técnica requer que o analista de requisitos desenvolva requisitos baseados no que ele imagina que os stakeholder, usuarios do sistema querem ou precisam que sejam fornecidos pelo software. Pegando uma funcionalidade do sistema e imaginando como o usuario utilizaria e quais outras funcionalidades poderiam ajuda-lo a cumprir com sucesso uma ação dentro do aplicativo.

Utilizando uma forma de diário enquanto ocorria a introspecção, foi possível organizar de forma fluida e identificar alguns requisitos.

![](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/blob/master/tecnicas_de_elicitacao/WhatsApp%20Image%202019-04-10%20at%2014.11.05.jpeg)


### 3. Introspecções
* ### INT01 - Usuário com destino final definido.

Alguem que quer ir á um local definido, tem o endereço, tem até pontos de referência mas nunca ou pouca vezes foi até o seu destino usando outro meio de transporte que não fosse o carro particular. Para utilizar da melhor forma eu com certeza terei que ter internet e gps habilitados no meu celular( mas seria bom não precisar do pacotes de dados/ consumir pouco)

|ID|Requisito|Prioridade|
|:---|:---|:---|
|`1`| `Deve ser possível baixar um pacote inicial que permita o uso sem internet`|Should|
|2| Deve ser possível digitar o endereço do local de destino|Must| 
|`3`| `Deve ser possível mostrar imagens de pontos de referência conhecidos proximos ao destino`|Could|
|4| Deve ser possível ter acesso ao gps do celular |Must| 
|`5`| `Deve ser possível atualizar em tempo real a posição e tempo até a chegada`|Should|
|6| Deve ser possível selecionar uma hora especifica para iniciar o trajeto|Should| 
|7| Deve ser possível filtrar o meio de transporte a ser utilizado|Must|
|8| Deve ser possível sugerir mais de um trajeto até o destino|Should| 
|`9`| `Deve ser possível mostrar o valor total em reais gasto em passagem até o destino`|Should|
|10| Deve ser possível apresentar em ordem cada transporte necessário para chegar ao destino|Must|
|11| Deve ser possível compartilhar o trajeto selecionado em aplicativos de bate papo|Could|
|12| Deve ser possível alertar o passageiro quando próximo ao destino|Must|
|13| Deve ser possível alertar o passageiro durante a viagem mesmo com o aplicativo em segundo plano|Should| 

*`Requisitos grafados são funcionalidades pensadas durante a introspecção que não aparecem no app`

* ### INT02 - Usuário sabe a linha que deve pegar.

Alguem que foi informado para estar em algum lugar mas que a unica informação relevante é a linha do ônibus que passa perto do destino final. Não tem a possibilidade de pesquisar por um endereço pois não conhece.

|ID|Requisito|Prioridade|
|:---|:---|:---|
|1| Deve ser possível selecionar uma lista com as linhas de ônibus|Must| 
|2| Deve ser possível pesquisar por uma linha |Must| 
|3| Deve ser possível mostrar a cor do ônibus dessa linha|Could| 
|4| Deve ser possível mostrar o início e o destino dessa linha|Must|
|5| Deve ser possível detalhar o trajeto dessa linha em um mapa|Must| 
|6| Deve ser possível alterar o sentindo desssa linha|Must|
|7| Deve ser possível apresentar em ordem cada parada do trajeto dessa linha|Could|
|8| Deve ser possível mostrar os horarios em que a linha passa por determinada parada do trajeto|Must|
|9| Deve ser possível ler notícias/alertas sobre esta linha|Should|

*`Requisitos grafados são funcionalidades pensadas durante a introspecção que não aparecem no app`

* ### INT03 - Usuário quer relatar condição do ônibus.

Alguem que utiliza bastante aplicativos de mobilidade urbana, e acha importante colaborar com informações que possam ajudar a população.

|ID|Requisito|Prioridade|
|:---|:---|:---|
|1| Deve ser possível ser informado sobre as condições do tranporte|Must| 
|2| Deve ser possível fazer reclamações sobre as condições do transporte |Must| 
|`3`| `Deve ser possível ter contato direto com um sac da empresa que faz o transporte`|Should| 
|4| Deve ser possível ter um sistema que recompense o usuario que contribua com informações|Should|
|`5`| `Deve ser possível premiar ao final de um período quem mais contribuiu com a plataforma`|Could|

*`Requisitos grafados são funcionalidades pensadas durante a introspecção que não aparecem no app`

### 4. Referências
SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 07. 2º/2018. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.

KHAN, QadeeM; UL-ARIF, Samir. REQUIREMENTS ENGINEERING PROCESSES, TOOLS/TECHNOLOGIES, & METHODOLOGIES.  International Journal of Reviews in Computing. 2009-2010 