# Simular pelo site

Aqui você descobre o que aconteceria em cada computador, sem mudar nada.

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

{% hint style="info" %}
Hoje esta tela só simula. O envio de verdade ainda não está disponível: para instalar, o computador precisa ser ligado pelo WinPE.
{% endhint %}

## Simular

<figure><img src="../.gitbook/assets/simular-envio-de-imagem.gif" alt="Animação: escolher dois computadores e a sequência e ver o resultado da simulação"><figcaption><p>Simular o envio para dois computadores.</p></figcaption></figure>

1. Abra **Implantação**, **Implantar**, aba **Imagens**.
2. Clique em **Implantar pelo site**.
3. Marque de 1 a 128 computadores. Só aparece quem já tem o agente, e quem está sem contato não pode ser escolhido.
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
