# Fazer o primeiro acesso

Aqui você cria o primeiro administrador e entra no site.

## O aviso do navegador

Na primeira vez, o navegador avisa que não conhece o certificado. Isso é esperado: o servidor criou o próprio.

Só continue se o endereço for o do seu servidor, na sua rede. Para o aviso parar, instale o [certificado](configurador-do-servidor.md#certificado) nos computadores de quem usa o site.

## Criar o primeiro administrador

<figure><img src="../.gitbook/assets/configuracao-inicial.png" alt="Tela Configuração inicial com o código, a primeira conta de administrador e as regras para máquinas novas"><figcaption><p>A configuração inicial aparece uma vez só, no servidor novo.</p></figcaption></figure>

1. Abra o endereço do servidor, como `https://<NOME_DO_SERVIDOR>:8443`.
2. Preencha os campos.
3. Escolha como tratar máquinas novas e reinstaladas.
4. Clique em **Criar administrador e entrar**.

| Campo | Como preencher |
|---|---|
| **Código de configuração** | O código mostrado no fim da instalação |
| **Nome de exibição** | O nome que aparece no site |
| **Nome de usuário** | De 3 a 64 caracteres: letras sem acento, números, ponto, hífen ou sublinhado |
| **Senha** | De 12 a 128 caracteres. Não pode conter o nome de usuário nem ser repetitiva |
| **Confirme a senha** | A mesma senha |

## Escolher como os computadores entram

| Escolha | Opção | O que acontece |
|---|---|---|
| Novas máquinas | **Aguardar aprovação** (recomendado) | O computador fica pendente até alguém aprovar |
| Novas máquinas | **Entrar direto** | Quem tem um código válido já entra liberado |
| Máquina reinstalada | **Religar sozinha** (recomendado) | Volta ao mesmo cadastro e mantém o histórico |
| Máquina reinstalada | **Exigir aprovação** | Espera alguém confirmar |

Em qualquer opção, um hardware que parece clonado é marcado como **Duplicado**.

<figure><img src="../.gitbook/assets/entrar.png" alt="Tela de entrada do Opidac com os campos Usuário e Senha"><figcaption><p>A tela de entrada, usada a partir do segundo acesso.</p></figcaption></figure>

## Se o código venceu

Gere outro no próprio servidor. Só funciona antes da primeira configuração, e o código novo invalida o anterior.

- No [configurador](configurador-do-servidor.md#acesso), abra **Acesso** e clique em **Gerar código**.
- No Terminal como administrador, use `Opidac.Server.exe codigo-configuracao`.
