# Etapas de um pacote de programas

Aqui você vê cada etapa que um pacote pode ter e os campos dela.

{% hint style="warning" %}
Os pacotes ainda não podem ser enviados aos computadores. Veja [Montar um pacote de programas](pacotes-de-programas.md).
{% endhint %}

<figure><img src="../.gitbook/assets/pacote-etapa-adicionar.png" alt="Janela Adicionar etapa do pacote de programas"><figcaption><p>A janela Adicionar etapa.</p></figcaption></figure>

## Campos de toda etapa

| Campo | O que faz | Valores | Padrão |
|---|---|---|---|
| **Nome da etapa** | Aparece no roteiro | Até 200 caracteres | O nome do tipo |
| **Etapa ligada** | Desligada, a etapa é pulada | Ligada ou desligada | Ligada |
| **Se der certo** | Para onde ir | Próxima etapa, terminar com sucesso, parar com falha ou uma etapa mais à frente | Próxima etapa |
| **Se falhar** | Para onde ir | As mesmas opções | Parar com falha |

No roteiro, os botões de cada etapa editam, mudam a ordem, copiam e retiram. **Guardar como etapa padrão** deixa a etapa pronta para outros pacotes.

Uma etapa só pode ir para outra que vem depois.

## Instalar programa

<figure><img src="../.gitbook/assets/pacote-etapa-programa.png" alt="Etapa Instalar programa com o que fazer se der certo ou falhar"><figcaption><p>A etapa Instalar programa.</p></figcaption></figure>

Instala uma versão publicada em **Programas** e confere se deu certo.

| Campo | Valores |
|---|---|
| **Programa e versão** | Uma versão publicada. O comando e a conferência já vêm dela |

## Executar comando

<figure><img src="../.gitbook/assets/pacote-etapa-comando.png" alt="Etapa Executar comando com códigos de sucesso"><figcaption><p>A etapa Executar comando.</p></figcaption></figure>

| Campo | O que faz | Valores | Padrão |
|---|---|---|---|
| **Comando** | Uma linha de comando do Windows | Uma linha só, sem senha | Vazio |
| **Códigos de sucesso** | Códigos que contam como certo | Até 20 números, sem repetir | 0, 1641, 3010 |

## Executar script

<figure><img src="../.gitbook/assets/pacote-etapa-script.png" alt="Etapa Executar script com o arquivo ajustar-energia.ps1"><figcaption><p>A etapa Executar script.</p></figcaption></figure>

| Campo | O que faz | Valores | Padrão |
|---|---|---|---|
| **Arquivo do script** | O script que roda | Um `.ps1` ou `.bat` já guardado no servidor | Nenhum |
| **Parâmetros (opcional)** | Vão para o script. Não ponha senha | Texto | Vazio |
| **Códigos de sucesso** | Códigos que contam como certo | Até 20 números | 0, 1641, 3010 |

## Fechar programa

<figure><img src="../.gitbook/assets/pacote-etapa-fechar.png" alt="Etapa Fechar programa com o nome do executável"><figcaption><p>A etapa Fechar programa.</p></figcaption></figure>

| Campo | O que faz | Padrão |
|---|---|---|
| **Nome do programa** | Como aparece no Gerenciador de Tarefas, por exemplo `leitor.exe` | Vazio |
| **Fechar também o que ele abriu** | Encerra os programas abertos por ele | Desligado |
| **Fechar mesmo sem responder. O que não foi salvo se perde.** | Encerra à força | Desligado |

## Desinstalar programa

<figure><img src="../.gitbook/assets/pacote-etapa-desinstalar.png" alt="Etapa Desinstalar programa pedindo o código do produto"><figcaption><p>A etapa Desinstalar programa.</p></figcaption></figure>

| Campo | O que faz | Padrão |
|---|---|---|
| **Código do produto** | O código do MSI, entre chaves | Vazio |
| **Códigos de sucesso** | Códigos que contam como certo | 0, 1641, 3010 |

## Conferir condição

<figure><img src="../.gitbook/assets/pacote-etapa-condicao.png" alt="Etapa Conferir condição pelo nome do computador"><figcaption><p>A etapa Conferir condição.</p></figcaption></figure>

Escolhe o caminho conforme o computador. Nesta etapa, os campos se chamam **Se for verdade** e **Se não for**. O padrão dos dois é ir para a próxima etapa.

| **O que conferir** | **Regra** |
|---|---|
| Fabricante, Modelo, Nome do computador, Sistema | é igual a, não é igual a, contém, não contém |
| Programa instalado | está instalado, não está instalado |
| Arquivo | existe, não existe |

## Reiniciar o computador

<figure><img src="../.gitbook/assets/pacote-etapa-reiniciar.png" alt="Etapa Reiniciar o computador no pacote"><figcaption><p>A etapa Reiniciar o computador.</p></figcaption></figure>

Avisa por 10 segundos, reinicia e continua na etapa seguinte. A pessoa vê o motivo e quem pediu.
