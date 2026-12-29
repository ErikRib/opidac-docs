# Perguntas frequentes

Aqui você encontra respostas curtas para as dúvidas mais comuns.

## Já posso baixar o Opidac?

Ainda não. Não há uma versão pública.

## Preciso pagar ou publicar algo para usar na empresa?

Não. Instalar e usar não cria obrigação. Quem modifica o Opidac e o oferece a outras pessoas precisa disponibilizar o código modificado. Veja [Licença](../projeto/licenca.md).

## O servidor precisa de internet?

O servidor não envia dados para os autores. Algumas tarefas usam a internet: baixar o Windows ADK pelo instalador e, nos computadores, instalar atualizações direto da Microsoft.

## Preciso instalar banco de dados ou .NET?

Não. O instalador do servidor já traz tudo.

## Posso instalar o agente fora do Windows?

Não. O agente roda apenas no Windows de 64 bits.

## O que acontece com um computador desligado?

A ordem espera. Na implantação de programas, você escolhe por quanto tempo. Também dá para mandar um sinal para ligar.

## Por que o navegador avisa sobre o certificado?

O servidor cria o próprio certificado, e o navegador não o conhece. Veja [Certificado](../comecar/configurador-do-servidor.md#certificado).

## Por que não consigo instalar programas?

A instalação de programas vem desligada. Veja [Arquivo de configuração](../administracao/arquivo-de-configuracao.md).

## Posso mudar uma versão publicada?

Não. Crie outra versão. Assim, o histórico mostra exatamente o que foi instalado.

## Remover um computador apaga o histórico?

Não. Ele sai da lista, e dá para restaurar em **Mostrar removidos**.

## O Opidac desinstala programas?

Um item em **Conteúdo** só instala. Nos pacotes de programas existe a etapa **Desinstalar programa**, para MSI, mas os pacotes ainda não aparecem na tela de implantação.

## Dá para iniciar computadores pela rede (PXE)?

Essa parte não está pronta. A opção aparece desligada no instalador.

## Dá para mandar uma imagem para um computador ligado, sem ir até ele?

A implantação de imagens está em testes em laboratório. Pelo site, isso hoje é só uma simulação: nada é enviado nem apagado. Veja [Simular pelo site](../imagens/simular-pelo-site.md).
