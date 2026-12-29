# Configurações de implantação

Aqui você decide quem pode implantar pelo WinPE e o que fazer quando um driver falha.

<figure><img src="../.gitbook/assets/configuracoes-implantacao.png" alt="Configurações de implantação: acesso pelo WinPE, código, drivers e cópia entre vizinhos"><figcaption><p>A parte Implantação das configurações.</p></figcaption></figure>

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

Abra **Configurações**, **Geral**, **Implantação**. As mudanças valem depois de **Salvar** e ficam na auditoria. **Descartar** desfaz o que ainda não foi salvo.

## Quem pode implantar pelo WinPE

| Opção | O que acontece |
|---|---|
| **Pedir login do Opidac** (padrão) | A pessoa entra com o usuário dela. A auditoria guarda quem mandou |
| **Autorizar pelo site** | A pessoa escolhe a sequência na máquina, e alguém confirma no site |
| **Sem login** | Abre direto na lista de sequências |

{% hint style="danger" %}
Com **Sem login**, qualquer pessoa na rede que ligar um computador pelo WinPE pode apagar o disco dele e instalar uma sequência. A tela pede que você confirme que entendeu o risco.
{% endhint %}

## Exigir código no WinPE

| Valor | O que acontece |
|---|---|
| Desligado (padrão) | O computador entra sozinho na lista |
| Ligado | O computador só entra na lista depois que alguém digita no site o código que aparece na tela dele |

Nos dois casos, nada é apagado sem autorização.

## Quando um driver não entrar

| Opção | O que acontece |
|---|---|
| **Esperar uma decisão** (padrão) | A página da implantação mostra o que falhou. Dá para corrigir o pacote e tentar só essa etapa |
| **Seguir com aviso** | A implantação termina, e o que falhou fica no registro |
| **Parar a implantação** | O computador não reinicia até alguém resolver |

Uma etapa pode ter a própria regra. Veja [Injetar drivers](../imagens/etapas/injetar-drivers.md).

## Tempo de espera pelo driver

Só vale com **Esperar uma decisão**.

| Opção | O que acontece |
|---|---|
| **Sem limite** | Espera até alguém decidir |
| **Por um tempo** (padrão) | De 5 a 1440 minutos. O padrão é 30. Sem decisão, segue com aviso |

## Copiar imagens entre computadores vizinhos

| Valor | O que acontece |
|---|---|
| Desligado (padrão) | Cada computador baixa do servidor |
| Ligado | Computadores vizinhos dividem o envio. Vale para o que for autorizado depois de ligar |

Precisa também da mídia de boot montada com `-P2PImagem`. Veja [Copiar entre computadores](../programas/copia-entre-computadores.md).
