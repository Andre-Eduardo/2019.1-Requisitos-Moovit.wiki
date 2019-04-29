|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|0.1|Criação da página|Gustavo Duarte Moreira|
|29/04/2019|0.1|Criação da página|André Eduardo|

### UC006 - Pesquisar Todas As Linhas

|Versão|0.1
|:-|:-|
|**Descrição**| descrever o processo de pesquisar As linhas |
|**Pré-Condições**| 1. ter acesso a aplicação web ou mobile <br>2. Ter acesso a internet |
|**Linha de Eventos**| Evento 1: Linhas -> Favoritas <br> Evento 2: Linhas -> pesquisar linha <br> |
|**Fluxo Principal:**| **FP01 - Pesquisar Todas As Linhas :** <br> 1. o usuário acessa a pagina principal da aplicação <br>2. o usuário escolhe a opção linhas <br> 3. o Usuário navega entre a lista de linhas |
|**Fluxos Alternativos:**| **FA01 - Pesquisar as Linhas favoritas:** <br>1. o usuário acessa a pagina principal da aplicação <br>2. o usuário escolhe a opção linhas<br> 3. o usuário seleciona a "estrela" do menu superior <br> **FA01 - Pesquisar uma linha especifica:** <br>1. o usuário acessa a pagina principal da aplicação <br>2. o usuário escolhe a opção linhas<br> 3. o usuário pesquisa uma linha <br> 4. o usuário seleciona uma das opções de linhas encontradas||
|**Fluxos De Exceção:**|Em **FA01** o usuário pode não ter linhas cadastradas como favorita assim o sistema não mostrara nenhuma opção|
|**Pós-Condições:**| O usuário terá acesso a uma lista com  as linhas cadastradas  da sua região ou suas favoritas|
|**Rastreabilidade**|[C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Cen%C3%A1rios#consultar-grade-horaria-de-uma-linha-de-trasporte-especifica)-Consultar grade horaria de uma linha de trasporte especifica|