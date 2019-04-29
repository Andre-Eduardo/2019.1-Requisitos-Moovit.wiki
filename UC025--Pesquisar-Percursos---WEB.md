|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|1.0|Criação e adição de conteúdo|Marcos Vinícius Rodrigues|

### UC025 - Pesquisar Percursos WEB

|Versão|1.0
|:-|:-|
|**Descrição**| Este caso de uso tem como funcionalidade pesquisar na aplicação WEB pelos percursos de acordo com os dados de local de partida e chegada fornecidos pelo usuário e visualizá-los no mapa.<br> **Funcionalidades:** <br> - Setar local de partida diretamente no mapa ou via texto <br> - Setar local de chegada diretamente no mapa ou via texto <br> - Listar todos os percursos que respeitem as entradas <br> - Mostrar o percurso mais rápido por padrão. <br> - Visualizar no mapa <br> - Filtrar por tipo de transporte e tipo de rota <br> - Filtrar por horários de saída, chegada e últimas partidas do dia <br>- Compartilhar percurso. |
|**Pré-Condições**|  O usuário deve ter acesso a internet <br> |
|**Linha de Eventos**| Evento 1:  Destino-> Início -> Fim -> Visualizar percursos -> Mostrar no Mapa <br> Evento 2: Mapa -> Início -> Fim -> Visualizar percursos -> Mostrar no Mapa <br> Evento 3: Destino -> Filtrar por horário -> Filtrar por percurso -> Início -> Fim -> Visualizar percurso -> Visualizar no mapa.  <br> Evento 4: Linhas -> Listar todas as Linhas <br> Evento 5: Linhas -> Listar Ônibus ou Metrô |
|**Fluxo Principal:**| **FP01 - Pesquisar rota :** <br> Este fluxo tem como finalidade permitir a pesquisa de uma rota com menor tempo de percurso: <br> 1. Na tela principal o Ator clica em direções <br> 2. O Ator clica início e informa o local de partida <br> 3. O Ator clica em Fim e informa o local de chegada <br> 2.1. O Ator seleciona a linha|
|**Fluxos Alternativos:**| **FA01 - Listar Linhas Favoritas :** <br> Este fluxo tem como finalidade listar todas as linhas favoritadas pelo ator. <br> 1. O Ator clica em linhas <br> 2. O Ator clica na estrela <br> 3. O Ator procura na tela a linha desejada <br> 4. O Ator seleciona a linha<br> <br> **FA02 - Listar Ônibus ou Metrôs :** <br> Este fluxo tem como finalidade listar apenas as linhas de Ônibus ou a de Metrô:<br> 1. O Ator clica em linhas <br> 2. O Ator clica em ônibus ou metrô <br> 3.O Ator procura na tela a linha desejada <br> 4. O Ator seleciona a linha<br> <br> **FA03 - Pesquisar Ônibus ou Metrôs :** <br> Este fluxo tem como finalidade pesquisar apenas as linhas de Ônibus ou a de Metrô:<br> 1. O Ator clica em linhas <br> 2. O Ator clica em Pesquise uma linha<br> 3. O Ator clica em ônibus ou metrô <br> 4.O Ator procura na tela a linha desejada <br> 5. O Ator seleciona a linha<br> <br> |
|**Fluxos De Exceção:**|-|
|**Pós-Condições:**| O cliente irá inserir os dados (com ou sem mapa) e visualizar os melhores trajetos de viagem de acordo com os dados fornecidos. Os trajetos |