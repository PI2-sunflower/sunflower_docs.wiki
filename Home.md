# Parte de Software

## Visão geral da solução

A solução pode ser observada na seguinte imagem abaixo: 

![](images/software_architecture_v2.png)

Conforme pode-se observar pela imagem, a solução proposta consiste em módulos desenvolvidos pela equipe e comunicação entre eles e com sistemas já existentes.

Os sistemas já existentes que serão integrados a solução são representados na imagem pelos blocos:
- Satellite APIs
- video-io


Os subsistemas desenvolvido pela equipe de software consiste dos seguintes módulos:
- sunflower [HTTP server].
- User: Front-end da aplicação.
- Middleware [ESP integration]
- message_broker [ESP integration]
- ESP32

O elemento central do sistema é o **sunflower [HTTP server]**, um servidor HTTP que:
- Recebe um *input* do usuário informando para qual satélite o sistema mecânico deve apontar.
- Consulta, via API, informações relacionadas a posição de determinado satélite (**Satellite APIs**), como o TLE.
- Transmite as informações atualizadas referentes aos satélites para o módulo **Local satellite tracking estimator**.
O módulo **Local satellite tracking estimator** é capaz de estimar a localização futura de um satélite e converter isso para ângulos, que caracterizam o movimento a ser executado.
- O servidor HTTP recebe esses ângulos que determinam qual o movimento a ser feito pelo sistema mecânico para apontar para a posição desejada e utiliza o **middleware [ESP integration]** para converter a informação para uma mensagem (string) padronizada que o  ESP32 entenda.
- Esta mensagem é publicada no **message_broker [ESP integration]**
- O controle do braço mecânico também pode manual. O caminho dos dados é equivalente ao que foi descrito anteriormente, porém não é utilizado o sistema de estimativa local.
- Ele também recebe dados de sensores publicados pelo ESP32 através do **message_broker [ESP integration]**.


O usuário interage com o bloco **User** (Front-end da aplicação). Este subsistema é responsável por:
- Interação com usuário, possibilitando o controle do sistema e  facilitando a visualização de dados relevantes.
- Interação com os endpoints do **sunflower [HTTP server]**.
- Visualização do streaming de vídeo.


Outro subsistema essencial para a solução é o **ESP32**. Ele envia informações de sensores para o *HTTP server* e recebe informações relacionadas ao movimento mecânico do braço via *broker*.


## Protocolos de comunicação

### HTTP

O protocolo HTTP(Hypertext Transfer Protocol) é utilizado principalmente para a comunicação entre o Back-end e o Front-end.

O HTTP utiliza o modelo cliente-servidor, como a maioria dos protocolos de rede, baseando-se no paradigma de requisição e resposta. Um programa requisitante (cliente) estabelece uma conexão com um outro programa receptor (servidor) e envia-lhe uma requisição, contendo a URI, a versão do protocolo, uma mensagem MIME (padrão utilizado para codificar dados em formato de textos ASCII para serem transmitidos pela Internet) contendo os modificadores da requisição, informações sobre o cliente e, possivelmente, o conteúdo no corpo da mensagem.
O servidor responde com uma linha de status (status line) incluindo sua versão de protocolo e com os códigos de erro informando se a operação foi bem sucedida ou fracasso, seguido pelas informações do servidor, meta informações da entidade e o possível conteúdo no corpo da mensagem. Após o envio da resposta pelo servidor, encerra-se a conexão estabelecida.

#### Justificativa

É a base para a comunicação de dados da World Wide Web e o método mais comum e utilizado entre aplicações web. Por ser suportado nativamente nos navegadores, acaba por ser a solução mais viável para a maioria dos casos.
Para a comunicação entre o back-end e o front-end, o protocolo suprir nossas necessidades perfeitamente. 


### MQTT

O MQTT (*Message Queue Telemetry Transport*) é utilizado para a comunicação entre o Back-end e a ESP32,  tendo o broker “mosquitto” como intermediário.

#### Resumo do protocolo

O padrão de troca de mensagens no MQTT é o publish/subscribe. Neste padrão, quando um elemento da rede deseja receber uma determinada informação ele se inscreve para receber mensagens associadas àquela informação. Outros elementos são responsáveis por publicar mensagens referentes a alguma informação.
Essa intermediação entre os inscritos e os que publicam as mensagens é feita por um elemento conhecidos como broker.
Dessa forma, uma mensagem publicada é recebida pelo broker e ele a distribui para todos os inscritos.

