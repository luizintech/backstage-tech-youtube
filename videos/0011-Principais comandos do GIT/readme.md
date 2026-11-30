# Guia Prático do Git --- Principais comandos para o dia a dia

Um guia prático para conhecer e utilizar os principais comandos do Git
no desenvolvimento de software. O vídeo apresenta comandos utilizados no
fluxo diário de trabalho, desde a configuração inicial de um repositório
até o gerenciamento de branches, sincronização com repositórios remotos
e recuperação de alterações.

> Vídeo do YouTube: **[ASSISTA AO VÍDEO](https://youtu.be/ONjrQL_9GZs)**

## Sobre o conteúdo

O Git é um sistema de controle de versão distribuído utilizado para
acompanhar alterações no código-fonte, organizar o trabalho em equipe e
manter o histórico de um projeto.

Neste vídeo do Backstage Tech, apresento os principais comandos do Git
com foco em situações comuns do desenvolvimento. A proposta é mostrar a
finalidade dos comandos e quando eles podem ser úteis no fluxo de
trabalho.

## O que você vai aprender

-   O que é Git e por que utilizar controle de versão.
-   Como configurar nome e e-mail com `git config`.
-   Como criar um repositório local com `git init`.
-   Como copiar um repositório existente com `git clone`.
-   Como verificar o estado dos arquivos com `git status`.
-   Como preparar alterações para o próximo commit com `git add`.
-   Como registrar alterações no histórico com `git commit`.
-   Como consultar o histórico de commits com `git log`.
-   Como criar, listar e alternar entre branches.
-   Como integrar alterações utilizando `git merge`.
-   Como baixar e integrar atualizações do repositório remoto com
    `git pull`.
-   Como enviar commits para o repositório remoto com `git push`.
-   Como comparar alterações com `git diff`.
-   Como descartar alterações em arquivos com `git restore`.
-   Como desfazer alterações por meio de um novo commit com
    `git revert`.
-   Como utilizar `git reset` e entender seus efeitos sobre o histórico
    e a área de staging.
-   Como guardar temporariamente alterações com `git stash`.
-   Como remover arquivos do controle de versão com `git rm`.
-   Como ignorar arquivos e diretórios utilizando `.gitignore`.
-   Como combinar esses comandos em um fluxo prático de trabalho.

## Principais comandos apresentados

  -----------------------------------------------------------------------
  Comando                             Finalidade
  ----------------------------------- -----------------------------------
  `git config`                        Configurar opções do Git, como nome
                                      e e-mail do usuário.

  `git init`                          Inicializar um novo repositório
                                      Git.

  `git clone`                         Clonar um repositório existente.

  `git status`                        Exibir o estado atual do
                                      repositório e dos arquivos.

  `git add`                           Adicionar alterações à área de
                                      staging.

  `git commit`                        Registrar as alterações preparadas
                                      no histórico.

  `git log`                           Consultar o histórico de commits.

  `git branch`                        Listar, criar ou gerenciar
                                      branches.

  `git switch`                        Alternar entre branches.

  `git merge`                         Integrar alterações de uma branch
                                      em outra.

  `git pull`                          Buscar e integrar alterações do
                                      repositório remoto.

  `git push`                          Enviar commits locais para um
                                      repositório remoto.

  `git diff`                          Comparar alterações entre arquivos,
                                      staging e commits.

  `git restore`                       Restaurar arquivos ou remover
                                      alterações ainda não commitadas.

  `git revert`                        Criar um novo commit que desfaz as
                                      alterações de outro commit.

  `git reset`                         Mover o ponteiro da branch e,
                                      conforme a opção utilizada, alterar
                                      staging e arquivos.

  `git stash`                         Guardar temporariamente alterações
                                      ainda não commitadas.

  `git rm`                            Remover arquivos do repositório e
                                      preparar essa remoção.
  -----------------------------------------------------------------------

## Entendendo as áreas de trabalho do Git

Durante o uso do Git, é importante compreender a diferença entre os
principais espaços envolvidos no controle de versão:

  -----------------------------------------------------------------------
  Área                                Descrição
  ----------------------------------- -----------------------------------
  Working Directory                   Diretório de trabalho onde os
                                      arquivos são criados e modificados.

  Staging Area                        Área intermediária que reúne as
                                      alterações selecionadas para o
                                      próximo commit.

  Repository                          Histórico em que os commits são
                                      armazenados.

  Remote Repository                   Repositório remoto utilizado para
                                      compartilhar alterações, por
                                      exemplo, no GitHub.
  -----------------------------------------------------------------------

O fluxo mais comum consiste em modificar arquivos, selecionar as
alterações com `git add` e registrá-las com `git commit`. Quando
necessário, os commits podem ser compartilhados com o repositório remoto
utilizando `git push`.

## Branches e integração de alterações

Branches permitem desenvolver funcionalidades, corrigir problemas e
experimentar mudanças sem trabalhar diretamente na branch principal.

-   `git branch` --- consultar e criar branches.
-   `git switch` --- mudar de branch.
-   `git merge` --- integrar o trabalho de outra branch.
-   `git pull` --- atualizar a branch local com alterações remotas.
-   `git push` --- publicar commits no repositório remoto.

## Desfazendo e recuperando alterações

O Git oferece diferentes comandos para lidar com mudanças e commits, mas
eles não têm o mesmo comportamento:

-   `git restore` --- restaurar arquivos e descartar alterações não
    commitadas, conforme a opção utilizada.
-   `git revert` --- desfazer um commit criando outro commit,
    preservando o histórico existente.
-   `git reset` --- reposicionar o histórico da branch e alterar staging
    e/ou arquivos, dependendo do modo utilizado.
-   `git stash` --- guardar temporariamente alterações para retomar o
    trabalho depois.

É importante entender as diferenças entre esses comandos antes de
utilizá-los, principalmente em repositórios compartilhados.

## Arquivos ignorados com .gitignore

O arquivo `.gitignore` permite informar ao Git quais arquivos e
diretórios não devem ser considerados para inclusão no controle de
versão.

Ele é útil para evitar o envio de arquivos temporários, logs, pastas de
build, configurações locais e outros conteúdos que não devem fazer parte
do repositório.

## Fluxo básico de trabalho

Um fluxo simplificado para registrar e compartilhar alterações pode
seguir estas etapas:

1.  Consultar o estado do repositório com `git status`.
2.  Modificar os arquivos do projeto.
3.  Revisar as alterações com `git diff`.
4.  Selecionar os arquivos com `git add`.
5.  Criar um commit com `git commit`.
6.  Atualizar a branch local, quando necessário, com `git pull`.
7.  Enviar os commits para o repositório remoto com `git push`.

Os comandos e a sequência podem variar conforme o fluxo adotado pelo
projeto e pela equipe.

## Para quem é este vídeo

-   Pessoas que estão começando a utilizar Git.
-   Desenvolvedores iniciantes e experientes que desejam revisar os
    comandos mais utilizados.
-   Desenvolvedores Backend e Full Stack.
-   Estudantes de programação e desenvolvimento de software.
-   Profissionais que trabalham com projetos versionados em equipe.
-   Pessoas que utilizam GitHub ou outras plataformas de hospedagem de
    repositórios.

## Sobre o canal

O **Backstage Tech** publica conteúdos e tutoriais sobre desenvolvimento
de software, programação, ferramentas para desenvolvedores, arquitetura
de sistemas e tecnologia.

-   YouTube: [Backstage Tech](https://www.youtube.com/@backstage-tech)
-   Site: [Luiz Intech](https://luizintech.com.br/)

------------------------------------------------------------------------

Se este material foi útil, **assista ao vídeo, inscreva-se no canal,
deixe seu comentário e compartilhe com outros desenvolvedores**.
