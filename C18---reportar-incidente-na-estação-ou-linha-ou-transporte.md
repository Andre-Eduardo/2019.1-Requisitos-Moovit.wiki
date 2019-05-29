|Data|Versão|Descrição|Autor|
|:---|:---|:---|:---|
|09/05/2019|1.0|Criação e adição de conteúdo|Matheus Toscano|
|10/05/2019|1.1|Revisão de conteúdo|Matheus Toscano|

### Cenário 18 - Reportar incidente na estação ou linha ou transporte

|Versão|1.0
|:-|:-|
|**Titulo**|reportar incidente na estação ou linha ou transporte|
|**Objetivo**|Repassar um feedback para a [comunidade](./Lexicos#comunidade) sobre algum incidente em determinada [linha](./Lexicos#linha) ou [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) . |
|**Contexto**|Local= [dentro](./Lexicos#a-bordo) ou fora do [veiculo](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L66-Veiculo) / [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) / [linha](./Lexicos#linha) <br> Tempo= enquanto o [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) e a [linha](./Lexicos#linha) estiver ativa<br>Pré-condição= Usuário [mobile](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L03---aplica%C3%A7ao-mobile) |
|**Ator(es)**|[usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) <br> [transporte](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L63---transporte) <br> [moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38---moovit) <br> [veiculo](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L66-Veiculo) <br> [linha](./Lexicos#linha) <br> [estação](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L18---esta%C3%A7%C3%A3o) |
|**Recursos**|internet <br> [aplicativo](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L03---aplica%C3%A7ao-mobile) <br> [mobile](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L03---aplica%C3%A7ao-mobile) |
|**Exceções**|Exceção: [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) [web](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L04--Aplica%C3%A7%C3%A3o-Web) Sistema fora do ar [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) sem internet |
|**Episódios**|O [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) do [moovit](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L38---moovit) clica para [visualizar](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/C22-visualizar) informações da [linha](./Lexicos#linha) , escolhe uma opção de adicionar reporte, escolhe a opção de [reportar](#reportar) incidente e informa quais os envolvidos no incidente(segurança, médico, incêndio, outros) e é capaz de fornecer mais detalhes.<br>O [usuario](https://github.com/Andre-Eduardo/2019.1-Requisitos-Moovit/wiki/L65-Usu%C3%A1rio) envia e repassa seu feedback |
