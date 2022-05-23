O [Git](https://git-scm.com/) é uma ferramenta incrivelmente poderosa de controle de versões de software utilizada em projetos grandes ou pequenos. Inicialmente pode parecer bastante intimidador aprender todos os comandos do Git, principalmente quando cometemos um erro e somos tomados pelo medo de piorar a situação e perdermos o código escrito.

# Novos Projetos

## Nomeando um novo projeto

Para nomear um projeto devemos nos atentar em algumas condições

* Nome do cliente do qual o projeto vai ser desenvolvido
* Categoria do projeto
* Identificação do projeto dentro do segmento

Vamos para o exemplo:

1. "Fipo" é o nosso cliente

2. A categoria do projeto será um "gerenciador"

3. Identificação do projeto será "nivy"

Como ficaria o nome do projeto tendo os dados do exempo acima:

### fipo-gerenciador-nivy

## Como documentar o novo projeto

# O que não versionar

## Arquivos Binarios

O que você tem de ter em mente é: formatos binários não são muito "diffáveis", ou seja, quando o arquivo mudar, o controle de versão vai armazenar uma versão nova do arquivo inteiro, e o tamanho total do repositório vai aumentar na mesma proporção. Se for um arquivo binário grande e que muda o tempo todo, isso pode ser um problema.
Geralmente se evita armazenar ativos que são produto do build/processo de compilação, pois mudam o tempo todo, não colaboram para "contar a história" do código-fonte, e podem ser gerados novamente sempre que necessário.

## Logs do sistema

Esses arquivos não devem ser versionados, pois eles não contribuim para a história do projeto

## Senhas da empresa ou dados comporativos frageis

É muito comum programadores versionarem arquivos que contem senhas pessoais de acesso da empresa como servidores, banco de dados, storage, chaves ssh entre outros. Devemos tomar muito cuidado ao subir para o repositório nossos códigos e devemos sempre nos certificar de que nada crucial de acesso está sendo "commitado"