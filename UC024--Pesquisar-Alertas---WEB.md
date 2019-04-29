|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|1.0|Criação e adição de conteúdo|Marcos Vinícius Rodrigues|

### UC024 - Pesquisar Alertas - WEB

|Versão|1.0
|:-|:-|
|**Descrição**| Este caso de uso tem como funcionalidade visualizar alertas e notificações emitidos pelos órgãos responsáveis pelo transporte público.<br> Funcionalidades: <br> - Listar todos os alertas <br> - Visualizar alerta. <br> - Compartilhar o Alerta FA01|
|**Pré-Condições**| - O usuário deve ter o acesso a internet <br> |
|**Linha de Eventos**| Evento 1: Alertas -> Listar todas os alertas <br> Evento 2:  Alertas -> Vizualizar alerta. <br> Evento 3: Alertas -> Vizualizar alerta -> Compartilhar alerta. |
|**Fluxo Principal:**| **FP01 - Listar alertas :** <br> 1. Na tela principal o ator clica em Alertas <br> 2. O Ator clica em um alerta <br> 3. O Ator vizualiza o alerta <br>|
|**Fluxos Alternativos:**| **FA01 - Compartilhar um alerta :** <br> 1. Na tela principal o ator clica em Alertas <br> 2. O Ator clica em um alerta <br> 3. O Ator clica em no ícone de compartilhamento <br> 4. O Ator vizualiza os métodos de compartilhamento. <br> 5. O Ator seleciona em algum dos métodos de compartilhamento <br> 6. O Ator compartilha. |
|**Fluxos De Exceção:**|-|
|**Pós-Condições:**| O Ator irá visualizar uma lista de alertas emitidos pelos órgãos competentes com opção de compartilhá-los  caso queira.|