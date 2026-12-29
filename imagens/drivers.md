# Guardar drivers

Aqui você liga uma pasta de drivers aos modelos de computador que precisam dela.

<figure><img src="../.gitbook/assets/drivers-lista.png" alt="Página Imagens, aba Drivers, com pacotes por fabricante e modelo"><figcaption><p>Os pacotes de drivers, por fabricante e modelo.</p></figcaption></figure>

{% hint style="warning" %}
Em testes. Só quem tem o perfil **Administrador da plataforma** importa drivers.
{% endhint %}

## Criar

1. Baixe os drivers no site do fabricante e extraia para uma pasta.
2. Abra **Conteúdo**, **Imagens**, aba **Drivers**.
3. Crie um item novo e envie a pasta.
4. Preencha o fabricante e os modelos.
5. Espere a conferência da assinatura.
6. Publique.

| Campo | Valores |
|---|---|
| **Fabricante** | Um dos que estão no inventário, ou outro |
| **Modelos** | Um ou mais modelos do inventário. Use **Outro modelo** para escrever um que ainda não existe lá |

O nome precisa ser o que o computador informa. O jeito mais seguro é escolher da lista.

## Conferência da assinatura

<figure><img src="../.gitbook/assets/drivers-pagina.png" alt="Pacote Drivers EX-300 com a assinatura conferida de cada driver"><figcaption><p>Um pacote com a assinatura de cada driver conferida.</p></figcaption></figure>

| Resultado | O que acontece |
|---|---|
| **Conferida** | O driver pode ser usado |
| **Não foi possível conferir** | O driver fica de fora |
| **Recusada** | O driver fica de fora |

Se nenhum driver da pasta teve a assinatura conferida, não dá para publicar. Programas que estejam na pasta nunca são executados.

Para usar os drivers, a sequência precisa da etapa [Injetar drivers](etapas/injetar-drivers.md).
