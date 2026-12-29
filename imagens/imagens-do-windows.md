# Guardar uma imagem do Windows

Ao terminar, a imagem fica pronta para ser usada em uma sequência.

<figure><img src="../.gitbook/assets/imagem-pagina.png" alt="Imagem Windows 11 26H2 com a versão publicada e as edições do arquivo"><figcaption><p>A página de uma imagem, com as edições que o arquivo tem.</p></figcaption></figure>

{% hint style="warning" %}
A implantação de imagens está em testes. Só quem tem o perfil **Administrador da plataforma** importa imagens.
{% endhint %}

## Criar

1. Abra **Conteúdo**, **Imagens**, aba **Windows**.
2. Crie um item novo.
3. Envie a imagem.
4. Escolha uma edição pelo nome.
5. Salve como rascunho ou publique.

| Aceita | Não aceita |
|---|---|
| `.wim`, `.esd` e `.iso` do Windows, até 500 GB | Imagem dividida em partes (`.swm`) |

De uma ISO, o servidor procura a imagem do Windows que está dentro dela.

## A lista de edições

| Coluna | O que mostra |
|---|---|
| **Edição** | Nome da edição, como Pro ou Education |
| **Detalhes** | O índice da edição, a versão, arquitetura, idiomas e tamanho depois de aplicada |

A edição Home do Windows não entra em domínio.

As versões funcionam como as de um programa. Veja [Cuidar das versões](../programas/versoes.md).
