|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|1.0|Criação e adição de conteúdo|André Eduardo|

### UC007 - Pesquisar Estações Ao Redor

|Versão|1.0
|:-|:-|
|**Descrição**| Este caso de uso tem como funcionalidade pesquisar pelas estacões ao redor do usuário.<br> Funcionalidades: <br> - Selecionar uma estaça <br> - Listar Estacões Favoritas <br> - lista linhas relacionas a uma estação <br> |
|**Pré-Condições**| - O usuário deve ter o aplicativo baixado <br> - O usuário deve ter acesso a internet <br> - O usuário deve estar com o gps ligado |
|**Linha de Eventos**| Evento 1: Estações  -> estações ao redor <br>Evento 2: Estações  -> estações ao redor -> Favoritas|
|**Fluxo Principal:**| **FP01 - Pesquisar Estações Ao Redor :** <br> Este fluxo tem como finalidade permitir escolha de estações ao redor do usuário :<br> 1. O usuário clica em Estações<br> 2. O usuário clica em visualizar estações ao redor  <br> 3. O usuário seleciona uma Estação<br> |
|**Fluxos Alternativos:**| **FA01 - Listar estacões Favoritas :** <br> Este fluxo tem como finalidade listar todas as Estações favoritadas pelo usuário . <br> 1. O usuário clica em Estações<br> 2. O usuário clica em visualizar estações ao redor <br> 3. O usuário seleciona a opção Favoritas <br>  |
|**Fluxos De Exceção:**|**FE01 - Selecionar estação sem uso do gps :** <br> Este fluxo tem como finalidade permitir a escolha direta da estação pelo mapa:<br> 1. O usuário clica em Estações <br> 2. O usuário movimenta o mapa ate encontrar uma estação <br> |
|**Pós-Condições:**| O usuário irá visualizar as linhas relacionadas a estação e poder selecionar uma delas|
|**Rastreabilidade:**|[C27](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Cen%C3%A1rioshttps://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C22-visualizar-todas-as-linhas-de-uma-esta%C3%A7%C3%A3o)- Visualizar todas as linhas de uma estação |