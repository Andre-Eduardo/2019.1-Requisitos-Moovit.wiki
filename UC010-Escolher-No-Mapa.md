|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|0.1|Criação da página|Gustavo Duarte Moreira|
|29/04/2019|1.0|Adição de conteúdo|Arthur Rodrigues|

### UC010 - Escolher No Mapa

|Versão|1.0
|:-|:-|
|**Descrição**|Este caso de uso consiste em representar uma pessoa escolhendo uma localidade no mapa |
|**Pré-Condições**| 1. Ter o aplicativo instalado<br>2. Ter acesso a internet<br>3. Escolher um local para ir|
|**Fluxo Principal:**| **FP01 - Escolher no mapa :**<br>1. O usuário clica em 'para onde você quer ir'<br>2. O usuário clica em marcar no mapa<br>3. O usuário escolhe o local   |
|**Fluxos Alternativos:**||
|**Fluxos De Exceção:**|**FE01 - Local fora da cobertura**<br> O local selecionado no mapa não esta na cobertura do moovit.
|**Pós-Condições:**| A localização de destino ter sido definida pelo mapa|
|**Rastreabilidade**| [Cenário - Definir uma Rota](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Cen%C3%A1rios#definir-uma-rota-rota)