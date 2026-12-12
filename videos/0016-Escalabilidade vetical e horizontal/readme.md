# System Design --- Aula 03: Escalabilidade (Scalability)

Este material acompanha a terceira aula da série de System Design e
Arquitetura de Software do canal Backstage Tech.

Nesta aula, estudamos como projetar aplicações capazes de acompanhar o
crescimento da demanda, distribuindo o processamento entre múltiplas
instâncias e organizando os dados para evitar gargalos.

🎬 **Assista à aula no YouTube:**\
https://youtu.be/gTFY0pQR3BQ

------------------------------------------------------------------------

## 🎯 Objetivo da aula

Compreender os principais conceitos e estratégias de escalabilidade
utilizados em arquiteturas modernas, entendendo como cada abordagem
funciona, quando pode ser aplicada e quais desafios ela introduz.

Ao longo da aula, utilizamos o exemplo de um e-commerce para demonstrar
como uma aplicação pode evoluir de uma infraestrutura simples para uma
arquitetura distribuída e escalável.

## 📚 Conteúdo abordado

### 1. O que é escalabilidade?

-   Conceito de Scalability.
-   Crescimento do número de usuários e de requisições simultâneas.
-   Aumento do volume de dados e das operações no banco de dados.
-   Diferença entre Performance e Scalability.
-   Identificação de gargalos em uma aplicação.

### 2. Vertical Scaling vs. Horizontal Scaling

  -----------------------------------------------------------------------
  Estratégia              Como funciona           Características
  ----------------------- ----------------------- -----------------------
  Vertical Scaling (Scale Aumenta os recursos de  Mais simples de
  Up)                     uma máquina existente,  implementar, mas
                          como CPU e memória.     limitado pela
                                                  capacidade máxima da
                                                  máquina.

  Horizontal Scaling      Adiciona novas          Permite expandir a
  (Scale Out)             instâncias ou           capacidade e criar
                          servidores para         redundância, mas exige
                          distribuir o            uma arquitetura
                          processamento.          preparada para
                                                  múltiplas instâncias.
  -----------------------------------------------------------------------

Principais pontos:

-   Scale Up: aumentar a capacidade de um servidor.
-   Scale Out: adicionar servidores ou instâncias.
-   Limites físicos e custos de escalabilidade vertical.
-   Distribuição de processamento e alta disponibilidade na
    escalabilidade horizontal.
-   Possibilidade de combinar as duas estratégias.

### 3. Stateful Applications vs. Stateless Applications

  -----------------------------------------------------------------------
  Conceito                            Descrição
  ----------------------------------- -----------------------------------
  Stateful Application                Mantém informações de estado
                                      localmente, por exemplo, na memória
                                      de uma instância.

  Stateless Application               Não depende de estado local
                                      persistente entre requisições. Cada
                                      requisição leva as informações
                                      necessárias ou consulta um
                                      armazenamento compartilhado.
  -----------------------------------------------------------------------

Conceitos relacionados:

-   Session Management.
-   Sticky Sessions.
-   JWT (JSON Web Token).
-   Redis como armazenamento compartilhado.
-   Independência entre as instâncias da aplicação.

Aplicações Stateless facilitam o uso de Horizontal Scaling, pois
qualquer instância disponível pode processar uma requisição sem depender
da memória de outra instância.

### 4. Replication --- Replicação de dados

Replication consiste em manter cópias dos dados em diferentes
servidores.

Em uma arquitetura comum:

-   Primary Database: recebe operações de escrita.
-   Read Replicas: podem atender operações de leitura.
-   Replication Lag: atraso entre a gravação no banco principal e a
    atualização das réplicas.

Também foram abordadas as diferenças entre:

-   Synchronous Replication.
-   Asynchronous Replication.
-   Consistência, latência e disponibilidade.

A replicação pode ajudar a distribuir a carga de leitura, mas exige
atenção ao comportamento das réplicas e aos requisitos de consistência
da aplicação.

### 5. Partitioning e Sharding

Partitioning divide grandes conjuntos de dados em partes menores. Essas
partições podem ser organizadas por data, região ou outro critério.

Sharding é uma estratégia de particionamento horizontal na qual os dados
são distribuídos entre diferentes servidores ou bancos de dados.

Estratégias de Sharding:

  -----------------------------------------------------------------------
  Estratégia                          Descrição
  ----------------------------------- -----------------------------------
  Range-Based Sharding                Distribui os registros de acordo
                                      com intervalos, como faixas de IDs
                                      ou datas.

  Hash-Based Sharding                 Utiliza uma função hash para
                                      determinar em qual shard os dados
                                      serão armazenados.

  Geographic Sharding                 Distribui os dados de acordo com a
                                      região geográfica.
  -----------------------------------------------------------------------

Outros conceitos:

-   Shard Router.
-   Distribuição dos dados entre shards.
-   Consultas que precisam acessar múltiplos shards.
-   Rebalanceamento.
-   Hotspots.

Diferença fundamental:

-   Replication cria cópias dos dados.
-   Partitioning divide os dados em partes menores.
-   Sharding distribui essas partes entre diferentes servidores ou
    bancos de dados.

### 6. Load Distribution e Load Balancing

Load Balancing é o mecanismo utilizado para distribuir requisições entre
diferentes instâncias de uma aplicação.

