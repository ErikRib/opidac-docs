# Links de suporte do fabricante

Com um link, a página do computador abre direto a página de suporte do fabricante.

<figure><img src="../.gitbook/assets/configuracoes-suporte.png" alt="Links de suporte por fabricante"><figcaption><p>Os links de suporte, por fabricante.</p></figcaption></figure>

O Opidac já vem com links de alguns fabricantes. Você pode mudar ou excluir qualquer um.

## Adicionar

1. Abra **Configurações**, **Geral**, **Suporte**.
2. Clique em **Adicionar link**.
3. Preencha os campos e salve.

| Campo | Valores |
|---|---|
| **Nome** | O texto que aparece no link |
| Fabricantes | Um ou mais. Escreva como aparece na página do computador |
| Link | Começa com `https://` |

No link, use:

| Escreva | Vira |
|---|---|
| `{serie}` | O número de série do computador |
| `{modelo}` | O modelo do computador |

Exemplo: `https://suporte.fabricante.example/produto?serie={serie}`

{% hint style="info" %}
O número de série vai para o site do fabricante quando alguém abre o link.
{% endhint %}

## Mudar ou excluir

Cada link pode ser editado ou excluído na mesma tela.
