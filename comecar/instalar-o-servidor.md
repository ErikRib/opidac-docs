# Instalar o servidor

Ao terminar, o servidor está funcionando e você tem o código para criar o primeiro administrador.

{% hint style="warning" %}
O instalador ainda não está disponível para baixar. Esta página mostra como a instalação funciona.
{% endhint %}

## Antes de começar

- Confira os [requisitos](requisitos.md).
- Escolha um computador que fique sempre ligado.
- Escolha o nome que os outros computadores vão usar para achar o servidor. Ele precisa apontar para este computador no DNS da rede.
- Decida onde guardar as imagens e os pacotes. Eles podem ficar em outro disco.

## Instalar

1. Abra o instalador como administrador. Ele ainda não tem assinatura digital, então o Windows avisa que o editor é desconhecido.
2. Leia os termos e marque **Li e aceito**.
3. Em **Configure o servidor**, confira os campos.
4. Em **Confira antes de instalar**, resolva o que aparecer como erro. Até aqui, nada foi mudado.
5. Instale e espere terminar.

| Campo | O que é | Valor inicial |
|---|---|---|
| **Nome do servidor na rede** | Nome usado pelos computadores. Entra no certificado. Aceita letras, números, ponto e hífen | O nome deste computador |
| **Porta** | Porta HTTPS do site e dos agentes, de 1 a 65535 | 8443 |
| **Pasta dos dados** | Banco, chaves e cópias de segurança. A raiz do disco não serve | `C:\ProgramData\Opidac` |
| **Pasta das imagens e pacotes** | Arquivos grandes | A pasta `conteudo`, dentro dos dados |
| **Liberar a porta no firewall, só para a rede local** | Cria a regra no Firewall do Windows | Marcado |
| **Preparar para montar a imagem de boot** | Baixa e instala o Windows ADK da Microsoft, que tem termos próprios | Desmarcado |

A opção de iniciar computadores pela rede (PXE) aparece desligada, porque essa parte não está pronta.

O programa fica em `C:\Program Files\Opidac` e liga junto com o Windows.

## O que é conferido antes

| Linha | Quando chama atenção |
|---|---|
| **Memória** | Abaixo do recomendado, que é 4 GB |
| **Porta** | Se outro programa já usa a porta, você precisa escolher outra |
| **Nome do servidor** | Se o nome ainda não aponta para este computador, ajuste o DNS |
| **Espaço para os dados** | Menos de 2 GB impede. O recomendado é 5 GB |
| **Espaço para imagens** | Menos de 2 GB impede. O recomendado é 100 GB |

## Copiar o código do primeiro administrador

A página **Crie o primeiro administrador** mostra um código. Ele vale 1 hora, serve uma vez e não aparece de novo.

1. Clique em **Copiar código**.
2. Clique em **Abrir o site**.
3. Siga o [primeiro acesso](primeiro-acesso.md).

{% hint style="warning" %}
Quem tiver este código antes de você pode criar o administrador. Não o envie por mensagem nem o salve em arquivo.
{% endhint %}
