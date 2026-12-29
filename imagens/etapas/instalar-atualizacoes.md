# Etapa Instalar atualizações

Com esta etapa, o Windows novo já sai com as correções instaladas.

<figure><img src="../../.gitbook/assets/etapa-atualizacoes.png" alt="Etapa Instalar atualizações com o que instalar, origem, reinícios e tempo máximo"><figcaption><p>A etapa Instalar atualizações, na edição de uma sequência.</p></figcaption></figure>

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

## Campos

| Campo | O que faz | Valores | Padrão |
|---|---|---|---|
| **Atualizações do Windows** | Correções de segurança e de qualidade. Não troca a versão do Windows | Ligado ou desligado | Ligado |
| **Outros produtos da Microsoft** | Como o Office instalado por uma etapa anterior | Ligado ou desligado | Desligado |
| **Drivers** | Os que o Windows Update tem. Podem trocar os do pacote de drivers por mais novos | Ligado ou desligado | Desligado |
| **De onde baixar** | Origem das atualizações | **Windows Update** ou **Meu servidor WSUS** | Windows Update |
| **Endereço do servidor** | Só com WSUS. Prefira `https` | Endereço | Vazio |
| **Reiniciar e procurar de novo até não sobrar nada** | Algumas atualizações só aparecem depois de outras | Ligado ou desligado | Ligado |
| **Procurar no máximo** | Quantas buscas | 2, 3, 5 ou 10 vezes | 3 vezes |
| **Tempo máximo da etapa** | Limite da etapa inteira | 1, 2, 4 ou 8 horas | 2 horas |

Com o Windows Update, cada computador baixa direto da Microsoft e precisa de internet. Com o WSUS, a configuração vale só durante a etapa, e ele decide quais atualizações estão aprovadas.

{% hint style="warning" %}
Com um endereço `http`, a conversa com o WSUS não é protegida.
{% endhint %}

## Se falhar

O padrão é avisar e continuar. Veja [Problemas com atualizações](../../solucao-de-problemas/atualizacoes.md).
