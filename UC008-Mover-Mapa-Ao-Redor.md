|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|0.1|Criação da página|Gustavo Duarte Moreira|
|29/04/2019|0.2|Adição de conteúdo|Mikhaelle Bueno|

### UC008 - Mover Mapa Ao Redor

|Versão|0.2
|:-|:-|
|**Descrição**| Este caso tem como funcionalidade movimentar o mapa ao redor da localização do ator |
|**Pré-Condições**| - O usuário deve ter o aplicativo baixado<br>- O usuário deve ter acesso a internet <br>- O usuário deve estar com o gps ligado |
|**Linha de Eventos**| Evento 1: Estações -> Mapa <br> Evento 2: Estações -> Mostrar Mapa <br> Evento 3 : Estações -> Icone da papel -> Mostrar bicicleta|
|**Fluxo Principal:**| **FP01 - Mover Mapa Ao Redor :** <br>1. O ator clica em Direções<br>2. O ator clica no mapa e arrasta até a estação|
|**Fluxos Alternativos:**|**FA01 - Mostrar estações de bicicleta**<br>1. O ator clica em Direções<br>2. O ator clica no ícone de folhas<br>3. O ator clica no botão mostrar estações de bicicleta|
|**Fluxos De Exceção:**|1.Usuário clica em estações: <br> - Mensagem de sem conexão com a internet <br> 2.Usuário clica em estações: <br> - Mensagem de sem acesso ao gps|
|**Pós-Condições:**| Estações ao redor são atualizadas|