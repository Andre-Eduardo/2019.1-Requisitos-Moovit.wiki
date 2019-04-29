|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|0.1|Criação da página|Gustavo Duarte Moreira|
|29/04/2019|1.1|Adição de conteúdo|Arthur Rodrigues|

### UC013 - Planejar Viagem

|Versão|1.0
|:-|:-|
|**Descrição**| Este caso de uso consiste em representar uma pessoa planejando uma viagem no moovit. |
|**Pré-Condições**| 1. Ter o aplicativo instalado<br>2. Ter acesso a internet<br>3. Escolher um local para ir
|**Fluxo Principal:**| 1. A pessoa clica em caixa de pesquisa<br>2. Digita o endereço de onde ela quer ir<br>3. Selecionar, entre uma lista de rotas gerada, a de sua prefência<br>4. Definir um horário de saída <br>5. Decidir por qual plano de viagem seguir.
|**Fluxos Alternativos:**|**FA01 - Não definir um horário de saída**<br>1. A pessoa clica em caixa de pesquisa<br>2. Digita o endereço de onde ela quer ir<br>3. Selecionar, entre uma lista de rotas gerada, a de sua prefência<br>4. A opção sair agora já vai estar selecionada por padrão<br>5. Decidir por qual plano de viagem seguir.<br><br>**FA02 - Ver as ultimas linhas para hoje**<br>1. A pessoa clica em caixa de pesquisa<br>2. Digita o endereço de onde ela quer ir<br>3. Selecionar, entre uma lista de rotas gerada, a de sua prefência<br>4. A opção sair agora já vai estar selecionada por padrão<br>5. Decidir por qual plano de viagem 
|**Fluxos De Exceção:**|**FE01 -Fora da área de cobertura**<br>O local pesquisado para destino está fora da área de cobertura do moovit
|**Pós-Condições:**| O usuário ter um plano de viagem ao final da execução|
|**Rastreabilidade**| [Cenário](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Cen%C3%A1rios#definir-uma-rota-rota)|