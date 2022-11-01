## Repositórios dentro de um repositório com push automático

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
git subtree add --prefix src/Http git@github.com:dump-components/php-http.git main --squash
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

### DockerHub build and push

* Necessário gerar uma key na conta utilizada para hospedar as imagens
  * Vá até o menu:
    * Account Settings 
    * Security
    * Na tela aparecerá 
      * Access Tokens
        * Clique em New Access Token
        * Coloque uma descrição e informe a permissão de leitura, escrita e deleção.
* Com o token em mãos vá até o github
  * No repositório que você quer automatizar o build/push
    * Precisamos criar as variáveis de ambiente
      * DOCKER_USERNAME => username do DockerHub
      * DOCKER_PASSWORD => token 
* Crie o arquivo YML abaixo na pasta .github/workflows
  * Agora quando subirmos uma tag branch o deploy e push vai começar automaticamente

```yml
name: Publish Docker image

on:
  push:
    tags:
      - '*.*.*'

jobs:
  push_to_registry:
    name: Push Docker image to Docker Hub
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:

      - name: Check out the repo
        uses: actions/checkout@v3

      - name: Set env
        run: echo "RELEASE_VERSION=${GITHUB_REF#refs/*/}" >> $GITHUB_ENV
      
      - name: Log in to Docker Hub
        uses: docker/login-action@f054a8b539a109f9f41c372932f1ae047eff08c9
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      
      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@98669ae865ea3cffbcbaa878cf57c20bbf1c6c38
        with:
          images: dumptec/php-fpm
      
      - name: Build and push Docker image | BASE
        uses: docker/build-push-action@v3
        env:
          TAG: ${{ steps.meta.outputs.tags }}
        with:
          context: ./Dockerfiles/base/
          push: true
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/php-fpm:base-${{ env.RELEASE_VERSION }}
            ${{ secrets.DOCKER_USERNAME }}/php-fpm:base-latest
          labels: ${{ steps.meta.outputs.labels }}

```

### Referências
 - [NxtLvLSoftware/git-subtree-action](https://github.com/NxtLvLSoftware/git-subtree-action)
 - [Git Subtree Basics](https://gist.github.com/SKempin/b7857a6ff6bddb05717cc17a44091202)
 - [Publishing Docker images](https://docs.github.com/en/actions/publishing-packages/publishing-docker-images)

