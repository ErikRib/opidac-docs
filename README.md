# O que é o Opidac

Aqui você entende para que serve o Opidac e o que já dá para fazer com ele.

<figure><img src=".gitbook/assets/visao-geral.png" alt="Visão geral com computadores online, instalações, falhas e espaço no servidor"><figcaption><p>A Visão geral, primeira tela depois de entrar.</p></figcaption></figure>

O Opidac é uma ferramenta de código aberto para cuidar de computadores Windows pela rede, usando o navegador.

{% hint style="warning" %}
O Opidac está em desenvolvimento e ainda não tem uma versão pública para baixar. Esta documentação cresce junto com ele, e os detalhes podem mudar.
{% endhint %}

## Para que serve

| Parte | O que você faz | Situação |
|---|---|---|
| Inventário | Vê os computadores, o modelo, o Windows instalado e o último contato | Em desenvolvimento |
| Grupos | Organiza os computadores e escolhe todos de uma vez | Em desenvolvimento |
| Programas | Publica um programa uma vez e instala em vários computadores | Em desenvolvimento |
| Registros e auditoria | Sabe o que foi feito, quando e por quem | Em desenvolvimento |
| Imagens do Windows | Instala o Windows com uma sequência de etapas | Em testes em laboratório |
| Entrada no domínio | Coloca o computador no Active Directory durante a implantação | Em testes em laboratório |
| Cópia entre computadores | Divide o envio de arquivos entre computadores vizinhos | Em testes em laboratório |

As páginas de partes em testes trazem um aviso no começo.

## As imagens desta documentação

As capturas e animações usam dados inventados: pessoas, computadores, programas, endereços e números são só exemplos.

## Segurança

- A comunicação usa sempre HTTPS.
- Não existe senha padrão.
- Cada pessoa só faz o que a permissão dela deixa.
- O agente só aceita ordens assinadas pelo servidor.
- A auditoria só aceita registros novos. Mudar ou apagar um registro antigo é detectado.
- Os dados ficam no seu servidor. O Opidac não envia nada para os autores.

## Por onde começar

1. Veja [como funciona](inicio/como-funciona.md).
2. Confira os [requisitos](comecar/requisitos.md).
3. Siga o guia da [primeira instalação](guias/primeira-instalacao.md).

O Opidac usa a licença GNU AGPL-3.0. Veja [Licença](projeto/licenca.md).
