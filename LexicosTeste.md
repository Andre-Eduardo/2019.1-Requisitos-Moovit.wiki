### **Cenários**

### ***<a name="Mapear Uma Linha De ônibus Dentro Do Veículo">Mapear uma linha de ônibus dentro do veículo</a>***

|**Objetivo**|Mostrar o processo de como o usuário pode registrar informações geográficas para atualizar o [trajeto](./Lexicos#trajeto) de uma [linha](./Lexicos#linha) |
|--|:--|
|**Contexto**|Local = Todo o [trajeto](./Lexicos#trajeto) daquela [linha](./Lexicos#linha)<br> Tempo = Quando o [veiculo](./Lexicos#veiculo) sair da primeira [parada de onibus](./Lexicos#parada-de-onibus) até chegar a ultima<br>Pré-condição = Estar [a bordo](./Lexicos#a-bordo) , acesso a internet |
|**Ator(es)**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio)<br> [moovit](./Lexicos#moovit)<br> [veiculo](./Lexicos#veiculo) |
|**Recursos**|[aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile)<br> [gps](./Lexicos#gps) funcionando|
|**Episódios**|O [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) clica em mapeie sua [linha](./Lexicos#linha) Quanto passar por uma [parada de onibus](./Lexicos#parada-de-onibus) clique no botão indicado<br>Quando terminar o [percurso](./Lexicos#percurso) , selecione a [linha](./Lexicos#linha) depois depois a [direção](./Lexicos#direcao) Envie os dados |
|**Exceções**|O onibus quebrar<br>O onibus ser obrigado a desviar a [rota](./Lexicos#rota) , devido a acidentes ou obras na pista |
<br><br>
### ***<a name="Realizar Uma Viagem">Realizar uma viagem</a>***

|**Objetivo**|Chegar ao [destino](./Lexicos#destino) selecionado no [moovit](./Lexicos#moovit) . |
|--|:--|
|**Contexto**|Realizar um deslocamento de um local de [partida](./Lexicos#partida) para um [destino](./Lexicos#destino) com a ajuda do [moovit](./Lexicos#moovit) . |
|**Ator(es)**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio); <br> [moovit](./Lexicos#moovit); . |
|**Recursos**|Internet, <br>[transporte](./Lexicos#transporte), <br>dinheiro, <br>cartão facil |
|**Episódios**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) verifica no [moovit](./Lexicos#moovit) o horário e as rotas para fazer a [viagem](./Lexicos#viagem) , vai para a [parada](./Lexicos#parada) ou [estação](./Lexicos#estacao) embarca no [transporte](./Lexicos#transporte) realiza o pagamento, pode avaliar [viagem](./Lexicos#viagem) e as condições do [transporte](./Lexicos#transporte) , solicitar o lembrete no [moovit](./Lexicos#moovit) para [saber quando descer](#saber-quando-descer) .Pode ser necessário trocar de [veiculo](./Lexicos#veiculo) para que ele chegue ao seu [destino](./Lexicos#destino) . |
|**Exceções**|Greve dos rodoviários/metroviários, assalto na [parada](./Lexicos#parada) , [transporte](./Lexicos#transporte) quebrar/inoperente, acesso a internet; [transporte](./Lexicos#transporte) passar no horário correto |
<br><br>
### ***<a name="Receber Notificações Sobre Informações De Transporte">Receber notificações sobre informações de transporte</a>***

|**Objetivo**|Informar o usuário sobre notícias relevantes relacionadas a rotas, [linhas](./Lexicos#linhas) , trânsito e obras na cidade |
|--|:--|
|**Contexto**|O usuário deseja saber os imprevistos que impactam sua locomoção|
|**Ator(es)**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio),<br> [moovit](./Lexicos#moovit)<br>  [dftrans](./Lexicos#dftrans) |
|**Recursos**|Acesso a internet|
|**Episódios**|Abra a barra de [notificações](./Lexicos#notificacoes) e clique na [notificação](./Lexicos#notificacao) O [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) clica em central de [notificações](./Lexicos#notificacoes) se não receber a [notificação](./Lexicos#notificacao) |
|**Exceções**|O usuário não ativou as [notificações](./Lexicos#notificacoes) |
<br><br>
### ***<a name="Reportar">Reportar</a>***

|**Objetivo**|Reportar incidentes, condições, [lotação](./Lexicos#lotacao) , itinerários do [transporte](./Lexicos#transporte) . |
|--|:--|
|**Contexto**|Local = em qualquer local;<br>Tempo = a qualquer tempo;<br>Pré-condição = [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) [mobile](./Lexicos#aplicação-mobile) |
|**Ator(es)**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) [moovit](./Lexicos#moovit)  |
|**Recursos**|Internet, <br> aplicação mobile |
|**Episódios**|O [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) reporta um incidente do tipo: [reportar condicoes do onibus](#reportar-condicoes-do-onibus) reportar condições de limpeza do [transporte](./Lexicos#transporte) ou linha<br>reportar incidente na estação ou linha ou [transporte](./Lexicos#transporte) reportar [lotação](./Lexicos#lotacao) do [transporte](./Lexicos#transporte) |
|**Exceções**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) [web](./Lexicos#aplicação-web) Sistema fora do ar<br>sem acesso a internet |
<br><br>

### **Léxicos**


### ***<a name="lotacao">Lotação</a>***


|Versão|1.0
|-|:-|
|**Sinonimos**|
|**Noção**|[meio de transporte](#meio-de-transporte) em sua capacidade máxima |
|**Impacto**|Usuário pode reportar uma lotação pela avaliação de usuarios.|
|**Classificação**| Objeto|
|**Rastreabilidade**| RichPicture |
### ***<a name="mapa">Mapa</a>***


|Versão|1.0
|-|:-|
|**Sinonimos**|mapas
|**Noção**|Representação gráfica, em escala reduzida, da superfície total ou parcial da Terra, de uma região, cidade, estado etc;|
|**Impacto**|O [usuario](#usuario) pode definir sua [localização](#localizacao-atual) atravez do  mapa; |
|**Classificação**| Objeto
|**Rastreabilidade**| RichPicture|
### ***<a name="notificacao">Notificação</a>***


|Versão|1.0
|-|:-|
|**Sinonimos**|
|**Noção**|Ato de levar uma informação a alguém|
|**Impacto**|Deixa o usuário informado a respeito de possíveis alterações de rotas, mudança de horários e notícias a respeito de [transportes](#transporte) |
|**Classificação**| Objeto
|**Rastreabilidade**| StoryTelling RF2|
### ***<a name="origem">Origem</a>***


|Versão|1.0
|-|:-|
|**Sinonimos**|
|**Noção**|[localização](#localizacao-atual) escolhida pelo [passageiro](#passageiro) ou fornecida pelo [gps](#gps) onde será o início da [viagem](#viagem) |
|**Impacto**|Usuário escolhe onde será o início da [viagem](#viagem) para planejar a [rota](#rota) até o [destino](#destino) final; |
|**Classificação**| Estado
|**Rastreabilidade**| RichPicture|
### ***<a name="parada">Parada</a>***


|Versão|1.0
|-|:-|
|**Sinonimos**|ponto
|**Noção**|Lugar em que se para;|
|**Impacto**|[usuario](#usuario) pode definir um local de parada; O [plano de viagem](#plano-de-viagem) pode definir/sugerir um local de parada; |
|**Classificação**| Objeto
|**Rastreabilidade**| RichPicture|
### ***<a name="parada">Parada</a>***


|Versão|1.0
|-|:-|
|**Sinonimos**|ponto
|**Noção**|Lugar em que se para;|
|**Impacto**|[usuario](#usuario) pode definir um local de parada; O [plano de viagem](#plano-de-viagem) pode definir/sugerir um local de parada; |
|**Classificação**| Objeto |
|**Rastreabilidade**| Introspecção INT02 /7|

### ***<a name="partida">Partida</a>***


|Versão|1.0
|-|:-|
|**Sinonimos**|
|**Noção**|Local de onde o usuário deseja começar a [viagem](#viagem) . |
|**Impacto**|Calculo de horário de [chegada](#chegada) , horário de saída. Definição de rotas. |
|**Classificação**| Verbo|
|**Rastreabilidade**| BrainStorming|
### ***<a name="passageiro">Passageiro</a>***


|Versão|1.0
|-|:-|
|**Sinonimos**|
|**Noção**|[usuario](#usuario) que utiliza algum [meio de transporte](#meio-de-transporte) para deslocar-se. |
|**Impacto**|Utiliza onibus como [transporte](#transporte) . Utiliza metro como [transporte](#transporte) . Utiliza carro como [transporte](#transporte) . Faz parte da [comunidade](#comunidade) . Podem [avaliar motorista](#avaliar-motorista) , [avaliar viagem](#avaliar-viagem) ; |
|**Classificação**| Sujeito|
|**Rastreabilidade**| RichPicture|