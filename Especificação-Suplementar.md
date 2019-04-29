|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|29/04/2019|1.0|Criação da page|Fabiana Ribas|
|29/04/2019|1.2|Adição de conteúdo|Fabiana Ribas|
***
##  Sumário

1. [Introdução](#1-introdução)

1.1 [Finalidade](#1.1-finalidade)

1.2 [Definições, Acrônimos e Abreviações](#1.2-definições-acrônimos-e-abreviações)

1.3 [Visão Geral](#1.3-visao-geral)

2.1 [Requisito de Usabilidade](#2.1-requisitos-de-usabilidade)

2.1.1 [RU01](#211-ru01)

2.1.2 [RU02](#212-ru02)

2.1.3 [RU03](#213-ru03)

2.1.4 [RU04](#214-ru04)

3. [Confiabilidade](#3-confiabilidade)

3.1 [Requisito de Confiabilidade](#3.1-requisito-de-confiabilidade)

3.1.1 [RC01](#311-rc01)

3.1.2 [RC02](#312-rc02)

4. [Suportabilidade](#4-suportabilidade)

4.1 [Requisito de Suportabilidade](#4.1-requisito-de-suportabilidade)

5. [Restrições de Design](#5-restrições-de-design)

5.1 [Restrição de Design](#5.1-restrição-de-design)

6. [Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line](#6-requisitos-de-sistema-de-ajuda-e-de-documentação-de-usuário-on-line)

7. [Componentes Utilizados](#7-componentes-utilizados)

8. [Interfaces](#8-interfaces)

8.1 [Interfaces do Usuário](#8.1-interfaces-de-usuário)

8.2 [Interfaces de Hardware](#8.2-interfaces-de-hardware)

8.3 [Interfaces de Software](#8.3-interfaces-de-software)

8.4 [Interfaces de Comunicação](#8.4-interfaces-de-comunicação)

9. [Requisitos de Licenciamento](#9-requisitos-de-licenciamento)

10. [Observações Legais, de Copyright e Outras](#10-observações-legais-de-copyright-e-outras)

11. [Padrões Aplicáveis](#11-padrões-aplicáveis)

12. [Referências](#12-referências)

## 1. Introdução
Este documento de Especificação Suplementar é um complemento para os Casos de Uso  e outas técnicas de elicitação aplicadas ou caso do aplicativo [Moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki#sobre-o-moovit), para documentar os requisitos do sistema. Esses requisitos englobam o conjunto de: requisitos de usabilidade, confiabilidade, requisitos não funcionais, suportabilidade, desempenho entre outros.

### 1.1 Finalidade
A finalidade deste documento é definir e complementar os requisitos do aplicativo Moovit levantados por Caso de Uso e [outras técnicas](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki#sobre-o-moovit). O conjunto dessas técnicas capturam um conjunto completo de requisitos do sistema.

### 1.2 Definições, Acrônimos e Abreviações
Consulte o documento de [Léxicos](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Lexicos) e [Cenários](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/Cen%C3%A1rios).

### 1.3 Visão Geral
Este documento apresenta os requisitos suplementares distribuídos em:
* funcionalidade;
* usabilidade;
* confiabilidade;
* desempenho;
* suportabilidade;
* restrições de design;
* requisitos de sistemas de ajuda e de documentação de usuário on-line;
* interfaces;
* requisitos de licenciamento;
* observações legais de Copyright e outras e padrões aplicáveis.

## 2. Usabilidade

Facilidade de uso.
 O usuário executa ações críticas em no máximo 5 clicks.
 A interface gráfica deve possuir cores que para que ajude na identificação dos itens
desejados.
 O sistema terá ícones intuitivos que direcionem o uso do sistema pelo usuário.

### 2.1 Requisito de Usabilidade

### 2.1.1 RU01

***Versão***: 1.0

***Importância***: ​ Essencial.

**Aprendizado rápido do sistema**: O aplicativo deve exibir ícones(ônibus,metrô,casa,localização),termos próximos a linguagem do usuário além das cores das linhas e estações de transporte, para aumentar a agilidade do mesmo ao utilizar a aplicação.

### 2.1.2 RU02

***Versão***: 1.0

***Importância***: ​ Essencial.

**Consistência e Padronização visual**: O aplicativo deve dar ao usuário formas de reconhecer padrões e informações na medida que ele navega pela aplicação. Fazer os design das paginas o mais próximo possível entre elas.Pois reconhecer padrões fornece muito mais dicas do que tentar acessar memórias.

### 2.1.3 RU03

***Versão***: 1.0

***Importância***: ​ Essencial.

**Estética e design minimalista**: Para o usuário, manter apenas as informações que são realmente necessárias(favoritos,viagens recentes e barra de pesquisa), as informações secundárias devem ser deixadas em segundo plano (menus, linhas e estações) assim a aplicação se torna eficiente ao transmitir informação aos usuários.

### 2.1.4 RU04

***Versão***: 1.0

***Importância***: ​ Essencial.

**Facilidade de Uso**: O usuário executa ações principais em no máximo 3 clicks. Além disso o sistema permite que o usuário tenha a opção de definir um endereço pelo mapa, facilitando o uso da aplicação, e proporciona o usuário executar a mesma função de duas formas. Tudo é disposto de maneira clara, e de fácil visualização.

## 3. Confiabilidade

### 3.1 Requisito de Confiabilidade

As informações apresentadas pelo sistema ao usuário devem condizer inequivocadamente com a
realidade do que foi registrado no banco de dados, pois o PHP Software Company trabalhará com
dados que refletem a situação financeira do usuário e que servirão para a tomada de decisões.

### 3.1.1 RC01

***Versão***: 1.0

***Importância***: ​ Essencial.

**Disponibilidade do sistema**: O sistema estará disponível de acordo com os horários das frotas de ônibus e metrô. Devido ao mecanismo de chegadas em tempo real que oferece conectividade com qualquer tipo e tamanho de frota para garantir que os usuários obtenham tempos de chegada precisos em tempo real. Nessa infraestrutura não é possível ter garantia de 100% de disponibilidade do serviço sem internet. Com o sistema off-line todas as informações das linhas também estão off-line. Caso a internet esteja disponível novamente, informações serão sincronizadas, e atualizações de locais de cada usuário, linhas e estações também serão atualizadas.

### 3.1.2 RC02

***Versão***: 1.0

***Importância***: ​ Essencial.

***Avisos e informações em tempo real***: A aplicação porta um mecanismo de alertas de serviço que sempre mantém seus usuários cientes das alterações e interrupções, de transportes e rotas, de última hora.

## 4. Suportabilidade

O website é suportado para navegadores em qualquer sistema operacional (Windows, Mac e Linux). A performance da aplicação pode variar de um sistema para outro e também entre navegadores. Já o aplicativo para as versões mobile, é oferecido suporte para Android (Google Play), Windows Phone e iOS (Apple Store).

## 5. Restrições de Design

### 5.1 Restrição de Design

## 6. Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line

## 7. Componentes Utilizados

## 8. Interfaces

### 8.1 Interfaces do Usuário
### 8.2 Interfaces de Hardware
### 8.3 Interfaces de Software
### 8.4 Interfaces de Comunicação

## 9. Requisitos de Licenciamento


## 10. Observações Legais, de Copyright e Outras

##11. Padrões Aplicáveis


## 12. Referências

* POLITICA DE PRIVACIDADE, Moovit. Disponível em: https://moovitapp.com/en-us/legal/privacy-policy-pt-pt/​ . Acesso em: 28 de Abr. 2019

* TERMOS DE SERVIÇO, Moovit. Disponível em: https://moovitapp.com/en-us/legal/terms-of-service-pt-pt/ . Acesso em: 28 de Abr. 2019

* LICENÇA, Moovit. Disponível em: http://static.moovitapp.com/userguide/license.pdf
