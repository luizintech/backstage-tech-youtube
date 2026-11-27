# Git Stash: como guardar alterações sem fazer commit

Tutorial prático sobre o Git Stash, um recurso do Git que permite guardar temporariamente alterações no diretório de trabalho sem criar um commit. O objetivo é mostrar como interromper uma tarefa, realizar outra atividade e recuperar as modificações posteriormente.

> Vídeo do YouTube: **[ASSISTA AO VÍDEO](COLE_AQUI_O_LINK_DO_VIDEO)**

## Sobre o conteúdo

Imagine que você está desenvolvendo uma funcionalidade e já modificou alguns arquivos. Antes de terminar, surge uma necessidade urgente: mudar de branch para corrigir um bug ou investigar outro problema.

Em vez de criar um commit incompleto ou copiar os arquivos manualmente, você pode utilizar o `git stash` para guardar temporariamente as alterações e deixar o diretório de trabalho limpo.

Neste tutorial, demonstro esse fluxo no terminal e explico como consultar, recuperar e remover alterações armazenadas.

## O que você vai aprender

- O que é Git Stash e quando utilizar.
- Como verificar alterações com `git status`.
- Como guardar alterações com `git stash`.
- Como adicionar uma descrição ao Stash.
- Como listar os Stashes armazenados.
- Como recuperar alterações com `git stash apply`.
- Como recuperar e remover um Stash com `git stash pop`.
- Como remover um Stash específico com `git stash drop`.

## Comandos apresentados

| Comando | O que faz |
|---|---|
| `git status` | Mostra o estado do diretório de trabalho e da área de preparação. |
| `git stash` | Guarda temporariamente alterações rastreadas e limpa o diretório de trabalho. |
| `git stash push -m "Descrição"` | Guarda as alterações com uma mensagem para facilitar a identificação. |
| `git stash list` | Lista os Stashes armazenados. |
| `git stash apply` | Aplica o Stash mais recente sem removê-lo da lista. |
| `git stash apply stash@{1}` | Aplica um Stash específico sem removê-lo da lista. |
| `git stash pop` | Aplica o Stash e, se a aplicação for concluída com sucesso, remove-o da lista. |
| `git stash drop stash@{0}` | Remove um Stash específico sem aplicá-lo. |

> Observação: os exemplos de índice, como `stash@{0}` e `stash@{1}`, dependem dos Stashes existentes no repositório. O índice `0` normalmente identifica o Stash mais recente.

## Fluxo demonstrado

1. Verificar as modificações com `git status`.
2. Guardar as alterações com `git stash`.
3. Fazer novas modificações e guardar outro Stash com uma descrição.
4. Consultar os itens armazenados com `git stash list`.
5. Recuperar alterações com `git stash apply`.
6. Comparar o comportamento de `apply` e `pop`.
7. Remover um Stash com `git stash drop`.

## Diferença entre `apply` e `pop`

- `git stash apply`: aplica as alterações, mas mantém o Stash armazenado na lista.
- `git stash pop`: aplica as alterações e remove o Stash da lista quando a aplicação é concluída com sucesso.

Essa diferença é importante quando você deseja manter o Stash disponível para reutilização ou removê-lo depois de recuperar o trabalho.

## Transcrição

A transcrição revisada está disponível em um arquivo separado:

[**Ler a transcrição completa do vídeo**](TRANSCRICAO.md)

## Para quem é este tutorial

- Desenvolvedores que estão começando a utilizar Git.
- Profissionais que trabalham com várias branches.
- Pessoas que precisam alternar entre tarefas durante o desenvolvimento.
- Desenvolvedores que desejam conhecer melhor os recursos do Git.

## Sobre o canal

Este conteúdo faz parte dos tutoriais do **Backstage Tech**, com dicas práticas sobre Git, programação, desenvolvimento de software, ferramentas para desenvolvedores e tecnologia.

- YouTube: [ADICIONE_AQUI_O_LINK_DO_CANAL](COLE_AQUI_O_LINK_DO_CANAL)
- Site: [ADICIONE_AQUI_O_LINK_DO_SITE](COLE_AQUI_O_LINK_DO_SITE)

---

Se este material foi útil, considere assistir ao vídeo, deixar seu comentário e compartilhar com outros desenvolvedores.
