# Acompanhar uma implantação de imagem

Aqui você vê em que etapa cada computador está e o que precisa de decisão.

{% hint style="warning" %}
Em testes em laboratório.
{% endhint %}

## Pela lista

1. Abra **Implantação**, **Implantar**, aba **Imagens**.
2. Veja a situação de cada computador.
3. Clique em um deles para abrir a página da implantação.

| Situação | O que fazer |
|---|---|
| **Esperando** | Autorizar |
| **Em andamento** | Esperar |
| **Sem contato** | Conferir se o computador está ligado e na rede |
| **Falhou** | Abrir a página e ler o motivo |
| **Concluída** | Nada |

## Pela página da implantação

<figure><img src="../.gitbook/assets/implantacao-imagem-andamento.png" alt="Implantação da SALA-11 em 46 por cento, na etapa Gravando o Windows"><figcaption><p>Uma implantação na etapa de gravar o Windows.</p></figcaption></figure>

| Parte | O que mostra |
|---|---|
| Etapas | Cada etapa e o estado dela |
| **Linha do tempo** | Os acontecimentos, com hora. Dá para pesquisar e ver só avisos e erros |
| **Origem dos arquivos** | De onde vieram os dados |
| **Baixar registro** | Salva os acontecimentos em um arquivo |

## Cancelar

O efeito depende do momento:

| Momento | O que acontece |
|---|---|
| Antes de apagar o disco | Nada muda no computador |
| Com o Windows gravado, esperando ele entrar no Opidac | A implantação termina, e o computador fica livre para outra |
| Com as etapas do Windows rodando | O Windows continua. As etapas que faltam não rodam. Um programa que já começou a instalar termina sozinho |

## Marcar uma falha como vista

Clique em **Já verifiquei**. O histórico continua em [Registros](../administracao/registros.md).

Se deu errado, veja [Recomeçar uma implantação](recomecar.md).
