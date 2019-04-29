|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|0.1|Criação da página|Gustavo Duarte Moreira|
|29/04/2019|0.2|Adição de conteúdo|Mikhaelle Bueno|

### UC004 - Gerenciar Viagens Recentes

|Versão|0.2
|:-|:-|
|**Descrição**| Este caso de uso gerencia as viagens recentes, deletando apenas uma viagem ou limpando todas |
|**Pré-Condições**| - O usuário deve ter o aplicativo baixado <br> - O usuário deve ter acesso a internet <br> - O usuário deve ter pesquisado uma viagem antes|
|**Linha de Eventos**| Evento 1: Direções -> Limpar -> Limpar todos. <br> Evento 2: Direções -> 3 pontos -> Deletar|
|**Fluxo Principal:**| **FP01 - Limpar viagens recentes :** <br> 1. O ator clica em limpar <br> 2. O ator clica em limpar todos |
|**Fluxos Alternativos:**|**FA01 - Deletar uma viagens recentes :** <br> 1. O ator clica em 3 pontos <br> 2. O ator clica em deletar|
|**Fluxos De Exceção:**|-|
|**Pós-Condições:**| Viagens recentes correspondentes desaparecem da tela de direções|