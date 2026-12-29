# Etapa Criar usuário local

Aqui você cria a conta que vai entrar no Windows novo.

<figure><img src="../../.gitbook/assets/etapa-criar-usuario.png" alt="Etapa Criar usuário local com nome, tipo de conta e senha em branco"><figcaption><p>A etapa Criar usuário local, na edição de uma sequência.</p></figcaption></figure>

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

## Campos

| Campo | O que faz | Valores | Padrão |
|---|---|---|---|
| **Nome do usuário** | Usado para entrar no Windows | Até 20 letras ou números | Vazio |
| **Nome de exibição (opcional)** | Nome mostrado pelo Windows | Texto | Vazio |
| **Tipo de conta** | O administrador pode instalar programas e mudar o Windows | **Usuário comum** ou **Administrador** | Usuário comum |
| **Senha** | Fica cifrada. Não aparece depois de salva, nem nos registros, nem no arquivo exportado | Texto | Vazio |
| **Pedir uma senha nova na primeira entrada** | Obriga a trocar | Ligado ou desligado | Ligado |
| **Logon automático** | O Windows liga e já entra nesta conta | **Desligado**, **Só durante a implantação** ou **Sempre** | Desligado |

Com **Só durante a implantação**, o Opidac desliga o logon automático quando a última etapa terminar, dando certo ou não.

{% hint style="warning" %}
Com **Sempre**, quem ligar o computador entra sem senha. Use só em lugar controlado.
{% endhint %}

## Cuidados

- Se nenhuma etapa criar um administrador, ninguém poderá administrar o computador por uma conta local.
- O usuário não pode ter o mesmo nome do computador.
- Nomes de contas e grupos do próprio Windows não são aceitos.

## Se falhar

| Mensagem | O que fazer |
|---|---|
| **A senha não cumpre as regras de senha deste Windows. Use uma maior ou mais variada.** | Troque a senha na etapa e publique de novo |
| **Este nome é de uma conta do próprio Windows. Escolha outro.** | Mude o nome do usuário |
| **O usuário não pode ter o mesmo nome do computador.** | Mude um dos dois |
