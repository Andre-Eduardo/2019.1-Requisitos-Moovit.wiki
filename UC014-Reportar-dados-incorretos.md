|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|1.0|Criação e adição de conteúdo|Matheus Toscano|

# UC014 - Reportar dados incorretos

## Descrição:
Este caso de uso é referente ao feedback dado pelo usuario sobre dados incorretos presente sobre uma linha presente no aplicativo.
    
## Ator(es):
- Usuário
- Moovit

## Pré-condições:
- Acesso a internet
- usuario da plataforma mobile

## Fluxo Principal:
1. Usuario abre o aplicativo moovit
2. Usuario seleciona a aba Linhas __[FA1]__ __[FA2]__
3. Usuario seleciona a linha que deseja reportar
4. Usuario aperta sobre o simbolo de tres pontos
5. Usuario seleciona a opção 'Reportar dados incorretos'
6. Usuario seleciona uma das 3 opções:
    - A linha está fora de serviço
    - A rota está incorreta ou mudou
    - A grade horária está incorreta
7. Usuario fornece mais detalhes no campo de texto 
8. Usuario aperta o botão "Enviar reporte" __[FA3]__

## Fluxo Alternativo:
__FA1__

2. Usuario seleciona a aba Estações
3. Usuario seleciona a linha que deseja reportar

__FA2__

3. Usuario pesquisa por uma linha
4. Usuario seleciona a linha que deseja reportar 

__FA3__

8. Usuario fornece o email para contato de forma opcional
9. Usuario aperta o botão "Enviar reporte"

## Fluxo de Exceção:
3. Usuario seleciona a linha que deseja reportar
    - a: Sem conexão com a internet

## Pós-condições:
- Usuario vê uma mensagem agradecendo pelo feedback dado

---
