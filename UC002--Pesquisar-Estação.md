|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|1.0|Criação e adição de conteúdo|Mikhaelle Bueno|

### UC002 - Pesquisar Estação

|Versão|1.0
|:-|:-|
|**Descrição**| Este caso de uso tem como funcionalidade pesquisar pelas estações ao redor de onde o ator se encontra.<br> Funcionalidades: <br> - Listar estações ao redor <br> - Mover mapa ao redor <br> - Listar estações favoritas |
|**Pré-Condições**| - O usuário deve ter o aplicativo baixado <br> - O usuário deve ter acesso a internet <br> - O usuário deve estar com o gps ligado |
|**Linha de Eventos**| Evento 1:  Estações -> Ao redor  <br> Evento 2: Estações -> Favoritas <br> Evento 3: Mapa -> estações ao redor <br>|
|**Fluxo Principal:**| **FP01 - Listar estações ao redor :** <br> Este fluxo tem como finalidade listar as estações perto do ator:<br> 1. O Ator clica em estações <br> 2. O Ator seleciona uma estação <br> |
|**Fluxos Alternativos:**| **FA01 - Listar estações Favoritas :** <br> Este fluxo tem como finalidade listar todas as estações favoritadas pelo ator. <br> 1. O Ator clica em estações <br> 2. O Ator clica em favoritas <br> 3. O Ator procura na tela a estação desejada <br> 4. O Ator seleciona a estação<br> <br> **FA02 - Mover o mapa :** <br> Este fluxo tem como finalidade mover o mapa para atualizar estações ao redor:<br> 1. O Ator clica em estações <br> 2. O Ator movimenta o mapa <br> 3.O Ator procura em ao redor a estação desejada <br> 4. O Ator seleciona a estação<br> <br> |
|**Fluxos De Exceção:**|-|
|**Pós-Condições:**| O cliente irá visualizar as linhas que passam na estação e em quanto tempo elas passarão.|