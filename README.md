# Essence Timesheet Desktop

Distribuição para Windows x64. Este repositório contém apenas os arquivos de distribuição e instruções. O acesso ao sistema exige uma conta autorizada no Essence Admin.

## Como baixar e usar

1. Abra [Releases](https://github.com/PauloHYBEX/timesheet-desktop-releases/releases). Se ainda não houver uma versão estável publicada, aguarde a liberação.
2. Em **Assets**, baixe somente **essence-timesheet.exe**. O manifesto é usado pelo atualizador. Os arquivos de código-fonte gerados pelo GitHub não contêm o aplicativo.
3. Confira o SHA-256 informado na versão, salve o EXE em uma pasta com permissão de escrita e abra o aplicativo. É necessário o Microsoft Edge WebView2 Runtime.
4. Entre com sua conta do Essence Admin. Use Alt + P para mostrar ou ocultar a janela. Para encerrar, use o ícone da bandeja.

## Atualizações

A partir da versão 0.19.1, o aplicativo consulta este repositório automaticamente, sem exigir login no GitHub. A instalação depende do aceite do usuário. Após a confirmação, encerre pela bandeja e reabra o EXE.

A assinatura ECDSA do manifesto autentica a atualização no aplicativo. Ela não identifica o editor no Windows. Se o antivírus bloquear o arquivo, suspenda a instalação e informe a versão e o alerta ao responsável da equipe.

Para calcular o SHA-256 na pasta onde o arquivo foi salvo, abra o PowerShell e execute `Get-FileHash .\essence-timesheet.exe -Algorithm SHA256`.