# Problemas com a implantação de imagens

Aqui você descobre por que uma sequência não começa ou parou no meio.

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

## Não dá para publicar

| Mensagem | O que fazer |
|---|---|
| **Falta a etapa Aplicar imagem.** | Adicione a etapa |
| **Deixe só uma etapa Aplicar imagem ligada.** | Desligue as outras |

## Não dá para autorizar

| Mensagem | O que fazer |
|---|---|
| **A implantação de imagens está desligada neste servidor.** | Ligue no [arquivo de configuração](../administracao/arquivo-de-configuracao.md) |
| **A instalação de drivers está desligada.** | Ligue `Opidac:Imagens:Drivers` ou tire a etapa |
| Esta sequência tem etapas depois da imagem | Ligue `Opidac:Imagens:AgenteNoFim` |
| **Esta sequência instala programas, e a instalação de programas está desligada neste servidor.** | Ligue a instalação de programas |
| Não há pacote de drivers para o modelo | Publique um [pacote](../imagens/drivers.md) ou mude a etapa para seguir com aviso |
| **Este computador tem mais de um disco. Use uma sequência com a etapa Preparar o disco.** | Adicione a [etapa](../imagens/etapas/preparar-o-disco.md) e escolha o disco |
| **Já existe uma implantação em andamento para este computador.** | Espere, cancele ou libere o computador |

## Não passou na conferência

Nada foi apagado. A tela mostra tudo o que falta. Veja [Conferir computador](../imagens/etapas/conferir-computador.md).

## Parou no meio

| Situação | O que fazer |
|---|---|
| Espera uma decisão sobre um driver | Escolha na página da implantação. Veja [Recomeçar](../imagens/recomecar.md#quando-um-driver-nao-entra) |
| **Sem contato** | Veja se o computador está ligado e na rede |
| **Falhou** | Leia a **Linha do tempo**, corrija e use **Recomeçar** |
| **Recusada pelo computador** | O disco não foi alterado. Atualize o WinPE com F5 e autorize de novo |
| Terminou, mas falta entrar no domínio | Veja [Domínio](dominio.md) |

## O Windows novo não aparece no Opidac

1. Veja se a chave `AgenteNoFim` está ligada.
2. Veja se o Windows novo tem rede. Pode faltar o driver da placa.
3. Siga [Problemas com o agente](agente.md).
