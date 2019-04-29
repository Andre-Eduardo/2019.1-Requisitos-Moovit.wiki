|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|0.1|Criação da página|Gustavo Duarte Moreira|
|29/04/2019|0.2|Adição de conteúdo|Mikhaelle Bueno|

### UC017 - Visualizar perfil

|Versão|0.2
|:-|:-|
|**Descrição**| Este caso de uso tem como funcionalidade conectar e desconectar o perfil <br> - Conectar conta <br> - Desconectar conta<br> - Visualizar informações da conta|
|**Pré-Condições**| - O usuário deve ter o aplicativo baixado <br> - O usuário deve ter uma conta de e-mail <br> - O usuário deve ter acesso a internet |
|**Linha de Eventos**| Evento 1: Direções -> menu lateral -> Foto perfil -> Conectar <br> Evento 2: Direções -> menu lateral -> Foto perfil -> Desconectar |
|**Fluxo Principal:**| **FP01 - Visualizar perfil :** <br> Este fluxo tem a finalidade de visualizar as informações do perfil <br> 1. O ator clica no menu lateral <br>2. O ator clica na foto de perfil |
|**Fluxos Alternativos:**|**FA01 - Conectar perfil:**<br> Este fluxo conecta uma conta ao moovit <br> 1. O ator clica no menu lateral <br> 2. O ator clica em conectar-se com Google/Facebook/Email <br>3. O ator entra com suas informações|
|**Fluxos De Exceção:**|O ator não poderá conectar se não tiver internet|
|**Pós-Condições:**| As viagens recentes e favoritos irão aparecer em outros dispositivos logado |