|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|0.1|Criação da página|Gustavo Duarte Moreira|
|11/05/2019|0.1|Criação da página|Mikhaelle Bueno|

### UC009 - Acompanhar Viagem

|Versão|0.1
|:-|:-|
|**Descrição**| Este caso de uso tem como funcionalidade acompanhar o trajeto do meio de transporte em que a pessoa embarcou ,através de um mapa<br> Funcionalidades:  <br> - Acompanhar viagem <br> - Avisar quando descer  |
|**Pré-Condições**| - O usuário deve ter o aplicativo baixado <br> - O usuário deve ter acesso a internet  <br> - O usuário deve estar com o gps ligado <br> - O usuário deve ter dado acesso a notificações ao aplicativo|
|**Linha de Eventos**| Evento 1: Direções -> Planejador de viagem -> Direções -> Começar viagem <br> Evento 2: Direções -> Planejador de viagem -> Direções -> Começar viagem -> Saiba quando descer |
|**Fluxo Principal:**| **FP01 - Acompanhar Viagem :** Este fluxo tem como finalidade acompanhar o trajeto e passo a passo das viagens: <br> 1. O Ator clica em direções <br> 2. O Ator clica em Para onde você quer ir? <br> 3. O Ator clica em uma rota sugerida <br> 4. O ator clica em Sim, vamos|
|**Fluxos Alternativos:**|**FA01 - Acompanhar Viagem :** Este fluxo tem como finalidade avisar o passageiro quando descer: <br> 1. O Ator clica em direções <br> 2. O Ator clica em Para onde você quer ir? <br> 3. O Ator clica em uma rota sugerida <br> 4. O ator clica em Sim, vamos <br> 5. O ator clica em Avisar quando descer
|**Fluxos De Exceção:**|Na tela de planejar viagens aparecerá uma mensagem "Sem conexão à internet" se o celular não estiver conectado a internet <br> Na tela de acompanhar a viagem aparecerá uma mensagem "Houve um erro" caso a linha pesquisada esteja indisponível|
|**Pós-Condições:**| O cliente será avisado ou não sobre quando descer|