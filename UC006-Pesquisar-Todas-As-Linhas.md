|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|0.1|Criação da página|Gustavo Duarte Moreira|
|29/04/2019|1.0|adição de conteúdo|André Eduardo|
|29/04/2019|1.1|atualização de conteúdo|André Eduardo|

### UC006 - Pesquisar Todas As Linhas

|Versão|0.1
|:-|:-|
|**Descrição**| descrever o processo de pesquisar As linhas |
|**Pré-Condições**| 1. ter acesso a aplicação web ou mobile <br>2. Ter acesso a internet |
|**Linha de Eventos**| Evento 1: Linhas -> Favoritas <br> Evento 2: Linhas -> pesquisar linha <br> |
|**Fluxo Principal:**| **FP01 - Pesquisar Todas As Linhas :** <br> 1. o usuário acessa a pagina principal da aplicação <br>2. o usuário escolhe a opção linhas <br> 3. o Usuário navega entre a lista de linhas |
|**Fluxos Alternativos:**| **FA01 - Pesquisar as Linhas favoritas:** <br>1. o usuário acessa a pagina principal da aplicação <br>2. o usuário escolhe a opção linhas<br> 3. o usuário seleciona a "estrela" do menu superior <br> **FA02 - Pesquisar uma linha especifica:** <br>1. o usuário acessa a pagina principal da aplicação <br>2. o usuário escolhe a opção linhas<br> 3. o usuário pesquisa uma linha <br> 4. o usuário seleciona uma das opções de linhas encontradas <br>**FA03 - Pesquisar uma linha de metro:** <br>1. o usuário acessa a pagina principal da aplicação <br> 2. o usuário escolhe a opção linhas <br> 3. o Usuário escolhe a opção metro no menu superior <br> o usuário escolhe uma das linhas de metro listada <br> **FA03 - Pesquisar uma linha de Ônibus:** <br>1. o usuário acessa a pagina principal da aplicação <br> 2. o usuário escolhe a opção linhas <br> 3. o Usuário escolhe a opção Ônibus no menu superior <br> o usuário escolhe uma das linhas de ônibus listada<br>|
|**Fluxos De Exceção:**|Em **FA01** o usuário pode não ter linhas cadastradas como favorita assim o sistema não mostrara nenhuma opção<br> Em **A03** se não existir linha de metro disponível na região a aplicação não mostrara a opção "metro" |
|**Pós-Condições:**| O usuário terá acesso a uma lista com  as linhas cadastradas  da sua região ou suas favoritas|
|**Rastreabilidade**|[C07](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Cen%C3%A1rios#consultar-grade-horaria-de-uma-linha-de-trasporte-especifica)-Consultar grade horaria de uma linha de trasporte especifica|