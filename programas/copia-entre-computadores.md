# Copiar entre computadores

Com esta opção, computadores vizinhos dividem o envio de um arquivo, e o servidor trabalha menos.

{% hint style="warning" %}
Esta parte está em testes em laboratório e vem desligada.
{% endhint %}

## Como funciona

1. Os computadores que recebem o mesmo arquivo, na mesma rede, se dividem.
2. Cada um baixa partes do servidor e pega o resto dos vizinhos.
3. Cada parte é conferida antes de ser usada.
4. Se um vizinho falhar, o computador continua pelo servidor.

Pela porta entre computadores passam só partes do arquivo, nunca ordens.

## Programas

Liga no [arquivo de configuração](../administracao/arquivo-de-configuracao.md) do servidor, em `Opidac:P2P:Ligado`. O computador só participa se:

- está no cabo e na tomada;
- usa uma rede marcada como privada ou de domínio no Windows;
- a conexão não é limitada por franquia.

O agente abre a porta TCP 49731 no firewall do computador só durante a distribuição e só para a mesma rede.

## Imagens

Precisa das duas coisas:

- a opção **Copiar imagens entre computadores vizinhos**, em [Configurações](../administracao/configuracoes-implantacao.md);
- a mídia de boot montada com `-P2PImagem`.

Os computadores precisam estar no cabo, na mesma rede. Sem isso, cada um continua baixando do servidor.
