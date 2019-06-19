|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|16/06/2019|1.0|Criação da page|André Eduardo|
|17/06/2019|1.1|Adição de Conteúdo|André Eduardo|
|17/06/2019|1.2|Adição de Conteúdo|Arthur Rodrigues|
|18/06/2019|1.3|Adição de Elos|André Eduardo|
|18/06/2019|1.4|Adição de conteudo|Fabiana Ribas|
|18/06/2019|1.5|Adição de Conteúdo|Mikhaelle Bueno|
***

##  Sumário

1. [Introdução](#1-introdução)



***

### 1. Introdução
Este artefato busca ligar os requisito levantado ao longo dos módulos anteriores  aos  seus respectivos métodos de elicitação e modelagem, utilizando rastreabilidade Backward From.

### Legenda
#### Modelagem
|Código|Significado|
|:---|:---|
|IS|iStar|
|NFR|NFR Framework|
|US|User Story|
|ECU|Especificações de Caso de Uso|
|ES|Especificação Suplementar|
|DCU|Diagramas de Caso de Uso|
|L|Léxicos|
|C|Cenários|

#### Elicitação
|Código|Significado|
|:---|:---|
|AP|Análise de Protocolo|
|AD|Análise de Discurso|
|ENT|Entrevista|
|Q|Questionário|
|INT|Introspecção|
|ST|Storytelling|

### Backward From

#### Tabela de Requisitos Funcionais
|Código|Descrição|Elicitação|Modelagem|Elo|
|:---|:---|:---|:---|:---|
|RF1|O usuário deve ser capaz de pesquisar uma linha de transporte|[INT02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int02---usu%C3%A1rio-sabe-a-linha-que-deve-pegar)|[US001](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P01---transporte#id---us001);<br>[P01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P01---transporte);<br>[DCU01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Vers%C3%A3o-1.2---Casos-de-Uso#dcu01---usu%C3%A1rio-app---parte-1---telas);<br>[UC006](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC006-Pesquisar-Todas-As-Linhas);<br> [C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao)|[E01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Backward-From#e01)|
|RF2|O usuário deve ser capaz de consultar o horario que um transporte passa em determinada parada.|[INT02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int02---usu%C3%A1rio-sabe-a-linha-que-deve-pegar)|[ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar);<br>[US002](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria#id---us002);<br> [P02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria);<br>[ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar);<br>[C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao);<br>[DCU01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Vers%C3%A3o-1.2---Casos-de-Uso#dcu01---usu%C3%A1rio-app---parte-1---telas)|[E02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Backward-From#e02)|
|RF3|O usuário deve ser capaz de definir uma rota;|[ST01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-1---definindo-rotas)|[ISR03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar);<br>[US003](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem#id---us003);<br>[P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem);<br>[C09](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C09-definir-rota)|[E03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Backward-From#e03)|
|RF4|O usuário deve ser capaz de realizar uma viagem;|[BS002](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Brainstorming-Vers%C3%A3o-2.0#bs002---processo-de-viagem)|[ISR04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar);<br>[US004](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem#id---us004);<br> [P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem);<br>[C13](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C13---Realizar_Uma_Viagem)|[E04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Backward-From#e04)|
|RF5|O usuário deve ser capaz de consultar a grade horaria do trasporte;|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema)|[US005](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem#id---us005);<br>[P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem);<br>[UC013](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC013-Consultar-grade-horaria);<br>[C05](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C05-consultar-grade);<br>[C06](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC013-Consultar-grade-horaria);<br>[C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao);<br>[ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar#4-istar)|[E05](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Backward-From#e05)|
|RF6|O usuário deve escolher ponto de partida ou destino diretamente no mapa;|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema)|[UC010](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC012-Escolher-No-Mapa);<br>[C09](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C09-definir-rota);<br>[P06](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P06---mapa)|E06|
|RF7|O usuário deve ser capaz de reportar as condições da linha|[INT03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int03---usu%C3%A1rio-quer-relatar-condi%C3%A7%C3%A3o-do-%C3%B4nibus)|[C15](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C15---reportar)<br>[C16](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C16---reportar-condi%C3%A7%C3%B5es-de-limpeza-do-transporte-ou-linha)<br>[C17](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C17---reportar-condicoes-do-onibus)<br>[C18](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C18---reportar-incidente-na-esta%C3%A7%C3%A3o-ou-linha-ou-transporte)<br>[C19](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C19---reportar-lota%C3%A7%C3%A3o-do-transporte)<br>[L05](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L05---avaliacao-do-usuario)<br>[L06](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L06---avaliar-motorista)<br>[L07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L07---avaliar-viagem)[UC012](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC012-Reportar-condi%C3%A7%C3%B5es-da-linha)|[E07]()|
|RF8|O usuário deve ser capaz de receber a informação de quando deve descer|[INT01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int01---usu%C3%A1rio-com-destino-final-definido) ID-12|[ST1](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-1---definindo-rotas) ID-04 <br>[C20](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C20-saber-descer)<br>[L38](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38-notifica%C3%A7ao)<br>[UC009](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC009-Acompanhar-Viagem)<br>|[E08]()|
|RF9|O usuário deve ter a opção de agendar uma viagem|[INT04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int04---usu%C3%A1rio-do-moovit-vers%C3%A3o-web) - ID013|[C09](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C09-definir-rota)<br>[L51](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L51---planejador-de-viagem)<br>[UC11](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC011-Planejar-Viagem)<br>[P018](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P018---agendar)|
|RF10|O usuário deve ser capaz de gerenciar(adicionar e deletar) os favoritos|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling)|[UC005](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC005-Gerenciar-Viagens-Favoritas),<br>[C01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C01---adicionar-locais-fav),<br>[RU03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Especificação-Suplementar#213-ru03),<br>[ISR04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar)|
|RF11|O usuário deve ser capaz de selecionar uma estação|[INT04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspecção#int04---usuário-do-moovit-versão-web) RF06|[UC02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC002--Pesquisar-Estação),<br>[C26](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C26-visualizar-estacao)<br>,[ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar)<br>,[ISR02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar)|
|RF12|O usuário deve poder mover o mapa para selecionar uma estação ao redor|[INT04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspecção#int04---usuário-do-moovit-versão-web) RF03|[UC008](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC008-Mover-Mapa-Ao-Redor)|
|RF13|O usuário deve ser capaz de acompanhar uma viagem|[ST2](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling)|[UC009](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC009-Acompanhar-Viagem)<br>|
|RF14|O usuário deve ser capaz de baixar o mapa offline||[P06](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P06---mapa),<br>[UC017](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC017-Baixar-Mapas-Offline)<br>|
|RF15|O usuário deve poder configurar a aplicação|-||
|RF16|O usuário pode definir o endereço pelo mapa|-||
|RF17|O usuário deve conseguir compartilhar uma rota|[INT04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int04---usu%C3%A1rio-do-moovit-vers%C3%A3o-web) RF15|[P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem)<br>[L11](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L11---compartilhar)<br>[L58](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L58---rota)|[E17]()|
|RF18|O usuario deve ser capaz de visualizar alertas emitidos por órgãos competentes.|[INT04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int04---usu%C3%A1rio-do-moovit-vers%C3%A3o-web) RF06|[C22](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C22-visualizar-operadores),<br>[L02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L02---alerta-dos-operadores)<br>[L43](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L43---operador)<br>[L38](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38-notifica%C3%A7ao)<br>[UC016](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC016-Visualizar-Notifica%C3%A7%C3%B5es)|[E18]()|
|RF19|O app deve ter acesso a localização via GPS|[ST01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-1---definindo-rotas) ID-01|[L21](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L21---gps)<br>[L33](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L33---tempo-real)<br>[UC009](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC009-Acompanhar-Viagem)|[E19]()|
|RF20||||
|RF21||||
|RF22||||
|RF23||||
|RF24||||
|RF25||||
|RF26||||
|RF27||||
|RF28||||
|RF29||||
|RF30||||
|RF31||||


#### Tabela de Requisitos  Não Funcionais
|Código|Descrição|Fonte|Elicitação|Modelagem|
|:---|:---|:---|:---|:---|
|RNF1|Compatibilidade entre vários sistemas||[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema)|[NFR02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr02---portabilidade)|
|RNF2|O app deve ter uma interface intuitiva|NIELSEN, Jakob. Usability engineering, page 88. Elsevier, 1994.|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema)|[NFR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr01---usabilidade)|
|RNF3|Prevenção de erros|NIELSEN, Jakob. Usability engineering, page 145. Elsevier, 1994.|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema)|[NFR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr01---usabilidade)|
|RNF4|O app deve ser compatível com diferentes sistemas||[ST2](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema) RNF01|[ES5](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Especifica%C3%A7%C3%A3o-Suplementar#5-suportabilidade)|
|RNF5|||||

## Elos 

### E01

#### Categoria
Desenvolvimento

#### Elementos Rastreáveis
* Product Backlog [P01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P01---transporte#id---us001) - Transporte
* Caso de Uso [UC006](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC006-Pesquisar-Todas-As-Linhas#uc006---pesquisar-todas-as-linhas) - Pesquisar Todas As Linhas
* Cenário [C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao#consultar-grade-horaria-dos-trasportes-de-uma-esta%C3%A7ao) Consultar grade estação
* Casos de uso [DCU01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Vers%C3%A3o-1.2---Casos-de-Uso#dcu01---usu%C3%A1rio-app---parte-1---telas)- Telas

#### Elo
* ***Alocação:*** [UC006](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC006-Pesquisar-Todas-As-Linhas) alocado em [US01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P01---transporte#id---us001)
* ***Representação:*** [DCU01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Vers%C3%A3o-1.2---Casos-de-Uso#dcu01---usu%C3%A1rio-app---parte-1---telas) Representa [UC006](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC006-Pesquisar-Todas-As-Linhas#uc006---pesquisar-todas-as-linhas) e [US01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P01---transporte#id---us001)

### E02

#### Categoria
Desenvolvimento

#### Elementos Rastreáveis
* Product Backlog [P02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria) -grade horaria
* Cenário [C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao#consultar-grade-horaria-dos-trasportes-de-uma-esta%C3%A7ao) Consultar grade estação
* Casos de uso [DCU01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Vers%C3%A3o-1.2---Casos-de-Uso#dcu01---usu%C3%A1rio-app---parte-1---telas) - Telas
* Historia de usuario [US002](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria#id---us002)
* IStar [ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar) - Consultar grade horária 

#### Elo
* ***Alocação:*** [US01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P01---transporte#id---us001) alocado em [P02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria)

* ***Representação:*** [DCU01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Vers%C3%A3o-1.2---Casos-de-Uso#dcu01---usu%C3%A1rio-app---parte-1---telas) Representa [C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC006-Pesquisar-Todas-As-Linhas#uc006---pesquisar-todas-as-linhas) e [US002](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria#id---us002)
* ***Representação:*** [ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar) Representa [C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC006-Pesquisar-Todas-As-Linhas#uc006---pesquisar-todas-as-linhas)


### E03

#### Categoria
Desenvolvimento

#### Elementos Rastreáveis
* Product Backlog [P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem) - Viagem
* Cenário [C09](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C09-definir-rota) - Definir rota
* Historia de usuario [US002](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria#id---us002)
* IStar [ISR03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar) - Procurar rotas  

#### Elo
* ***Agregação:*** [P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem) Agrega [US002](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria#id---us002)

* ***Representação:*** [ISR03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar) Representa [C09](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C09-definir-rota)

### E04

#### Categoria
Desenvolvimento

#### Elementos Rastreáveis
* Product Backlog [P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem) - Viagem
* Cenário [C13](hhttps://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C13---Realizar_Uma_Viagem) Realizar uma viagem
* Historia de usuario [US003](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria#id---us002)
* IStar [ISR04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar) - Realizar Viagem


#### Elo
* ***Alocação:*** [US003](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC006-Pesquisar-Todas-As-Linhas) alocado em [C13](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P01---transporte#id---us001)
* ***Agregação:*** [P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem) Agrega [US003](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria#id---us002)

* ***Representação:*** [ISR03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar) Representa [C09](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C09-definir-rota)


### E05

#### Categoria
Desenvolvimento

#### Elementos Rastreáveis
* Historia de usuario [US005](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem#id---us005)
* Caso de Uso [UC0013](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC013-Consultar-grade-horaria) - Consultar grade horaria
* Cenário [C05](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao#consultar-grade-horaria-dos-trasportes-de-uma-esta%C3%A7ao) Consultar grade horaria
* Cenário [C06](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao#consultar-grade-horaria-dos-trasportes-de-uma-esta%C3%A7ao) Consultar grade trasporte
* Cenário [C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao#consultar-grade-horaria-dos-trasportes-de-uma-esta%C3%A7ao) Consultar grade estação
* Casos de uso[DCU01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Vers%C3%A3o-1.2---Casos-de-Uso#dcu01---usu%C3%A1rio-app---parte-1---telas)
* IStar [ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar) - Consultar grade horária 


#### Elo
* ***Alocação:*** * [C06](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao#consultar-grade-horaria-dos-trasportes-de-uma-esta%C3%A7ao)  e  [C05](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao#consultar-grade-horaria-dos-trasportes-de-uma-esta%C3%A7ao) alocado em [C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao#consultar-grade-horaria-dos-trasportes-de-uma-esta%C3%A7ao) 
* ***Representação:*** [DCU01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Vers%C3%A3o-1.2---Casos-de-Uso#dcu01---usu%C3%A1rio-app---parte-1---telas) Representa [UC0013](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC013-Consultar-grade-horaria) e [US005](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem#id---us005)

* ***Representação:*** [ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar) representa [UC0013](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC013-Consultar-grade-horaria)


