# Ações da auditoria

Use esta página para saber o que cada ação da [auditoria](auditoria.md) quer dizer e qual código procurar em uma planilha.

## Entrada e usuários

| Nome na tela | Código |
|---|---|
| Tentativa de entrar | `login.falha` |
| Saiu do Opidac | `login.saida` |
| Entrou no Opidac | `login.sucesso` |
| Mudou usuário | `usuario.alterado` |
| Ativou usuário | `usuario.ativado` |
| Criou usuário | `usuario.criado` |
| Desativou usuário | `usuario.desativado` |
| Mudou a foto | `usuario.foto_alterada` |
| Redefiniu a senha de um usuário | `usuario.senha_redefinida` |
| Trocou a própria senha | `usuario.senha_trocada` |

## Computadores e agentes

| Nome na tela | Código |
|---|---|
| Agente não conseguiu se identificar | `agente.autenticacao_falhou` |
| Dois computadores com a mesma identidade | `agente.conflito` |
| Endereço do computador mudou | `agente.endereco_alterado` |
| Inscrição de agente recusada | `agente.inscricao_recusada` |
| Agente inscrito | `agente.inscrito` |
| Computador reinstalado espera aprovação | `agente.religacao_pendente` |
| Computador reinstalado voltou ao cadastro | `agente.religado` |
| Aprovou computador | `computador.aprovado` |
| Recusou computador | `computador.recusado` |
| Removeu computador | `computador.removido` |
| Restaurou computador | `computador.restaurado` |
| Mandou sinal para ligar | `computador.sinal_para_ligar` |
| Computador removido voltou | `computador.voltou` |
| Criou código de inscrição | `inscricao.token_criado` |
| Cancelou código de inscrição | `inscricao.token_revogado` |

## Grupos

| Nome na tela | Código |
|---|---|
| Mudou grupo de computadores | `grupo.alterado` |
| Criou grupo de computadores | `grupo.criado` |
| Excluiu grupo de computadores | `grupo.excluido` |
| Mudou os computadores de um grupo | `grupo.membros_alterados` |

## Arquivos

| Nome na tela | Código |
|---|---|
| Arquivo adicionado | `arquivo.adicionado` |
| Envio de arquivo abandonado | `arquivo.envio_abandonado` |
| Envio de arquivo cancelado | `arquivo.envio_cancelado` |
| Envio de arquivo começou | `arquivo.envio_iniciado` |
| Arquivo excluído | `arquivo.excluido` |
| Importação cancelada | `arquivo.importacao_cancelada` |
| Importação com arquivo danificado | `arquivo.importacao_danificada` |
| Importação começou | `arquivo.importacao_iniciada` |
| Importação interrompida | `arquivo.importacao_interrompida` |
| Arquivo recuperado | `arquivo.recuperado` |
| Arquivo renomeado | `arquivo.renomeado` |
| Arquivo já existia | `arquivo.repetido` |

## Programas

| Nome na tela | Código |
|---|---|
| Aposentou versão de programa | `pacote.aposentado` |
| Excluiu item de Conteúdo | `pacote.item_excluido` |
| Editou item de Conteúdo | `pacote.item_editado` |
| Publicou versão de programa | `pacote.publicado` |
| Descartou rascunho | `pacote.rascunho_descartado` |
| Gravou rascunho | `pacote.rascunho_gravado` |
| Reativou versão de programa | `pacote.reativado` |

## Implantação de programas e ordens

| Nome na tela | Código |
|---|---|
| Cancelou implantação | `implantacao.cancelada` |
| Implantação voltou para a fila | `implantacao.de_volta_a_fila` |
| Implantação interrompida | `implantacao.interrompida` |
| Pediu implantação | `implantacao.pedida` |
| Implantação mandou sinal para ligar | `implantacao.sinal_para_ligar` |
| Implantação venceu | `implantacao.vencida` |
| Verificou falha de implantação | `implantacao.verificada` |
| Ordem cancelada | `ordem.cancelada` |
| Ordem terminou | `ordem.concluida` |
| Ordem começou | `ordem.iniciada` |
| Ordem pedida | `ordem.pedida` |
| Ordem venceu sem executar | `ordem.vencida` |

## Sequências, pacotes e etapas padrão

| Nome na tela | Código |
|---|---|
| Mudou etapa padrão | `etapa_padrao.alterada` |
| Criou etapa padrão | `etapa_padrao.criada` |
| Mudou pasta de sequências | `pasta_sequencia.alterada` |
| Criou pasta de sequências | `pasta_sequencia.criada` |
| Excluiu pasta de sequências | `pasta_sequencia.excluida` |
| Ativou pacote de programas | `sequencia.ativada` |
| Criou sequência ou pacote | `sequencia.criada` |
| Desativou pacote de programas | `sequencia.desativada` |
| Mudou o nome ou a descrição de sequência ou pacote | `sequencia.editada` |
| Excluiu sequência ou pacote | `sequencia.excluida` |
| Exportou sequência ou pacote | `sequencia.exportada` |
| Importou sequência ou pacote | `sequencia.importada` |
| Mudou sequência de pasta | `sequencia.movida` |
| Publicou sequência ou pacote | `sequencia.publicada` |
| Salvou sequência ou pacote | `sequencia.salva` |

