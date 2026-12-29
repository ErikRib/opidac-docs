# Usar a auditoria

Aqui você descobre quem fez o quê, quando e de onde.

<figure><img src="../.gitbook/assets/auditoria.png" alt="Auditoria com quem fez, ação, resultado e origem"><figcaption><p>A lista da auditoria.</p></figcaption></figure>

## Procurar

1. Abra **Configurações**, **Auditoria**.
2. Procure por pessoa, ação ou nome.
3. Abra **Detalhes** para ver o valor antigo e o novo, quando houver.

<figure><img src="../.gitbook/assets/auditoria-detalhes.png" alt="Registro de auditoria aberto com os detalhes"><figcaption><p>Os detalhes de um registro.</p></figcaption></figure>

| Coluna | O que mostra |
|---|---|
| **Quando** | Data e hora |
| **Quem** | A pessoa, o agente, um servidor de apoio ou o próprio Opidac |
| **Ação** | O que foi feito. Veja a [lista completa](acoes-da-auditoria.md) |
| **Sobre** | O computador, programa, usuário ou configuração |
| **Resultado** | **Sucesso**, **Falha**, **Recusada** ou **Aviso** |
| **Veio de** | O endereço de rede |

<figure><img src="../.gitbook/assets/exportar-auditoria.gif" alt="Animação: pesquisar SALA-03 na Auditoria, abrir os detalhes e exportar"><figcaption><p>Pesquisar um computador, abrir os detalhes e exportar. A janela do Windows para salvar o arquivo não aparece na animação.</p></figcaption></figure>

**Exportar planilha** salva a lista em um arquivo.

## Como ler a coluna Quem

| Texto | Quem é |
|---|---|
| Opidac (automático) | O próprio servidor |
| (agente) | Um computador gerenciado |
| (sem entrar) | Alguém que não estava com a conta aberta |
| (no WinPE, sem entrar) | Um computador ligado pelo WinPE, sem login |
| (comando no servidor) | Alguém que usou a linha de comando no servidor |

## Os registros não mudam

Cada registro é ligado ao anterior. Se alguém mudar ou apagar um registro antigo direto no banco, a ligação quebra e a tela avisa. Não há botão para apagar a auditoria.

O servidor confere essa ligação quando liga e todos os dias às 3h. Para conferir na hora, use `Opidac.Server.exe auditoria verificar`.

Se aparecer que os registros não conferem, veja [Problemas com o servidor](../solucao-de-problemas/servidor.md#auditoria).
