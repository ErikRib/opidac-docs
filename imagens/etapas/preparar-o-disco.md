# Etapa Preparar o disco

Aqui você escolhe as partições, o disco que recebe o Windows e o que fazer com um segundo disco.

<figure><img src="../../.gitbook/assets/etapa-preparar-disco.png" alt="Etapa Preparar o disco com as partições e o aviso de que o disco é apagado"><figcaption><p>A etapa Preparar o disco, na edição de uma sequência.</p></figcaption></figure>

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

{% hint style="danger" %}
Tudo o que há no disco do Windows é apagado. O disco escolhido aparece em **Implantar**, antes de você autorizar.
{% endhint %}

Sem esta etapa, a imagem usa a inicialização e o resto do disco para o Windows.

## Divisão padrão

| Partição | Tamanho |
|---|---|
| **Inicialização (EFI)** | 260 MB |
| **Windows** | O resto do disco |
| **Recuperação** | 1024 MB |

## Campos de uma partição

| Campo | Valores |
|---|---|
| **Nome da partição** | Até 32 caracteres: letras, números, espaço, parênteses, - e _ |
| **Para que serve** | **Inicialização (EFI)**, **Windows**, **Recuperação** ou **Dados** |
| **Tamanho** | Número inteiro. Em branco, usa o resto do disco |
| **Medida** | MB, GB ou % |

## Regras

- São até 12 partições.
- A EFI é a primeira e vai de 260 a 1024 MB.
- Existe uma partição do Windows, e só uma.
- A recuperação tem pelo menos 500 MB.
- Uma partição de dados tem pelo menos 100 MB.
- Só uma partição pode ficar com o resto do disco.
- No Windows precisam caber o sistema, a imagem baixada e mais 17 GB de folga.

O Windows novo escolhe a letra das partições de dados. Em geral, a primeira recebe a letra D.

## Qual disco recebe o Windows

| Opção | Quando não começa |
|---|---|
| **O único disco interno** (padrão) | Com dois ou mais discos |
| **O menor disco interno** | Se houver empate de tamanho |

Pendrive e disco externo nunca são escolhidos.

## Disco de dados

**Adicionar disco** inclui o outro disco interno.

| Campo | Opções |
|---|---|
| O que já está no disco de dados | **Manter os arquivos**: nada é apagado; se o disco estiver vazio, vira uma partição com o nome Dados. **Apagar e dividir**: apaga e usa as partições escolhidas |
| **Se o computador não tiver este disco** | **Seguir com aviso** ou **Parar antes de apagar** |

{% hint style="danger" %}
**Apagar e dividir** apaga também o segundo disco.
{% endhint %}

## Se falhar

Se algo não couber no computador, a implantação para antes de apagar.
