|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|1.0|Criação e adição de conteúdo|Matheus Toscano|
|10/04/2019|1.1|Revisão e adição de conteúdo|Matheus Toscano|

### UC012 - Reportar condições da linha

|Versão|1.1
|:-|:-|
|**Descrição**| Este caso de uso é referente ao feedback dado pelo usuario sobre as condições que se encontram uma determinada linha durante uma viagem. |
|**Ator(es)**| - Usuário<br>- Moovit |
|**Pré-Condições**|- Acesso a internet<br>- Usuario da plataforma mobile |
|**Linha de Eventos**|  |
|**Fluxo Principal:**| 1. Usuario abre o aplicativo moovit<br>2. Usuario seleciona a aba Linhas __[FA1]__ __[FA2]__<br>3. Usuario seleciona a linha que deseja reportar<br>4. Usuario aperta sobre o simbolo de tres pontos<br>5. Usuario seleciona a opção 'Reportar condições do serviço'<br>6. Usuario seleciona uma das 6 opções:<br>- Veiculo nao parou!<br>- Lotação<br>- Incidente<br>- Avaliação do Motorista<br>- Limpeza<br>- Clima<br>7. Usuario define em uma escala o seu nivel de satisfação|
|**Fluxos Alternativos:**| __FA1__<br>2. Usuario seleciona a aba Estações<br>3. Usuario seleciona a linha que deseja reportar<br><br>__FA2__<br>3. Usuario pesquisa por uma linha<br>4. Usuario seleciona a linha que deseja reportar |
|**Fluxos De Exceção:**| 3. Usuario seleciona a linha que deseja reportar<br>- a: Sem conexão com a internet |
|**Pós-Condições:**| - Usuario recebe pontos pelo feedback dado |
|**Rastreabilidade**| |
