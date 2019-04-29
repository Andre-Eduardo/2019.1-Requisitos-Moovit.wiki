|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|1.0|Criação e adição de conteúdo|Matheus Toscano|

# UC012 - Reportar condições do Transporte

## Descrição:
Este caso de uso é referente ao feedback dado pelo usuario sobre as condições que se encontram uma determinada linha durante uma viagem.
    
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
5. Usuario seleciona a opção 'Reportar condições do serviço'
6. Usuario seleciona uma das 6 opções:
    - Veiculo nao parou!
    - Lotação
    - Incidente
    - Avaliação do Motorista
    - Limpeza
    - Clima
7. Usuario define em uma escala o seu nivel de satisfação

## Fluxo Alternativo:
__FA1__

2. Usuario seleciona a aba Estações
3. Usuario seleciona a linha que deseja reportar

__FA2__

3. Usuario pesquisa por uma linha
4. Usuario seleciona a linha que deseja reportar 

## Fluxo de Exceção:
3. Usuario seleciona a linha que deseja reportar
    - a: Sem conexão com a internet

## Pós-condições:
- Usuario recebe pontos pelo feedback dado

---
