# Fundamentos de Redes para System Design

Aula introdutória sobre os principais fundamentos de redes utilizados na comunicação entre aplicações e sistemas. O objetivo é entender como os dispositivos se identificam, como os dados são transportados e como a comunicação entre clientes e servidores pode ser protegida.

> Vídeo do YouTube: **[ASSISTA AO VÍDEO](https://youtu.be/5xBjr8Z9SCI)**

## Sobre o conteúdo

Quando uma aplicação frontend realiza uma chamada para uma API, várias etapas acontecem nos bastidores: o domínio precisa ser resolvido, o destino precisa ser identificado, uma conexão pode ser estabelecida e os dados precisam ser transmitidos entre cliente e servidor.

Nesta aula da série sobre System Design e Arquitetura de Software, apresento os conceitos fundamentais que permitem compreender esse fluxo. O conteúdo aborda os protocolos de rede mais utilizados no desenvolvimento de software, com exemplos relacionados a APIs, aplicações backend, bancos de dados e arquiteturas distribuídas.

## O que você vai aprender

- O que é IP e como funciona o endereçamento de dispositivos.
- As diferenças entre IPv4 e IPv6.
- A diferença entre endereços IP públicos e privados e o papel do NAT.
- Como funciona o TCP e por que ele oferece comunicação confiável.
- O que é o TCP Three-Way Handshake: SYN, SYN-ACK e ACK.
- As diferenças entre TCP e UDP e quando cada protocolo pode ser utilizado.
- O que é DNS e como acontece a resolução de nomes de domínio.
- Para que servem os registros DNS A, AAAA, CNAME, MX e TXT.
- O que são portas de comunicação e como elas identificam serviços.
- Exemplos de portas convencionais utilizadas por HTTP, HTTPS, SSH, DNS e bancos de dados.
- O que são sockets e como permitem a comunicação entre aplicações.
- Como o TLS protege a comunicação por meio de criptografia, integridade e autenticação.
- O que é mTLS e como pode ser utilizado em arquiteturas de microserviços.
- Como funciona o modelo de requisição e resposta do HTTP.
- Para que servem os métodos HTTP GET, POST, PUT, PATCH e DELETE.
- Como interpretar os principais códigos de status HTTP.
- Qual é a diferença entre HTTP e HTTPS.
- Como esses conceitos se conectam no acesso a uma API.

## Conceitos e protocolos apresentados

| Conceito | Descrição |
|---|---|
| IP | Protocolo responsável pelo endereçamento e encaminhamento de pacotes entre dispositivos. |
| IPv4 | Versão do IP que utiliza endereços de 32 bits. |
| IPv6 | Versão do IP que utiliza endereços de 128 bits. |
| TCP | Protocolo de transporte que oferece entrega confiável e ordenada dos dados. |
| UDP | Protocolo de transporte sem garantia de entrega ou ordenação dos pacotes. |
| DNS | Sistema responsável por traduzir nomes de domínio em endereços IP. |
| Ports | Portas que identificam pontos de comunicação associados a serviços e aplicações. |
| Sockets | Abstração utilizada pelas aplicações para enviar e receber dados pela rede. |
| TLS | Protocolo que protege a comunicação por meio de criptografia, integridade e autenticação. |
| HTTP | Protocolo utilizado na comunicação entre clientes e servidores na Web. |
| HTTPS | HTTP protegido por TLS. |

## Registros DNS abordados

| Registro | Finalidade |
|---|---|
| `A` | Associa um domínio a um endereço IPv4. |
| `AAAA` | Associa um domínio a um endereço IPv6. |
| `CNAME` | Cria um alias para outro nome de domínio. |
| `MX` | Identifica os servidores responsáveis pelo recebimento de e-mails. |
| `TXT` | Armazena informações utilizadas em configurações e verificações. |

## Portas convencionais mencionadas

| Porta | Serviço |
|---:|---|
| `22` | SSH |
| `53` | DNS |
| `80` | HTTP |
| `443` | HTTPS |
| `1433` | Microsoft SQL Server |
| `3306` | MySQL |
| `5432` | PostgreSQL |
| `6379` | Redis |

As portas apresentadas são valores convencionais. A configuração real pode variar de acordo com o ambiente e com a instalação do serviço.

## Métodos HTTP apresentados

| Método | Finalidade |
|---|---|
| `GET` | Consultar informações. |
| `POST` | Enviar dados ou criar recursos. |
| `PUT` | Substituir um recurso. |
| `PATCH` | Realizar uma atualização parcial. |
| `DELETE` | Remover um recurso. |

## Códigos de status HTTP apresentados

| Código | Significado |
|---:|---|
| `200` | OK — operação concluída com sucesso. |
| `201` | Created — recurso criado. |
| `400` | Bad Request — requisição inválida. |
| `401` | Unauthorized — autenticação necessária ou inválida. |
| `403` | Forbidden — acesso proibido. |
| `404` | Not Found — recurso não encontrado. |
| `500` | Internal Server Error — erro interno no servidor. |

## TCP e UDP: principais diferenças

- TCP estabelece uma conexão antes da transmissão e oferece mecanismos de confiabilidade, controle de sequência e retransmissão.
- UDP permite enviar dados sem estabelecer previamente uma conexão e não garante entrega ou ordenação.
- TCP é comum em cenários que exigem entrega confiável, como conexões tradicionais com APIs e bancos de dados.
- UDP pode ser adequado para aplicações em tempo real, como voz, videoconferência e jogos online, nas quais a baixa latência pode ser mais importante do que retransmitir dados que ficaram desatualizados.

A escolha depende dos requisitos da aplicação e das condições da rede.

## Fluxo simplificado de uma chamada HTTPS

Ao acessar uma API utilizando um endereço como `https://api.exemplo.com`, um fluxo simplificado pode envolver:

1. DNS resolve o nome de domínio e retorna um endereço IP.
2. IP permite encaminhar os pacotes até o destino.
3. A porta identifica o serviço que receberá a comunicação — convencionalmente, a porta `443` para HTTPS.
4. O transporte e a proteção da conexão são estabelecidos. Em HTTP/1.1 e HTTP/2 sobre TLS, isso normalmente envolve TCP e TLS.
5. HTTP define a requisição enviada pelo cliente e a resposta retornada pelo servidor.

Observação: HTTP/3 utiliza QUIC sobre UDP, em vez de TCP.

## Aplicação em desenvolvimento de software

Esses fundamentos são importantes para desenvolvedores que trabalham com:

- APIs REST e aplicações ASP.NET Core.
- Comunicação entre frontend e backend.
- Bancos de dados como SQL Server, MySQL e PostgreSQL.
- Microserviços e sistemas distribuídos.
- Aplicações hospedadas em ambientes cloud.
- Configuração de portas, firewalls e infraestrutura.
- Diagnóstico de problemas de DNS, conectividade, timeout e certificados TLS.

Compreender esses conceitos ajuda a investigar problemas de comunicação e a tomar decisões mais conscientes durante o desenho de uma arquitetura.

## Para quem é esta aula

- Desenvolvedores iniciantes e experientes.
- Desenvolvedores Backend e Full Stack.
- Profissionais que trabalham com .NET e ASP.NET Core.
- Estudantes de desenvolvimento de software e Ciência da Computação.
- Pessoas que estão estudando arquitetura de software e System Design.
- Profissionais que desejam se preparar para entrevistas técnicas.

## Sobre a série

Este conteúdo faz parte da série de estudos sobre System Design e Arquitetura de Software do **Backstage Tech**.

A proposta é apresentar os conceitos utilizados na construção de sistemas modernos, escaláveis e distribuídos, partindo dos fundamentos e avançando gradualmente para temas mais complexos.

## Próxima aula

Aula 2.2 — Latência, Throughput e Bandwidth.

Vamos entender como esses conceitos influenciam o desempenho, a capacidade de processamento e a escalabilidade de aplicações.

## Sobre o canal

O **Backstage Tech** publica conteúdos e tutoriais sobre desenvolvimento de software, programação, arquitetura de sistemas, ferramentas para desenvolvedores e tecnologia.

- YouTube: [Backstage Tech](https://www.youtube.com/@backstage-tech)
- Site: [Luiz Intech](https://luizintech.com.br/)

---

Se este material foi útil, assista ao vídeo, inscreva-se no canal, deixe seu comentário e compartilhe com outros desenvolvedores.
