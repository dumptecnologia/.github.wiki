## Introdução

Uma boa prática ao utilizar o Git é limitar o tamanho da linha de assunto do commit em 72 caracteres, para que as mensagens fiquem mais legíveis e fáceis de ler, além de não ultrapassar e acabar cortando na visualização da árvore de alterações. Neste tutorial, vamos mostrar como configurar essa opção no VSCode, nas IDE's da Jetbrains e através de uma extensão no navegador.

#### Índice

- [Configuração no VSCode](#configurando-no-vscode)
- [Configuração na JetBrains](#configurando-na-jetbrains)
- [Configuração no navegador](#configurando-no-navegador)

## Configurando no VSCode

1. Abra um projeto Git no VSCode.
2. Clique em "Arquivo" > "Preferências" > "Configurações".
3. Na barra de pesquisa, digite "git.inputValidation" e pressione Enter.
4. Selecione "Editar em settings.json".
5. Adicione as variáveis `git.inputValidation`, `git.InputValidationLength` e `git.InputValidationSubjectLength` ao arquivo JSON de configuração.

O valor da variável `git.InputValidationLength` é o número máximo de caracteres permitidos no commit. O valor da variável `git.InputValidationSubjectLength` é o número máximo de caracteres permitidos no assunto do commit.

## Configurando na Jetbrains

1. Abra o Jetbrains e vá em "Settings".
2. Em "Settings", clique em "Version Control" e depois em "Commit".
3. Localize a opção "Limit Subject Line" e defina o limite de caracteres para 72.
4. Marque a opção "Show warning" (Mostrar Aviso) para ativar o aviso quando o limite for ultrapassado.
5. Clique em "OK" para salvar as alterações.

Agora, quando você realizar um commit no Jetbrains, a linha do assunto será limitada a 72 caracteres. Se você ultrapassar o limite, o Jetbrains irá mostrar um aviso.

## Configurando no navegador

Também podemos configurar o aviso desses limites diretamente pelo navegador, utilizando a extensão "Git Commit Size Checker".

1. Abra o Google Chrome e vá para a página da extensão Git Commit Size Checker na Chrome Web Store: [Git Commit Size Checker](https://chrome.google.com/webstore/detail/git-commit-size-checker/bmllpipoppkmokcdnomlbbgeocjhmbag)
2. Clique no botão "Adicionar ao Chrome" para instalar a extensão.
3. Aguarde até que a extensão seja instalada e apareça o ícone do Git Commit Size Checker na barra de ferramentas do Chrome.

Após a instalação da extensão, será ativado automaticamente um aviso quando o seu commit ultrapassar o limite de caracteres durante o processo de commit ou PR no GitHub.

![image](https://user-images.githubusercontent.com/41749399/229126038-2b8c467d-d6c7-41a2-8dfc-8166e8cf19c7.png)