# Opidac Atalhos

Com este programa opcional, um link abre uma ferramenta do Windows já no computador certo.

{% hint style="info" %}
Ele ainda não está disponível para baixar, e o site ainda não mostra esses links. A página serve para quem compila o projeto.
{% endhint %}

Ele fica no computador do técnico. Não precisa ser instalado nos computadores gerenciados.

## Registrar

1. Copie `Opidac.Atalhos.exe` para uma pasta fixa do computador. Não use pasta de rede.
2. Abra o Terminal com o seu usuário normal, sem ser administrador.
3. Rode `Opidac.Atalhos.exe registrar`.

| Comando | O que faz |
|---|---|
| `registrar` | Liga os endereços `opidac:` ao programa, só para o seu usuário |
| `situacao` | Mostra se está registrado |
| `remover` | Desfaz o registro. Faça antes de apagar o arquivo |

## Endereços

`opidac://abrir/<acao>?alvo=<COMPUTADOR>`

| Ação | O que abre |
|---|---|
| `rdp` | Área de Trabalho Remota |
| `disco` | Disco C: pela rede |
| `assistencia` | Assistência Remota |
| `gerenciar` | Gerenciamento do Computador |
| `eventos` | Visualizador de Eventos |
| `politicas` | Políticas de Grupo |

O alvo é um nome, um nome completo ou um endereço IP.

## Segurança

- Uma confirmação aparece sempre. Não há como desligar.
- Se você não reconhece o computador, responda **Não**. O Windows pode tentar entrar nele com o seu usuário.
- O programa não recebe nem guarda senha e nunca pede elevação.
