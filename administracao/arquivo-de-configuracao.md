# Arquivo de configuração do servidor

Aqui você liga partes do Opidac que não têm botão no site.

O arquivo se chama `appsettings.json` e fica na pasta do programa. No padrão, `C:\Program Files\Opidac`.

## Mudar

1. Abra o Bloco de Notas como administrador.
2. Guarde uma cópia do arquivo.
3. Mude o valor e salve.
4. No [configurador](../comecar/configurador-do-servidor.md), abra **Situação** e clique em **Reiniciar**.

{% hint style="warning" %}
Um erro de vírgula ou de aspas impede o servidor de ligar. Se acontecer, devolva a cópia. Nunca escreva senhas neste arquivo.
{% endhint %}

## Ligar a instalação de programas

Vem desligada. Mude dentro de `Opidac`:

```json
"Pacotes": {
  "InstalacaoLigada": true,
  "DownloadsSimultaneos": 8
}
```

Se desligar de novo, o que está esperando não começa, e o que já começou termina.

## Valores

Os dois-pontos separam os níveis do arquivo: `Opidac:Https:Port` é `Port`, dentro de `Https`, dentro de `Opidac`.

| Chave | O que faz | Valores | Padrão |
|---|---|---|---|
| `Opidac:Https:Port` | Porta do servidor. Prefira mudar pelo configurador | De 1 a 65535 | 8443 |
| `Opidac:Pacotes:InstalacaoLigada` | Libera a instalação de programas | `true` ou `false` | `false` |
| `Opidac:Pacotes:DownloadsSimultaneos` | Downloads ao mesmo tempo | De 1 a 200 | 8 |
| `Opidac:Arquivos:TamanhoMaximoGB` | Tamanho máximo de um arquivo | De 1 a 1024 | 500 |
| `Opidac:Arquivos:ReservaLivreGB` | Espaço sempre livre | De 1 a 10240 | 10 |
| `Opidac:Arquivos:EnviosAbertosPorUsuario` | Envios abertos por pessoa | De 1 a 20 | 3 |
| `Opidac:Arquivos:HorasParaAbandonar` | Horas até apagar um envio parado | De 1 a 720 | 24 |
| `Opidac:Arquivos:PastaDeEntrada` | Pasta de onde o servidor importa. Caminho completo em um disco do servidor | Um caminho | Uma pasta dentro dos dados |
| `Opidac:Limites:InscricaoPorMinuto` | Inscrições de agente por endereço | De 10 a 10000 | 60 |
| `Opidac:Limites:AutenticacaoAgentePorMinuto` | Entradas de agente por endereço | De 30 a 100000 | 600 |

Muitos computadores atrás do mesmo endereço, como em uma filial, contam como um só nos dois últimos.

Se alguém mudou os downloads, o tamanho máximo, o espaço livre ou a cópia de imagens entre vizinhos pelo site, vale o que está no site.

## Partes em testes

{% hint style="danger" %}
Ligue só em laboratório. A implantação de imagens apaga discos.
{% endhint %}

| Chave | O que libera | Padrão |
|---|---|---|
| `Opidac:Imagens:Aplicar` | Implantação de imagens | `false` |
| `Opidac:Imagens:Drivers` | Drivers na implantação | `false` |
| `Opidac:Imagens:AgenteNoFim` | O Windows novo entra sozinho no Opidac | `false` |
| `Opidac:Imagens:P2P` | Cópia de imagens entre vizinhos | `false` |
| `Opidac:P2P:Ligado` | Cópia de programas entre computadores | `false` |
| `Opidac:P2P:MiBPorSegundo` | Limite de velocidade da cópia, de 1 a 1024 | 80 |

Estas chaves não vêm escritas no arquivo. Acrescente dentro de `Opidac`, separando com vírgula do que já existe:

```json
"Imagens": {
  "Aplicar": true,
  "Drivers": true
}
```

Para `AgenteNoFim`, informe também o programa do agente, em um disco do servidor:

| Chave | O que é |
|---|---|
| `Opidac:Imagens:Agentes:x64:Arquivo` | Caminho completo do programa |
| `Opidac:Imagens:Agentes:x64:Sha256` | O SHA-256 dele |
| `Opidac:Imagens:Agentes:x64:Versao` | A versão |
