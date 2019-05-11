|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|0.1|Criação da página|Gustavo Duarte Moreira|
|11/05/2019|0.2|Adição de conteudo|Mikhaelle Bueno|

### UC021 - Enviar Comentário

|Versão|0.1
|:-|:-|
|**Descrição**| A funcionalidade envia um comentário para o moovit |
|**Pré-Condições**| - Ter o aplicativo baixado <br> - Ter acesso a internet|
|**Linha de Eventos**| Evento 1: -> Menu lateral -> Comentários -> Enviar <br> Evento 2: Menu lateral -> Comentários -> Cancelar -> Apagar Rascunho <br> Evento 3: Menu lateral -> Comentários -> Cancelar -> Salvar Rascunho|
|**Fluxo Principal:**| **FP01 - Enviar Comentário :** O usuário envia um comentário ao moovit <br> 1. O Ator clica no menu lateral <br> 2. O ator clica em comentários <br> 3. O ator escreve e envia o comentário|
|**Fluxos Alternativos:**| **FA01 - Salvar rascunho :** O usuário salva o rascunho do comentario <br> 1. O Ator clica no menu lateral <br> 2. O ator clica em comentários <br> 3. O ator escreve e cancela o comentário <br> 4. O Autor salva o rascunho <br> **FA02 - Apagar rascunho :** O usuário deleta o rascunho do comentário <br> 1. O Ator clica no menu lateral <br> 2. O ator clica em comentários <br> 3. O ator escreve e cancela o comentário <br> 4. O Autor apaga o rascunho <br> |
|**Fluxos De Exceção:**|-|
|**Pós-Condições:**|-|