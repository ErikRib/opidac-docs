# Códigos de resultado de instaladores

Aqui você entende o que o código de saída quer dizer e o que o Opidac faz com ele.

## Os códigos que o Opidac trata

| Código | O que significa | O que o Opidac faz |
|---|---|---|
| 0 | Terminou certo | Confere se o programa ficou instalado |
| 3010 | Certo, falta reiniciar | Reinicia o computador sozinho, com 10 segundos de aviso |
| 1641 | Certo, e o próprio instalador já pediu o reinício | Se o reinício não acontecer, o agente reinicia |
| 1618 | Outra instalação está em andamento | Na instalação de um programa, tenta de novo a cada minuto, até o tempo máximo. Em um script, não repete |
| Outro | Depende do instalador | Conta como falha, a não ser que esteja em **Códigos que significam sucesso** |

O 1618 não pode ser código de sucesso, porque nada foi instalado.

## Outros códigos comuns do Windows Installer

Estes não têm tratamento próprio no Opidac: aparecem como falha. O significado é do Windows.

| Código | O que costuma significar | O que conferir |
|---|---|---|
| 1602 | A pessoa cancelou | O instalador abriu uma janela. Falta o parâmetro silencioso |
| 1603 | Erro durante a instalação | O final do registro do instalador, em **Registros** |
| 1619 | O pacote não pôde ser aberto | Se o arquivo está inteiro |
| 1620 | O pacote não é válido | Se é mesmo um MSI |
| 1625 | Uma regra do computador proíbe a instalação | As políticas do Windows |
| 1633 | O pacote não serve para este tipo de processador | Se a versão é de 32, 64 bits ou ARM |
| 1638 | Outra versão do produto já está instalada | Se é preciso remover a antiga |

<figure><img src="../.gitbook/assets/registro-log.png" alt="Log do Editor de Textos na SECRETARIA-01, terminado com o código 1603"><figcaption><p>Uma instalação que terminou com o código 1603.</p></figcaption></figure>

## Código certo, mas resultado de falha

O Opidac não confia só no código. Se a conferência não acha o programa, aparece **O instalador disse que deu certo, mas o programa não ficou instalado.** Quase sempre o nome ou a versão mínima da conferência está errado.

Veja mais em [Problemas com programas](../solucao-de-problemas/programas.md).
