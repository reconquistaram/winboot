# WinBoot v2025.3.6 (fork)

Script em batch para criar uma unidade de boot do Windows **sem pendrive ou mídia externa**, instalar o Windows em dual-boot ou atualizar o sistema instalado.

> **Autoria original:** WINBOOT, por **@DuanyDias** e **Grupo Sayro Digital**.
> **Fork atualizado e melhorado por reconquistaram.**

> [!WARNING]
> O script reduz, cria, formata e apaga partições, altera as entradas de boot (BCD) e o registro do Windows. **Faça backup dos seus arquivos antes de usar.** O uso é por sua conta e risco.

## O que mudou neste fork

- Corrigida a **falha na verificação de hash**: os valores de `7z.exe` e `7z.dll` foram atualizados para o 7-Zip 26.02.
- Removida a abertura automática de páginas no navegador quando o script termina.
- Acrescentado o crédito do fork no título da janela e no cabeçalho do script.
- Documentação reunida neste README.
- Nova **opção 5** para dividir o disco.

## Requisitos

- Executar como administrador (o script pede a elevação sozinho).
- Internet para a **opção 1**, que baixa o 7-Zip e o DISM.
- Para a opção 1, uma imagem **ISO** do Windows ou de um utilitário WinPE.
- As opções 2 e 4 não funcionam em versões anteriores ao Windows 8.1. A documentação original indica a opção 2 a partir do Windows 10.

### Windows 7, 8.1, Server 2008 e 2012

