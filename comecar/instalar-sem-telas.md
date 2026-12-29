# Instalar o servidor sem telas

Aqui você instala ou desinstala o servidor por linha de comando.

{% hint style="info" %}
Instalar assim é aceitar os termos mostrados na primeira tela do instalador.
{% endhint %}

## Instalar

Abra o Terminal como administrador:

```
Opidac-Servidor-<versão>.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

| Opção | O que faz | Padrão |
|---|---|---|
| `/PORTA=8443` | Porta HTTPS, de 1 a 65535 | 8443 |
| `/NOME=<NOME_DO_SERVIDOR>` | Nome do servidor na rede. Entra no certificado | O nome deste computador |
| `/PASTADADOS="<PASTA>"` | Pasta dos dados | `C:\ProgramData\Opidac` |
| `/PASTAIMAGENS="<PASTA>"` | Pasta das imagens e pacotes | `conteudo`, nos dados |
| `/FIREWALL=1` | 1 cria a regra para a rede local. 0 não cria | 1 |
| `/ADK=1` | Baixa e instala o Windows ADK, com os termos da Microsoft | 0 |
| `/DIR="<PASTA>"` | Pasta do programa, dentro de Arquivos de Programas | `C:\Program Files\Opidac` |
| `/LOG="<ARQUIVO>"` | Grava o registro da instalação | Não grava |

## Gerar o código do administrador

Nesse modo, nenhum código é gerado. Depois da instalação, use:

```
"C:\Program Files\Opidac\Opidac.Server.exe" codigo-configuracao
```

## Códigos de saída

| Código | O que significa | O que fazer |
|---|---|---|
| 0 | Deu certo | Nada |
| 4 ou 5 | Falhou na cópia dos arquivos | Leia o arquivo de `/LOG` |
| 7 | Não pôde começar | Leia o arquivo de `/LOG`. O configurador pode estar no meio de uma mudança |
| 20 | Instalado, mas a porta ainda não respondeu | Espere. O banco pode estar sendo atualizado |
| 21 | Atualizado, mas o serviço não ligou e o banco já tinha mudado | Veja o motivo no registro. A versão antiga não foi recolocada |
| 22 | O serviço não pôde ser configurado ou ligado | Tudo foi desfeito. Leia o registro |
| 23 | Servidor funcionando, sem o Windows ADK | Instale o ADK depois, se for montar a mídia de boot |

## Na atualização

`/PORTA`, `/PASTADADOS` e `/DIR` são recusados se forem diferentes do que já está instalado. `/NOME` e `/PASTAIMAGENS` também não mudam na atualização. Para mudar, use o [configurador](configurador-do-servidor.md).

## Desinstalar

{% hint style="danger" %}
`/APAGARDADOS=1` apaga o banco, as chaves, o conteúdo e as cópias. Não tem volta.
{% endhint %}

```
"C:\Program Files\Opidac\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

Sem `/APAGARDADOS=1`, os dados ficam guardados.
