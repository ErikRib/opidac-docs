# Implantar pelo WinPE

Ao terminar, o Windows está sendo instalado nos computadores que você autorizou.

<figure><img src="../.gitbook/assets/implantar-imagens.png" alt="Página Implantar, aba Imagens, com computadores esperando e em andamento"><figcaption><p>A aba Imagens de Implantar, com computadores esperando e em andamento.</p></figcaption></figure>

{% hint style="warning" %}
Em testes em laboratório. Não use em computadores com dados importantes.
{% endhint %}

## Antes de começar

- A sequência precisa estar publicada.
- A mídia de boot precisa ter sido montada com `-AplicarImagem`.
- Faça cópia do que importa no computador.

## Ligar o computador

1. Ligue o computador pela mídia de boot, em UEFI.
2. Espere a tela do Opidac. Veja [A tela do WinPE](tela-do-winpe.md).

## Autorizar pelo site

{% hint style="danger" %}
Autorizar apaga o disco escolhido em cada computador. Leia a lista de discos antes de clicar.
{% endhint %}

1. Abra **Implantação**, **Implantar**, aba **Imagens**.
2. Se o site pedir o código, digite o que aparece no computador e clique em **Adicionar**.
3. Marque os computadores e clique em **Implantar imagem**.
4. Preencha os campos da tabela.
5. Leia quais discos serão apagados e quais não.
6. Digite a quantidade de computadores e clique em **Autorizar e implantar**.

| Campo | O que é |
|---|---|
| **Sequência de imagem** | Uma sequência publicada |
| Nome | O nome de cada computador depois de instalado |
| Domínio | Sim ou não, se a sequência pergunta. Também dá para escolher outra OU |

Se alguém já escolheu a sequência no próprio computador, a linha mostra o pedido e o botão **Implantar**.

Cada computador ainda mostra uma contagem de 10 segundos, com Esc para cancelar.

## Regras do nome

- Até 15 caracteres.
- Letras sem acento, números e hífen no meio.
- Não pode ser só números nem repetir na lista.

## Autorizar no próprio computador

Depende de **Quem pode implantar pelo WinPE**, em [Configurações](../administracao/configuracoes-implantacao.md).

1. Entre com o seu usuário do Opidac, se a tela pedir.
2. Escolha a sequência.
3. Digite o nome do computador e responda sobre o domínio, se aparecer.
4. Confira o que será apagado.
5. Escolha **Apagar e instalar**.

## Próximo passo

[Acompanhe a implantação](acompanhar.md).
