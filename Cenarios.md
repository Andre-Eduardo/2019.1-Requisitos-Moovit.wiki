|Data|Versão|Descrição|Autor|
|:---|:---|:---|:----|
|16/04/2019|1.0|Criação da page |André Eduardo|
|17/04/2019|1.1|Adição de conteúdo |André Eduardo|




##  Sumário

1. [Introdução]()

2. [Metodologia]()




### 1. Introdução


### 2. Metodologia

## 2. <a name="2">Cénarios</a>


|**Título**| Consultar grade horaria de uma [linha](Lexico#linha) específica |
-|-
**Objetivo**| Descrever o processo realizado por um [Usuário](./Lexicos#usuario) do [Moovit](./Lexicos#usuario), que deseja buscar o horário de um meio de trasporte a partir da sua linha.
**Ator(es)**|  [Usuário](./Lexicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da aplicação [web](./Lexicos#web) ou [mobile](./Lexicos#mobile).
**Pré-condições**| Acesso à internet e acesso ao [Moovit](./Lexicos#moovit).
**Pós-condições**| O [Usuário ](./Lexicos#Usuario) obtém informações referentes a linha transporte escolhida.
**Episódios**| O [Usuário](./Lexicos#usuario) clica no botão "Linhas".<br/> O [Usuário](./Lexicos#usuario)  pesquisa uma linha.<br/>O [Usuário](./Lexicos#usuario) seleciona uma opção de linha.<br/> O [Usuário](./Lexicos#usuario) clica no no link "Grade Horaria Completa"
**Exceções**| A [linha](Lexico#linha) fornecida pode não existir ou não constar no banco de dados.


**Título**| Definir uma rota [rota](Lexico#rota) específica |
-|-
**Objetivo**| Descrever o processo realizado por um [Usuário](./Lexicos#usuario) do [Moovit](./Lexicos#usuario), que deseja definir uma [rota](Lexico#rota).
**Ator(es)**|  [Usuário](./Lexicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da aplicação [web](./Lexicos#web) ou [mobile](./Lexicos#mobile), [Gps](Lexico#gps).
**Pré-condições**| Acesso à internet, acesso ao [Moovit](./Lexicos#moovit), [localização](Lexico#gps) do [usuario](Lexico#usuario) e do destino final .
**Pós-condições**| O [Usuário ](./Lexicos#Usuario) obtém varias informações referentes a [rota](Lexico#rota) definida.
**Episódios**| O [Usuário](./Lexicos#usuario) clica na barra de pesquisa "para onde você quer ir?".<br/> O [Usuário](./Lexicos#usuario) digita o endereço, nome do local ou pesquisa no mapa.<br/> O [Usuário](./Lexicos#usuario) seleciona uma das opções sugeridas pelo Moovit .<br/> O [Usuário](./Lexicos#usuario) clica na barra de pesquisa "escolha o local de partida"<br> O [Usuário](./Lexicos#usuario) digita o local, ou insere sua [localização](./Lexicos#gps) atual, ou escolhe no mapa.<br>O [Usuário](./Lexicos#usuario) clica em "Encontrar rotas".
**Exceções**| A [localização](./Lexicos#gps) fornecida pode não existir ou não constar no banco de dados.<br> O [Gps](./Lexicos#gps) pode estar desabilitado.<br> O [Moovit](./Lexicos#usuario) pode não encontrar rotas para aquela [localização](./Lexicos#gps).
