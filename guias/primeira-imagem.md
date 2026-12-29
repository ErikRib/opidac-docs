# Guia: primeira implantação de imagem

Ao terminar, um computador de teste está com o Windows instalado pelo Opidac.

{% hint style="danger" %}
A implantação apaga o disco e está em testes. Use uma máquina virtual ou um computador sem nada importante.
{% endhint %}

## 1. Ligue as partes em testes

Siga [Arquivo de configuração](../administracao/arquivo-de-configuracao.md) e ligue `Opidac:Imagens:Aplicar`. Ligue também as outras chaves de imagem se for usar drivers ou etapas depois da imagem. Reinicie o servidor.

## 2. Guarde a imagem

Siga [Guardar uma imagem do Windows](../imagens/imagens-do-windows.md) e publique.

## 3. Monte a sequência mais simples

1. Em **Sequências de imagem**, clique em **Nova sequência**.
2. Comece por **Só o Windows**.
3. Em **Aplicar imagem**, escolha a imagem e a edição.
4. Salve e publique.

Deixe drivers, programas e domínio para depois que esta funcionar.

## 4. Monte a mídia

Siga [Montar a mídia de boot](../imagens/midia-de-boot.md), com `-AplicarImagem`.

## 5. Implante

1. Ligue o computador de teste pela mídia, em UEFI.
2. No site, abra **Implantar**, aba **Imagens**.
3. Marque o computador e clique em **Implantar imagem**.
4. Leia qual disco será apagado.
5. Clique em **Autorizar e implantar**.

## 6. Acompanhe

Siga [Acompanhar uma implantação](../imagens/acompanhar.md) até **Concluída**.

## Depois que funcionar

Acrescente uma coisa por vez e teste de novo:

1. [Drivers](../imagens/etapas/injetar-drivers.md)
2. [Usuário local](../imagens/etapas/criar-usuario-local.md)
3. [Programas](../imagens/etapas/instalar-programa.md)
4. [Atualizações](../imagens/etapas/instalar-atualizacoes.md)
5. [Domínio](../imagens/etapas/entrar-no-dominio.md)
