# Etapa Injetar drivers

Com esta etapa, o Windows novo já liga com os drivers do modelo.

<figure><img src="../../.gitbook/assets/etapa-drivers.png" alt="Etapa Injetar drivers no modo automático pelo modelo"><figcaption><p>A etapa Injetar drivers, na edição de uma sequência.</p></figcaption></figure>

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

## Campos

| Campo | O que faz | Valores | Padrão |
|---|---|---|---|
| **Quais drivers** | De onde vem o pacote | **Automático pelo modelo** ou **Um pacote escolhido** | Automático |
| **Pacote de drivers** | Vai para todos os computadores da sequência | Um pacote publicado | Nenhum |
| **Se não houver pacote para o modelo** | Só no automático | **Seguir com aviso** ou **Não começar a implantação** | Seguir com aviso |
| **Se um driver falhar** | O que fazer quando o Windows não aceita um driver | **Usar o que está em Configurações**, **Seguir com aviso**, **Esperar alguém resolver** ou **Parar a implantação** | Usar o que está em Configurações |

No automático, o Opidac olha o fabricante e o modelo e usa o [pacote ligado a eles](../drivers.md).

Para usar um pacote escolhido só em um modelo, ponha uma condição na etapa.

## Se falhar

Com **Esperar alguém resolver**, o computador fica parado até alguém decidir na página da implantação. Veja [Recomeçar uma implantação](../recomecar.md#quando-um-driver-nao-entra).
