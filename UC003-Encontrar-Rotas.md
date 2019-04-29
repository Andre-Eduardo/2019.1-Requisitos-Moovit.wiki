|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|1.0|Criação da página|Gustavo Duarte Moreira|
|29/04/2019|1.1|Adição de descrição, fluxo principal|Gustavo Duarte Moreira|
|29/04/2019|1.2|Adição de fluxos alternativos|Gustavo Duarte Moreira|
|29/04/2019|1.3|formatação troca de nome para Encontrar rotas|Gustavo Duarte Moreira|

### UC003 - Encontrar Rotas

|Versão|1.3
|:-|:-|
|**Descrição**| Este caso de uso tem como funcionalidade procurar as rotas para o destino final.<br> Funcionalidades: <br> - Encontrar uma rota <br> - Trocar partida e destino <br> - Listar rotas sugeridas <br> - Filtrar tipo de rota e tipos de transporte <br> - Escolher horários |
|**Pré-Condições**| - O usuário deve ter o aplicativo baixado <br> - O usuário deve ter acesso a internet <br> - O usuário deve estar com o gps ligado |
|**Linha de Eventos**| Evento 1:  Direções -> Para onde você quer ir? -> Digite o endereço ou local-> Encontrar rotas -> Listar Recentes <br> Evento 2: Direções -> Para onde você quer ir? -> Digite o endereço ou local-> Encontrar rotas Filtro -> Tipo de rota / Tipos de transporte <br> Evento 3: Direções -> Para onde você quer ir? -> Digite o endereço ou local -> Filtro de Horário <br> |
|**Fluxo Principal:**| **FP01 - Escolher Rotas :** <br> Este fluxo tem como finalidade permitir ao usuário encontrar rotas:<br> 1. O Ator clica em Direções; <br> 2. O Ator clica em Para onde você quer ir?; <br> 3. O Ator digita o endereço ou local; <br> 4. O Ator seleciona uma das rotas sugeridas; |
|**Fluxos Alternativos:**| **FA01 - Escolher rotas no mapa :** <br> Este fluxo tem como finalidade mostrar o mapa para escolher o local de destino. <br> 1. O Ator clica em Direções; <br> 2. O Ator clica em Para onde você quer ir?; <br> 3. O Ator escolhe no mapa o local de destino; <br> 4. O Ator seleciona uma das rotas sugeridas; <br> <br> **FA02 - Escolher rotas recentes :** <br> Este fluxo tem como finalidade mostrar a escolha de viagem a partir das pesquisas recentes. <br> 1. O Ator clica em Direções; <br> 2. O Ator clica em Para onde você quer ir?; <br> 3. O Ator seleciona na lista de recentes; <br> 4. O Ator seleciona uma das rotas sugeridas; <br> <br> **FA03 - Escolher rota com filtro de tipos de rotas e de transporte :** <br> Este fluxo tem como finalidade escolher a rota com tipo de rota e tipos de transporte. <br> 1. O Ator clica em Direções; <br> 2. O Ator clica em Para onde você quer ir?; <br> 3. O Ator seleciona o filtro de tipos de rotas e de transporte; <br> 4. O Ator pesquisa a rota; <br> 5. O Ator seleciona uma das rotas sugeridas; <br> <br> **FA04 - Escolher rota com filtro de horários :** <br> Este fluxo tem como finalidade escolher a rota com filtro de horários. <br> 1. O Ator clica em Direções; <br> 2. O Ator clica em Para onde você quer ir?; <br> 3. O Ator seleciona o filtro de horários; <br> 4. O Ator pesquisa a rota; <br> 5. O Ator seleciona uma das rotas sugeridas; <br>|
|**Fluxos De Exceção:**|-|
|**Pós-Condições:**| O Ator irá visualizar as rotas sugeridas|