## Imagens e drivers guardados

| Nome na tela | Código |
|---|---|
| Aposentou versão de imagem | `imagem.aposentada` |
| Publicou versão de imagem | `imagem.publicada` |
| Descartou rascunho de imagem | `imagem.rascunho_descartado` |
| Gravou rascunho de imagem | `imagem.rascunho_gravado` |
| Reativou versão de imagem | `imagem.reativada` |
| Aposentou versão de drivers | `drivers.aposentado` |
| Publicou versão de drivers | `drivers.publicado` |
| Descartou rascunho de drivers | `drivers.rascunho_descartado` |
| Gravou rascunho de drivers | `drivers.rascunho_gravado` |
| Reativou versão de drivers | `drivers.reativado` |

## Implantação de imagens

| Nome na tela | Código |
|---|---|
| Parou as etapas depois da imagem | `imagem.etapas.canceladas` |
| Terminou as etapas depois da imagem | `imagem.etapas.concluidas` |
| Uma etapa depois da imagem falhou | `imagem.etapas.falharam` |
| Cancelou pareamento do WinPE | `boot.cancelado` |
| Parou a implantação por causa de um driver | `boot.drivers.parar` |
| Terminou o prazo para decidir sobre um driver | `boot.drivers.prazo` |
| Instalou drivers na implantação | `boot.drivers.resultado` |
| Seguiu a implantação sem um driver | `boot.drivers.seguir` |
| Mandou instalar os drivers de novo | `boot.drivers.tentar` |
| Muitos códigos errados do WinPE | `boot.excesso_tentativas` |
| Cancelou a entrada automática de um computador | `boot.i4.cancelamento` |
| Computador implantado entrou no Opidac | `boot.i4.conclusao` |
| Entrada automática preparada | `boot.i4.emissao` |
| Computador implantado foi aprovado | `boot.i4.inscricao` |
| Entrada automática precisa de conferência | `boot.i4.pendente` |
| Nova implantação cancelou a anterior | `boot.i4.substituicao` |
| Autorizou implantação de imagem | `boot.imagem.autorizada` |
| Implantação de imagem começou | `boot.imagem.inicio` |
| Liberou computador no WinPE | `boot.imagem.liberada` |
| Implantação de imagem recusada | `boot.imagem.recusada` |
| Implantação de imagem terminou | `boot.imagem.resultado` |
| Começou a apagar o disco | `boot.imagem.sem_volta` |
| Verificou falha de imagem | `boot.imagem.verificada` |
| Muitas tentativas de entrar no WinPE | `boot.login.excesso` |
| Tentou entrar no WinPE sem permissão | `boot.login.sem_permissao` |
| Pareou computador no WinPE | `boot.pareado` |

## Domínio

| Nome na tela | Código |
|---|---|
| Salvou o domínio | `dominio.salvo` |
| Apagou a configuração do domínio | `dominio.apagado` |
| Testou a conexão com o domínio | `dominio.testado` |
| Criou o computador no domínio | `dominio.computador_criado` |
| Reaproveitou o computador no domínio | `dominio.computador_reaproveitado` |
| Não pôde preparar o computador no domínio | `dominio.computador_recusado` |

## Configurações e servidor

| Nome na tela | Código |
|---|---|
| Fez cópia do banco | `configurador.copia_feita` |
| Restaurou cópia do banco | `configurador.copia_restaurada` |
| Mudou a pasta do servidor | `configurador.pasta_mudada` |
| Mudou o nome, a porta ou o firewall do servidor | `configurador.rede_alterada` |
| Ligou o servidor | `configurador.servidor_ligado` |
| Parou o servidor | `configurador.servidor_parado` |
| Reiniciou o servidor | `configurador.servidor_reiniciado` |
| Mudou configuração | `configuracao.alterada` |
| Código de configuração inicial criado | `configuracao.codigo_criado` |
| Configuração inicial concluída | `configuracao.inicial_concluida` |
| Tentativa de configuração inicial | `configuracao.inicial_falhou` |
| Mudou link de suporte | `fabricante.link_alterado` |
| Criou link de suporte | `fabricante.link_criado` |
| Excluiu link de suporte | `fabricante.link_excluido` |
| Mudou o logo de um fabricante | `fabricante.logo_alterado` |

## Servidores de apoio

| Nome na tela | Código |
|---|---|
| Servidor de apoio precisa de nova aprovação | `servidor.aprovacao_desfeita` |
| Aprovou servidor de apoio | `servidor.aprovado` |
| Servidor de apoio não conseguiu se identificar | `servidor.autenticacao_falhou` |
| Criou código para conectar servidor | `servidor.codigo_criado` |
| Inscrição de servidor de apoio recusada | `servidor.inscricao_recusada` |
| Servidor de apoio pediu para se conectar | `servidor.inscrito` |
| Pausou servidor de apoio | `servidor.pausado` |
| Recusou servidor de apoio | `servidor.recusado` |
| Mudou as redes de um servidor de apoio | `servidor.redes_alteradas` |
| Removeu servidor de apoio | `servidor.removido` |
| Retomou servidor de apoio | `servidor.retomado` |
