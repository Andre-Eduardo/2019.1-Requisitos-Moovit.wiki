### **Cenários**

### ***<a name="Mapear Uma Linha De ônibus Dentro Do Veículo">Mapear uma linha de ônibus dentro do veículo</a>***

|**Objetivo**|Mostrar o processo de como o usuário pode registrar informações geográficas para atualizar o [trajeto](./Lexicos#trajeto) de uma [linha](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L27---linha) |
|--|:--|
|**Contexto**|Local = Todo o [trajeto](./Lexicos#trajeto) daquela [linha](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L27---linha)<br> Tempo = Quando o [veiculo](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L66-Veiculo) sair da primeira [parada de onibus](./Lexicos#parada-de-onibus) até chegar a ultima<br>Pré-condição = Estar [a bordo](./Lexicos#a-bordo) , acesso a internet |
|**Ator(es)**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio)<br> [moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38---moovit)<br> [veiculo](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L66-Veiculo) |
|**Recursos**|[aplicativo](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L03---aplica%C3%A7ao-mobile) [mobile](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L03---aplica%C3%A7ao-mobile)<br> [gps](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L21---gps) funcionando|
|**Episódios**|O [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) clica em mapeie sua [linha](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L27---linha) Quanto passar por uma [parada de onibus](./Lexicos#parada-de-onibus) clique no botão indicado<br>Quando terminar o [percurso](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L50---percurso) , selecione a [linha](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L27---linha) depois depois a [direção](./Lexicos#direcao) Envie os dados |
|**Exceções**|O onibus quebrar<br>O onibus ser obrigado a desviar a [rota](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L58---rota) , devido a acidentes ou obras na pista |
<br><br>
### ***<a name="Realizar Uma Viagem">Realizar uma viagem</a>***

|**Objetivo**|Chegar ao [destino](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L14---destino) selecionado no [moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38---moovit) . |
|--|:--|
|**Contexto**|Realizar um deslocamento de um local de [partida](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L43---partida) para um [destino](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L14---destino) com a ajuda do [moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38---moovit) . |
|**Ator(es)**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio); <br> [moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38---moovit); . |
|**Recursos**|Internet, <br>[transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte), <br>dinheiro, <br>cartão facil |
|**Episódios**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) verifica no [moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38---moovit) o horário e as rotas para fazer a [viagem](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L67-Viagem) , vai para a [parada](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L41---parada) ou [estação](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L18---esta%C3%A7%C3%A3o) embarca no [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) realiza o pagamento, pode avaliar [viagem](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L67-Viagem) e as condições do [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) , solicitar o lembrete no [moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38---moovit) para [saber quando descer](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C20-saber-descer) .Pode ser necessário trocar de [veiculo](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L66-Veiculo) para que ele chegue ao seu [destino](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L14---destino) . |
|**Exceções**|Greve dos rodoviários/metroviários, assalto na [parada](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L41---parada) , [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) quebrar/inoperente, acesso a internet; [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) passar no horário correto |
<br><br>
### ***<a name="Receber Notificações Sobre Informações De Transporte">Receber notificações sobre informações de transporte</a>***

|**Objetivo**|Informar o usuário sobre notícias relevantes relacionadas a rotas, [linhas](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L30---linhas) , trânsito e obras na cidade |
|--|:--|
|**Contexto**|O usuário deseja saber os imprevistos que impactam sua locomoção|
|**Ator(es)**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio),<br> [moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38---moovit)<br>  [dftrans](./Lexicos#dftrans) |
|**Recursos**|Acesso a internet|
|**Episódios**|Abra a barra de [notificações](./Lexicos#notificacoes) e clique na [notificação](./Lexicos#notificacao) O [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) clica em central de [notificações](./Lexicos#notificacoes) se não receber a [notificação](./Lexicos#notificacao) |
|**Exceções**|O usuário não ativou as [notificações](./Lexicos#notificacoes) |
<br><br>
### ***<a name="Reportar">Reportar</a>***

|**Objetivo**|Reportar incidentes, condições, [lotação](./Lexicos#lotacao) , itinerários do [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) . |
|--|:--|
|**Contexto**|Local = em qualquer local;<br>Tempo = a qualquer tempo;<br>Pré-condição = [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) [mobile](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L03---aplica%C3%A7ao-mobile) |
|**Ator(es)**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) [moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38---moovit)  |
|**Recursos**|Internet, <br> aplicação mobile |
|**Episódios**|O [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) reporta um incidente do tipo: [reportar condicoes do onibus](#reportar-condicoes-do-onibus) reportar condições de limpeza do [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) ou linha<br>reportar incidente na estação ou linha ou [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) reportar [lotação](./Lexicos#lotacao) do [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) |
|**Exceções**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) [web](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L04--Aplica%C3%A7%C3%A3o-Web) Sistema fora do ar<br>sem acesso a internet |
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