A identificação das mensagens no MQTT se dá através de tópicos (topics). O tópico lembra o conceito de URI, com níveis separados por barras (“/”). Elementos da rede podem enviar diversos tópicos para o broker e os inscritos podem escolher os tópicos nos quais desejam se inscrever.

#### Justificativa

A decisão de utilizar o MQTT como protocolo de comunicação foi feita principalmente pela necessidade de um protocolo rápido, leve, confiável e que já possui bibliotecas implementadas para a ESP32.

Alguns motivos que favorecem sua utilização são:
- É bastante leve.
- É um protocolo centrado em dados.
- É baseado no modelo Publish/Subscribe, permitindo com que as funcionalidades executadas por um microcontrolador possam ser transferidas facilmente para outros. Ou seja, pode facilitar o desacoplamento do envio e recebimento dos dados por diferentes microcontroladores.
- É um protocolo rápido (93 vezes mais rápido que HTTP).
- Possui garantia de entrega de mensagem. Garante que cada mensagem chegará exatamente uma vez ao seu destino, não menos nem mais.
- Cabeçalhos de mensagens são bem curtos.
- É fácil de utilizar.

Este protocolo está sendo muito utilizado nos últimos anos em IoT (Internet of Things). 


## Visão de cada subsistema

### Back-end

#### Resumo da Arquitetura (Django)

Para o nosso servidor, foi escolhido o framework web Django, por ser o mais utilizado, com uma quantidade maior de material disponível e com funcionalidades convenientes já implementadas, bastando apenas serem configuradas.

O Django segue o padrão arquitetural MVC(Model, View, Controller), porém, renomeado como MVT(Model, View, Template), onde a Controller do MVC é renomeada para View e a View do MVC é renomeada para Template. Na prática não há nenhuma mudança além do nome.

O MVC é utilizado em muitos projetos devido à arquitetura que possui, o que possibilita a divisão do projeto em camadas muito bem definidas. Cada uma delas, o Model, o Controller e a View, executa o que lhe é definido e nada mais do que isso. A utilização do padrão MVC trás como benefício isolar as regras de negócios da lógica de apresentação, a interface com o usuário. Isto possibilita a existência de várias interfaces com o usuário que podem ser modificadas sem que haja a necessidade da alteração das regras de negócios, proporcionando assim muito mais flexibilidade e oportunidades de reuso das classes.

No modelo arquitetural do Django cada camada exerce a seguinte função:

Model: É responsável pela leitura e escrita de dados, além de notificar a View quando os dados forem alterados (validações) - ou seja - ele está ligado a manipulação de dados.
View: É responsável por controlar todo o fluxo de informação que passa pelo site/sistema. Define quais informações devem ser geradas, quais regras devem ser acionadas e para onde as informações devem ir, é na controladora que essas operações devem ser executadas.
Template: É a parte de apresentação de dados ao usuário, toda a interface, informação, não importando sua fonte de origem.

No esquema MVC do Django não estamos utilizando as views(renomeadas como template no Django) pois essa camada estará desacoplada do back-end, sendo realizada pela aplicação front-end.
O Django está sendo utilizado principalmente como uma API(Application Program Interface) que internamente, de acordo com as requisições realizadas, vai estar fazendo diferentes tarefas para o nosso sistema, como rastrear satélites ou controlar a antena.

![](images/servidor_visao_geral.png)

#### Diagrama de Classes

![](images/server_diagram_2.png)

O diagrama pode ser dividido em duas partes, o rastreamento de satélites a o controle da antena.

##### Rastreamento de satélites

![](images/rastreamento_satelite)

No rastreamento, a API requisita um satélite pelo seu código NORD. A classe Tracker faz requisições HTTP periódicas na API da NY2O para obter o TLE do satélite.

##### Controle da antena

![](images/controle_antena.png)

No controle da antena a API realiza comandos diretos sobre a antena como por exemplo mudar as angulações de seus eixos. Os comando são enviados ao MQTT Broker na forma de código gcode. 

