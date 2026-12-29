# Problemas com o agente e os computadores

Aqui você resolve computador que não aparece, perde o contato ou não obedece.

No computador, abra o Terminal como administrador e rode:

```powershell
& 'C:\Program Files\Opidac\Agente\Opidac.Agent.exe' diagnostico
```

## O agente não instala ou o computador não aparece

| Mensagem | Causa provável | O que fazer |
|---|---|---|
| **Não foi possível conferir o servidor** | Endereço errado, porta fechada ou impressão digital diferente | Abra o endereço no navegador desse computador. Copie de novo o comando do site |
| **certificado do servidor não confere com a impressão digital configurada** | O certificado mudou, ou o endereço leva a outro servidor | Compare com a impressão digital do configurador. Se não for a mesma, pare e investigue |
| **Inscrição recusada pelo servidor** | Código vencido, cancelado ou sem usos, ou relógio errado | Acerte o relógio e crie outro código. O agente tenta de novo em 15 minutos |
| **A pasta de dados do agente não é confiável** | A pasta já existia com permissões abertas | Descubra quem criou a pasta antes de apagar. Depois instale de novo |

Se está tudo certo, veja na lista de computadores se ele está com a situação **Aguardando aprovação**.

## Sem contato

1. Veja se o computador está ligado e na rede.
2. Abra o endereço do servidor no navegador dele.
3. Veja se o serviço `OpidacAgente` está em execução.
4. Se todos ficaram sem contato juntos, o problema é o [servidor](servidor.md).

**Sem contato** não é uma falha. O computador pode só estar desligado.

## Duplicado

Duas máquinas usam a mesma identidade, quase sempre porque um disco foi clonado com o agente dentro.

1. Descubra quais são as duas.
2. Na que é cópia, instale o agente de novo com uma inscrição nova.
3. Resolva a duplicidade na página do computador.

## As ordens não funcionam

| Mensagem | O que fazer |
|---|---|
| O agente não reconhece a chave de ordens deste servidor | Inscreva o computador de novo |
| O agente ainda não sabe fazer isso | Atualize o agente |
| **Este computador não está liberado. Aprove-o ou resolva a duplicidade primeiro.** | Aprove ou resolva a duplicidade |

## O computador não liga pela rede

| Mensagem | O que fazer |
|---|---|
| O agente não informou o endereço MAC | Ligue o computador uma vez, com o agente atualizado |
| Um sinal acabou de ser enviado | Espere um pouco antes de repetir |
| **O servidor não conseguiu mandar o sinal por nenhuma placa de rede.** | Confira a rede do servidor |

Se o sinal foi enviado e nada aconteceu:

- ligue o Wake-on-LAN na BIOS e na placa de rede;
- use cabo;
- veja se o computador está na mesma rede do servidor;
- tente a porta 7 em [Configurações](../administracao/configuracoes-rede-e-arquivos.md).
