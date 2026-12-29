# Configurar o domínio

Ao terminar, as sequências conseguem colocar computadores no Active Directory.

<figure><img src="../.gitbook/assets/configuracoes-dominio.png" alt="Configurações de domínio com escola.exemplo e a senha guardada"><figcaption><p>A parte Domínio das configurações.</p></figcaption></figure>

{% hint style="warning" %}
A entrada no domínio está em testes em laboratório.
{% endhint %}

## Antes de começar

Crie uma conta no domínio só para isso. Ela precisa apenas criar computadores na OU certa. Não use um administrador do domínio.

## Configurar

1. Abra **Configurações**, **Geral**, **Domínio**.
2. Preencha os campos.
3. Clique em **Salvar**.
4. Clique em **Testar**.

| Campo | O que é | Valores |
|---|---|---|
| Domínio | O nome completo | Com ponto, como `escola.exemplo` |
| **Controlador de domínio (opcional)** | O servidor do domínio | Nome DNS. O endereço IP não serve. Em branco, o Opidac procura um |
| Conta | Quem cria os computadores | `usuario@dominio` ou `DOMINIO\usuario` |
| Senha | A senha da conta. Fica cifrada no servidor e nunca vai para os computadores | Em branco, continua a guardada |

Ao mudar o domínio, o controlador ou a conta, digite a senha de novo.

## Usar

Adicione a etapa [Entrar no domínio](../imagens/etapas/entrar-no-dominio.md) em uma sequência.

## Remover

**Remover** faz o Opidac esquecer o domínio. Nada muda no Active Directory, e os computadores que já entraram continuam nele.

Se o teste falhar, veja [Problemas com o domínio](../solucao-de-problemas/dominio.md).
