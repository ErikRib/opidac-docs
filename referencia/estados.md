# Estados e o que significam

Use esta página para entender uma situação que apareceu na tela.

## Computadores

| Estado | O que significa | O que fazer |
|---|---|---|
| **Online** | Falou com o servidor há pouco | Nada |
| **Sem contato** | Mais de 3 minutos sem notícia. Não é uma falha | Ver se está ligado e na rede |
| **Aguardando aprovação** | Inscrito, mas sem acesso | Aprovar ou recusar |
| **Duplicado** | Duas máquinas parecem usar a mesma identidade. Fica sem acesso | Investigar. Pode ser um disco clonado |

## Ordens

| Estado | O que significa |
|---|---|
| **Aguardando a máquina** | O computador ainda não buscou a ordem |
| **Entregue** | O agente recebeu, mas ainda não começou |
| **Executando** | Em andamento |
| **Concluída** | Terminou certo |
| **Falhou** | Terminou com erro |
| **Venceu sem executar** | O prazo acabou antes de começar |
| **Cancelada** | Alguém cancelou antes de começar |
| **Sem notícia** | Começou, e o computador parou de responder |
| **Interrompida: não dá para saber se terminou** | O agente parou no meio e não repetiu |

## Implantação de programas

| Estado | O que significa |
|---|---|
| **Agendada** | Espera a data marcada |
| **Na fila** | Espera a vez, pelo limite de computadores ao mesmo tempo |
| **Aguardando** | Espera o computador aparecer |
| **Em andamento** | Pelo menos um computador está instalando |
| **Concluída** | Todos terminaram certo |
| **Terminou com falhas** | Acabou, mas alguém falhou |
| **Cancelada** | Alguém cancelou |
| **Resultado desconhecido** | Não dá para saber se o programa foi instalado |

## Implantação de imagem

Esta parte está em testes em laboratório.

| Estado | O que significa |
|---|---|
| **Autorizada** | Alguém autorizou, e o computador ainda não começou |
| **Em andamento** | Trabalhando |
| **Sem contato** | Parou de responder |
| **Concluída** | Terminou certo |
| **Falhou** | Parou com erro |
| **Cancelada** | Alguém cancelou |
| **Recusada pelo computador** | O computador conferiu e não aceitou a ordem. O disco não foi alterado |
| **Venceu** | O prazo da autorização acabou |
| **Liberada** | Alguém soltou o computador para outra implantação |

Uma etapa pode estar **Feita**, **Em andamento**, **Esperando**, **Parou**, **Falhou**, pulada, com aviso ou pendente.

## Versões de programas, imagens e drivers

| Estado | O que significa |
|---|---|
| **Rascunho** | Pode mudar. Não pode ser instalada |
| **Publicada** | Pode ser instalada. Não muda mais |
| **Aposentada** | Não aceita instalações novas |

## Sequências e pacotes

| Estado | O que significa |
|---|---|
| Rascunho | Nunca foi publicada |
| Publicada | A última versão está em uso |
| Publicada na versão N, com mudanças | Há mudanças salvas que ainda não foram publicadas |
| Desativada | Não pode ser implantada |
| Modelo | Só serve de ponto de partida |

## Usuários

| Estado | O que significa |
|---|---|
| **Ativo** | Pode entrar |
| **Primeiro acesso pendente** | Ainda não trocou a senha provisória |
| **Senha provisória vencida** | Passaram 7 dias |
| **Bloqueado por tentativas** | 5 erros seguidos. Libera em 15 minutos |
| **Desativado** | Não entra |

## Servidores de apoio

| Estado | O que significa |
|---|---|
| **Aguardando aprovação** | Alguém precisa conferir a impressão digital |
| **Funcionando** | É o servidor principal |
| **Em contato** | Falando com o principal |
| **Sem contato** | Mais de 90 segundos sem notícia |
| **Pausado** | Ligado, mas sem prestar o serviço |