1. Instale o [.NET Framework 4.8](https://dotnet.microsoft.com/pt-br/download/dotnet-framework/net48).
2. Atualize o [PowerShell para a versão 5.1](https://www.microsoft.com/en-us/download/details.aspx?id=54616).

A documentação original também pede para executar o `AlterarCMD.exe`, que ajusta a aparência do Prompt de Comando. **Esse programa não está incluído neste repositório.**

## Como usar

1. Baixe o `winboot.cmd`.
2. Execute o arquivo e aceite o pedido de administrador.
3. Escolha uma opção no menu:

| Tecla | Função |
|---|---|
| `1` | Criar uma unidade de boot sem mídia externa |
| `2` | Instalar uma edição do Windows em dual-boot |
| `3` | Remover partição e entradas de boot |
| `4` | Atualizar o Windows instalado |
| `5` | Dividir disco: diminuir uma unidade e criar outra |
| `x` | Sair |

Ao iniciar (Windows 8.1 ou superior), o script desmonta as imagens ISO montadas que contenham arquivos de instalação do Windows.

## Opção 1: unidade de boot sem mídia externa

O script baixa o 7-Zip e o DISM, confere o hash SHA-256 de cada arquivo e pergunta o tipo de partição:

- **`I`**: instalador do Windows ou utilitário WinPE.
- **`R`**: partição de recuperação. Sempre reduz a partição do Windows e tenta criar uma partição de 32 GB (mínimo de cerca de 28 GB).

Depois ele:

1. Reduz a partição escolhida e cria uma nova. Com `I`, o tamanho é o da ISO mais 8 GB (mínimo de 6 GB além da ISO).
2. Extrai a ISO para a nova partição.
3. Exporta os drivers do sistema instalado, se a arquitetura for a mesma da imagem, e salva o `RbakDrives.cmd` para reintegrá-los pelo WinPE.
4. Cria a entrada no gerenciador de boot, com tempo de escolha de 30 segundos.

Nomes possíveis da entrada: `Instalação do Windows`, `WinPE Utilitários`, `Imagem de Recuperação` ou `WinPE e Recuperação`.

### Usar outra partição (por exemplo, o disco D:)

1. Escolha `1` e depois `I`.
2. Em "Deseja reduzir uma outra partição?", responda `S`.
3. Selecione a partição, por exemplo `D:`.
4. Selecione a ISO.

> [!CAUTION]
> **Não cancele a janela de seleção de partição.** Se cancelar, o script continua e tenta reduzir o **C:**. Nesse caso, feche o Prompt de Comando imediatamente. O mesmo vale para a tecla `P` da opção 2.

### Arquivos de resposta (Autounattend)

Em imagens do Windows com compilação acima de 19044, se não houver arquivo `.xml` na raiz da partição, o script cria um `Autounattend.xml` que:

- aceita o contrato de licença;
- define `BypassNRO`, `PreventDeviceEncryption` e `LongPathsEnabled`;
- no Windows 11, pula as verificações de TPM, Secure Boot, memória, armazenamento e processador.

Ele também cria o `ei.cfg`, caso não exista, para liberar a escolha de edições.

### Partição de recuperação

Com a opção `R`, o script salva na partição o `CaptImagem.cmd`. Execute-o no ambiente do WinPE, depois de otimizar o sistema, para capturar a imagem. Ele **substitui a imagem de instalação** da pasta `sources`. Evite capturar arquivos pessoais.

## Opção 2: Windows em dual-boot

- **`P`**: reduz uma partição e cria outra, com o tamanho que você digitar em GB.
- **`A`**: usa uma partição existente. A imagem é aplicada **direto nela, sem formatar antes**. A partição precisa estar em NTFS, em disco MBR se o sistema estiver em modo BIOS, ou GPT se estiver em UEFI.

Aceita imagens **ISO, WIM, ESD e SWM**, aplicadas com o DISM. É possível instalar o Windows 7 ou 8.1 se o computador suportar a inicialização desses sistemas.

O script salva o identificador da entrada de boot em `%SystemRoot%\_guidcode.txt`. Ele guarda apenas a **última** instalação feita por esta opção.

## Opção 3: remover partição e entradas de boot

O script abre uma janela de seleção e pede confirmação antes de apagar.

- **Depois da opção 2:** selecione a partição onde o Windows foi instalado. Se ela estiver no mesmo disco do sistema, é apagada e você escolhe a partição a estender. Se estiver em **outro disco, ela é formatada**.
- **Depois da opção 1:** o script procura `\sources\*.wim` de `D:` a `Z:`. Selecione a partição **adjacente** à que será apagada, para estendê-la.

> [!CAUTION]
> **Desconecte pendrives e discos externos antes**, para o script não confundir as unidades. Confira a letra mostrada antes de confirmar.

Para remover a entrada de boot manualmente, abra o `msconfig`, vá em "Inicialização do Sistema" e exclua a entrada. Depois, no Gerenciamento de Disco, apague a partição criada e estenda a anterior.

## Opção 4: atualizar o Windows

Monta uma ISO do Windows e permite escolher a edição para a atualização. A arquitetura precisa ser a mesma do sistema instalado.

Em imagens a partir da compilação 22621, o script pergunta se o computador atende aos requisitos do Windows 11. Responder `N` altera o registro para contornar a verificação. A Microsoft pode bloquear esse contorno no futuro.

Ao final, o script apaga a pasta `C:\$WINDOWS.~BT`.

## Opção 5: dividir disco

Diminui uma unidade e cria outra em NTFS com o nome `Novo Disco`, sem instalar nada. Exemplo: separar um SSD de 1 TB em duas partes.

1. Escolha `5` e digite a letra da unidade que será diminuída, por exemplo `C`.
2. Digite o tamanho da **nova** unidade em GB.
3. Confira o resumo e confirme.

Depois, para instalar o Windows nela, use a opção `2` e pressione `a`.

- Um SSD de "1 TB" aparece no Windows com cerca de 931 GB. Criando uma unidade de 450 GB, sobram cerca de 480 GB na original.
- O Windows pode não conseguir reduzir todo o espaço livre, por causa de arquivos que ele não move. Nesse caso nada é alterado; tente um tamanho menor.

## Alterações no registro

A documentação original diz que o registro é apenas lido, mas o código também grava nele:

- Opções 1, 2 e 4: pode alterar `ProductName`, quando difere do nome informado pelo Windows.
- Opção 4: altera `EditionID` durante a atualização e restaura o valor anterior ao terminar. Ao contornar os requisitos, apaga e cria chaves de compatibilidade.

## Personalização

Para editar o script, remova antes o atributo **Somente leitura**.

Se o WinPE não usar `\sources\boot.wim`, altere as variáveis no início do arquivo. Exemplo para o Sergei Strelec (`\SSTR\strelec10x64Eng.wim`):

```bat
set "winpefsrc=SSTR"
set "winpename=strelec10x64Eng"
```

O tamanho da partição de recuperação, em MB, fica em `_partmin` e `_partmax`.

ISOs *dualboot* com os arquivos de instalação em pastas separadas (por exemplo, `x86` e `x64`, do MediaCreationTool) não são compatíveis.

## Falha na verificação de hash

Os arquivos baixados vêm de [duferdias/tools](https://github.com/duferdias/tools), por links `bit.ly`, e este fork não controla esse repositório.

A mensagem aparece quando um download falha ou quando um arquivo do repositório muda. Neste fork, o `7z.exe` e o `7z.dll` (32 bits, versão 26.02) foram comparados com os do instalador oficial do [7-Zip](https://www.7-zip.org/) e são idênticos.

Se o erro voltar:

1. Verifique a internet e tente novamente.
2. Se persistir, compare os arquivos baixados com os oficiais.
3. **Só atualize os hashes no script se os arquivos forem idênticos.** Eles são executados como administrador.

## Histórico de versões

### Fork reconquistaram (30/12/2026)

- Opção 5: dividir disco, criando uma nova unidade NTFS.

### Fork reconquistaram (29/11/2026)

- Hashes atualizados para o 7-Zip 26.02.
- Removida a abertura automática de páginas ao sair.

### v2025.3.6 (06/03/2025)

- Removido o parâmetro `/product server`, que pulava os requisitos do Windows 11.
- Adicionado o contorno dos requisitos ao atualizar a partir de uma imagem montada.

### v2025.1.0 (08/01/2025)

- Opção de selecionar uma partição existente para instalar o Windows em dual-boot.
- Correções nas mensagens.

### v2024.2.8 (15/10/2024)

- Espaço extra somado à ISO aumentado de 4 GB para 8 GB.

### v2024.2.7 (21/08/2024)

- Adicionada a versão do 7-Zip.
- Espaço extra reduzido de 6 GB para 4 GB.

### v2024.2.6 (07/08/2024)

- Elevação para administrador via PowerShell, no lugar do VBScript.
- Comandos WMIC substituídos por PowerShell nas versões recentes do Windows.
- Setup do Windows 11 executado com `/product server`.

### v2024.2.5 (19/05/2024)

- Redução de partição para dual-boot.
- Aplicação de imagens ISO, WIM, ESD e SWM via DISM.

### v2024.2.4

- Nome da edição do Windows deixou de ser obtido pelo registro.
- Partição de recuperação com o `CaptImagem.cmd`, e sua remoção.

### v2024.2.3

- Menus, janelas e mensagens ajustados.

### v2024.2.2

- Verificação de integridade dos arquivos baixados.
- Exportação e importação de drivers.
- Remoção automática das entradas de boot.
- Atualização para outra edição do Windows.

### v2024.2.1

- Remoção da partição de instalação e menu de entradas de boot.

### v2024.2.0

- Suporte a utilitários WinPE e WinRE.
- Escolha de partição diferente da do Windows.
- Arquivos de suporte movidos do Google Drive para o GitHub.

### v1.0

- Primeira versão: unidade de boot sem mídia externa a partir de uma ISO do Windows.

## Créditos

- **Autoria original:** @DuanyDias e [Grupo Sayro Digital](https://sayrodigital.net) ([canal no YouTube](https://www.youtube.com/@SayroDigital_)).
- **Fork atualizado e melhorado por:** reconquistaram.
- **7-Zip:** Igor Pavlov, [7-zip.org](https://www.7-zip.org/).
- **DISM:** Microsoft.
