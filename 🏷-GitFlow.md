## Introdução

...

## Git

...

## Branch's

...

## Convenção de Projeto

...

## Padrões de Projeto

...

### Padrões de Commits

> É recomendado ler o artigo original do [Conventional Commits](https://www.conventionalcommits.org/pt-br/) para total
> coompreensão.

Conforme a documentação do [Conventional Commits](https://www.conventionalcommits.org/pt-br/), Commits Semânticos são
uma convenção simples para ser utilizada nas mensagens de commit. Essa convenção define um conjunto de regras para criar
um histórico de commit explícito, facilitando a criação de ferramentas automatizadas.

Esses commits auxiliarão você e sua equipe a entenderem de forma facilitada quais alterações foram realizadas no trecho
de código que foi commitado. Isso é feito atraves de palavras-chave que vão informar a categoria ou tipo daquele commit,
por exemplo.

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
