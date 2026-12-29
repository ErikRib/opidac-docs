# Recomeçar uma implantação

Aqui você resolve uma implantação que parou no meio.

{% hint style="warning" %}
Em testes em laboratório.
{% endhint %}

## Tentar de novo

{% hint style="danger" %}
**Começar do zero** apaga o disco e faz tudo de novo.
{% endhint %}

1. Ligue o computador de novo pelo WinPE.
2. Abra a implantação e clique em **Recomeçar**.
3. Escolha por onde.

| Opção | O que faz |
|---|---|
| **Só os drivers** | Refaz só a etapa dos drivers. O Windows gravado foi conferido e continua valendo |
| **Continuar de onde parou** | Refaz a parte que falhou e segue |
| **Começar do zero** | Apaga o disco e faz tudo de novo |

Uma opção fica desligada quando o ponto em que parou não permite, ou quando a máquina, o disco ou a sequência mudou.

## Quando um driver não entra

Com **Esperar uma decisão**, o computador fica parado e a página mostra o driver.

| Botão | O que faz |
|---|---|
| **Tentar de novo** | Repete a etapa. Se houver uma versão nova do pacote, dá para usar ela |
| **Seguir sem este driver** | Continua e deixa um aviso |
| **Parar a implantação** | O computador não reinicia. Para usá-lo, será preciso recomeçar |

Para corrigir o pacote sem perder a implantação:

1. Publique uma versão nova do [pacote de drivers](drivers.md).
2. Volte à página da implantação.
3. Clique em **Tentar de novo** com a versão nova.

## Quando o computador ficou sem contato

Se ele voltar a responder, continua sozinho. Se foi desligado, ligue de novo pelo WinPE.

**Liberar computador** serve para quando a energia caiu ou ele foi desligado no meio. Ele sai da implantação e pode receber outra.

{% hint style="warning" %}
Se o computador ainda estiver trabalhando sem rede, liberar tira a autorização dele.
{% endhint %}

A auditoria guarda quem liberou e quem cancelou.
