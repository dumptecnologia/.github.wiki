## Introdução

Uma boa prática no uso do Git é limitar o tamanho da linha de assunto do commit em 72 caracteres, para que as mensagens fiquem mais legíveis e fáceis de ler, além de não ultrapassar e acabar cortando na visualização da árvore de alterações. Neste tutorial, mostraremos como configurar essa opção no VSCode e no Jetbrains, além de uma extensão para validar essa regra nos navegadores.

## Configuração no VSCode

No Visual Studio Code, podemos configurar as seguintes variáveis:

```javascript
git.inputValidation
git.InputValidationLength
git.InputValidationSubjectLength
```

Para fazer isso, siga as etapas abaixo:

1. Abra o VSCode e abra um projeto Git.
1. Clique em "Arquivo" no menu superior e selecione "_Preferências" > "Configurações_".
1. Na barra de pesquisa, digite "`git.inputValidation`" e pressione Enter.
1. Selecione "_Editar em settings.json_".
1. Adicione as variáveis `git.inputValidation`, `git.InputValidationLength` e `git.InputValidationSubjectLength` ao arquivo JSON de configuração.

O valor da variável `git.InputValidationLength` é o número máximo de caracteres permitidos no commit. O valor da variável `git.InputValidationSubjectLength` é o número máximo de caracteres permitidos no assunto do commit.

## Configuração na JetBrains

1. Abra o JetBrains e vá em "Settings".
1. Em "Settings", clique em "Version Control" e depois em "Commit".
1. Localize a opção "Limit Subject Line" e defina o limite de caracteres para 72.
1. Marque a opção "Show warning" (Mostrar Aviso) para ativar o aviso quando o limite for ultrapassado.
1. Clique em "OK" para salvar as alterações.

Agora, quando você realizar um commit no JetBrains, a linha do assunto será limitada a 72 caracteres. Se você ultrapassar o limite, o JetBrains irá mostrar um aviso.

## Configuração no navegador

...
