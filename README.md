# TempCleaner

Aplicativo para Windows que remove arquivos temporários, a pasta `Screenshots` do usuário e o conteúdo da Lixeira. O programa solicita elevação para administrador e executa a limpeza inteira ao ser iniciado; não há modo de pré-visualização, seleção de itens ou confirmação antes das exclusões.

## O que é removido

Na ordem em que o programa executa as operações:

1. Arquivos diretamente dentro do diretório temporário retornado pelo Windows (`%TEMP%`).
2. Pastas diretamente dentro de `%TEMP%`, incluindo todo o conteúdo dessas pastas.
3. Arquivos diretamente dentro de `%WINDIR%\Temp`.
4. Pastas diretamente dentro de `%WINDIR%\Temp`, incluindo todo o conteúdo dessas pastas.
5. A pasta `Screenshots` dentro da pasta Imagens conhecida do usuário (normalmente `Imagens\Screenshots`), se ela existir. A pasta inteira é excluída recursivamente.
6. A pasta `$RECYCLE.BIN` na raiz de cada unidade detectada, exceto `G:\`.

Arquivos temporários têm seus atributos redefinidos para `Normal` antes da tentativa de exclusão. As exclusões são permanentes: os itens não são enviados à Lixeira. A exclusão direta de `$RECYCLE.BIN` também pode tornar irrecuperáveis os itens que estavam na Lixeira daquela unidade.

## Requisitos

- Windows.
- .NET 10 SDK para compilar ou publicar a partir do código-fonte.
- Permissão para elevar o processo a administrador. Se a elevação for recusada, a limpeza não é iniciada.

A publicação configurada pelo projeto gera um executável self-contained para Windows x64, então o computador de destino não precisa ter o runtime .NET instalado.

## Compilar e executar

Na raiz do repositório, restaure e compile a solução:

```powershell
dotnet restore .\TempCleaner.sln
dotnet build .\TempCleaner.sln --configuration Release
```

Para publicar o executável Windows x64 de arquivo único:

```powershell
dotnet publish .\TempCleaner\TempCleaner.csproj `
  --configuration Release `
  --runtime win-x64 `
  --self-contained true `
  -p:PublishSingleFile=true `
  -p:PublishTrimmed=false `
  --output .\publish
```

Execute `publish\TempCleaner.exe`. O Windows solicitará autorização do UAC caso o programa ainda não esteja elevado. Revise previamente os locais listados acima: o programa começa a excluir os itens assim que a inicialização termina.

## Logs

O programa cria ou acrescenta registros a `TempCleaner.log` no diretório do executável. O log registra cada alvo, o resultado das tentativas e erros capturados. A pasta do executável precisa permitir a criação e a escrita desse arquivo.

## Publicação pelo GitHub Actions

O workflow [release.yml](.github/workflows/release.yml) é iniciado manualmente (`workflow_dispatch`). Ele configura o .NET 10 no Windows, restaura as dependências, publica o executável self-contained `win-x64` de arquivo único e cria uma release com o artefato `TempCleaner.exe`. O nome da tag e da release usa o número da execução do workflow (`build-N`).

## Estrutura do projeto

- `TempCleaner/Program.cs`: sequência de inicialização e limpeza.
- `TempCleaner/InitializerService.cs`: verificação e solicitação de privilégios de administrador e inicialização do log.
- `TempCleaner/PathsService.cs`: resolução dos diretórios e do arquivo de log.
- `TempCleaner/CleanService.cs`: exclusão de arquivos, pastas, capturas de tela e lixeiras.
- `TempCleaner/LogService.cs`: gravação dos registros.
- `TempCleaner/Resources/cleaner.ico`: ícone do aplicativo.
- `.github/workflows/release.yml`: publicação manual da release para Windows x64.
