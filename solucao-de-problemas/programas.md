# Problemas com programas e scripts

Aqui você descobre por que uma instalação falhou.

Comece pelo log: em **Registros**, abra a linha e clique em **Ver log**.

## Não começa

| Mensagem | O que fazer |
|---|---|
| **A instalação de programas está desligada neste servidor.** | [Ligue](../administracao/arquivo-de-configuracao.md) e reinicie o servidor |
| **Só administradores podem publicar e executar scripts.** | Peça a um administrador da plataforma |
| Fica em **Aguardando** | O computador está desligado ou espera a vez de baixar |
| **A conta que pediu esta implantação foi desativada, perdeu a permissão ou está com senha provisória.** | Peça a outra pessoa para implantar de novo |
| **Venceu sem executar** | O prazo acabou. Implante de novo com um prazo maior |

## Terminou certo

| Mensagem | O que significa |
|---|---|
| **Programa instalado.** | A conferência achou o programa |
| **O programa já estava instalado: nada foi feito.** | A conferência já dava certo antes |
| **O programa foi instalado por outra instalação que estava em andamento.** | Outra pessoa ou ferramenta instalou |
| **Script executado.** | O código de saída está na lista de sucesso |

## Falhou

| Mensagem | Causa provável | O que fazer |
|---|---|---|
| **O instalador terminou com erro.** | Depende do código | Veja [Códigos de resultado](../programas/codigos-de-resultado.md) e o final do log |
| **O instalador disse que deu certo, mas o programa não ficou instalado.** | Nome ou versão mínima errados na conferência | Compare com a lista do Windows. Corrija em uma versão nova |
| **O instalador terminou com erro, embora o programa conste como instalado.** | Aviso do instalador, ou instalação incompleta | Abra o programa no computador. Se o código for normal, inclua nos de sucesso |
| O tempo máximo acabou e o instalador foi encerrado | Uma janela ficou esperando, ou o tempo é curto | Confira o parâmetro silencioso. Depois aumente o tempo |
| **O tempo máximo acabou antes de o instalador começar. Nada foi executado.** | O download demorou | Aumente o tempo ou implante em grupos menores |
| **Outra instalação está em andamento neste computador e não terminou a tempo. Nada foi instalado.** | O Windows instala uma coisa por vez | Reinicie o computador e tente de novo |
| **O servidor não tem mais o arquivo deste programa. Nada foi executado.** | O arquivo sumiu do servidor | [Envie o mesmo arquivo](../programas/arquivos-enviados.md) de novo |
| **O arquivo recebido não é o que está na ordem (o SHA-256 não confere). Nada foi executado.** | O arquivo mudou no caminho ou no disco | Tente de novo. Se repetir, envie o arquivo outra vez e confira o disco |
| Falta espaço em disco | O computador está cheio | Libere espaço. Sobra sempre 1 GB livre |
| **O script terminou com erro.** | Código fora da lista de sucesso | Leia o log e rode o script à mão em um computador de teste |

## Resultado desconhecido

O agente parou no meio, por exemplo porque o computador foi desligado. Ele não repete sozinho, para não estragar nada.

1. Veja no computador se o programa está lá.
2. Se não estiver, implante de novo.

## A tela recusa a linha de instalação

| Mensagem | O que fazer |
|---|---|
| **Falta fechar as aspas nos parâmetros.** | Feche as aspas |
| **O código 1618 significa que nada foi instalado e não pode ser de sucesso.** | Tire o 1618 da lista |
| **A linha ou o conteúdo mudou. Digite os valores secretos de novo.** | Digite os valores de novo |
| **Falta o valor de um nome entre chaves.** | Preencha todos os valores secretos |

As regras de MSI estão nas [receitas](../programas/receitas-silenciosas.md#msi).