#### Endpoints
* GET /api/track/<satid>: Requisita o rastreamento de um dado satélite pelo seu código NORD.
* GET /api/track-data: Requisita os dados do atual satélite sobre rastreamento.
* GET /api/track-stop: Requisita a parada do rastreamento.
* POST /api/move-command: Ordena a movimenta da antena para um dado eixo e ângulo.
* POST /api/turn-command: Ordena a ativação ou desativação da antena.

### Front-end

Para o front-end da aplicação(interface de usuário) foi escolhido o framework Vue.

O Vue é um framework progressivo para a construção de interfaces de usuário. Ao contrário de outros frameworks monolíticos, Vue foi projetado desde sua concepção para ser adotável incrementalmente. A biblioteca principal é focada exclusivamente na camada visual (view layer), sendo fácil adotar e integrar com outras bibliotecas ou projetos existentes. Por outro lado, Vue também é perfeitamente capaz de dar poder a sofisticadas Single-Page Applications quando usado em conjunto com ferramentas modernas e bibliotecas de apoio.

#### Fotos do estado atual da interface gráfica.

##### Tela de rastreamento

![](images/rastreamento.png)

##### Tela de controle

![](images/controle.png)

### Broker

Conforme dito anteriormente, o Broker é o intermediário no processo de comunicação do protocolo MQTT.

O Broker utilizado nesse projeto foi o *Mosquitto*. O *Eclipse Mosquitto* é uma implementação *open source* do protocolo MQTT versão 3.1 e 3.1.1. Ele é leve e consome poucos recursos, podendo ser usado em hardwares com baixo poder computacional.

#### Publishers
Os *publishers* nesse projeto serão
- ESP32: Dados de sensores, mensagens de confirmação para o Back-end.
- Back-end: Dados para comando dos movimentos da estrutura mecânica.


#### Subscribers
Os *Subscribers* nesse projeto serão
- ESP32: Recebe do back-end dados referentes aos movimentos a serem realizados pela estrutura mecânica.
- Back-end: Recebe dados dos Sensores.

#### Tópicos definidos
Os tópicos definidos foram:

- sensor/“tipo_de_sensor”
Aqui as mensagens com informações relacionadas a sensores são postadas.

- movement/up_down/base
Este tópico é utilizado somente para subir e descer a base da antena.

- movement/up_down/expansion
Este tópico é utilizado somente para subir e descer o braço da antena utilizando o compressor.

- movement/axis/“tipo_de_movimento”
Nesse tópico são enviados dados que indicam quais os movimentos que devem ser realizados pelo braço.

- movement/axis/“feedback”
Assim que for realizado o movimento pelo braço, retorna-se um feedback indicando qual movimento foi realizado.

- status/“tipo_de_status”
Representa alterações no status do sistema. Retorna informações como, por exemplo, qual elemento se conectou ao sistema.



#### Padronização das Mensagens
Para os tópicos citados foram definidos padrões de mensagens, a fim de padronizar a comunicação entre as diferentes partes do sistema.

* movement/up_down/base
A mensagem enviada é uma string terminando com ‘\0’. As possíveis strings a serem utilizadas são:
- “UP”: Levanta a base da antena
- “DOWN”: Desce a base da antena
- “STOP”: Para de levantar/descer a base da antena.

* movement/up_down/expansion
A mensagem enviada é uma string terminando com ‘\0’. As possíveis strings a serem utilizadas são:
- “EXPAND”: Levanta o braço da antena
- “CONTRACT”: Desce o braço da antena.
- “STOP_EXPANSION”: Para de levantar/descer o braço da antena.

* movement/axis/“tipo_de_movimento”
A mensagem enviada é uma string contendo as seguintes informações separadas por vírgulas e terminando com ‘\0’:
- Id do movimento
-  ngulo do eixo 1
-  ngulo do eixo 2
-  ngulo do eixo 3
- Velocidade de movimento

* movement/axis/“feedback”
A mensagem enviada é uma string contendo somente a:
- Id do movimento
Isso é suficiente para saber qual movimento foi realizado.


### ESP32

Na ESP32 o código pode ser separado em duas funcionalidades:
- Comunicação com o restante do sistema
- Execução de movimento dos motores

A parte de software se preocupou com a comunicação da ESP32 com o broker MQTT.

A biblioteca utilizadas para possibilitar a comunicação MQTT foi a PubSubClient.h.


## Docker
Para configurar os ambientes dos diferentes subsistemas foi utilizada a tecnologia Docker.

