# Cuidar dos usuários

Aqui você cria uma pessoa, gera uma senha provisória ou tira o acesso dela.

<figure><img src="../.gitbook/assets/usuarios-lista.png" alt="Lista de usuários com perfil, situação e última entrada"><figcaption><p>A lista de usuários.</p></figcaption></figure>

## Criar

<figure><img src="../.gitbook/assets/criar-usuario.gif" alt="Animação: criar Elisa Modelo com o perfil Técnico"><figcaption><p>Criar uma pessoa. A animação pula a janela da senha provisória: ela aparece logo depois de Criar usuário, uma vez só.</p></figcaption></figure>

1. Abra **Configurações**, **Usuários**.
2. Clique em **Novo usuário**.
3. Preencha os dados e escolha o perfil.
4. Confira e clique em **Criar usuário**.
5. Copie a senha provisória com **Copiar senha** e entregue à pessoa por um meio seguro.
6. Clique em **Já anotei**.

| Campo | Valores |
|---|---|
| **Nome da pessoa** | Até 255 caracteres. É o que aparece no site |
| **Usuário para entrar** | De 3 a 64 caracteres: letras sem acento, números, ponto, hífen ou sublinhado. Não dá para mudar depois |
| **Perfil** | Veja [Perfis e permissões](permissoes.md) |

A senha provisória aparece uma vez só, vale 7 dias e precisa ser trocada na primeira entrada.

## Situações

| Situação | O que significa | O que fazer |
|---|---|---|
| **Ativo** | Pode entrar | Nada |
| **Primeiro acesso pendente** | Ainda não trocou a senha provisória | Esperar |
| **Senha provisória vencida** | Passaram 7 dias | Gerar outra |
| **Bloqueado por tentativas** | Errou a senha 5 vezes | Esperar 15 minutos ou gerar uma senha provisória |
| **Desativado** | Não entra | Reativar, se for o caso |

## Ações

Na lista, clique no nome da pessoa.

<figure><img src="../.gitbook/assets/usuario-editar.png" alt="Janela de edição de usuário com o perfil e o acesso"><figcaption><p>A janela que abre ao clicar no nome.</p></figcaption></figure>

| Botão | O que faz |
|---|---|
| **Salvar** | Guarda o nome e o perfil novos |
| **Gerar senha provisória** | A senha atual deixa de valer, e a pessoa sai de todos os navegadores |
| **Desativar** | A pessoa perde o acesso na hora. O histórico fica |
| **Reativar** | Devolve o acesso |

{% hint style="warning" %}
Desativar uma pessoa ou gerar uma senha provisória para ela também para as implantações que ela pediu e ainda não começaram. Confira as implantações agendadas antes.
{% endhint %}

O último administrador ativo não pode ser desativado. Antes, deixe outra pessoa como administradora, com a senha dela já trocada.

## Regras da senha

- De 12 a 128 caracteres. Uma frase funciona bem.
- Não pode conter o nome de usuário.
- Não pode ser repetitiva.
- Precisa ser diferente da atual.
