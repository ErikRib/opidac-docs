# Criar e publicar um programa

Ao terminar, o programa fica pronto para ser instalado nos computadores.

<figure><img src="../.gitbook/assets/programas-lista.png" alt="Lista de programas com finalidade e versão publicada"><figcaption><p>A lista de programas e scripts.</p></figcaption></figure>

## Antes de começar

- Tenha um instalador `.msi` ou `.exe` que funcione sem perguntas. Veja as [receitas](receitas-silenciosas.md).
- Teste o instalador à mão em um computador de teste.

## Criar

<figure><img src="../.gitbook/assets/adicionar-programa.gif" alt="Animação: criar um item, enviar o instalador, preencher as etapas e publicar"><figcaption><p>Criar e publicar um programa. A janela do Windows para escolher o arquivo não aparece na animação.</p></figcaption></figure>

1. Abra **Conteúdo**, **Programas**.
2. Clique em **Novo item**.
3. Preencha as páginas do assistente.
4. Na revisão, escolha **Salvar rascunho** ou **Publicar**.

Só a versão publicada pode ser instalada.

## Item

| Campo | Valores |
|---|---|
| **Nome** | Como ele aparece na lista. Não pode repetir |
| **Descrição (opcional)** | Uma linha |
| **Finalidade** | **Aplicativo** instala um programa. **Script** executa um `.bat`, `.cmd` ou `.ps1`. Veja [Scripts](scripts.md) |
| **Tipo** | **Arquivo único** ou **Pasta**. Use pasta quando o instalador precisa de outros arquivos ao lado |

## Conteúdo

<figure><img src="../.gitbook/assets/programa-novo-conteudo.png" alt="Novo item com o instalador enviado e a versão preenchida"><figcaption><p>A etapa Conteúdo, com o instalador já enviado.</p></figcaption></figure>

Envie o arquivo ou a pasta, ou escolha algo já guardado. Em uma pasta, escolha qual arquivo instala. Arraste uma pasta só, e não arquivos soltos.

| Campo | Valores |
|---|---|
| **Versão** | Números e pontos, como o Windows mostra. Não pode repetir no mesmo item |

De um `.msi`, o servidor lê o nome e a versão. De um `.exe`, preencha a versão à mão.

Enviar o arquivo não instala nada. Só publicar a versão libera a instalação.

## Instalação

<figure><img src="../.gitbook/assets/programa-novo-instalacao.png" alt="Novo item com a linha de instalação, códigos de sucesso e tempo máximo"><figcaption><p>A etapa Instalação.</p></figcaption></figure>

| Campo | O que faz | Valores | Padrão |
|---|---|---|---|
| **Linha de instalação** | O que é executado, com os parâmetros | Texto, como no CMD ou no PowerShell | Montada a partir do arquivo |
| **Valores secretos** | O valor de cada nome entre chaves da linha, como `{senha}` | De 4 a 200 caracteres, até 10 valores | Vazio |
| **Códigos que significam sucesso** | Os códigos de saída que contam como certo | De 1 a 20 números. O 1618 não é aceito | 0, 3010, 1641 |
| **Pasta de trabalho (opcional)** | Onde o instalador é executado. Só aparece com o tipo **Pasta** | Uma subpasta do próprio conteúdo | A pasta do conteúdo |
| **Tempo máximo, em minutos** | Depois disso, o agente encerra o instalador e confere se o programa ficou instalado | De 1 a 240 minutos | 30 minutos |

{% hint style="warning" %}
Não escreva senha direto na linha. Quem administra o Opidac consegue ler a linha, e uma versão publicada não muda. Use um valor secreto: ele fica cifrado e não aparece depois de salvo.
{% endhint %}

O quadro **O computador vai executar** mostra como a linha ficou.

Endereços de rede ou de internet não são aceitos nos parâmetros. O instalador precisa ter tudo no próprio conteúdo.

## Conferência

<figure><img src="../.gitbook/assets/programa-novo-conferencia.png" alt="Novo item com a escolha de como conferir se o programa ficou instalado"><figcaption><p>A etapa Conferência.</p></figcaption></figure>

É o que prova que o programa ficou instalado. Também evita instalar de novo o que já está lá.

| Jeito | Campos | Quando usar |
|---|---|---|
| **Programa na lista do Windows** (recomendado) | **Nome do programa**, exatamente como aparece no Windows, com pelo menos 3 letras, e **Versão mínima** | Quase sempre |
| **Arquivo no computador** | Caminho do arquivo e versão mínima maior que zero | Quando o programa não aparece na lista |

O arquivo precisa ficar em Arquivos de Programas ou na pasta do Windows.

## Revisão

<figure><img src="../.gitbook/assets/programa-novo-revisao.png" alt="Novo item na revisão, com Salvar rascunho e Publicar"><figcaption><p>A revisão, antes de publicar.</p></figcaption></figure>

A tela mostra tudo o que você escolheu.

| Botão | O que faz |
|---|---|
| **Salvar rascunho** | Guarda, e dá para mudar depois |
| **Publicar** | Libera para uso e trava as opções |

## O que acontece se falhar

Se o código de saída não está na lista de sucesso, ou se a conferência não acha o programa, o resultado é **Falhou**. Veja [Códigos de resultado](codigos-de-resultado.md).
