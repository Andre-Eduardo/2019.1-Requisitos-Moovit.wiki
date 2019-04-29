|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|1.0|Criação e adição de conteúdo|Mikhaelle Bueno|

### UC001 - Pesquisar Linhas

|Versão|1.0
|:-|:-|
|**Descrição**| Este caso de uso tem como funcionalidade pesquisar pelas linhas de transporte público diretamente.<br> Funcionalidades: <br> - Pesquisar uma linha <br> - Listar Linhas Favoritas <br> - Pesquisar Ônibus ou Metrô <br> - Listar Todas As Linhas <br> - Listar Ônibus ou Metrôs |
|**Pré-Condições**| - O usuário deve ter o aplicativo baixado <br> - O usuário deve ter acesso a internet <br> - O usuário deve estar com o gps ligado |
|**Linha de Eventos**| Evento 1:  Linhas -> Pesquisar Linhas -> Pesquisar Em Todas As Linhas <br> Evento 2: Linhas -> Pesquisar Linhas -> Pesquisar Linhas de Ônibus ou Metrô <br> Evento 3: Linhas -> Linhas favoritas <br> Evento 4: Linhas -> Listar todas as Linhas <br> Evento 5: Linhas -> Listar Ônibus ou Metrô |
|**Fluxo Principal:**| **FP01 - Pesquisar em Todas as Linhas :** <br> Este fluxo tem como finalidade permitir a pesquisa de qualquer tipo de linha:<br> 1. O Ator clica em linhas <br> 2. O Ator clica em Pesquise uma linha <br> 3. O Ator digita a linha <br> 4. O Ator seleciona a linha|
|**Fluxos Alternativos:**| **FA01 - Listar Linhas Favoritas :** <br> Este fluxo tem como finalidade listar todas as linhas favoritadas pelo ator. <br> 1. O Ator clica em linhas <br> 2. O Ator clica na estrela <br> 3. O Ator procura na tela a linha desejada <br> 4. O Ator seleciona a linha<br> <br> **FA02 - Listar Ônibus ou Metrôs :** <br> Este fluxo tem como finalidade listar apenas as linhas de Ônibus ou a de Metrô:<br> 1. O Ator clica em linhas <br> 2. O Ator clica em ônibus ou metrô <br> 3.O Ator procura na tela a linha desejada <br> 4. O Ator seleciona a linha<br> <br> **FA03 - Pesquisar Ônibus ou Metrôs :** <br> Este fluxo tem como finalidade pesquisar apenas as linhas de Ônibus ou a de Metrô:<br> 1. O Ator clica em linhas <br> 2. O Ator clica em Pesquise uma linha<br> 3. O Ator clica em ônibus ou metrô <br> 4.O Ator procura na tela a linha desejada <br> 5. O Ator seleciona a linha<br> <br> |
|**Fluxos De Exceção:**|Em FA01 o usuário pode não ter linhas cadastradas como favorita assim o sistema não mostrara nenhuma opção <br> Na tela de planejar viagens aparecerá uma mensagem "Sem conexão à internet" se o celular não estiver conectado a internet|
|**Pós-Condições:**| O cliente irá visualizar as linhas pesquisadas e poder selecionar uma delas|