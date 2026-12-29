# Problemas com atualizações

Aqui você resolve a etapa **Instalar atualizações** que não terminou ou terminou com aviso.

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

| Mensagem | Causa provável | O que fazer |
|---|---|---|
| **Nenhuma atualização faltando.** | O Windows está em dia | Nada |
| Não deu para procurar atualizações | Sem internet, ou o WSUS não respondeu | Confira a rede e o endereço do WSUS |
| **O tempo máximo acabou antes de terminar.** | Muitas atualizações ou internet lenta | Aumente o tempo na [etapa](../imagens/etapas/instalar-atualizacoes.md) |
| **O Windows precisa reiniciar antes de instalar o resto.** | A procura repetida está desligada | Ligue **Reiniciar e procurar de novo até não sobrar nada** |
| **A busca de atualizações parou sem dizer o motivo.** | O computador desligou, ou o Windows Update fechou | Rode o Windows Update nesse computador e veja o erro |

## O WSUS não oferece nada

O WSUS só entrega o que foi aprovado nele. Confira as aprovações para essa versão do Windows.

## Para demorar menos

Use uma imagem do Windows mais nova. Sobram menos atualizações para instalar.
