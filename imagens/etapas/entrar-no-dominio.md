# Etapa Entrar no domínio

Com esta etapa, o computador sai da implantação dentro do Active Directory.

<figure><img src="../../.gitbook/assets/etapa-entrar-dominio.png" alt="Etapa Entrar no domínio com a pergunta na hora e o lugar no domínio"><figcaption><p>A etapa Entrar no domínio, na edição de uma sequência.</p></figcaption></figure>

{% hint style="warning" %}
A entrada no domínio está em testes em laboratório.
{% endhint %}

Antes, [configure o domínio](../../administracao/dominio.md). O servidor cria o computador no Active Directory, e a conta e a senha do domínio nunca vão para o computador.

## Campos

| Campo | O que faz | Valores | Padrão |
|---|---|---|---|
| **Quando entrar no domínio** | Quem decide | **Perguntar na hora**: a pessoa escolhe sim ou não, no WinPE ou no site. **Sempre entrar**: sem perguntar | Perguntar na hora |
| **Onde o computador fica** | A OU, que decide quais regras o computador recebe | Lugar padrão do domínio ou **Escolher a OU** | Lugar padrão |

## Regras

- Só uma por sequência.
- Fica sempre depois da imagem, dos drivers e do usuário local.
- Um computador que já existe no domínio continua na OU dele, a não ser que você escolha outra.
- A edição Home do Windows não entra em domínio.
- Nunca é feita com o acesso **Sem login** no WinPE.

{% hint style="info" %}
Tenha também a etapa **Criar usuário local**. Se a entrada no domínio falhar, é com essa conta que alguém entra no Windows.
{% endhint %}

## Se falhar

As mensagens estão em [Problemas com o domínio](../../solucao-de-problemas/dominio.md).
