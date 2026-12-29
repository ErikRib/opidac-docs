# Problemas com o WinPE

Aqui você resolve o que aparece na tela do computador ligado pela mídia de boot.

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

## A mídia não liga

| Sintoma | O que fazer |
|---|---|
| O computador recusa a mídia por segurança | Monte com o outro [certificado](../imagens/midia-de-boot.md#certificado-2011-ou-2023). Não desligue a Inicialização Segura |
| **Inicie em UEFI. BIOS antigo não é aceito.** | Mude o modo de inicialização para UEFI |

## Rede e servidor

| Mensagem | Causa provável | O que fazer |
|---|---|---|
| **Esta máquina não recebeu endereço de rede.** | Cabo, DHCP ou falta de driver da placa | Confira o cabo e a rede. Aperte F5 |
| **Não há caminho de rede até o servidor.** | O computador está em outra rede | Use a rede certa |
| A máquina respondeu, mas o Opidac não está aberto nessa porta | Servidor parado ou porta diferente | Veja o servidor. Se a porta mudou, monte outra mídia |
| **O servidor não respondeu a tempo.** | Servidor desligado ou firewall | Veja o [servidor](servidor.md) |
| O nome não foi encontrado na rede | Falta o registro no DNS | Corrija o DNS |
| **Conexão recusada: o certificado não é o do seu servidor.** | O certificado mudou, ou outro computador respondeu | Compare a impressão digital. Se o certificado mudou mesmo, monte outra mídia |

## Entrada e código

| Mensagem | O que fazer |
|---|---|
| **Não foi possível entrar. Confira o usuário e a senha.** | Confira. Quem está com senha provisória troca antes no site |
| **A sua conta não tem permissão para implantar. Peça a um administrador.** | Peça a permissão |
| **Muitas tentativas. Espere alguns minutos e tente de novo.** | Espere |
| **Código inválido ou vencido.** | O código vale 10 minutos. Aperte F5 e use o novo |
| **Sua entrada venceu. Entre de novo para continuar.** | Entre de novo |
| Há mais de um computador com a mesma identificação | Desligue o outro e espere 30 segundos |
| **Nenhuma sequência publicada e ligada para instalar.** | [Publique uma sequência](../imagens/sequencias-de-imagem.md) |

## Discos

| Mensagem | O que fazer |
|---|---|
| **Nenhum disco encontrado** | Veja se o disco aparece na BIOS |
| **É necessário um único disco.** | Use a etapa [Preparar o disco](../imagens/etapas/preparar-o-disco.md) |
| **Falta espaço para a imagem e o Windows.** | Use um disco maior ou uma imagem menor |
| **A divisão do disco não cabe nesta máquina.** | Diminua as partições na sequência |
| **A autorização venceu ou um disco mudou. Nada foi alterado.** | Confira os discos e autorize de novo |

## Atualize a imagem de boot

O servidor pede algo que a mídia antiga não sabe fazer. [Monte outra](../imagens/midia-de-boot.md) com a versão atual.