Algoritmos abordados:

  -----------------------------------------------------------------------
  Algoritmo                           Funcionamento
  ----------------------------------- -----------------------------------
  Round Robin                         Distribui as requisições
                                      sequencialmente entre os
                                      servidores.

  Least Connections                   Prioriza o servidor com a menor
                                      quantidade de conexões ativas.

  Weighted Round Robin                Distribui as requisições
                                      considerando pesos diferentes para
                                      cada servidor.
  -----------------------------------------------------------------------

Também foram apresentados:

-   Health Checks.
-   Identificação de instâncias indisponíveis.
-   Distribuição de tráfego.
-   Alta disponibilidade.

Tecnologias relacionadas:

-   Azure Application Gateway.
-   AWS Application Load Balancer (ALB).
-   NGINX.
-   HAProxy.
-   Kubernetes Services.

### 7. Construindo uma arquitetura escalável

Ao final da aula, reunimos os conceitos em um cenário de e-commerce:

1.  A aplicação começa com uma instância de API e um banco de dados.
2.  Novas instâncias são adicionadas para distribuir o processamento.
3.  Um Load Balancer direciona as requisições.
4.  A aplicação utiliza uma abordagem Stateless para não depender de uma
    instância específica.
5.  Read Replicas ajudam a distribuir as operações de leitura.
6.  Partitioning e Sharding podem ser avaliados quando o volume de dados
    exigir uma distribuição maior.

A evolução deve acontecer de acordo com os gargalos e requisitos reais
do sistema, evitando complexidade desnecessária.

------------------------------------------------------------------------

## 🧠 Principais conceitos aprendidos

Ao concluir esta aula, você deverá conseguir explicar:

-   O que é escalabilidade e como ela se relaciona com performance.
-   A diferença entre Vertical Scaling e Horizontal Scaling.
-   Quando uma aplicação Stateful pode apresentar desafios em ambientes
    com múltiplas instâncias.
-   Como Stateless Applications facilitam a distribuição de requisições.
-   Como funciona a replicação de bancos de dados.
-   O que é Replication Lag e como ele pode afetar as consultas.
-   A diferença entre Replication, Partitioning e Sharding.
-   Como funcionam as estratégias Range-Based, Hash-Based e Geographic
    Sharding.
-   Como um Load Balancer distribui requisições.
-   Como Round Robin, Least Connections e Weighted Round Robin
    funcionam.
-   Por que Health Checks são importantes para a disponibilidade.

## 💡 Aplicações práticas

Esses conceitos aparecem em diferentes cenários de desenvolvimento e
arquitetura de software:

-   APIs executadas em múltiplas instâncias.
-   Aplicações web com grande volume de acessos simultâneos.
-   Sistemas de e-commerce e plataformas digitais.
-   Serviços que precisam distribuir operações de leitura e escrita.
-   Bancos de dados com grandes volumes de registros.
-   Arquiteturas em nuvem e sistemas distribuídos.
-   Ambientes conteinerizados e orquestrados com Kubernetes.

## ⚖️ Decisões arquiteturais e trade-offs

Escalabilidade não significa simplesmente adicionar mais servidores ou
distribuir os dados.

Cada decisão introduz consequências que precisam ser avaliadas:

-   Horizontal Scaling aumenta a capacidade, mas exige coordenação entre
    instâncias.
-   Stateless reduz a dependência de estado local, mas pode exigir
    armazenamento compartilhado.
-   Replication distribui leituras, mas pode introduzir atraso de
    sincronização.
-   Sharding distribui os dados, mas aumenta a complexidade de consultas
    e operações.
-   Load Balancing distribui o tráfego, mas precisa considerar a saúde e
    a capacidade das instâncias.

Uma boa arquitetura é aquela que atende aos requisitos do sistema sem
adicionar complexidade desnecessária.

------------------------------------------------------------------------

## 🛠️ Tecnologias e ferramentas relacionadas

Os conceitos apresentados podem ser aplicados ou observados em
tecnologias como:

-   Microsoft Azure
-   Amazon Web Services (AWS)
-   SQL Server
-   Redis
-   NGINX
-   HAProxy
-   Kubernetes
-   ASP.NET Core

A aula aborda os conceitos de arquitetura. As tecnologias listadas são
referências relacionadas aos assuntos estudados, não uma implementação
prática completa de todas elas.

## 👥 Para quem é esta aula?

-   Desenvolvedores Backend.
-   Desenvolvedores Full Stack.
-   Software Engineers.
-   Software Architects.
-   Profissionais que desejam aprofundar conhecimentos em arquitetura de
    software.
-   Pessoas que estão estudando para entrevistas técnicas de System
    Design.

## 📺 Série: System Design e Arquitetura de Software

Esta aula faz parte da série do Backstage Tech dedicada aos fundamentos
de System Design.

O objetivo da série é apresentar conceitos essenciais de arquitetura de
software, comunicação entre sistemas, escalabilidade e construção de
aplicações distribuídas.

Confira o canal para acompanhar as próximas aulas:

[Backstage Tech --- YouTube](https://www.youtube.com/@BackstageTech)

## 🔗 Links

-   Vídeo desta aula: https://youtu.be/gTFY0pQR3BQ
-   Canal Backstage Tech: https://www.youtube.com/@BackstageTech

## 🤝 Compartilhe conhecimento

Se este material ajudou nos seus estudos, compartilhe o vídeo e o
repositório com outros desenvolvedores.

Conhecimento técnico cresce quando é compartilhado.

------------------------------------------------------------------------

Backstage Tech --- Tecnologia, desenvolvimento de software e arquitetura
na prática.
