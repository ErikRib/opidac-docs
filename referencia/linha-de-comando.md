# Linha de comando do servidor

Aqui você vê os comandos que rodam no próprio servidor.

Abra o Terminal como administrador e entre na pasta do programa. No padrão, `C:\Program Files\Opidac`.

| Comando | O que faz |
|---|---|
| `Opidac.Server.exe ajuda` | Mostra os comandos |
| `Opidac.Server.exe codigo-configuracao` | Cria o código do primeiro administrador. Vale 1 hora |
| `Opidac.Server.exe token criar` | Cria um código de instalação do agente. Aparece uma vez |
| `Opidac.Server.exe token listar` | Lista os códigos, sem mostrar o valor |
| `Opidac.Server.exe token revogar <id>` | Cancela um código. Inscrições novas com ele são recusadas |
| `Opidac.Server.exe certificado` | Mostra a validade e a impressão digital |
| `Opidac.Server.exe auditoria verificar` | Confere os registros da auditoria e diz onde quebrou, se quebrou |
| `Opidac.Server.exe banco` | Mostra a última atualização do banco. Só lê |
| `Opidac.Server.exe servico situacao` | Mostra a situação do serviço |
| `Opidac.Server.exe servico iniciar` | Liga o serviço |
| `Opidac.Server.exe servico parar` | Para o serviço |

## Opções de token criar

| Opção | Valores |
|---|---|
| `--validade` | Número com `m`, `h` ou `d`, como `24h`. Até `30d` |
| `--usos` | De 1 a 10000 |
| `--nota` | Um texto para você lembrar, até 255 caracteres |

```
Opidac.Server.exe token criar --validade 24h --usos 10 --nota "Sala de aula"
```

{% hint style="warning" %}
Não salve o código em arquivo nem em script compartilhado.
{% endhint %}

## Agente

No computador gerenciado, como administrador:

| Comando | O que faz |
|---|---|
| `Opidac.Agent.exe diagnostico` | Mostra se o computador está inscrito e onde fica a chave |

O agente fica em `C:\Program Files\Opidac\Agente`.

## Outra pasta de dados

Se os dados não estão na pasta padrão, acrescente `--Opidac:DataDirectory=<PASTA>` ao comando.
