|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|16/06/2019|1.0|Criação da page|André Eduardo|
|17/06/2019|1.1|Adição de Conteúdo|André Eduardo|
|17/06/2019|1.2|Adição de Conteúdo|Arthur Rodrigues|
|18/06/2019|1.3|Adição de Elos|André Eduardo|
|18/06/2019|1.4|Adição de conteudo|Fabiana Ribas|
|18/06/2019|1.5|Adição de Conteúdo|Mikhaelle Bueno|
|19/06/2019|1.6|Adição de Conteúdo|Fabiana Ribas|
|19/06/2019|2.0|Removendo Elos|André Eduardo|
|19/06/2019|2.1|Adição de Conteúdo|Mikhaelle Bueno|
|22/06/2019|2.1|Correção de links|André Eduardo|
|23/06/2019|2.2|Versão 2.0 da tabela|Fabiana Ribas|
|23/06/2019|2.2|Adição de Conteúdo|Fabiana Ribas|
***

##  Sumário

1. [Introdução](#1-introdução)
2. [Metodologia](#2-metodologia)


***

### 1. Introdução
Este artefato busca ligar os requisito levantado ao longo dos módulos anteriores  aos  seus respectivos métodos de elicitação e modelagem, utilizando rastreabilidade Backward From.

### 2. Metodologia
A equipe de 7 membros se dividiu em 2 grupos, sendo um de 4 pessoas e outro de 3 pessoas para preencher as tabelas, Backward From e Foward From, com os devido requisitos funcionais e não funcionais separadamente, além de fazer a relação dos elos e lincagens dos artefatos, englobando todos os módulos já estudados na disciplina. Entretanto, apesar da divisão de grupos, a tabala está disponibilizada para toda a equipe de forma a agilizar a lincagem, organização dos dados informados nas tabelas e a revisão final do trabalho. Para a criação das telas foi seguido o passo a passo de acordo com a linha de eventos descrita nos casos de uso e histórias de usuário. 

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
|P|Épico|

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

#### [Tabela de Requisitos Funcionais - Versão 1.0](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Backward-From-tabela-v1)

#### Tabela de Requisitos Funcionais - Versão 2.0
|Código|Descrição|Elicitação|Modelagem|Elo|
|:---|:---|:---|:---|:---|
|RF1|O usuário deve ser capaz de pesquisar uma linha de transporte|[INT02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int02---usu%C3%A1rio-sabe-a-linha-que-deve-pegar)|[US001](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P01---transporte#id---us001);<br>[P01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P01---transporte);<br>[DCU01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Vers%C3%A3o-1.2---Casos-de-Uso#dcu01---usu%C3%A1rio-app---parte-1---telas);<br>[UC006](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC006-Pesquisar-Todas-As-Linhas);<br> [C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao)|[E01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e01)|
|RF2|O usuário deve ser capaz de consultar o horario que um transporte passa em determinada parada.|[INT02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int02---usu%C3%A1rio-sabe-a-linha-que-deve-pegar)|[ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar);<br>[US002](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria#id---us002);<br> [P02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P02---grade-horaria);<br>[ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar);<br>[C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao);<br>[DCU01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Vers%C3%A3o-1.2---Casos-de-Uso#dcu01---usu%C3%A1rio-app---parte-1---telas)|[E02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e02)|
|RF3|O usuário deve ser capaz de definir uma rota;|[ST01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-1---definindo-rotas)|[ISR03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar);<br>[US003](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem#id---us003);<br>[P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem);<br>[C09](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C09-definir-rota)|[E03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Backward-From#e03)|
|RF4|O usuário deve ser capaz de realizar uma viagem;|[BS002](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Brainstorming-Vers%C3%A3o-2.0#bs002---processo-de-viagem)|[ISR04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar);<br>[US004](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem#id---us004);<br> [P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem);<br>[C13](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C13---Realizar_Uma_Viagem)|[E04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e04)|
|RF5|O usuário deve ser capaz de consultar a grade horaria do trasporte;|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema)|[US005](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem#id---us005);<br>[P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem);<br>[UC013](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC013-Consultar-grade-horaria);<br>[C05](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C05-consultar-grade);<br>[C06](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC013-Consultar-grade-horaria);<br>[C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao);<br>[ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar#4-istar)|[E05](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e05)|
|RF6|O usuário deve escolher ponto de partida ou destino diretamente no mapa;|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema)|[UC010](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC012-Escolher-No-Mapa);<br>[C09](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C09-definir-rota);<br>[P06](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P06---mapa)|[E06](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e06)|
|RF7|O usuário deve ser capaz de reportar as condições da linha|[INT03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int03---usu%C3%A1rio-quer-relatar-condi%C3%A7%C3%A3o-do-%C3%B4nibus-vers%C3%A3o---20)- ID2|[C15](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C15---reportar)<br>[C16](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C16---reportar-condi%C3%A7%C3%B5es-de-limpeza-do-transporte-ou-linha)<br>[C17](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C17---reportar-condicoes-do-onibus)<br>[C18](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C18---reportar-incidente-na-esta%C3%A7%C3%A3o-ou-linha-ou-transporte)<br>[C19](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C19---reportar-lota%C3%A7%C3%A3o-do-transporte)<br>[L05](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L05---avaliacao-do-usuario)<br>[L06](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L06---avaliar-motorista)<br>[L07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L07---avaliar-viagem)[UC012](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC012-Reportar-condi%C3%A7%C3%B5es-da-linha)|[E07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e07)|
|RF8|O usuário deve ser capaz de receber a informação de quando deve descer|[INT01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int01---usu%C3%A1rio-com-destino-final-definido-vers%C3%A3o---20) ID-12<br> [ST1](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-1---definindo-rotas) ID-04 <br>|[C20](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C20-saber-descer)<br>[L38](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38-notifica%C3%A7ao)<br>[UC009](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC009-Acompanhar-Viagem)<br>|[E08](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e08)|
|RF9|O usuário deve ter a opção de agendar uma viagem|[INT04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int04---usu%C3%A1rio-do-moovit-vers%C3%A3o-web-vers%C3%A3o---20) - ID013|[C09](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C09-definir-rota)<br>[L51](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L51---planejador-de-viagem)<br>[UC11](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC011-Planejar-Viagem)<br>[P018](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P018---agendar)|[E09](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e09)|
|RF10|O usuário deve ser capaz de gerenciar(adicionar e deletar) os favoritos|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling)|[UC005](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC005-Gerenciar-Viagens-Favoritas),<br>[C01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C01---adicionar-locais-fav),<br>[RU03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Especificação-Suplementar#213-ru03),<br>[ISR04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar)|[E10](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e10)|
|RF11|O usuário deve ser capaz de selecionar uma estação|[INT04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int04---usu%C3%A1rio-do-moovit-vers%C3%A3o-web-vers%C3%A3o---20) RF06|[UC02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC002--Pesquisar-Estação),<br>[C26](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C26-visualizar-estacao)<br>,[ISR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar)<br>,[ISR02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/IStar)|[E11](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e11)|
|RF12|O usuário deve poder mover o mapa para selecionar uma estação ao redor|[INT04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int04---usu%C3%A1rio-do-moovit-vers%C3%A3o-web-vers%C3%A3o---20) RF03|[UC008](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC008-Mover-Mapa-Ao-Redor)|[E12](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e12)|
|RF13|O usuário deve ser capaz de acompanhar uma viagem|[ST2](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling)|[UC009](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC009-Acompanhar-Viagem)<br>|[E13](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e13)|
|RF14|O usuário deve ser capaz de baixar o mapa offline|[INT01- ID14](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int01---usu%C3%A1rio-com-destino-final-definido-vers%C3%A3o---20)|[P06](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P06---mapa),<br>[UC017](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC017-Baixar-Mapas-Offline)<br>|[E14](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e14)|
|RF15|O usuário deve poder configurar a aplicação|-|[UC018](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC018-Configurar-Aplica%C3%A7%C3%A3o)|[E15](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e15)|
|RF16|O usuário pode definir o endereço pelo mapa|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling)|[UC010](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC010-Escolher-No-Mapa)|[E16](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e16)|
|RF17|O usuário deve conseguir compartilhar uma rota|[INT04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int04---usu%C3%A1rio-do-moovit-vers%C3%A3o-web-vers%C3%A3o---20) RF15|[P03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P03---viagem)<br>[L11](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L11---compartilhar)<br>[L58](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L58---rota)|[E17](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e17)|
|RF18|O usuario deve ser capaz de visualizar alertas emitidos por órgãos competentes.|[INT04](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int04---usu%C3%A1rio-do-moovit-vers%C3%A3o-web-vers%C3%A3o---20) RF06|[C22](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C22-visualizar-operadores),<br>[L02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L02---alerta-dos-operadores)<br>[L43](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L43---operador)<br>[L38](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38-notifica%C3%A7ao)<br>[UC016](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC016-Visualizar-Notifica%C3%A7%C3%B5es)|[E18](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e18)|
|RF19|O app deve ter acesso a localização via GPS|[ST01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-1---definindo-rotas) ID-01|[L21](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L21---gps)<br>[L33](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L33---tempo-real)<br>[UC009](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC009-Acompanhar-Viagem)|[E19]()|
|RF20|O usuário deve ser capaz de enviar feedback para a equipe do MOOVIT|[INT03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Introspec%C3%A7%C3%A3o#int03---usu%C3%A1rio-quer-relatar-condi%C3%A7%C3%A3o-do-%C3%B4nibus-vers%C3%A3o---20) - ID6|[UC021](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC021-Enviar-Coment%C3%A1rio)<br>|[E20](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e20)|
|RF21|O Usuário deve ser capaz de convidar amigos para conhecer o moovit.|-|[UC025](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC025--convidar-amigos)<br>[]()<br>|[E21](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e21)|
|RF22|O Usuário deve conseguir realizar login|-|[P017](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P017---login)<br>[UC24](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC024--acessar-perfil)<br>|[E22](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e22)|
|RF23|O app deve ter a opção de criar conta|[ST2](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema) - ID RF6|[P05](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/P05---conta)<br>|[E23](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e23)|
|RF24|O app deve ter a opção do usuário vincular uma conta de um email ou rede social já existente para conseguir se logar|[ST2](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema) - ID RF8|[UC015](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/UC015-Visualizar-perfil)|[E24](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Elos#e24)|


#### Tabela de Requisitos  Não Funcionais
|Código|Descrição|Fonte|Elicitação|Modelagem|
|:---|:---|:---|:---|:---|
|RNF1|Compatibilidade entre vários sistemas|[LICENÇA,Moovitapp Global – End User License Agreement-Moovit.](http://static.moovitapp.com/userguide/license.pdf)|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema) RNF01|[NFR02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr02---portabilidade)<br>[ES5](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Especifica%C3%A7%C3%A3o-Suplementar#5-suportabilidade)|
|RNF2||||[NFR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr01---usabilidade)|
|RNF3|Prevenção de erros|[10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema)|[NFR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr01---usabilidade)|
|RNF4|O app deve preservar os dados do usuário de modo que o usuário fique mais confortável ao utilizar|[TERMOS-DE-SERVIÇO,Moovit Terms of Service(pt)-Moovit.](https://moovitapp.com/en-us/legal/terms-of-service-pt-pt/)|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema) RNF02|[NFR02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr02---portabilidade)|
|RNF5|O app deve motivar o usuário a contribuir apresentando-o um modelo de gamificação para assim melhorar o aplicativo|-|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema) RNF03|-|
|RNF6|O app deve exigir pouco espaço de armazenamento|[TERMOS-DE-SERVIÇO,Moovit Terms of Service(pt)-Moovit.](https://moovitapp.com/en-us/legal/terms-of-service-pt-pt/)|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema) RNF05|[NFR02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr02---portabilidade)|
|RNF7|O app deve ter um layout agradável e bonito.|[10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema) RNF06|[ES6](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Especifica%C3%A7%C3%A3o-Suplementar#6-design)<br>[NFR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr01---usabilidade)|
|RNF8|Ajuda e suporte ao usuário|[CENTRAL-DE-AJUDA - Moovit](https://moovitapp.zendesk.com/hc/pt)|[ES7](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Especifica%C3%A7%C3%A3o-Suplementar#7-requisitos-de-sistema-de-ajuda-e-de-documenta%C3%A7%C3%A3o-de-usu%C3%A1rio-on-line)|[NFR03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr03---ajuda-e-suporte-ao-usu%C3%A1rio)|
|RNF9||||[NFR02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr02---portabilidade)|
|RNF10|O app deve ter uma interface intuitiva|[10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)|[ST02](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Storytelling#st-2---intera%C3%A7%C3%A3o-de-novo-usu%C3%A1rio-com-o-sistema) RNF04|[NFR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr01---usabilidade)|
|RNF11||||[NFR03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr03---ajuda-e-suporte-ao-usu%C3%A1rio)|
|RNF12|Estética e designe minimalista|[10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)|[ES2](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Especifica%C3%A7%C3%A3o-Suplementar#213-ru03)|[NFR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr01---usabilidade)|
|RNF13||||[NFR01](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr01---usabilidade)|
|RNF14||||[NFR03](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/NFR-Softgoal#nfr03---ajuda-e-suporte-ao-usu%C3%A1rio)|


