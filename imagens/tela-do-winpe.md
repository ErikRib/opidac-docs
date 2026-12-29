# Usar a tela do WinPE

Aqui você entende o que aparece no computador ligado pela mídia de boot e quais teclas usar.

{% hint style="warning" %}
Em testes em laboratório.
{% endhint %}

## O que ela faz ao ligar

1. Prepara a rede.
2. Procura o servidor e confere a impressão digital.
3. Lê o modelo e os discos.
4. Mostra o login, a lista de sequências ou o aviso para autorizar no site.

O código mostrado na tela vale por 10 minutos.

## Teclas no diagnóstico

| Tecla | O que faz |
|---|---|
| F5 ou A | Confere tudo de novo |
| R | Reinicia, depois de confirmar com S |
| D | Desliga, depois de confirmar com S |
| C | Abre a linha de comando. `exit` volta |
| T | Mostra os textos com ou sem acentos |
| X | Desiste da sessão |
| Setas, PageUp e PageDown | Rolam a tela |

{% hint style="danger" %}
A linha de comando do WinPE tem todos os poderes sobre os discos. O que for digitado ali não passa pelas proteções do Opidac.
{% endhint %}

A linha de comando, reiniciar e desligar ficam bloqueados durante uma implantação.

## Teclas na lista de sequências

| Tecla | O que faz |
|---|---|
| Tab | Próximo campo |
| Setas | Escolhem na lista, abrem e fecham pastas |
| Enter | Abre, continua ou confirma |
| Esc | Volta |
| F5 | Atualiza |

## Teclas durante a implantação

| Tecla | O que faz |
|---|---|
| Esc | Cancela durante a contagem, antes de apagar o disco |
| E | Mostra ou esconde as etapas |

Depois que o disco começa a ser apagado, não dá para cancelar pelo computador.
