# Problemas com o servidor

Aqui você resolve o que impede o servidor de ligar ou o site de abrir.

Comece pelo **Diagnóstico** do [configurador](../comecar/configurador-do-servidor.md). Os erros do serviço também ficam no Visualizador de Eventos, em Logs do Windows, Aplicativo.

## O servidor não liga ou o site não abre

| Mensagem | Causa provável | O que fazer |
|---|---|---|
| **O servidor está parado.** | O serviço foi parado ou fechou com erro | Clique em **Ligar**. Se parar de novo, veja o **Diagnóstico** |
| **O servidor está ligado, mas o site não responde.** | Ainda está começando, ou a porta não abriu | Espere um minuto e aperte F5. Depois veja a porta no **Diagnóstico** |
| **O serviço do Opidac não está instalado neste computador.** | O serviço foi removido | Rode o instalador de novo |
| **Uma mudança foi interrompida no meio.** | O computador desligou durante uma mudança | Siga o que o configurador mostra antes de qualquer outra coisa |
| **está sendo usada por outro programa** | Outro programa usa a porta | Pare o outro programa ou escolha outra porta |

## Só abre no próprio servidor

| Mensagem | O que fazer |
|---|---|
| **A regra do Opidac não existe no firewall do Windows.** | Use a correção oferecida no **Diagnóstico** |
| **A regra do Opidac está desligada.** | Ligue a regra |
| A regra libera uma porta, e o servidor usa outra | Corrija pelo configurador |

Se a regra está certa, veja se o computador está em outra rede. A regra libera só a [rede local](../referencia/portas-e-firewall.md).

## O navegador avisa que o site não é seguro

O certificado foi criado pelo próprio servidor, e o navegador ainda não o conhece. Salve o certificado pelo [configurador](../comecar/configurador-do-servidor.md#certificado) e instale nos computadores de quem administra. Antes de aceitar o aviso, compare a impressão digital.

## Banco e arquivos

| Mensagem | Causa provável | O que fazer |
|---|---|---|
| **O banco está danificado. Restaure uma cópia.** | Falha no disco ou desligamento brusco | [Restaure uma cópia](../administracao/copias-de-seguranca.md) e confira o disco |
| **O certificado não existe ou não pôde ser lido.** | Arquivo apagado ou permissão mudada | Desfaça a mudança nas permissões. Trocar o certificado faz os agentes perderem o contato |
| **O banco está ocupado. Tente de novo em instantes.** | Outra operação em andamento | Espere e repita |
| **O Windows negou o acesso a um arquivo ou a uma pasta.** | Permissão mudada ou antivírus | Devolva as permissões da pasta |

## O instalador parou

| Mensagem | O que fazer |
|---|---|
| **A versão instalada é mais nova que a deste instalador.** | Use o instalador mais novo |
| **O configurador do servidor está aberto ou terminando uma mudança.** | Feche o configurador e tente de novo |
| **O Windows ainda não terminou de remover o serviço** | Feche a janela de Serviços e reinicie o Windows |
| O caminho passa por um atalho de pasta | Escolha a pasta verdadeira |

## Auditoria

**Os registros de auditoria não conferem.** quer dizer que um registro antigo foi mudado ou apagado direto no banco, ou que o banco se danificou.

1. Não restaure nem apague nada ainda.
2. Guarde uma cópia do banco com **Copiar agora**.
3. Rode `Opidac.Server.exe auditoria verificar` para saber onde começa.
4. Descubra quem teve acesso de administrador ao servidor.
