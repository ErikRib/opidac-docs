# Guia: testar a cópia de segurança

Ao terminar, você sabe que a sua cópia funciona, e não só que ela existe.

{% hint style="danger" %}
Restaurar desfaz tudo o que mudou depois da cópia. Faça em um horário sem implantações.
{% endhint %}

## Fazer o teste

1. No configurador, página **Cópias**, clique em **Copiar agora**.
2. No site, crie um grupo chamado `Teste da cópia`.
3. No configurador, clique em **Restaurar uma cópia** e escolha a que você acabou de fazer.
4. Entre no site e veja se o grupo sumiu. Se sumiu, a restauração funcionou.
5. Veja se os computadores voltam para **Online**.

## Voltar ao estado de antes

Restaure a cópia com a origem **guardada antes de restaurar**. O grupo de teste volta. Depois, exclua o grupo.

## Rotina sugerida

| Quando | O que fazer |
|---|---|
| Toda semana | Olhar **Última cópia do banco** na página **Situação** |
| Antes de atualizar ou mudar algo grande | **Copiar agora** |
| De tempos em tempos | Repetir este teste |

Veja os campos em [Cópias de segurança](../administracao/copias-de-seguranca.md).
