# Ansible para Iniciantes: Automatizando a Configuração de Servidores

Vídeo da série de conteúdos sobre DevOps, Linux e automação de infraestrutura do Backstage Tech, apresentando o Ansible e sua utilização para automatizar tarefas administrativas e configurações de servidores.

O objetivo é demonstrar como o Ansible permite gerenciar múltiplos servidores de maneira centralizada, reduzindo tarefas manuais, padronizando ambientes e simplificando a administração de infraestrutura.

> Vídeo do YouTube: [ASSISTA AO SHORTS](https://youtube.com/shorts/o4zp3BPmki0)

## Sobre o conteúdo

Imagine precisar configurar dez ou mais servidores Linux, instalando pacotes, configurando serviços, criando usuários e garantindo que todas as máquinas tenham exatamente a mesma configuração.

Executar essas tarefas manualmente pode consumir muito tempo e aumentar as chances de erros e inconsistências.

Nesta apresentação, conhecemos o Ansible, uma ferramenta open source de automação de infraestrutura que permite administrar e configurar múltiplos servidores a partir de uma única máquina.

O conteúdo apresenta os principais conceitos da ferramenta, sua arquitetura de funcionamento e como ela utiliza arquivos YAML chamados Playbooks para automatizar tarefas.

## O que você vai aprender

- O que é Ansible e para que serve.
- Como funciona a automação de infraestrutura.
- Como administrar múltiplos servidores de maneira centralizada.
- O que é Control Node e qual sua responsabilidade.
- O que são Managed Nodes.
- Para que serve o Ansible Inventory.
- O que são Playbooks e como utilizam YAML.
- Como o Ansible utiliza SSH para administrar servidores Linux.
- Como automatizar a instalação e configuração de serviços.
- O que significa idempotência no Ansible.
- Como o Ansible pode ser utilizado em ambientes DevOps.
- Como Ansible, Terraform e pipelines de CI/CD podem fazer parte de uma estratégia de automação.

## O que é Ansible?

Ansible é uma ferramenta open source de automação de infraestrutura, utilizada para configuração de servidores, gerenciamento de sistemas, implantação de aplicações e execução de tarefas administrativas.

Desenvolvida originalmente por Michael DeHaan e atualmente mantida pela Red Hat, a ferramenta permite automatizar operações em diferentes máquinas utilizando uma estrutura centralizada.

Uma das suas principais características é a arquitetura agentless, que em ambientes Linux normalmente utiliza SSH para comunicação com os servidores gerenciados, sem exigir a instalação de agentes adicionais nessas máquinas.

## Arquitetura do Ansible

A arquitetura básica do Ansible utiliza três componentes fundamentais:

| Componente | Descrição |
|---|---|
| Control Node | Máquina onde o Ansible está instalado e de onde as automações são executadas. |
| Managed Nodes | Servidores e máquinas que serão administrados pelo Ansible. |
| Inventory | Arquivo responsável por identificar, organizar e agrupar os servidores gerenciados. |

Essa arquitetura permite centralizar a administração de diversos servidores e executar tarefas de maneira padronizada.

## Playbooks: automatizando tarefas

Os Playbooks são arquivos escritos em YAML que descrevem as tarefas que o Ansible deverá executar.

Por meio deles, podemos definir sequências de operações para configurar servidores, instalar pacotes, gerenciar serviços e manter ambientes padronizados.

### Exemplo de utilização

Imagine um cenário em que precisamos configurar três servidores Linux com o servidor web Nginx.

Com Ansible, podemos criar um Playbook responsável por:

- Atualizar os pacotes do sistema.
- Instalar o Nginx.
- Configurar os serviços necessários.
- Garantir que o Nginx esteja em execução.

A partir do Control Node, podemos executar esse Playbook nos servidores definidos no Inventory.

Assim, uma única automação pode configurar várias máquinas sem precisar repetir manualmente os mesmos procedimentos.

## Idempotência no Ansible

Um dos conceitos importantes da ferramenta é a idempotência.

Isso significa que, utilizando módulos adequados, podemos executar uma automação várias vezes sem provocar alterações desnecessárias quando o ambiente já está no estado desejado.

Por exemplo, se um Playbook determina que o Nginx deve estar instalado e em execução, uma nova execução não precisa reinstalar o pacote ou reiniciar o serviço desnecessariamente quando tudo já está configurado corretamente.

Esse comportamento ajuda a manter a consistência dos ambientes e torna as automações mais previsíveis.

## Aplicações do Ansible em DevOps

O Ansible pode ser utilizado em diferentes cenários de automação e administração de infraestrutura.

Entre suas principais aplicações estão:

- Configuração automatizada de servidores Linux.
- Instalação e gerenciamento de serviços.
- Padronização de ambientes.
- Provisionamento e configuração de infraestrutura.
- Implantação automatizada de aplicações.
- Gerenciamento de múltiplos servidores.
- Integração com pipelines de CI/CD.
- Automação de tarefas em ambientes Cloud Computing.

Também pode trabalhar em conjunto com ferramentas como Terraform, complementando processos de provisionamento e configuração de infraestrutura.

## Tecnologias e conceitos relacionados

| Tecnologia / Conceito | Descrição |
|---|---|
| Ansible | Ferramenta de automação de infraestrutura e gerenciamento de configurações. |
| Linux | Sistema operacional amplamente utilizado nos ambientes administrados pelo Ansible. |
| SSH | Protocolo utilizado para comunicação remota com servidores Linux. |
| YAML | Formato utilizado para escrever Playbooks e definir configurações. |
| Inventory | Estrutura que organiza os servidores gerenciados. |
| Playbooks | Arquivos que descrevem as tarefas de automação. |
| DevOps | Cultura e conjunto de práticas que aproximam desenvolvimento e operações. |
| Terraform | Ferramenta de infraestrutura como código que pode complementar o Ansible. |
| CI/CD | Práticas de integração e entrega contínuas que podem incorporar automações com Ansible. |

## Para quem é este conteúdo

- Desenvolvedores interessados em DevOps.
- Administradores de sistemas Linux.
- Profissionais de infraestrutura.
- Engenheiros DevOps.
- Estudantes de tecnologia.
- Profissionais interessados em automação de servidores.
- Pessoas que desejam conhecer ferramentas de Infrastructure as Code.

## Artigo complementar

Para aprofundar os conceitos apresentados neste vídeo, confira também nosso artigo completo:

[Ansible para iniciantes: automatizando a configuração de servidores](https://luizintech.com.br/ansible-para-iniciantes-automatizando-a-configuracao-de-servidores?ref=github)

No artigo, você encontra uma introdução à ferramenta e seus principais conceitos, com informações para começar a explorar a automação de infraestrutura.

## Sobre a série

Este conteúdo faz parte da série de estudos sobre Ansible, DevOps e automação de infraestrutura do Backstage Tech.

A proposta é apresentar os fundamentos da ferramenta e avançar gradualmente para configurações, Playbooks, Roles e projetos práticos de automação.

## Sobre o canal

O Backstage Tech publica conteúdos e tutoriais sobre desenvolvimento de software, programação, arquitetura de sistemas, ferramentas para desenvolvedores, infraestrutura e tecnologia.

- YouTube: [Backstage Tech](https://www.youtube.com/@backstage-tech)
- Site: [Luiz InTech](https://luizintech.com.br/)

---

Se este material foi útil, assista ao vídeo, inscreva-se no canal, deixe seu comentário e compartilhe com outros profissionais de tecnologia.