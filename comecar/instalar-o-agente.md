# Instalar o agente e aprovar computadores

Ao terminar, o computador aparece no inventário e pode receber ordens.

{% hint style="warning" %}
O instalador do agente ainda não está disponível para baixar. Esta página mostra como funciona.
{% endhint %}

## Criar o código de instalação

<figure><img src="../.gitbook/assets/instalar-agente.png" alt="Janela Instalar agente com quantidade de computadores e validade do código"><figcaption><p>A janela que cria o código. O código aparece depois, uma vez só.</p></figcaption></figure>

1. Abra **Inventário**, **Computadores**.
2. Clique em **Instalar agente**.
3. Preencha os campos e clique em **Criar código**.
4. Copie o código. Ele aparece uma vez só.

| Campo | Valores |
|---|---|
| **Quantos computadores** | De 1 a 10.000 |
| **Vale por** | 1 hora, 1 dia (padrão), 7 dias ou 30 dias |

{% hint style="warning" %}
Trate o código como uma senha. Quem tiver o código pode ligar computadores ao seu servidor.
{% endhint %}

## Instalar em um computador

1. Abra o instalador do agente como administrador.
2. Cole o código de instalação.
3. Em **Confira o servidor**, veja se a impressão digital confere.
4. Clique em **Instalar** e espere o resultado.

Sem o código, marque **Sem o código: preencher os três dados à mão**. No site, os dados ficam em **Preencher à mão**:

| Dado | O que é |
|---|---|
| **Endereço do servidor** | Como `https://<NOME_DO_SERVIDOR>:8443` |
| **Impressão digital** | 64 letras e números do certificado do servidor |
| **Token** | A autorização, criada junto com o código |

## Ler o resultado

| Mensagem | O que fazer |
|---|---|
| **Falta aprovar este computador no site, em Computadores.** | Aprove, como mostrado abaixo |
| **Este computador já aparece no site, em Computadores.** | Nada |
| **O servidor ainda não respondeu. O agente continua tentando sozinho.** | Confira a rede e a porta do servidor |

## Aprovar

<figure><img src="../.gitbook/assets/computadores-aprovacao.png" alt="Computador SALA-09 marcado, com os botões Aprovar e Recusar"><figcaption><p>Um computador marcado, com os botões Aprovar e Recusar.</p></figcaption></figure>

1. Em **Computadores**, marque quem está com a situação **Aguardando aprovação**.
2. Confira o nome e o modelo.
3. Clique em **Aprovar**. O acesso é liberado no próximo contato.

Se você não reconhece o computador, clique em **Recusar**. Ele perde o acesso e sai da lista.

## Quando o computador já existia

O site avisa se o computador parece ser um já cadastrado. Ao aprovar a troca, a instalação que estava em uso perde o acesso.

**Duplicado** quer dizer que duas máquinas se apresentam com a mesma identidade, como em um disco clonado. Veja [Problemas com o agente](../solucao-de-problemas/agente.md).
