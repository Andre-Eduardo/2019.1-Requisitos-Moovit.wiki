|Data|Versão|Descrição|Autor|
|:---|:---|:---|:----|
|08/04/2019|1.0|Criação da page |Matheus Toscano|
|08/04/2019|1.1|Adição do INT01 e INT02 |Matheus Toscano|
|10/04/2019|1.2|Adição do INT03 |Matheus Toscano|
|10/04/2019|1.3|Adição imagem rastreabilidade |Matheus Toscano|
|10/04/2019|1.4|Adição do INT04 |Marcos Vinícius Rodrigues|
|10/05/2019|1.5|Adição de conteúdo |Matheus Toscano|

***

* ### INT04 - Usuário do moovit versão WEB. Versão - 1.0
 
Levantamento de requisitos atráves da técnica de introspecção para a versão web do moovit. Esses dados serão refinados a partir do levantamento de dados de outras técnicas como exemplos Entrevistas, questionários, Brainstorms e etc.

|ID| Descrição | Comentário |	Prioridade|	Plataforma|	Rastreabilidade|
| --------- | -------- | --------- | ------- | ------- | ------ |
| RF00 | Seleção de Localidade país/cidade | O usuário escolhe um país e uma cidade em uma lista e esses dados serão utilizados para filtrar os resultados dos demais campos de pesquisa.| Must | WEB | Introspecção|
|RF01|	Adicionar local de partida via caixa de pesquisa|O usuário informa pra onde deseja partir via texto.	|Must|	WEB|	Introspecção|
|RF02|	Adicionar local de destino via caixa de pesquisa| O usuário informa via texto o local de destino.		|Must|WEB|	Introspecção|
|RF03|	Adicionar local de partida via mapa	|O usuário clica diretamente no mapa o local de partida.	|Must|WEB|	Introspecção|
|RF04|	Adicionar local de chegada via mapa	|O usuário clica diretamente no mapa o local de destino.	|Must|WEB|	Introspecção|
|RF05|	Adicionar Linha de onibus/metrô via caixa de pesquisa|	O usuário informa a linha, ou uma cidade e tem como retorno uma lista de linhas.	|Must|WEB|	Introspecção|
|RF06|	Visualizar alertas emitidos por orgãos competentes.|	Informações sobre alterações de linhas, estações, paradas, horários.	|Must|WEB|	Introspecção|
|RF07|	Editar idioma da página|	As informações básicas da página devem ser alteradas de acordo com o idioma do usuário.	|Must|WEB|	Introspecção|
|RF08|	Marcar local de partida no mapa caso adicionado via caixa de pesquisa RF01|	Usuário marca no mapa de maneira direta o local de partida.	|Must|WEB|	Introspecção|
|RF09|	Marcar local de destino no mapa caso adicionado via caixa de pesquisa RF02|	Usuário marca no mapa de maneira direta o local de chegada.	|Must|WEB|	Introspecção|
|RF10|	Mostrar caixa com rotas sugeridas e estimativa de tempo pra cada percurso (RF01,...,RF05)|	Mostra uma lista de possíveis trajetos com suas linhas e tempo estimado de acordo com as entradas das (RF01,...,RF05).	|Must|WEB|	Introspecção|
|RF11|	Mostrar trajeto no mapa com indicações de paradas (RF01,...,RF05)	|Mostra o trajeto selecionado no mapa com suas paradas. 	|Must|WEB|	Introspecção|
|RF12|	Exibir filtro com tipos de rota e transporte.|	Filtros com opções de trajeto mais rápido, menos paradas, mais caminhada.	|Must|WEB|	Introspecção|
|RF13|	Exibir filtro com opções de horários e datas de partida e chegada	|Definir horário  e data, de saída, chegada, últimas partidas do dia.	|Must|WEB|	Introspecção|
|RF14|	Compartilhar resultados da viagem RF10|	Geração de link para compartilhar informações da viagem, caixa para enviar direto para um email específico, integração com messenger.	|Must|WEB|	Introspecção|
|RF15|	Compartilhar trajeto de determinada linha RF05|	Geração de link para compartilhar informações das linhas, caixa para enviar direto para um email específico, integração com messenger.	|Must|WEB|	Introspecção|
|RF16|	Compartilhar alerta RF06	|Geração de link para compartilhar alertas, caixa para enviar direto para um email específico, integração com messenger.	|Must|WEB|	Introspecção|
|RF17|	Compartilhar Local (RF01, ... ,RF04)|	Geração de link para compartilhar informações de locais, caixa para enviar direto para um email específico, integração com messenger.	|Must|WEB|	Introspecção|
|RF18|	Exibir caixa com links de download do aplicativo mobile	|Links de download da versão mobile Android e IOS.	|Must|WEB|	Introspecção|
|RF19|	Exibir caixa com link para participação da comunidade mooviter|	Link direto para o cadastro para se tornar um editor do mooviter onde a própria comunidade insere dados e mudanças nas informações do aplicativo principal.	|Must|WEB|	Introspecção|
|RF20|	Exibir caixa com links para os outros produtos da empresa	|Link à plicação MUMA (Moovit Urban Mobility Analytics) um produto do moovit que faz análises detalhadas do sistema de transporte com foco em Governos e empresas de Transporte.	|Must|WEB|	Introspecção|
|`RF21`|`	Exibir caixa com informações da empresa e artigos da imprensa `|`	Caixa contendo ícone que leva para uma lista de artigos e notícias relacionadas ao moovit.`|	`Should`	|`WEB`|	`Introspecção`|
|`RF22`|`	Compartilhar link direto com mais sites e aplicativos`|	`Ao compartilhar algo refentente a aplicação ter acesso de maneira direta a outros aplicativos. Ex: twitter, facebook, whatsapp, telegram...`|`Could`	|`WEB`|`	Introspecção`|
|`RF23`|	`Reportar informações incorretas.`|	`O usuário deve ser capaz de reportar possíveis erros em trajetos, informações de linhas.`|	`Should`|	`WEB`|	`Introspecção`|
|`RF24`|	`Link de compartilhamento do próprio aplicativo`|	`A aplicação deve possuir de maneira legível um botão/link que permita o compartilhamento da própria aplicação em outros aplicativos. Ex: twitter, facebook, whatsapp, telegram...`|	`Could`	|`WEB`|`	Introspecção`|

Data:09/04/2019


*`Requisitos grafados são funcionalidades pensadas durante a introspecção que não aparecem no app`.