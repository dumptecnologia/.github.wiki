## Introdução

...
<br><br>

## Fluxo

> É recomendado ler o artigo sobre [Git Flow](https://www.bitbull.it/en/blog/how-git-flow-works/) para total coompreensão dos padrões aplicados.

Nosso fluxo sempre começa da branch ``main``, ela se refere ao código que está em produção.

A partir da branch `main` temos a branch de homologação ou QA, aqui chamada de `homolog`. É da branch de homologação que saem as releases e versões novas do projeto. É da branch de `homolog` que os colaboradores criam suas ramificações de trabalho que, após concluídas, são mergeadas novamente na `homolog` para que então, na janela de deploy, seja criada a release e mergeada na `main`, onde o código irá entrar em produção.

Branches de correções que têm prefixado `fixe` são criadas a partir da `main` e mergeadas tanto na `main` quanto na `homolog` seguindo as práticas de versionamento semântico.

O seguinte diagrama exemplifica esse fluxo de branchs nos projetos.

```mermaid
%%{init: { 'logLevel': 'debug', 'gitGraph': {'showCommitLabel': false}} }%%

gitGraph
    commit
    branch fixe
    branch homolog
    checkout homolog
    commit
    branch feat-189
    commit
    checkout homolog
    commit
    branch feat-394
    commit
    checkout homolog
    merge feat-394
    checkout feat-189
    commit id: "add"
    checkout fixe
    commit
    checkout main
    merge fixe
    checkout homolog
    merge feat-189
    merge fixe
    checkout main
    merge homolog
    commit
    commit
```

<br><br>

## Versionamento Semântico

> É recomendado ler o artigo sobre [Versionamento Semântico](https://semver.org/lang/pt-BR/) para total coompreensão dos padrões aplicados.

O [versionamento Semântico](https://semver.org/lang/pt-BR/) é uma técnica de versionamento de software que segue uma estrutura de três números (MAJOR.MINOR.PATCH). Cada um desses números tem um significado específico, conforme as alterações realizadas no código.

MAJOR: é a primeira parte do número de versão e indica mudanças significativas no código, que podem afetar a compatibilidade com versões anteriores.

MINOR: a segunda parte do número de versão indica adição de novas funcionalidades ao código, mantendo a compatibilidade com versões anteriores.

PATCH: a terceira parte do número de versão indica correções de bugs e outras pequenas alterações no código, sem afetar a compatibilidade com versões anteriores.

Na Dump, atualizamos a versão MINOR sempre que uma nova release sobe de `homolog` para `main`. Já para casos de correções de bugs em produção, sempre que subimos da branch `fixe` para `main` atualizamos a versão PATCH. Isso nos permite manter o controle e organização das versões do projeto, facilitando identificar e corrigir possíveis problemas.

Versoões MAJOR são somente atualizadas em lançamentos solidos de projetos em produção ou troca de framework onde a compatibilidade com verões mais antigas é perdida.

O seguinte diagrama exemplifica esse fluxo de versionamento nos projetos.

```mermaid
%%{init: { 'logLevel': 'debug', 'gitGraph': {'showCommitLabel': false}} }%%

gitGraph
    commit tag: "release 0.0"
    branch fixe
    branch homolog
    checkout homolog
    commit
    branch feat-456
    commit
    checkout homolog
    commit
    branch refactor-423
    commit
    checkout homolog
    merge refactor-423
    checkout feat-456
    commit id: "add"
    checkout fixe
    commit
    checkout main
    merge fixe tag: "release 0.0.1"
    checkout homolog
    merge feat-456
    merge fixe
    checkout main
    merge homolog tag: "release 0.1"
    checkout homolog
    commit
    commit
    branch feat-321
    commit
    commit
    commit
    checkout homolog
    merge feat-321
    commit
    commit
    commit
    checkout main
    merge homolog tag: "release 0.2"
    commit
    commit
```

<br><br>

## Convenção de Projeto

...

### Padrões de Repositorio

...

### Padrões de Branch's

...

### Padrões de Commits

> É recomendado ler o artigo original do [Conventional Commits](https://www.conventionalcommits.org/pt-br/) para total coompreensão.

Conforme a documentação do [Conventional Commits](https://www.conventionalcommits.org/pt-br/), Commits Semânticos são uma convenção simples para ser utilizada nas mensagens de commit. Essa convenção define um conjunto de regras para criar um histórico de commit explícito, facilitando a criação de ferramentas automatizadas.

Esses commits auxiliarão você e sua equipe a entenderem de forma facilitada quais alterações foram realizadas no trecho de código que foi commitado. Isso é feito atraves de palavras-chave que vão informar a categoria ou tipo daquele commit, por exemplo.

A mensagem do commit deve ser estruturada da seguinte forma:

```text
<tipo>[escopo opcional]: <descrição>

[corpo opcional]

[rodapé(s) opcional(is)]
```

Abaixo uma tabela dos tipos prefixados que a Dump usa, eles informam a intenção do seu commit.

| Tipo       | Descrição                                                                                                                                                                                                                                                                                         |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `feat`     | Usado quando um commit adiciona um novo recurso ou biblioteca. (se relaciona com o *MINOR* do versionamento semântico).                                                                                                                                                                           |
| `fix`      | Commits do tipo fix indicam que seu trecho de código commitado está **solucionando um problema** (bug fix), (se relaciona com o PATCH do versionamento semântico).                                                                                                                                |
| `docs`     | Commits do tipo docs indicam que houve **mudanças na documentação**, como, por exemplo, no Readme do seu repositório. (Não inclui alterações em código).                                                                                                                                          |
| `test`     | Commits do tipo test são utilizados quando são realizadas **alterações em testes**, seja criando, alterando ou excluindo testes unitários. (Não inclui alterações em código)                                                                                                                      |
| `build`    | Commits do tipo build são utilizados quando são realizadas modificações em **arquivos de build e dependências**.                                                                                                                                                                                  |
| `refactor` | Commits do tipo refactor referem-se a mudanças devido a **refatorações que não alterem sua funcionalidade**, como por exemplo, uma alteração no formato como é processada determinada parte da tela, mas que manteve a mesma funcionalidade, ou melhorias de performance devido a um code review. |
| `ci`       | Commits do tipo ci indicam mudanças relacionadas a **integração contínua** (*continuous integration*).                                                                                                                                                                                            |
| `revert`   |                                                                                                                                                                                                                                                                                                   |

#### Recomendações

- Adicione um título consistente com o título do conteúdo;
- Recomendamos que na primeira linha deve ter no máximo 4 palavras;
- Para descrever com detalhes, usar a descrição do commit;
- Um link precisa ser adicionado em sua forma mais autêntica, ou seja: sem encurtadores de link e links afiliados;

#### Exemplos

- docs: update fluxogram
- fix: loop schedule deleted files
- feat: new page login
- ci: update dockerfile
- refactor: add arrow functions
- test: add profile tests

### Padrões de Pull Request

...
