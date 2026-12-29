# Configurações de rede e de arquivos

Aqui você ajusta o sinal para ligar computadores, os downloads e os limites de arquivos.

Abra **Configurações**, **Geral**. Nenhuma destas opções precisa reiniciar o servidor.

## Mudar uma opção

<figure><img src="../.gitbook/assets/mudar-configuracao.gif" alt="Animação: abrir Rede e energia, mudar os downloads para 12 e salvar"><figcaption><p>Mudar os downloads ao mesmo tempo e salvar.</p></figcaption></figure>

1. Abra a parte **Rede e energia** ou **Arquivos**.
2. Mude o valor.
3. Clique em **Salvar**, na barra que aparece embaixo. **Descartar** desfaz.

## Rede e energia

<figure><img src="../.gitbook/assets/configuracoes-rede.png" alt="Configurações de rede: porta do Wake-on-LAN e downloads ao mesmo tempo"><figcaption><p>A parte Rede e energia.</p></figcaption></figure>

| Opção | O que faz | Valores | Padrão |
|---|---|---|---|
| **Porta para ligar computadores** | Porta UDP do Wake-on-LAN. Algumas redes usam a 7 | De 1 a 65535 | 9 |
| **Downloads ao mesmo tempo** | Quantos computadores baixam juntos do servidor. Os outros esperam a vez | De 1 a 200 | 8 |

Se a rede ou o servidor ficar lento durante uma implantação, diminua **Downloads ao mesmo tempo**. Quem já está baixando termina.

## Arquivos

<figure><img src="../.gitbook/assets/configuracoes-arquivos.png" alt="Configurações de arquivos: tamanho máximo e espaço livre"><figcaption><p>A parte Arquivos.</p></figcaption></figure>

| Opção | O que faz | Valores | Padrão |
|---|---|---|---|
| **Tamanho máximo de um arquivo** | Arquivos maiores são recusados. Os que já estão guardados continuam valendo | De 1 a 1024 GB | 500 GB |
| **Espaço que fica sempre livre** | O servidor para de aceitar arquivos antes de encher o disco | De 1 a 10240 GB | 10 GB |

{% hint style="warning" %}
Não diminua demais o espaço livre. Com o disco cheio, o banco e a auditoria param.
{% endhint %}

Se o espaço livre pedido for maior que o disco, nenhum arquivo novo é aceito. A tela avisa.

## Se outra pessoa mudou ao mesmo tempo

A tela avisa, e nada é salvo. Confira os valores novos e salve de novo.
