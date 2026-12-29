# Como a implantação de imagens funciona

Depois desta página, você sabe quais peças precisa para instalar o Windows pelo Opidac.

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório e vem desligada. Não use em computadores com dados importantes.
{% endhint %}

## O caminho

1. Você [envia a imagem do Windows](imagens-do-windows.md) e os [drivers](drivers.md).
2. Você monta uma [sequência de imagem](sequencias-de-imagem.md) e publica.
3. O computador é ligado pela [mídia de boot](midia-de-boot.md) e aparece no site.
4. Alguém [autoriza](implantar-pelo-winpe.md).
5. O computador mostra uma contagem, apaga o disco e grava o Windows.
6. O Windows novo liga, o agente entra no Opidac e as etapas que faltam rodam.
7. Você [acompanha](acompanhar.md) pelo site.

## O que protege os discos

- Nada começa sem autorização.
- O disco que será apagado aparece antes de autorizar.
- A ordem é assinada pelo servidor e vale para aquele computador e aquele disco. Se um dos dois mudar, nada é apagado.
- Pendrive e disco externo nunca são escolhidos.
- O computador mostra uma contagem, e Esc cancela.

## Ligar no servidor

As opções ficam no [arquivo de configuração](../administracao/arquivo-de-configuracao.md):

| Chave | O que libera |
|---|---|
| `Opidac:Imagens:Aplicar` | Gravar imagens |
| `Opidac:Imagens:Drivers` | Colocar drivers |
| `Opidac:Imagens:AgenteNoFim` | O Windows novo entrar sozinho no Opidac. As etapas depois da imagem precisam disso |
