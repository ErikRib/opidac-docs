# Receitas de instalação silenciosa

Aqui você encontra pontos de partida para preencher a **Linha de instalação**.

O instalador roda sem ninguém para responder. Se ele abrir uma janela e esperar um clique, vai ficar parado até o tempo máximo.

{% hint style="info" %}
São exemplos genéricos. Cada fabricante escolhe os próprios parâmetros. Confira na documentação do programa e teste em um computador antes.
{% endhint %}

## MSI

| Objetivo | Parâmetros |
|---|---|
| Sem telas | `/qn` |
| Sem telas e sem reiniciar por conta própria | `/qn /norestart` |
| Só uma barra de progresso | `/passive` |
| Com uma opção do fabricante | `/qn NOME=valor` |
| Com um valor secreto | `/qn CHAVE={chave}` |

Regras do Opidac para MSI:

- São aceitas as opções `/qn`, `/qb`, `/qr`, `/quiet`, `/passive` e `/norestart`.
- As opções do fabricante são escritas como `NOME=valor`.
- `REBOOT` só é aceito como `REBOOT=ReallySuppress`: quem reinicia é o Opidac, com aviso.
- `TRANSFORMS` só aceita arquivos `.mst` que estejam na pasta enviada.
- `REMOVE`, `ACTION`, `PATCH`, `SOURCELIST` e outras que mudam o que a ordem faz não são aceitas.
- Códigos de sucesso: deixe 0, 3010 e 1641.

## EXE

Não há um padrão único. Estes são comuns, conforme a ferramenta que criou o instalador:

| Parâmetros | Onde costumam funcionar |
|---|---|
| `/S` | Instaladores NSIS. A letra é maiúscula |
| `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART` | Instaladores Inno Setup |
| `/quiet /norestart` | Vários instaladores que juntam mais de um pacote |
| `/s /v"/qn"` | Alguns instaladores InstallShield que levam um MSI dentro |

Para descobrir, abra o instalador em um computador de teste com `/?` ou `/help`.

## Pasta com vários arquivos

1. No tipo do item, escolha **Pasta**.
2. Envie a pasta inteira.
3. Escolha o arquivo que instala.
4. Escreva os caminhos a partir da própria pasta.

## Escolher a conferência

1. Instale o programa em um computador de teste.
2. Abra a lista de aplicativos instalados do Windows.
3. Copie o nome exatamente como aparece, e a versão.
4. Use os dois em **Programa na lista do Windows**.

Se o nome do programa muda a cada versão, use **Arquivo no computador**.

## Conferir antes de publicar

- O instalador termina sozinho, sem janela.
- O programa aparece na lista do Windows ou o arquivo existe.
- O tempo máximo é maior que o tempo medido no teste.
- Não há senha escrita na linha.
