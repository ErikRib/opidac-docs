# Fazer e restaurar cópias do banco

Aqui você protege os dados do Opidac e volta para uma cópia quando precisa.

{% hint style="warning" %}
A cópia serve para voltar neste mesmo servidor. Ela não leva o certificado, as chaves, as imagens nem os pacotes. Se o computador for perdido, ela sozinha não basta.
{% endhint %}

## Configurar a cópia diária

1. Abra o configurador do servidor, página **Cópias**.
2. Preencha os campos.
3. Clique em **Conferir e aplicar**.

| Campo | O que faz | Valores | Padrão |
|---|---|---|---|
| **Copiar o banco todos os dias** | Liga a cópia diária | Ligado ou desligado | Ligado |
| **Horário** | Hora do servidor | Como 03:00 | 03:00 |
| **Quantas guardar** | As diárias mais velhas são apagadas. As manuais e as feitas antes de atualizar, nunca | De 1 a 365 | 14 |
| **Onde guardar** | De preferência em outro disco ou em outro computador | Uma pasta | A pasta `copias`, nos dados |

### Guardar em uma pasta de rede

1. Crie uma pasta só para isso.
2. Dê permissão de alteração, no compartilhamento e na pasta, para a conta do servidor: o nome do computador seguido de `$`.
3. Escreva o caminho em **Onde guardar**, como `\\<SERVIDOR>\<PASTA>`.

Se os dois computadores não estão no mesmo domínio, use um disco do próprio servidor.

## Copiar agora

Clique em **Copiar agora**. Faça isso antes de uma mudança grande.

## Restaurar

{% hint style="danger" %}
Tudo o que mudou depois da cópia deixa de valer. O servidor para durante a troca.
{% endhint %}

1. Na página **Cópias**, clique em **Restaurar uma cópia**.
2. Escolha pela data e pela origem.
3. Clique em **Restaurar** e espere.
4. Entre no site e confira computadores e usuários.

O banco de agora é guardado antes, para você poder voltar.

| Origem | De onde veio |
|---|---|
| diária | Cópia automática |
| manual | **Copiar agora** |
| antes de atualizar | Feita na troca de versão |
| guardada antes de restaurar | O banco que estava em uso |

## Proteger o resto

Guarde à parte, em lugar seguro, os instaladores, as imagens e os drivers originais. Eles não entram na cópia do banco.

As mensagens de erro estão em [Problemas com cópias](../solucao-de-problemas/copias.md).
