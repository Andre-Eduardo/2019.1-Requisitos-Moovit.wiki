|Data|Versão|Descrição|Autor|
|:---|:---|:---|:----|
|16/04/2019|1.0|Criação da page |André Eduardo|
|17/04/2019|1.1|Adição de conteúdo |André Eduardo|
|26/04/2019|1.2| Adição de conteúdo|Todo o grupo|
|26/04/2019|1.3|Adição de conteúdo| Arthur Rodrigues|
|28/04/2019|1.4|Adição de conteúdo| Mikhaelle Bueno|
|28/04/2019|1.4|Adição de conteúdo| Fabiana Ribas|
|29/04/2019|1.4|Adição de conteúdo| Ingrid Galvão|
|09/04/2019|1.5|Revisão de conteúdo|Arthur Rodrigues|
|09/05/2019|1.6|Adição de conteúdo| Matheus Toscano|
|11/05/2019|1.7|Adição de conteúdo| Mikhaelle Bueno|

##  Sumário

1. [Introdução](#1-introdução)

2. [Metodologia](#2-metodologia)

3. [Cenários](#3-cenários)

4. [Padronização de Cenários](#4-padronização)

5. [Referências](#4-referências)




### 1. Introdução
Cenário é uma técnica de descrição que vem sendo utilizado por algum tempo. Esta técnica auxilia o entendimento de uma situação específica
de uma aplicação de software, priorizando o seu comportamento. O processo
de construção de cenários está relacionado à existência do Léxico, onde seus termos expressam a denotação e a conotação dos conceitos da aplicação. [[1]](#Referências)

### 2. Metodologia
Faz uso de algumas abstrações específicas, são elas:<br>
1. Título;<br>
2. Metas/Objetivos;<br>
3. Contexto;<br>
4. Ator(es);<br>
5. Recursos;<br>
6. Exceção;<br>
7. Episódios<br>
<br>
Onde é descrito, para cada tópico, as informações relacionadas àquele cenário. <br> 
O processo de construção de cenários está relacionado à existência dos Lexicos

## 3. <a name="2">Cenários</a>
|Quantidade de cenários| 28|
|-|-|

- ### [C01 - Adicionar Locais Favoritos](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C01---adicionar-locais-fav)
- ### [C02 - Alterar Configurações Sobre A Cidade, Região](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C02---alterar-config)
- ### [C03 - Avaliar O Aplicativo](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C03---avaliar-app)
- ### [C04 - Canal de Acesso Direto ao Moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C04---canal-direto)
- ### [C05 - Consultar Grade Horaria de um Trasporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C05-consultar-grade)
- ### [C06 - Consultar Grade Horaria de uma Linha de Trasporte Especifica](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C06-consultar-grade-linha)
- ### [C07 - Consultar Grade Horaria dos Trasportes de uma Estaçao](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C07-consultar-grade-estacao)
- ### [C08 - Contribuir com a comunidade adicionando paradas de ônibus](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C08---contribuir_comunidade)
- ### [C12 - Mapear uma linha de ônibus de dentro do veículo](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C12---mapear_linha)
- ### [C13 - Realizar Uma Viagem](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C13---Realizar_Uma_Viagem)
- ### [C14 - Receber notificações sobre informações de transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C14---notificacoes_transporte)
- ### [C15 - reportar](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C15---reportar)
- ### [C16 - reportar condições de limpeza do transporte ou linha](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C16---reportar-condi%C3%A7%C3%B5es-de-limpeza-do-transporte-ou-linha)
- ### [C17 - reportar condicoes do onibus](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C17---reportar-condicoes-do-onibus)
- ### [C18 - reportar incidente na estação ou linha ou transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C18---reportar-incidente-na-esta%C3%A7%C3%A3o-ou-linha-ou-transporte)
- ### [C19 - reportar lotação do transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C19---reportar-lota%C3%A7%C3%A3o-do-transporte)
- ### [C23 - voltar para casa de metrô](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C20---voltar-para-casa-de-metro)
- ### [C24 - ir para o parque de bicicleta](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C21---ir-para-o-parque)
- ### [C25 - viajar de ônibus para casa de parentes em Goiás](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C22-viajar-de-onibus-para-goias)

### ***<a name="Adicionar Locais Favoritos">Adicionar locais favoritos</a>***

|**Objetivo**|descrever o processo para adicionar um local aos [favoritos](./Lexicos#favoritos) |
|--|:--|
|**Contexto**|Local= em qualquer lugar<br>Tempo= a qualquer momento<br>Pré-condição= definir uma [localização](./Lexicos#localização-atual) como sendo favorita |
|**Ator(es)**|[moovit](./Lexicos#moovit) [usuario](./Lexicos#usuario) |
|**Recursos**|[gps](./Lexicos#gps) internet<br>acesso a [aplicação web](./Lexicos#aplicação-web) ou [mobile](./Lexicos#aplicação-mobile) |
|**Episódios**|clicar em "Adicionar" no campo favorito;<br>Digitar o local na barra de pesquisa ou,<br>escolher a [localização atual](./Lexicos#localização-atual) ou,<br>escolher no [mapa](./Lexicos#mapa) ;<br>clicar em "Salvar" |
|**Exceções**|[usuario](./Lexicos#usuario) sem internet. [usuario](./Lexicos#usuario) não encontrar [localização](./Lexicos#localização-atual) desejada |
<br><br>
### ***<a name="Alterar Configurações Sobre A Cidade, Região">Alterar configurações sobre a cidade, região</a>***

|**Objetivo**|Mostrar o processo de alterar a localidade em que o [usuario](./Lexicos#usuario) está |
|--|:--|
|**Contexto**|O [usuario](./Lexicos#usuario) de uma cidade x viajou para uma cidade y e precisa alterar a sua [localização](./Lexicos#localização-atual) para aparecer dados sobre a cidade atual |
|**Ator(es)**|[usuario](./Lexicos#usuario) [veiculo](./Lexicos#veiculo) [moovit](./Lexicos#moovit) |
|**Recursos**|Internet [aplicação mobile](./Lexicos#aplicação-mobile) ou [aplicação web](./Lexicos#aplicação-web) |
|**Episódios**|O [usuario](./Lexicos#usuario) clica em configurações<br>Depois clica em cidade / região<br>Escolhe a cidade desejada |
|**Exceções**|Cidade atual não estar cadastrada|
<br><br>
### ***<a name="Avaliar O Aplicativo">Avaliar o aplicativo</a>***

|**Objetivo**|O [usuario](./Lexicos#usuario) deseja avaliar o [aplicativo](./Lexicos#aplicação-mobile) na loja de aplicativos. |
|--|:--|
|**Contexto**|O [usuario](./Lexicos#usuario) deseja realizar um elogio, crítica ou melhoria ao [aplicativo](./Lexicos#aplicação-mobile) na loja virtual de aplicativos (Google Play ou [app](./Lexicos#aplicação-mobile) Store) |
|**Ator(es)**|[usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) [moovit](./Lexicos#moovit) nota<br>loja de aplicativos |
|**Recursos**|[aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) internet<br>cadastro na loja virtual |
|**Episódios**|O [usuario](./Lexicos#usuario) abre o [moovit](./Lexicos#moovit) e clica na opção avalie na loja virtual, ao clicar a loja referente ao sistema nativo abre e são dadas as opções de avaliação: nota e comentários, após preenchimento o usuário confirma. |
|**Exceções**|sistema fora do ar [usuario](./Lexicos#usuario) sem internet [usuario](./Lexicos#usuario) [web](./Lexicos#aplicação-web) [usuario](./Lexicos#usuario) sem cadastro na loja virtual |
<br><br>
### ***<a name="Canal De Acesso Direto Ao Moovit">Canal de acesso direto ao moovit</a>***

|**Objetivo**|Informar a opinião, sugestão, bug, crítica e etc direto ao [moovit](./Lexicos#moovit) . |
|--|:--|
|**Contexto**|O [usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) deseja submeter uma opinião, dúvida, sugestão, bug, crítica, à equipe de suporte [moovit](./Lexicos#moovit) . |
|**Ator(es)**|[moovit](./Lexicos#moovit) [usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) email |
|**Recursos**|[aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) internet<br>email |
|**Episódios**|O [usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) abre o [moovit](./Lexicos#moovit) , clica na opção comentários, o sistema (Android ou IOS) pergunta qual [aplicativo](./Lexicos#aplicação-mobile) de emails o usuário deseja utilizar, após selecionado o [moovit](./Lexicos#moovit) gera um email padrão com todas as informações do sistema e do [usuario](./Lexicos#usuario) . O [usuario](./Lexicos#usuario) pode enviar apenas esse log ou adicionar mais informações. |
|**Exceções**|sistema fora do ar [usuario](./Lexicos#usuario) sem email [usuario](./Lexicos#usuario) [web](./Lexicos#aplicação-web) |
<br><br>
### ***<a name="Consultar Grade Horaria De Um Trasporte">Consultar grade horaria de um trasporte</a>***

|**Objetivo**|descrever o processo para consultar a grande horaria de um [transporte público](./Lexicos#transporte-público) |
|--|:--|
|**Contexto**|Local = em qualquer lugar; <br>Tempo = a qualquer tempo;<br>Pré-condição = acesso a [aplicação mobile](./Lexicos#aplicação-mobile) ou [web](./Lexicos#aplicação-web) |
|**Ator(es)**|[usuario](./Lexicos#usuario) , [moovit](./Lexicos#moovit) |
|**Recursos**|internet|
|**Episódios**|o [usuario](./Lexicos#usuario) clica em direções em seguida em estações;<br>O [usuario](./Lexicos#usuario) tambémm tem a opção de clicar em " [linhas](./Lexicos#linhas) " |
|**Exceções**|[transporte](./Lexicos#transporte) não constar no banco de dados ou não existir |
<br><br>
### ***<a name="Consultar Grade Horaria De Uma Linha De Trasporte Especifica">Consultar grade horaria de uma linha de trasporte especifica</a>***

|**Objetivo**|descrever o processo para consultar os horários refentes a uma [linha](./Lexicos#linha) de [transporte](./Lexicos#transporte) publico |
|--|:--|
|**Contexto**|Local = em qualquer lugar; <br>Tempo = a qualquer tempo;<br>Pré-condição = numero da [linha](./Lexicos#linha) |
|**Ator(es)**|[usuario](./Lexicos#usuario) , [moovit](./Lexicos#moovit) |
|**Recursos**|internet, acesso a aplicação [moovit](./Lexicos#moovit) |
|**Episódios**|O [usuario](./Lexicos#usuario) clica no botão " [linhas](./Lexicos#linhas) " e pesquisa uma [linha](./Lexicos#linha) . Em seguida seleciona uma opção de [linha](./Lexicos#linha) e clica no no link "Grade Horaria Completa" para obter a grade. |
|**Exceções**|o Usuário não possuir o numero de identificação da [linha](./Lexicos#linha) . |
<br><br>
### ***<a name="Consultar Grade Horaria Dos Trasportes De Uma Estaçao">Consultar grade horaria dos trasportes de uma estaçao</a>***

|**Objetivo**|descrever o processo para consultar os horários de um [transporte](./Lexicos#transporte) que passam por uma [estação](./Lexicos#estacao) |
|--|:--|
|**Contexto**|Local = em qualquer lugar; <br>Tempo = a qualquer tempo;<br>Pré-condição = acesso a [aplicação web](./Lexicos#aplicação-web) ou [mobile](./Lexicos#aplicação-mobile) |
|**Ator(es)**|[usuario](./Lexicos#usuario) , [moovit](./Lexicos#moovit) |
|**Recursos**|internet<br>acesso a aplicação [moovit](./Lexicos#moovit) |
|**Episódios**|O [usuario](./Lexicos#usuario) clica no botão "estações", localiza a [estação](./Lexicos#estacao) desejada no [mapa](./Lexicos#mapa) e seleciona a [estação](./Lexicos#estacao) .<br>O [usuario](./Lexicos#usuario) seleciona uma das [linhas](./Lexicos#linhas) de [transporte](./Lexicos#transporte) que passam pela [estação](./Lexicos#estacao) e clica no link "Grade Horaria Completa" para obter a grade completa. |
|**Exceções**|o [usuario](./Lexicos#usuario) nao localizar a [estação](./Lexicos#estacao) desejada |
<br><br>
### ***<a name="Contribuir Com A Comunidade Adicionando Paradas De Onibus">Contribuir com a comunidade adicionando paradas de onibus</a>***

|**Objetivo**|Mostrar o processo de como o [usuario](./Lexicos#usuario) pode melhorar a cidade dele. |
|--|:--|
|**Contexto**|O [usuario](./Lexicos#usuario) percebe que uma [parada de onibus](./Lexicos#parada-de-onibus) não está cadastrada no [moovit](./Lexicos#moovit) , e decide adicionar ela ao sistema |
|**Ator(es)**|[usuario](./Lexicos#usuario) [moovit](./Lexicos#moovit) [comunidade](./Lexicos#comunidade) |
|**Recursos**|Cadastro no [moovit](./Lexicos#moovit) Acesso a internet |
|**Episódios**|O [usuario](./Lexicos#usuario) clica em Melhore sua cidade;<br>O [usuario](./Lexicos#usuario) cria uma conta e confirma o seu e-mail, caso não for cadastrado;<br>O [usuario](./Lexicos#usuario) clica em Atualize o seu primeiro [ponto](./Lexicos#parada) , e clica em ‘+’ para adicionar uma [parada](./Lexicos#parada) de ônibus |
|**Exceções**|Sistema fora do ar<br>Não carregar o [mapa](./Lexicos#mapa) para ativar o botão de adicionar [parada de onibus](./Lexicos#parada-de-onibus) O [usuario](./Lexicos#usuario) precisa de autenticação se não for cadastrado |
<br><br>
### ***<a name="Definir Uma Rota">Definir uma rota</a>***

|**Objetivo**|Descrever o processo realizado por um [usuario](./Lexicos#usuario) do [moovit](./Lexicos#moovit) , que deseja definir uma [rota](./Lexicos#rota) . |
|--|:--|
|**Contexto**|Local= em qualquer lugar<br>Tempo= a qualquer momento<br>Pré-condição= definir um local de [origem](./Lexicos#origem) e [destino](./Lexicos#destino) |
|**Ator(es)**|[usuario](./Lexicos#usuario) [moovit](./Lexicos#moovit) |
|**Recursos**|Dispositivo [aplicação web](./Lexicos#aplicação-web) ou [mobile](./Lexicos#aplicação-mobile) [gps](./Lexicos#gps) . |
|**Episódios**|O [usuario](./Lexicos#usuario) clica na barra de pesquisa "para onde você quer ir?", digita o [endereço](./Lexicos#endereco) , nome do local ou pesquisa no [mapa](./Lexicos#mapa) , seleciona uma das opções sugeridas pelo [moovit](./Lexicos#moovit) , clica na barra de pesquisa "escolha o local de [partida](./Lexicos#partida) ", digita o local, ou insere sua [localização atual](./Lexicos#localização-atual) , ou escolhe no [mapa](./Lexicos#mapa) .<br>O [usuario](./Lexicos#usuario) clica em "Encontrar rotas". |
|**Exceções**|A [localização](./Lexicos#localização-atual) fornecida pode não existir ou não constar no banco de dados.<br>O [moovit](./Lexicos#moovit) pode não encontrar rotas para aquela [localização](./Lexicos#localização-atual) .<br>o [usuario](./Lexicos#usuario) não informar a [localização](./Lexicos#localização-atual) inicial<br>o [usuario](./Lexicos#usuario) não informar o [destino](./Lexicos#destino) |
<br><br>
### ***<a name="Divulgar O Moovit">Divulgar o moovit</a>***

|**Objetivo**|Divulgar o [moovit](./Lexicos#moovit) para amigos ou encontrar o perfil dele nas redes sociais(Twitter, Instagram, Snapchat) |
|--|:--|
|**Contexto**|Local= em qualquer lugar<br>Tempo= a qualquer tempo<br>Pré-condição= [usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) |
|**Ator(es)**|[usuario](./Lexicos#usuario) ; [moovit](./Lexicos#moovit) ; |
|**Recursos**|Internet<br>Conta nas redes sociais|
|**Episódios**|[usuario](./Lexicos#usuario) acessa o menu do [moovit](./Lexicos#moovit) escolhe a opção "Divulge" e pode acessar "Convide seus amigos" nesta opção é necessário ter conta nas rede social escolhida ou "Encontre-nos" para [visualizar](#visualizar) o perfil do [moovit](./Lexicos#moovit) . |
|**Exceções**|sem conexão de internet<br>sem conta nas redes sociais para convidar amigos.|
<br><br>
### ***<a name="Ir Para O Clube De Bicicleta">Ir para o clube de bicicleta</a>***

|**Objetivo**|Chegar no clube de bicicleta|
|--|:--|
|**Contexto**|Local= local de [partida](./Lexicos#partida) definido pelo usuário do [app](./Lexicos#aplicação-mobile) Tempo= tempo determinado pelo usuário do [app](./Lexicos#aplicação-mobile) Pré-condição= Pneu cheio |
|**Ator(es)**|Usuário do [app](./Lexicos#aplicação-mobile) , [moovit](./Lexicos#moovit) |
|**Recursos**|Internet, [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) ou [web](./Lexicos#aplicação-web) , bicicleta |
|**Episódios**|Dar início do [trajeto](./Lexicos#trajeto) de onde estiver<br>Pesquisar trajetos<br>Planejar [viagem](./Lexicos#viagem) Pedalar em [direção](./Lexicos#direcao) ao [destino](./Lexicos#destino) definido<br>Acompanhar o [trajeto](./Lexicos#trajeto) pelo celular<br>Chegar no [destino](./Lexicos#destino) desejado |
|**Exceções**|Tempestades fortes<br>Bicicleta quebrar<br>Pneu furar|
<br><br>
### ***<a name="Mapear Uma Linha De ônibus Dentro Do Veículo">Mapear uma linha de ônibus dentro do veículo</a>***

|**Objetivo**|Mostrar o processo de como o usuário pode registrar informações geográficas para atualizar o [trajeto](./Lexicos#trajeto) de uma [linha](./Lexicos#linha) |
|--|:--|
|**Contexto**|Local = Todo o [trajeto](./Lexicos#trajeto) daquela [linha](./Lexicos#linha) Tempo = Quando o [veiculo](./Lexicos#veiculo) sair da primeira [parada de onibus](./Lexicos#parada-de-onibus) até chegar a ultima<br>Pré-condição = Estar [a bordo](./Lexicos#a-bordo) , acesso a internet |
|**Ator(es)**|[usuario](./Lexicos#usuario) [moovit](./Lexicos#moovit) [veiculo](./Lexicos#veiculo) |
|**Recursos**|[aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) [gps](./Lexicos#gps) funcionando [mapa](./Lexicos#mapa) |
|**Episódios**|O [usuario](./Lexicos#usuario) clica em mapeie sua [linha](./Lexicos#linha) Quanto passar por uma [parada de onibus](./Lexicos#parada-de-onibus) clique no botão indicado<br>Quando terminar o [percurso](./Lexicos#percurso) , selecione a [linha](./Lexicos#linha) depois depois a [direção](./Lexicos#direcao) Envie os dados |
|**Exceções**|O onibus quebrar<br>O onibus ser obrigado a desviar a [rota](./Lexicos#rota) , devido a acidentes ou obras na pista |
<br><br>
### ***<a name="Realizar_Uma_Viagem">Realizar uma viagem</a>***

|**Objetivo**|Chegar ao [destino](./Lexicos#destino) selecionado no [moovit](./Lexicos#moovit) . |
|--|:--|
|**Contexto**|Realizar um deslocamento de um local de [partida](./Lexicos#partida) para um [destino](./Lexicos#destino) com a ajuda do [moovit](./Lexicos#moovit) . |
|**Ator(es)**|[usuario](./Lexicos#usuario) , [moovit](./Lexicos#moovit) . |
|**Recursos**|Internet, [transporte](./Lexicos#transporte) , dinheiro, cartão facil |
|**Episódios**|[usuario](./Lexicos#usuario) verifica no [moovit](./Lexicos#moovit) o horário e as rotas para fazer a [viagem](./Lexicos#viagem) , vai para a [parada](./Lexicos#parada) ou [estação](./Lexicos#estacao) embarca no [transporte](./Lexicos#transporte) realiza o pagamento, pode avaliar [viagem](./Lexicos#viagem) e as condições do [transporte](./Lexicos#transporte) , solicitar o lembrete no [moovit](./Lexicos#moovit) para [saber quando descer](#saber-quando-descer) .Pode ser necessário trocar de [veiculo](./Lexicos#veiculo) para que ele chegue ao seu [destino](./Lexicos#destino) . |
|**Exceções**|Greve dos rodoviários/metroviários, assalto na [parada](./Lexicos#parada) , [transporte](./Lexicos#transporte) quebrar/inoperente, acesso a internet; [transporte](./Lexicos#transporte) passar no horário correto |
<br><br>
### ***<a name="Receber Notificações Sobre Informações De Transporte">Receber notificações sobre informações de transporte</a>***

|**Objetivo**|Informar o usuário sobre notícias relevantes relacionadas a rotas, [linhas](./Lexicos#linhas) , trânsito e obras na cidade |
|--|:--|
|**Contexto**|O usuário deseja saber os imprevistos que impactam sua locomoção|
|**Ator(es)**|[usuario](./Lexicos#usuario) [moovit](./Lexicos#moovit) [transporte](./Lexicos#transporte) [linhas](./Lexicos#linhas) [transito](./Lexicos#transito) [dftrans](./Lexicos#dftrans) |
|**Recursos**|Acesso a internet|
|**Episódios**|Abra a barra de [notificações](./Lexicos#notificacoes) e clique na [notificação](./Lexicos#notificacao) O [usuario](./Lexicos#usuario) clica em central de [notificações](./Lexicos#notificacoes) se não receber a [notificação](./Lexicos#notificacao) |
|**Exceções**|O usuário não ativou as [notificações](./Lexicos#notificacoes) |
<br><br>
### ***<a name="Reportar">Reportar</a>***

|**Objetivo**|Reportar incidentes, condições, [lotação](./Lexicos#lotacao) , itinerários do [transporte](./Lexicos#transporte) . |
|--|:--|
|**Contexto**|Local = em qualquer local;<br>Tempo = a qualquer tempo;<br>Pré-condição = [usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) |
|**Ator(es)**|[usuario](./Lexicos#usuario) [moovit](./Lexicos#moovit) [transporte](./Lexicos#transporte) |
|**Recursos**|Internet [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) [trajeto](./Lexicos#trajeto) [lotação](./Lexicos#lotacao) incidente |
|**Episódios**|O [usuario](./Lexicos#usuario) reporta um incidente do tipo: [reportar condicoes do onibus](#reportar-condicoes-do-onibus) reportar condições de limpeza do [transporte](./Lexicos#transporte) ou linha<br>reportar incidente na estação ou linha ou [transporte](./Lexicos#transporte) reportar [lotação](./Lexicos#lotacao) do [transporte](./Lexicos#transporte) |
|**Exceções**|[usuario](./Lexicos#usuario) [web](./Lexicos#aplicação-web) Sistema fora do ar<br>sem acesso a internet |
<br><br>
### ***<a name="Reportar Condicoes Do Onibus">Reportar condicoes do onibus</a>***

|**Objetivo**|Repassar um feedback para a [comunidade](./Lexicos#comunidade) sobre características inerentes a determinada [linha](./Lexicos#linha) ou [estação](./Lexicos#estacao) de [transporte](./Lexicos#transporte) . |
|--|:--|
|**Contexto**|Local= [dentro](./Lexicos#a-bordo) do [veiculo](./Lexicos#veiculo) / [transporte](./Lexicos#transporte) Tempo= enquanto o [transporte](./Lexicos#transporte) estiver ativo<br>Pré-condição= Usuário [mobile](./Lexicos#aplicação-mobile) |
|**Ator(es)**|Usuário [transporte](./Lexicos#transporte) [moovit](./Lexicos#moovit) [veiculo](./Lexicos#veiculo) |
|**Recursos**|Internet [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) clima<br>limpeza [trajeto](./Lexicos#trajeto) [lotação](./Lexicos#lotacao) incidente<br>habilidade do motorista |
|**Episódios**|O [usuario](./Lexicos#usuario) clica para [visualizar](#visualizar) informações da [linha](./Lexicos#linha) , escolhe uma opção de adicionar reporte , escolhe entre diversas opções qual tipo de reporte deseja informar<br>O [usuario](./Lexicos#usuario) repassa seu feedback |
|**Exceções**|Usuário [web](./Lexicos#aplicação-web) Sistema fora do ar<br>sem internet |
<br><br>
### ***<a name="Reportar Condições De Limpeza Do Transporte Ou Linha">Reportar condições de limpeza do transporte ou linha</a>***

|**Objetivo**|Repassar um feedback para a [comunidade](./Lexicos#comunidade) sobre as condições de limpeza de uma determinada [linha](./Lexicos#linha) ou [transporte](./Lexicos#transporte) . |
|--|:--|
|**Contexto**|Local= [dentro](./Lexicos#a-bordo) do [veiculo](./Lexicos#veiculo) / [transporte](./Lexicos#transporte) / [linha](./Lexicos#linha) Tempo= enquanto o [transporte](./Lexicos#transporte) estiver rodando e a [linha](./Lexicos#linha) Pré-condição= Usuário [mobile](./Lexicos#aplicação-mobile) |
|**Ator(es)**|[usuario](./Lexicos#usuario) [transporte](./Lexicos#transporte) [moovit](./Lexicos#moovit) [veiculo](./Lexicos#veiculo) [linha](./Lexicos#linha) |
|**Recursos**|internet [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) limpeza |
|**Episódios**|O [usuario](./Lexicos#usuario) clica para [visualizar](#visualizar) informações da [linha](./Lexicos#linha) , escolhe uma opção de adicionar reporte , escolhe a opção de [reportar](#reportar) limpeza e classifica a limpeza entre(impecavel, limpo, sujo, imundo)<br>O [usuario](./Lexicos#usuario) envia e repassa seu feedback |
|**Exceções**|[usuario](./Lexicos#usuario) [web](./Lexicos#aplicação-web) Sistema fora do ar [usuario](./Lexicos#usuario) sem internet |
<br><br>
### ***<a name="Reportar Incidente Na Estação Ou Linha Ou Transporte">Reportar incidente na estação ou linha ou transporte</a>***

|**Objetivo**|Repassar um feedback para a [comunidade](./Lexicos#comunidade) sobre algum incidente em determinada [linha](./Lexicos#linha) ou [transporte](./Lexicos#transporte) . |
|--|:--|
|**Contexto**|Local= [dentro](./Lexicos#a-bordo) ou fora do [veiculo](./Lexicos#veiculo) / [transporte](./Lexicos#transporte) / [linha](./Lexicos#linha) Tempo= enquanto o [transporte](./Lexicos#transporte) e a [linha](./Lexicos#linha) estiver ativa<br>Pré-condição= Usuário [mobile](./Lexicos#aplicação-mobile) |
|**Ator(es)**|[usuario](./Lexicos#usuario) [transporte](./Lexicos#transporte) [moovit](./Lexicos#moovit) [veiculo](./Lexicos#veiculo) [linha](./Lexicos#linha) [estação](./Lexicos#estacao) |
|**Recursos**|internet [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) |
|**Episódios**|O [usuario](./Lexicos#usuario) do [moovit](./Lexicos#moovit) clica para [visualizar](#visualizar) informações da [linha](./Lexicos#linha) , escolhe uma opção de adicionar reporte, escolhe a opção de [reportar](#reportar) incidente e informa quais os envolvidos no incidente(segurança, médico, incêndio, outros) e é capaz de fornecer mais detalhes.<br>O [usuario](./Lexicos#usuario) envia e repassa seu feedback |
|**Exceções**|Exceção: [usuario](./Lexicos#usuario) [web](./Lexicos#aplicação-web) Sistema fora do ar [usuario](./Lexicos#usuario) sem internet |
<br><br>
### ***<a name="Reportar Lotação Do Transporte">Reportar lotação do transporte</a>***

|**Objetivo**|Repassar um feedback para a [comunidade](./Lexicos#comunidade) sobre a [lotação](./Lexicos#lotacao) de uma determinada [linha](./Lexicos#linha) ou [transporte](./Lexicos#transporte) . |
|--|:--|
|**Contexto**|Local= [dentro](./Lexicos#a-bordo) do [veiculo](./Lexicos#veiculo) / [transporte](./Lexicos#transporte) / [linha](./Lexicos#linha) Tempo= enquanto o [transporte](./Lexicos#transporte) estiver rodando e a [linha](./Lexicos#linha) estiver ativa<br>Pré-condição= Usuário [mobile](./Lexicos#aplicação-mobile) |
|**Ator(es)**|[usuario](./Lexicos#usuario) [transporte](./Lexicos#transporte) [moovit](./Lexicos#moovit) [veiculo](./Lexicos#veiculo) [linha](./Lexicos#linha) |
|**Recursos**|internet [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) |
|**Episódios**|O [usuario](./Lexicos#usuario) do [moovit](./Lexicos#moovit) clica para [visualizar](#visualizar) informações da [linha](./Lexicos#linha) , escolhe uma opção de adicionar reporte, escolhe a opção de [reportar](#reportar) [lotação](./Lexicos#lotacao) e classifica a [lotação](./Lexicos#lotacao) entre(vazio, parcial, cheio, lotado)<br>O [usuario](./Lexicos#usuario) envia e repassa seu feedback |
|**Exceções**|[usuario](./Lexicos#usuario) [web](./Lexicos#aplicação-web) Sistema fora do ar [usuario](./Lexicos#usuario) sem internet |
<br><br>
### ***<a name="Saber Quando Descer">Saber quando descer</a>***

|**Objetivo**|Informar ao [usuario](./Lexicos#usuario) a onde e  quando descer ou parar |
|--|:--|
|**Contexto**|Local= [dentro](./Lexicos#a-bordo) do [veiculo](./Lexicos#veiculo) / [transporte](./Lexicos#transporte) / [linha](./Lexicos#linha) Tempo= enquanto o [transporte](./Lexicos#transporte) estiver próximo ao [destino](./Lexicos#destino) Pré-condição= Usuário [mobile](./Lexicos#aplicação-mobile) |
|**Ator(es)**|[usuario](./Lexicos#usuario) [transporte](./Lexicos#transporte) [linha](./Lexicos#linha) [estação](./Lexicos#estacao) [parada](./Lexicos#parada) |
|**Recursos**|internet [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) [origem](./Lexicos#origem) [destino](./Lexicos#destino) |
|**Episódios**|O [usuario](./Lexicos#usuario) define um [destino](./Lexicos#destino) e escolhe uma [linha](./Lexicos#linha) . O [usuario](./Lexicos#usuario) clica no botão Saiba quando descer e o seu [percurso](./Lexicos#percurso) é acompanhado pelo [gps](./Lexicos#gps) até seu [destino](./Lexicos#destino) final. O aviso é disponibilizado uma [parada](./Lexicos#parada) antes da [parada](./Lexicos#parada) final do [usuario](./Lexicos#usuario) . |
|**Exceções**|[usuario](./Lexicos#usuario) [web](./Lexicos#aplicação-web) Sistema fora do ar [usuario](./Lexicos#usuario) sem internet [usuario](./Lexicos#usuario) sem [parada](./Lexicos#parada) [usuario](./Lexicos#usuario) sem [destino](./Lexicos#destino) |
<br><br>
### ***<a name="Viajar De ônibus Para Casa De Parentes Em Goiás">Viajar de ônibus para casa de parentes em goiás</a>***

|**Objetivo**|Planejar [viagem](./Lexicos#viagem) que possibilite chegar na casa dos familiares em Goiás |
|--|:--|
|**Contexto**|Local= [parada](./Lexicos#parada) de ônibus<br>Tempo= tempo determinado pelo [passageiro](./Lexicos#passageiro) Pré-condição= [parada](./Lexicos#parada) e onibus ativos, cobrador e motorista no ônibus, estar com o cartão do DF trans; passagem |
|**Ator(es)**|[passageiro](./Lexicos#passageiro) , motorista, [moovit](./Lexicos#moovit) |
|**Recursos**|Internet, [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) ou [aplicativo](./Lexicos#aplicação-mobile) [web](./Lexicos#aplicação-web) , dinheiro da passagem, passe estudantil, ônibus |
|**Episódios**|Conferir se tem [transporte](./Lexicos#transporte) para o [destino](./Lexicos#destino) em Goiás<br>Chegar na [parada](./Lexicos#parada) desejada<br>Pesquisar horários e [linhas](./Lexicos#linhas) Planejar [viagem](./Lexicos#viagem) Entrar no ônibus desejado<br>Pagar a passagem<br>Acompanhar o [trajeto](./Lexicos#trajeto) pelo [aplicativo](./Lexicos#aplicação-mobile) Chegar na [parada](./Lexicos#parada) mais próxima do [destino](./Lexicos#destino) desejado |
|**Exceções**|Greve de ônibus<br>Ônibus quebrado<br>Ônibus não chegar no horário determinado no [moovit](./Lexicos#moovit) |
<br><br>
### ***<a name="Visualizar">Visualizar</a>***

|**Objetivo**|Realizar a visualização de: [alerta dos operadores](./Lexicos#alerta-dos-operadores) ;<br>ultimas linas do dia; [mapa](./Lexicos#mapa) off-line;<br>estações do metrô;<br>todas as [linhas](./Lexicos#linhas) de uma [estação](./Lexicos#estacao) ; |
|--|:--|
|**Contexto**|Local = em qualquer lugar<br>Templo = a qualquer momento;<br>Pré-condição = [usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) ou [web](./Lexicos#aplicação-web) |
|**Ator(es)**|[usuario](./Lexicos#usuario) ; [linha](./Lexicos#linha) ; [estação](./Lexicos#estacao) ; [transporte](./Lexicos#transporte) ; [moovit](./Lexicos#moovit) ; [alerta dos operadores](./Lexicos#alerta-dos-operadores) ; |
|**Recursos**|Internet; [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) ou [web](./Lexicos#aplicação-web) ; [localização](./Lexicos#localização-atual) ; [grade horária](./Lexicos#grade-horária) |
|**Episódios**|O [usuario](./Lexicos#usuario) pode visualizar: [visualizar alerta dos operadores](#visualizar-alerta-dos-operadores) [visualizar as ultimas linhas do dia de uma rota](#visualizar-as-ultimas-linhas-do-dia-de-uma-rota) [visualizar mapa offline](#visualizar-mapa-offline) [visualizar todas as estacoes do metro](#visualizar-todas-as-estacoes-do-metro) [visualizar todas as linhas de uma estacao](#visualizar-todas-as-linhas-de-uma-estacao) |
|**Exceções**|sistema fora do ar; [usuario](./Lexicos#usuario) sem internet; |
<br><br>
### ***<a name="Visualizar Alerta Dos Operadores">Visualizar alerta dos operadores</a>***

|**Objetivo**|Informar ao [usuario](./Lexicos#usuario) um feed de notícias do twitter com informações sobre o [transporte](./Lexicos#transporte) local. |
|--|:--|
|**Contexto**|Local = em qualquer lugar<br>Tempo = a qualquer momento<br>Pré-condição = [usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) ou [usuario](./Lexicos#usuario) [web](./Lexicos#aplicação-web) |
|**Ator(es)**|[usuario](./Lexicos#usuario) [moovit](./Lexicos#moovit) twitter [alerta dos operadores](./Lexicos#alerta-dos-operadores) |
|**Recursos**|internet [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) ou [web](./Lexicos#aplicação-web) |
|**Episódios**|O [usuario](./Lexicos#usuario) acessa o [moovit](./Lexicos#moovit) e clica na opção [alerta dos operadores](./Lexicos#alerta-dos-operadores) , o [moovit](./Lexicos#moovit) mostra uma lista com todos os alertas que foram informados na última semana no twitter. |
|**Exceções**|sistema fora do ar [usuario](./Lexicos#usuario) sem internet<br>operadores de [transporte](./Lexicos#transporte) sem twitter |
<br><br>
### ***<a name="Visualizar As Ultimas Linhas Do Dia De Uma Rota">Visualizar as ultimas linhas do dia de uma rota</a>***

|**Objetivo**|consultar as ultimas [linhas](./Lexicos#linhas) e horários disponiveis para a [rota](./Lexicos#rota) solicitada pelo [usuario](./Lexicos#usuario) |
|--|:--|
|**Contexto**|Local = em qualquer lugar<br>Tempo = a qualquer horario;<br>Pré-condição =  ter definido uma [rota](./Lexicos#rota) [dentro](./Lexicos#a-bordo) do [moovit](./Lexicos#moovit) |
|**Ator(es)**|[usuario](./Lexicos#usuario) , [moovit](./Lexicos#moovit) |
|**Recursos**|internet<br>ter uma [rota](./Lexicos#rota) definida no [moovit](./Lexicos#moovit) |
|**Episódios**|Após o usuário de definir uma [rota](./Lexicos#rota) , clicar na seleção "Sair agora";<br>selecionar a opção "ultimas [linhas](./Lexicos#linhas) para hoje" |
|**Exceções**|usuário sem acesso a internet|
<br><br>
### ***<a name="Visualizar Mapa Offline">Visualizar mapa offline</a>***

|**Objetivo**|Fazer download dos [mapas](./Lexicos#mapa) ou percursos disponíveis. |
|--|:--|
|**Contexto**|O [usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) pode ficar sem acesso a internet e precisa realizar o download de um [mapa](./Lexicos#mapa) ou [percurso](./Lexicos#percurso) offline. |
|**Ator(es)**|[usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) [transporte](./Lexicos#transporte) [moovit](./Lexicos#moovit) [percurso](./Lexicos#percurso) [linha](./Lexicos#linha) [mapa](./Lexicos#mapa) [paradas](./Lexicos#paradas) |
|**Recursos**|[aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) internet |
|**Episódios**|O [usuario](./Lexicos#usuario) acessa o [aplicativo](./Lexicos#aplicação-mobile) , clica na opção [mapas](./Lexicos#mapa) offlines, visualiza uma lista com vários [mapas](./Lexicos#mapa) disponíveis para a região dela e clica no icone de download. O [mapa](./Lexicos#mapa) é salvo no aparelho e pode ser acessado mesmo sem internet. |
|**Exceções**|sistema fora do ar [usuario](./Lexicos#usuario) sem internet [usuario](./Lexicos#usuario) [web](./Lexicos#aplicação-web) |
<br><br>
### ***<a name="Visualizar Todas As Estações Do Metrô">Visualizar todas as estações do metrô</a>***

|**Objetivo**|Fazer com que o [usuario](./Lexicos#usuario) tenha acesso a todas as estações de [parada](./Lexicos#parada) do metrô |
|--|:--|
|**Contexto**|Local = em qualquer lugar<br>Tempo = a qualquer momento<br>Pré-condição = [usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) |
|**Ator(es)**|[usuario](./Lexicos#usuario) [parada](./Lexicos#parada) [estação](./Lexicos#estacao) |
|**Recursos**|internet [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) [localização](./Lexicos#localização-atual) |
|**Episódios**|O [usuario](./Lexicos#usuario) clica no menu de " [linhas](./Lexicos#linhas) " clica na [linha](./Lexicos#linha) desejada e recebe uma lista de todas as estações onde a [linha](./Lexicos#linha) do metrô para. |
|**Exceções**|sistema fora do ar [usuario](./Lexicos#usuario) sem internet |
<br><br>
### ***<a name="Visualizar Todas As Linhas De Uma Estação">Visualizar todas as linhas de uma estação</a>***

|**Objetivo**|encontrar [linhas](./Lexicos#linhas) de [transporte](./Lexicos#transporte) disponíveis em estações de interesse do [usuario](./Lexicos#usuario) |
|--|:--|
|**Contexto**|Local = em qualquer lugar<br>Tempo = a qualquer momento<br>Pré-condição = [usuario](./Lexicos#usuario) [mobile](./Lexicos#aplicação-mobile) ou [usuario](./Lexicos#usuario) [web](./Lexicos#aplicação-web) |
|**Ator(es)**|[usuario](./Lexicos#usuario) [linha](./Lexicos#linha) [estação](./Lexicos#estacao) [transporte](./Lexicos#transporte) |
|**Recursos**|internet [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) ou [web](./Lexicos#aplicação-web) [gps](./Lexicos#gps) ligado [grade horária](./Lexicos#grade-horária) |
|**Episódios**|O [usuario](./Lexicos#usuario) clica no menu de "estações" clica no botão " [visualizar](#visualizar) todas as [linha](./Lexicos#linha) desta [estação](./Lexicos#estacao) " e recebe uma lista de todas as [linhas](./Lexicos#linhas) que partem e chegam na [estação](./Lexicos#estacao) . |
|**Exceções**|sistema fora do ar [usuario](./Lexicos#usuario) sem internet |
<br><br>
### ***<a name="Voltar Para Casa De Metrô">Voltar para casa de metrô</a>***

|**Objetivo**|Chegar em casa|
|--|:--|
|**Contexto**|Local= [estação](./Lexicos#estacao) de metrô<br>Tempo= final do dia<br>Pré-condição= [estação](./Lexicos#estacao) e catraca ativas, cobrador na [estação](./Lexicos#estacao) , estar com o cartão do DF trans |
|**Ator(es)**|[passageiro](./Lexicos#passageiro) , cobrador, motorista, [moovit](./Lexicos#moovit) |
|**Recursos**|Internet, [aplicativo](./Lexicos#aplicação-mobile) [mobile](./Lexicos#aplicação-mobile) , dinheiro da passagem; passe estudantil, metrô |
|**Episódios**|Pesquisar horários e [linhas](./Lexicos#linhas) Chegar na [estação](./Lexicos#estacao) desejada<br>Passar pela catraca<br>Embarcar no metrô<br>Chegar em casa |
|**Exceções**|Greve de metrô<br>Metrô quebrado<br>Metrô se atrasar|
<br><br>

## 4. <a name="Padronização">Padronização de Cenários</a>
- Adicionar versionamento com descrição e autor
- Contexto deve ter sempre Local, Tempo e Pré-condição
- Não utilizar acento nas descrições e começar o nome do cenário com minusculo

### 5. <a name="referências">Referências</a>
1. C&L: Um Ambiente para Edição e Visualização de
Cenários e Léxicos, disponível em: http://pes.inf.puc-rio.br/cel/Artigos/C&L.pdf

2. SERRANO, Maurício; SERRANO, Milene. Requisitos - Aula 010. 1º/2019. Material apresentado para a disciplina de Requisitos de Software no curso de Engenharia de Software da UnB, FGA.