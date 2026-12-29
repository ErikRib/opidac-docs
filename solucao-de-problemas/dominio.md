# Problemas com o domínio

Aqui você resolve o teste que falha e o computador que não entrou no domínio.

{% hint style="warning" %}
A entrada no domínio está em testes em laboratório.
{% endhint %}

## Conta e senha

| Mensagem | O que fazer |
|---|---|
| **O domínio recusou a conta ou a senha.** | Confira e digite de novo |
| **A senha da conta do domínio venceu.** | Troque no domínio e em **Configurações** |
| **A conta do domínio está bloqueada.** | Desbloqueie no domínio |
| **A conta do domínio está desativada.** | Ative no domínio ou use outra |
| **A conta do domínio não tem permissão para fazer isso neste lugar.** | Dê à conta permissão para criar computadores nessa OU |
| **Esta conta já criou todos os computadores que o domínio deixa. Peça permissão para criar computadores neste lugar.** | Dê a permissão na OU |
| **O servidor não consegue mais abrir a senha da conta do domínio. Digite-a de novo em Configurações.** | Digite a senha de novo |

## Rede e nomes

| Mensagem | O que fazer |
|---|---|
| O DNS não acha o domínio | Confira o nome e se o servidor usa o DNS do domínio |
| **O domínio não respondeu a tempo. Confira se o controlador está ligado e se este servidor chega até ele.** | Confira o controlador e o firewall |
| **Digite o nome DNS do controlador, como servidor.escola.exemplo. O endereço IP não serve.** | Use o nome |
| **O domínio não aceitou uma conversa cifrada. Nada foi enviado.** | Peça a quem cuida do domínio para conferir o controlador |

## Computador

| Mensagem | O que fazer |
|---|---|
| **Já existe um computador com este nome no domínio e ele não é este.** | Escolha outro nome. Só apague o antigo se ninguém o usa |
| **Este computador está desativado no domínio. Ative-o lá antes de continuar.** | Ative no Active Directory |
| **O lugar escolhido no domínio não existe mais. Escolha outra OU.** | Abra a etapa e escolha outra |
| Este computador já está em outra OU, e a conta não pode movê-lo | Mova no domínio ou escolha a OU em que ele está |
| A edição Home do Windows não entra em domínio | Use uma imagem Pro, Education ou Enterprise |
| A hora está diferente da hora do domínio em mais de 5 minutos | Acerte o relógio do computador |
| **Nenhum domínio está configurado no servidor: o computador fica fora de domínio.** | [Configure o domínio](../administracao/dominio.md) |

Se a entrada falhar, o Windows continua instalado. Entre com a conta criada pela etapa [Criar usuário local](../imagens/etapas/criar-usuario-local.md).
