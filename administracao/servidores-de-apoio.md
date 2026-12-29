# Conectar servidores de apoio

Aqui você conecta um servidor que vai ajudar o principal em outra rede.

<figure><img src="../.gitbook/assets/servidores-lista.png" alt="Servidor principal e três servidores de apoio, um aguardando aprovação"><figcaption><p>O servidor principal e três servidores de apoio de exemplo.</p></figcaption></figure>

{% hint style="warning" %}
O serviço que eles vão prestar, o Opidac Cache, ainda não está disponível para instalar. Hoje a tela existe, mas não há o que conectar.
{% endhint %}

O servidor principal decide tudo. Os outros ajudam de perto dos computadores e não assumem o lugar dele.

## Como a conexão funciona

1. Abra **Configurações**, **Servidores**, e clique em **Conectar servidor**.
2. Clique em **Criar código**. Ele vale 1 hora, serve uma vez e não instala o agente.
3. No servidor novo, o código é usado no instalador do serviço, quando ele existir.
4. Volte à tela e clique em **Conferir**.
5. Compare a impressão digital com a do servidor novo e marque **Conferi, é igual**.
6. Escolha as redes que ele atende e aprove.

Enquanto não for aprovado, o servidor novo não recebe nada.

## Redes que atende

Escreva em IPv4, com o tamanho da faixa, como `10.0.0.0/24`. Para um endereço só, use `/32`. Uma faixa não pode ser atendida por dois servidores.

## Ações

<figure><img src="../.gitbook/assets/servidor-pagina.png" alt="Servidor Unidade Centro em contato, com endereço e redes que atende"><figcaption><p>A página de um servidor de apoio.</p></figcaption></figure>

| Botão | O que acontece |
|---|---|
| **Mudar redes** | Troca as faixas atendidas |
| **Pausar** | Continua ligado ao principal, mas deixa de prestar o serviço. As redes ficam guardadas |
| **Retomar** | Volta a prestar o serviço |
| **Recusar** | Sai da lista. Para tentar de novo, precisa de um código novo |
| **Remover** | Perde o acesso na hora, e as redes ficam livres |

As situações estão em [Estados](../referencia/estados.md#servidores-de-apoio).
