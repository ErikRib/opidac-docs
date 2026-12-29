# Implantar pelo site

Aqui você instala o Windows em computadores ligados, sem ir até eles. Antes de enviar, o site simula e mostra o que seria apagado.

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

{% hint style="danger" %}
A implantação apaga o disco do Windows. Se faltar energia depois disso, o computador não volta sozinho: alguém precisa ir até ele com a [mídia de boot](midia-de-boot.md).
{% endhint %}

## Simular

<figure><img src="../.gitbook/assets/simular-envio-de-imagem.gif" alt="Animação: escolher dois computadores e a sequência e ver o resultado da simulação"><figcaption><p>Simular o envio para dois computadores.</p></figcaption></figure>

1. Abra **Implantação**, **Implantar**, aba **Imagens**.
2. Clique em **Implantar pelo site**.
3. Marque de 1 a 128 computadores. Só aparece quem já tem o agente. Se você escolher um que está sem contato, o pedido espera ele ligar, dentro do prazo.
4. Escolha a sequência.
5. Confira os nomes e responda sobre o domínio, se aparecer.
6. Em **Conferir**, leia o que seria apagado e clique em **Simular**. A partir de 5 computadores, digite a quantidade.

<figure><img src="../.gitbook/assets/implantar-pelo-site-sequencia.png" alt="Assistente com a sequência Windows 11 das salas escolhida"><figcaption><p>A escolha da sequência.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/implantar-pelo-site-nome-e-dominio.png" alt="Assistente com os nomes dos computadores e a pergunta do domínio"><figcaption><p>Os nomes e a pergunta do domínio.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/implantar-pelo-site-conferir.png" alt="Assistente mostrando o que seria apagado em cada computador"><figcaption><p>O que seria apagado em cada computador.</p></figcaption></figure>

## Ler o resultado

<figure><img src="../.gitbook/assets/implantar-pelo-site-resultado.png" alt="Resultado da simulação com o aviso de que nada foi enviado nem apagado"><figcaption><p>O resultado da simulação.</p></figcaption></figure>

O resultado começa com **Nada foi enviado nem apagado.**

| Resultado | O que significa |
|---|---|
| Poderia receber | Não há impedimento conhecido |
| Não começaria | A tela mostra o motivo |
| Sem contato | O computador não falou com o servidor |

A tela também mostra os discos que seriam apagados.

A conferência de memória, disco e TPM só acontece no WinPE. Um computador que poderia receber ainda pode ser recusado lá.

## Enviar

1. No resultado, clique em **Seguir para o envio**.
2. Em **Aviso antes de reiniciar**, escolha quanto tempo a pessoa tem para salvar o trabalho. O máximo é 240 minutos. Com **Não aguardar**, o computador reinicia assim que estiver pronto.
3. Leia o aviso sobre falta de energia e marque **Entendi**.
4. Clique em **Apagar e implantar**.

O computador prepara o WinPE no próprio disco, reinicia nele e instala o Windows. Quem está impedido não recebe nada.

## Acompanhar o pedido

Veja a lista **Enviados pelo site**, na página **Implantar**.

| Situação | O que significa |
|---|---|
| **Esperando o computador** | Ele ainda não recebeu o pedido |
| **Preparando** | O computador recebeu o pedido e está se preparando para reiniciar |
| **Reiniciando** | O computador está entrando no WinPE |
| **Implantando** | A instalação começou |
| **Concluído** | O Windows foi instalado e as etapas terminaram |
| **Falhou** | A coluna **Detalhe** mostra o motivo |
| **Cancelado** | O pedido foi cancelado |
| **Passou do prazo** | O pedido venceu antes de começar. O prazo fica em **Configurações**, **Geral** |
| **Voltou ao Windows sem começar** | O computador reiniciou, mas a instalação não começou |
| **Sem notícia** | O computador parou de responder. Isso não quer dizer que falhou |

Para desistir, clique em **Cancelar** até o computador reiniciar para a instalação. Ele continua com o Windows que tem hoje.

## Se o computador recusar

O WinPE confere a ordem antes de apagar. Se algo não bate, ele não apaga nada, volta ao Windows e manda o motivo para o site. Leia o motivo em **Enviados pelo site** ou em [Registros](../administracao/registros.md).
