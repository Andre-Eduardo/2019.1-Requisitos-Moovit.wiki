|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|1.0|Criação e adição de conteúdo|Matheus Toscano|

# UC005 - Gerenciar viagens favoritas

## Descrição:
Este caso de uso é referente aa opções de gerenciamento (adicionar, editar, excluir) que o usuario possui em relação a uma localidade favorita.
    
## Ator(es):
- Usuário
---
## Adicionar local favorito

### Pré-condições:
- Acesso a internet
- usuario da plataforma mobile

### Fluxo Principal:
1. Usuario abre o aplicativo moovit
2. Usuario aperta sobre a palavra "Adicionar" 
3. Usuario digita um local favorito __[FA1]__ __[FA2]__ __[FA3]__
4. Usuario seleciona o local
5. Usuario adiciona um nome para o local 
6. Usuario aperta o botão "Salvar"

### Fluxo Alternativo:
__FA1__

3. Usuario seleciona a opção "Sua localização atual"
4. Usuario adiciona um nome para o local
5. Usuario aperta o botão "Salvar"

__FA2__

3. Usuario seleciona a opção "Escolher no mapa"
4. Usuario seleciona um local arrastando um *pin* sobre o mapa
5. Usuario aperto o botão "Ok"
6. Usuario adiciona um nome para o local 
7. Usuario aperta o botão "Salvar"

__FA3__

3. Usuario seleciona um dos locais na lista de recentes
4. Usuario aperta o botão "Salvar"

### Fluxo de Exceção:
2. Usuario aperta sobre a palavra "Adicionar"
    - a: Sem conexão com a internet

### Pós-condições:
- Local favoritado aparece na lista disposta na tela inicial do aplicativo


---
## Editar/Excluir local favorito

### Pré-condições:
- ter adicionado algum local à lista de favoritos [FA
- usuario da plataforma mobile

### Fluxo Principal:
1. Usuario abre o aplicativo moovit
2. Usuario aperta sobre os três pontos no canto direito ao nome do local
3. Usuario seleciona uma das 2 opções:
    - Editar favorito [FA1]
    - Remover favorito 

### Fluxo Alternativo:
__FA1__

5. Usuario adiciona um nome para o local 
6. Usuario aperta o botão "Salvar"


### Fluxo de Exceção:

### Pós-condições:
- Usuario vê sua lista de favoritos atualizada na tela

---