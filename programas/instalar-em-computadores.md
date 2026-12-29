# Instalar em computadores

Aqui você manda um programa publicado para um ou mais computadores e acompanha o resultado.

<figure><img src="../.gitbook/assets/implantar-programas.png" alt="Página Implantar, aba Programas, com instalações concluídas e uma falha"><figcaption><p>A aba Programas de Implantar, com instalações concluídas e uma falha.</p></figcaption></figure>

## Antes de começar

- A instalação de programas precisa estar [ligada no servidor](../administracao/arquivo-de-configuracao.md).
- A versão precisa estar publicada.
- Os computadores precisam estar aprovados.

## Implantar

<figure><img src="../.gitbook/assets/instalar-programa-em-grupo.gif" alt="Animação: escolher o programa, marcar o grupo Recepção e implantar em dois computadores"><figcaption><p>Instalar um programa em um grupo.</p></figcaption></figure>

{% hint style="danger" %}
Se o programa pedir, o computador reinicia sozinho, com 10 segundos de aviso. Quem estiver usando perde o que não salvou. Escolha um horário sem uso.
{% endhint %}

1. Abra **Implantação**, **Implantar**, aba **Programas**.
2. Clique em **Implantar programa**.
3. Em **O que**, escolha o programa. Confira o arquivo e a linha de instalação.
4. Em **Onde**, marque os computadores, ou um grupo inteiro.
5. Em **Quando**, escolha o começo e o prazo.
6. Em **Conferir**, leia o resumo e clique em **Implantar em N computadores**.

<figure><img src="../.gitbook/assets/implantar-programa-o-que.png" alt="Assistente Implantar programa com o Leitor de PDF Exemplo escolhido"><figcaption><p>A etapa O que.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/implantar-programa-onde.png" alt="Assistente Implantar programa com o grupo Recepção marcado"><figcaption><p>A etapa Onde, com um grupo marcado.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/implantar-programa-quando.png" alt="Assistente Implantar programa com início, prazo e quantidade ao mesmo tempo"><figcaption><p>A etapa Quando.</p></figcaption></figure>

| Campo | Valores | Padrão |
|---|---|---|
| **Marcar um grupo inteiro (opcional)** | Um dos seus grupos. Uma implantação vai até 2.000 computadores | Nenhum |
| **Começar** | **Agora** ou **Em uma data e hora**, até 60 dias à frente. Vale o relógio do seu computador | **Agora** |
| **Se o computador estiver desligado, esperar até** | 24 horas, 3 dias, 7 dias ou **Nunca (sem prazo)** | 24 horas |
| **Tentar ligar os desligados (Wake-on-LAN)** | Ligado ou desligado | Desligado |
| **Quantos ao mesmo tempo** | Automático (até 10), 5, 20 ou 50 | Automático |

<figure><img src="../.gitbook/assets/implantar-programa-conferir.png" alt="Assistente Implantar programa com o resumo antes de confirmar"><figcaption><p>A etapa Conferir.</p></figcaption></figure>

Quem não começar dentro do prazo não instala. Quando um termina, começa o próximo. Um computador desligado não segura a fila.

## Instalar em um computador só

Abra a [página do computador](../computadores/pagina-do-computador.md) e clique em **Instalar programa**.

## Acompanhar

A lista mostra cada computador com a situação e a última mensagem.

- Quem deu certo sai da lista depois de 24 horas.
- Quem falhou fica até alguém clicar em **Já verifiquei**.
- O histórico completo está em **Registros**.

## Cancelar

O cancelamento só tira da fila quem ainda não começou. Uma instalação em andamento vai até o fim.

As situações estão em [Estados](../referencia/estados.md#implantacao-de-programas).
