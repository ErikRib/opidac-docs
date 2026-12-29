# Etapa Aplicar imagem

Aqui você escolhe o Windows que será instalado, o nome do computador e as respostas das telas iniciais.

<figure><img src="../../.gitbook/assets/etapa-aplicar-imagem.png" alt="Etapa Aplicar imagem com versão, nome do computador e idioma"><figcaption><p>A etapa Aplicar imagem, na edição de uma sequência.</p></figcaption></figure>

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

{% hint style="danger" %}
Esta etapa apaga o disco. Nada começa sem alguém autorizar em **Implantar**.
{% endhint %}

Uma sequência precisa ter uma etapa Aplicar imagem ligada, e só uma.

## Imagem

| Campo | O que faz | Valores |
|---|---|---|
| **Imagem e versão** | A imagem que será gravada | Uma versão publicada |
| **Index da imagem** | O número da edição dentro do arquivo | Uma das edições |

## Nome do computador

| Campo | O que faz | Valores |
|---|---|---|
| Jeito de nomear | Como o nome aparece em **Implantar** | **Digitar cada um em Implantar**, **Texto e número de série** ou **Texto e contagem** |
| **Texto do começo** | O início do nome | Letras sem acento, números e hífen |
| **Começar em** | Primeiro número da contagem | De 1 a 999 |
| **Manter o nome de quem já está no inventário** | Ao reinstalar, sugere o nome atual | Ligado ou desligado. Em uma etapa nova, vem ligado |

O nome tem até 15 caracteres. Se passar, o começo do número de série é cortado. Dá para mudar antes de autorizar.

## Telas iniciais do Windows

| Campo | O que faz | Padrão |
|---|---|---|
| **Responder sozinho** ou **Deixar para a pessoa** | Escolhe quem responde às telas | Responder sozinho |
| **Idioma** | Precisa existir na imagem | Português (Brasil) |
| **Teclado** | Tipo de teclado | Português (Brasil ABNT2) |
| **Fuso horário** | Horário do computador | Brasília |
| **Aceitar o contrato de licença do Windows** | Aceita o contrato da Microsoft em nome de quem é dono dos computadores | Ligado |
| **Bloquear Shift+F10** | Impede abrir um Prompt de Comando com poder total durante a instalação | Ligado |

A conta do Windows vem da etapa [Criar usuário local](criar-usuario-local.md). Sem ela, a conta é criada na tela do Windows.

## Se falhar

Depois que o disco começa a ser apagado, o Windows antigo não volta. Veja [Recomeçar uma implantação](../recomecar.md).
