# Comunicação entre Serviços: REST, gRPC, GraphQL, WebSockets e Messaging

Aula da série sobre System Design e Arquitetura de Software dedicada aos
principais modelos e tecnologias utilizados na comunicação entre
serviços. O objetivo é compreender como aplicações e microsserviços
trocam informações, as diferenças entre comunicação síncrona e
assíncrona e quando utilizar cada abordagem.

> Vídeo do YouTube: [ASSISTA AO VÍDEO](https://youtu.be/fWbbbGCh2Fw)

## Sobre o conteúdo

Em uma arquitetura distribuída, diferentes serviços precisam colaborar
para executar operações de negócio. Em um e-commerce, por exemplo, os
serviços de pedidos, produtos, pagamentos, estoque e notificações
precisam trocar informações durante o processamento de uma compra.

Nesta aula, apresento cinco abordagens utilizadas em aplicações
modernas: REST, gRPC, GraphQL, WebSockets e Messaging. O conteúdo
explica como cada uma funciona, suas características, vantagens,
limitações e cenários de utilização.

## O que você vai aprender

-   A diferença entre comunicação síncrona e assíncrona.
-   Como funciona o modelo de requisição e resposta.
-   Como serviços podem trocar mensagens e processar eventos de forma
    independente.
-   O que é REST e como APIs REST utilizam recursos, URLs e métodos
    HTTP.
-   Como funcionam GET, POST, PUT, PATCH e DELETE em APIs REST.
-   O que é gRPC e como funciona o modelo de chamadas de procedimentos
    remotos.
-   Para que servem Protocol Buffers e os contratos definidos em
    arquivos `.proto`.
-   Como o gRPC utiliza HTTP/2 e oferece diferentes modelos de
    streaming.
-   O que é GraphQL e como o consumidor solicita somente os campos de
    que precisa.
-   As diferenças entre Query, Mutation e Subscription.
-   O que são over-fetching e under-fetching.
-   Como funcionam os WebSockets e as conexões persistentes e
    bidirecionais.
-   Em quais cenários WebSockets são utilizados, como chats, jogos e
    dashboards em tempo real.
-   O que é Messaging e como funciona a comunicação baseada em
    mensagens.
-   O papel de Producers, Consumers e Message Brokers.
-   As diferenças entre Queue e Topic.
-   Como eventos, como `OrderCreated`, podem integrar diferentes
    serviços.
-   O conceito de consistência eventual em arquiteturas distribuídas.
-   Como escolher entre REST, gRPC, GraphQL, WebSockets e Messaging.
-   Como combinar diferentes tecnologias em uma mesma arquitetura.
-   O papel de Service Discovery, API Gateway, Circuit Breaker, Retry e
    Distributed Tracing.

## Modelos de comunicação apresentados

  -----------------------------------------------------------------------
  Modelo                              Descrição
  ----------------------------------- -----------------------------------
  Comunicação síncrona                Um serviço envia uma solicitação e
                                      aguarda a resposta do serviço
                                      chamado antes de continuar
                                      determinada operação.

  Comunicação assíncrona              Um serviço envia uma mensagem ou
                                      publica um evento, permitindo que o
                                      processamento aconteça de forma
                                      independente.
  -----------------------------------------------------------------------

## Tecnologias de comunicação abordadas

  -----------------------------------------------------------------------
  Tecnologia                          Descrição
  ----------------------------------- -----------------------------------
  REST                                Estilo arquitetural para APIs que
                                      utiliza HTTP, recursos
                                      identificados por URLs e métodos
                                      HTTP.

  gRPC                                Framework de chamadas de
                                      procedimentos remotos que utiliza
                                      contratos e Protocol Buffers para
                                      comunicação eficiente entre
                                      serviços.

  GraphQL                             Linguagem de consulta para APIs que
                                      permite ao consumidor especificar
                                      os campos que deseja receber.

  WebSockets                          Tecnologia que estabelece uma
                                      conexão persistente e bidirecional
                                      entre cliente e servidor,
                                      permitindo troca de mensagens em
                                      tempo real.

  Messaging                           Modelo de comunicação assíncrona no
                                      qual serviços trocam mensagens por
                                      meio de intermediários, como
                                      Message Brokers.
  -----------------------------------------------------------------------

## REST: conceitos apresentados

  -----------------------------------------------------------------------
  Conceito                            Descrição
  ----------------------------------- -----------------------------------
  Recursos                            Elementos da API identificados por
                                      URLs.

  GET                                 Consulta informações ou recursos.

  POST                                Envia dados ou cria recursos.

  PUT                                 Substitui um recurso.

  PATCH                               Realiza uma atualização parcial.

  DELETE                              Remove um recurso.

  JSON                                Formato de dados frequentemente
                                      utilizado nas requisições e
                                      respostas de APIs REST.

  Over-fetching                       Situação em que a API retorna mais
                                      dados do que o consumidor precisa.
  -----------------------------------------------------------------------

## gRPC: conceitos apresentados

  -----------------------------------------------------------------------
  Conceito                            Descrição
  ----------------------------------- -----------------------------------
  RPC                                 Modelo em que um serviço invoca uma
                                      operação disponibilizada
                                      remotamente por outro serviço.

  Protocol Buffers                    Mecanismo de serialização binária
                                      utilizado pelo gRPC para
                                      representar dados de forma
                                      compacta.

  `.proto`                            Arquivo utilizado para definir
                                      serviços, operações, parâmetros e
                                      estruturas de dados.

  HTTP/2                              Protocolo de transporte utilizado
                                      pelo gRPC, com recursos como
                                      multiplexação de chamadas.

  Unary RPC                           Uma requisição do cliente e uma
                                      resposta do servidor.

  Server Streaming                    Uma requisição do cliente e várias
                                      mensagens enviadas pelo servidor.

  Client Streaming                    Várias mensagens enviadas pelo
                                      cliente e uma resposta do servidor.

  Bidirectional Streaming             Cliente e servidor trocam várias
                                      mensagens de forma independente na
                                      mesma comunicação.

  gRPC-Web                            Alternativa para permitir o consumo
                                      de serviços gRPC por aplicações
                                      executadas em navegadores.
  -----------------------------------------------------------------------

## GraphQL: operações apresentadas

  -----------------------------------------------------------------------
  Operação                            Finalidade
  ----------------------------------- -----------------------------------
  `Query`                             Consultar informações.

  `Mutation`                          Criar, atualizar ou excluir
                                      informações.

  `Subscription`                      Receber atualizações quando
                                      determinados eventos acontecem.
  -----------------------------------------------------------------------

Também são apresentados os conceitos de over-fetching e under-fetching,
além do problema conhecido como N+1, que pode provocar consultas
adicionais ao buscar dados relacionados.

## WebSockets: características e cenários

WebSockets permitem manter uma conexão aberta entre cliente e servidor
para troca contínua de mensagens. Os dois lados podem enviar informações
sem iniciar uma nova requisição para cada mensagem.

Exemplos de utilização:

-   Aplicações de chat e mensagens instantâneas.
-   Jogos multiplayer.
-   Dashboards com atualizações em tempo real.
-   Sistemas de notificações.
-   Aplicações colaborativas.

A aula também destaca desafios relacionados ao gerenciamento de conexões
abertas, reconexões e distribuição de mensagens quando a aplicação
possui várias instâncias.

## Messaging: componentes e conceitos apresentados

  -----------------------------------------------------------------------
  Conceito                            Descrição
  ----------------------------------- -----------------------------------
  Producer                            Serviço responsável por produzir e
                                      publicar mensagens ou eventos.

  Consumer                            Serviço responsável por receber e
                                      processar mensagens.

  Message Broker                      Intermediário que recebe, armazena,
                                      encaminha ou distribui mensagens.

  Queue                               Fila utilizada para armazenar
                                      mensagens que serão processadas
                                      pelos consumidores.

  Topic                               Canal utilizado para distribuir
                                      mensagens ou eventos aos
                                      consumidores interessados.

  Event                               Informação sobre algo que aconteceu
                                      no sistema, como a criação de um
                                      pedido.

  Consistência eventual               Modelo em que diferentes partes do
                                      sistema podem apresentar estados
                                      temporariamente distintos,
                                      convergindo após o processamento
                                      das atualizações.
  -----------------------------------------------------------------------

### Tecnologias de mensageria mencionadas

-   RabbitMQ
-   Apache Kafka
-   Azure Service Bus
-   Amazon SQS

### Exemplo: evento OrderCreated

Em um cenário de e-commerce, quando um pedido é criado, o serviço de
pedidos pode publicar o evento `OrderCreated` em um Message Broker.

Outros serviços podem consumir esse evento e executar suas
responsabilidades de forma independente:

-   Pagamentos inicia o processamento financeiro.
-   Estoque atualiza a quantidade disponível.
-   Notificações envia uma comunicação ao cliente.

Esse modelo reduz o acoplamento entre os serviços, mas exige atenção a
mensagens duplicadas, falhas de processamento, ordenação e
reprocessamento.

## Comparação das tecnologias

  -----------------------------------------------------------------------
  Tecnologia              Modelo ou               Cenários de utilização
                          característica          
                          principal               
  ----------------------- ----------------------- -----------------------
  REST                    APIs baseadas em HTTP e APIs públicas,
                          recursos                integrações e operações
                                                  tradicionais de CRUD.

  gRPC                    Chamadas remotas com    Comunicação interna
                          contratos e Protocol    entre serviços e
                          Buffers                 cenários que exigem
                                                  eficiência e baixa
                                                  latência.

  GraphQL                 Consultas flexíveis     Interfaces complexas e
                          definidas pelo          aplicações com
                          consumidor              diferentes necessidades
                                                  de consulta.

  WebSockets              Conexão persistente e   Chats, jogos,
                          bidirecional            dashboards e
                                                  atualizações em tempo
                                                  real.

  Messaging               Comunicação assíncrona  Processos em segundo
                          por mensagens e eventos plano, integração
                                                  desacoplada e
                                                  processamento
                                                  distribuído.
  -----------------------------------------------------------------------

A escolha depende dos requisitos funcionais e não funcionais do sistema,
incluindo desempenho, latência, volume de dados, disponibilidade,
escalabilidade e complexidade operacional. As tecnologias também podem
ser combinadas em uma mesma arquitetura, desde que cada uma tenha uma
responsabilidade bem definida.

## Conceitos complementares apresentados

  -----------------------------------------------------------------------
  Conceito                            Descrição
  ----------------------------------- -----------------------------------
  Service Discovery                   Mecanismo para localizar
                                      dinamicamente instâncias
                                      disponíveis de serviços em uma
                                      arquitetura distribuída.

  API Gateway                         Ponto de entrada para APIs, podendo
                                      centralizar roteamento,
                                      autenticação, autorização e
                                      controle de requisições.

  Circuit Breaker                     Padrão que interrompe
                                      temporariamente chamadas para um
                                      serviço que apresenta falhas
                                      recorrentes, ajudando a evitar
                                      falhas em cascata.

  Retry                               Estratégia que permite tentar
                                      novamente uma operação após uma
                                      falha temporária. Deve ser
                                      utilizada com limites e atenção à
                                      idempotência.

  Distributed Tracing                 Técnica para acompanhar uma
                                      operação enquanto ela percorre
                                      diferentes serviços de uma
                                      arquitetura distribuída.

  OpenTelemetry                       Conjunto de padrões e ferramentas
                                      para instrumentar aplicações e
                                      coletar dados de observabilidade,
                                      como traces, métricas e logs.
  -----------------------------------------------------------------------

## Aplicação em desenvolvimento de software

Os conceitos desta aula são importantes para desenvolvedores que
trabalham com:

-   APIs REST e aplicações backend.
-   Comunicação entre frontend e backend.
-   Arquiteturas de microsserviços.
-   Sistemas distribuídos e orientados a eventos.
-   Integrações entre aplicações e serviços.
-   Processamento assíncrono e sistemas de mensageria.
-   Aplicações que precisam transmitir atualizações em tempo real.
-   Sistemas hospedados em ambientes cloud.
-   Diagnóstico de problemas de latência, disponibilidade e comunicação
    entre serviços.

Compreender as características de cada modelo ajuda a escolher soluções
adequadas e a evitar complexidade desnecessária durante o desenho de uma
arquitetura.

## Para quem é esta aula

-   Desenvolvedores iniciantes e experientes.
-   Desenvolvedores Backend e Full Stack.
-   Profissionais que trabalham com APIs e microsserviços.
-   Estudantes de desenvolvimento de software e Ciência da Computação.
-   Pessoas que estão estudando arquitetura de software e System Design.
-   Profissionais que desejam se preparar para entrevistas técnicas.

## Sobre a série

Este conteúdo faz parte da série de estudos sobre System Design e
Arquitetura de Software do **Backstage Tech**.

A proposta é apresentar os conceitos utilizados na construção de
sistemas modernos, escaláveis e distribuídos, partindo dos fundamentos e
avançando gradualmente para temas mais complexos.

## Sobre o canal

O **Backstage Tech** publica conteúdos e tutoriais sobre desenvolvimento
de software, programação, arquitetura de sistemas, ferramentas para
desenvolvedores e tecnologia.

-   YouTube: [Backstage Tech](https://www.youtube.com/@backstage-tech)
-   Site: [Luiz Intech](https://luizintech.com.br/)

------------------------------------------------------------------------

Se este material foi útil, assista ao vídeo, inscreva-se no canal, deixe
seu comentário e compartilhe com outros desenvolvedores.
