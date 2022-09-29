# 👨🏽‍💻
> #### Essa pagina visa organizar e estruturar a metodologia de trabalho da Dump, a fim de documentar os padrões dos projetos e processos do dia a dia.

## Introdução

A [padronização de processos](https://blog-pt.checklistfacil.com/padronizacao-de-processos/) é um processo com uma função importantíssima para a Dump. Ela tem como objetivo normatizar e organizar fluxos de trabalho a fim de aumentar a produtividade e melhorar a interação entre projetos.

Isso se dá porque, quando não há um padrão, a tendência é que as equipes atuem de formas distintas, sem uma organização aparente. Desta forma, com o tempo, projetos comecem a ficar confusos, a troca de projetos e manutenção também são afetados pois acabamos levando mais tempo para localizar e intender certos fluxos. 

Conforme você avançar por essa wiki, verá em vários momentos hiperlinks que vão apontar para leitura adicional do conteúdo falado, ou artigos relacionados. É importante ter em mente que esses conteúdos são complementares a essa documentação, logo, a leitura deles se torna imprescindível para entendimento completo do que esta sendo abordado. Um exemplo claro é o começo dessa introdução, que no caso contem um artigo sobre gestão de processos, texto do qual este foi baseado. 

<br><br>
## Fluxo de trabalho e dia a dia

Usamos uma variação do [Scrum ](https://www.youtube.com/watch?v=3aCww_1RnL0) para planejamento, organização e execução das tarefas. Nosso ciclo de desenvolvimento tem duração de uma semana, começando sempre após uma [Sprint Planning](https://www.ieepeducacao.com.br/sprint-planning/) onde organizamos e delegamos issues para cada colaborador. Planning essa que geralmente ocorre as segundas-feiras, dessa maneira conseguimos ter uma visão e planejamento do que é esperado ser entregue nos próximos sete dias. 

As issues são categorizadas por tipo(`feature`, `bug`, `debit`) e priorizadas com o Negocio toda semana, issues que não entraram na sprint são mantidas no nosso [Product Backlog](https://www.voitto.com.br/blog/artigo/product-backlog) onde serão reavaliadas para entrada na próxima sprint. 

Hoje usamos o [Jira](https://www.atlassian.com/br/software/jira) como ferramenta para gerenciar nosso fluxo, para se aprofundar e entender mais nessas questões leia a [nossa documentação sobre o 🔷 Jira](https://github.com/dumptecnologia/.github/wiki/🔷-Jira), nela você vai conhecer e se familiarizar com os itens de trabalho, tipos e status das tarefas desenvolvidas. 

![scrum-dark-theme](https://user-images.githubusercontent.com/41749399/173139088-d66866dc-7872-448e-883d-62a305788958.png)

<br><br>
## Repositórios

A Dump tem dois repositórios principais de código, o [Dump Tecnologia `/dumptecnologia`](https://github.com/dumptecnologia) onde deixamos os projetos principais da empresa e dos clientes, e o [The Dump Components `/dump-components`](https://github.com/dump-components) que usamos para pequenos pacotes de código a ser usados nos projetos principais. Essa divisão foi feita para não poluir o repositório principal com pequenos pacotes de apoio ou código de builds.

Hoje usamos o [Github](https://github.com) como serviço principal para armazenar nossos projetos.

#### Publico ou Privado?

Seguimos uma filosofia de [Software Livre](https://www.alura.com.br/artigos/o-que-e-software-livre#:~:text=Software%20Livre%20(Free%20Software)%20%C3%A9,mudar%20e%20melhorar%20o%20software.), pois utilizamos e ganhamos dinheiro com eles, logo, nada mais justo que nossos projetos de apoio ou imagens docker, por exemplo, possam ser usados e compartilhados com a comunidade. Projetos de clientes DEVE ser por padrão `privado`, exceções podem ocorrer caso a caso, mais tenha em mente que na criação de um projeto para algum cliente, o mesmo DEVE estar como `privado` nas configurações do repositório. Projetos de apoio, repositório de compartilhamento de pacotes ou imagens docker, DEVE estar como `publico`, incentivamos a qualquer um mandar seu [PR](https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) e contribuir com melhorias, documentação e sugestão.  


<br><br>
## Projetos


<br><br>
## Seja um escoteiro 

<br><br>
## Código em Inglês x Português 

### Descrever certas ações em inglês é bem mais fácil, ex:

```php
setName(string name)

```

Já em português:

- `setNome`, mistura inglês com português.
- `setarNome`, neologismo na palavra *setar*.
- `atribuirNome`, um pouco grande de escrever/ler além de abrir espaço para certas variações (`preencherNome`, `colocarNome`, etc).

Além de outras vantagens (em inglês):

- Possibilidade de qualquer um (diferentes nacionalidades) trabalhar no seu código (essencial se open source).
- Fica bem mais coerente com os nomes das APIs/frameworks que você utilizará, que provavelmente estarão em inglês.

Enfim, no final das contas, escrever inglês é vantajoso em minha opnião. Mas para isso o resto da seu time tem que saber escrever/ler bem em inglês (para não ser mais uma dificuldade).

E claro, **seja consistente**. Assuma uma forma em seu projeto e a mantenha.

<br><br>
## Git

<br><br>
## RFC

<br><br>
## Style Code













