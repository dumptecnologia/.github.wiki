## Repositórios dentro de um repositório com sincronização automática

Guia rápido para aplicar o conceito de sub pastas como repositório e sincronizando automaticamente. 

### Git Subtree

O `Git subtree` é uma alternativa ao `git submodule`, o conceito aqui é o mesmo, ter um diretório dentro do seu projeto que é um clone/espelho de um outro projeto, tendo comandos como push, commit ou pull sincronizados. Voce pode conferir no desenho abaixo um exemplo de como fica a arquitetura, onde a pasta http é na verdade o repositório 
[dump-components/php-http](https://github.com/dump-components/php-http).

```python
dumptecnologia/php-framework
|    bin
|    console
|    src
|    |    Http (esta pasta dentro do projeto é na verdade o repositório dump-components/php-http)
|    |    Patterns
|    |    Log
|    test
```

O exemplo foi tirado do nosso repositório [dumptecnologia/php-framework](https://github.com/dumptecnologia/php-framework) que contém essa implementação.

### Vamos lá

Por padrão, `Git subtree` requer comandos adicionais para pode sincronizar ou clonar, para entender como isso funciona, pare um pouquinho e [leia o guia básico da subtree](https://gist.github.com/SKempin/b7857a6ff6bddb05717cc17a44091202), para contornar isso, podemos fazer uma configuração no [GitHub Actions](https://docs.github.com/pt/actions) para automatizar o processo de sincronização, fazendo com que você de `push` no repositório pai e ele atualize os repositórios da `subtree` automaticamente. Essa é a mesma ideia que o Laravel usa em seu framework, tendo [projetos para cada pacote](https://github.com/illuminate) e um [projeto pai gerenciando tudo](https://github.com/laravel/framework). 


 1. Adicione uma pasta como um [`git subtree`](https://gist.github.com/SKempin/b7857a6ff6bddb05717cc17a44091202)
```shell
git subtree add --prefix --prefix src/Http git@github.com:dump-components/php-http.git main --squash
```

 2. De `push` no repositório para atualizar com a informação da nova `subtree`
```shell
git subtree push --prefix src/Http git@github.com:dump-components/php-http.git main
```

Agora seu repositório tem uma referencia a `subtree`,vamos automatizar o processo de push dela usando uma action do github. 

 3. Escreva uma action com as informações da sincronização, essa irá rodar cada vez que o repositório tiver um `push`, a action ira verificar se teve alterações na `subtree` e dará `git subtree push` automaticamente. 
```yml
name: push-sub-repositories

on: [ push ]

jobs:
  update-php-http:
    name: dump-components/php-http
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
        with:
          fetch-depth: 0
      - uses: nxtlvlsoftware/git-subtree-action@1.1
        with:
          repo: 'dump-components/php-http'
          path: 'src/Http'
          deploy_key: '${{ secrets.PHP_HTTP }}'
          force: true
```

### Leia mais
 - [NxtLvLSoftware/git-subtree-action](https://github.com/NxtLvLSoftware/git-subtree-action)
 - [Git Subtree Basics](https://gist.github.com/SKempin/b7857a6ff6bddb05717cc17a44091202)
 - Sobre Git Submodules
   - [Git Tools - Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
   - [Utilizando o Git Submodules](https://imasters.com.br/desenvolvimento/utilizando-o-git-submodules)

