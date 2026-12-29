# Ligar e reiniciar

Aqui você liga um computador pela rede e entende quando o Opidac reinicia um.

## Preparar para ligar pela rede

O Wake-on-LAN só funciona se o computador:

- está ligado à rede pelo cabo;
- tem a função ativada na BIOS e no Windows;
- está na mesma rede do servidor;
- está aprovado e já informou o endereço MAC pelo agente.

O sinal usa a porta UDP 9. Para mudar, veja [Rede e arquivos](../administracao/configuracoes-rede-e-arquivos.md).

## Ligar um computador

1. Abra a página do computador.
2. Clique em **Ligar (Wake-on-LAN)**.
3. Espere alguns minutos.

O computador não responde ao sinal. Se ele ligar, aparece como **Online** quando o agente fizer contato.

Na implantação de programas, a opção **Tentar ligar os desligados (Wake-on-LAN)** faz o mesmo antes de instalar.

## Quando o computador reinicia

Não existe um botão avulso para reiniciar. O reinício acontece quando:

- o programa ou o script instalado pede, com o código 3010 ou 1641;
- uma sequência chega na etapa **Reiniciar o computador**;
- as atualizações do Windows ou a entrada no domínio precisam.

{% hint style="danger" %}
O aviso aparece por 10 segundos e não dá para adiar. Quem estiver usando o computador perde o que não salvou.
{% endhint %}

O aviso mostra o motivo e quem pediu. Se o Windows não aceitar o reinício, o agente tenta de novo mais tarde, com outro aviso.
