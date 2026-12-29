# Como funciona

Depois desta página, você sabe quais são as peças do Opidac e como elas conversam.

## As peças

| Peça | Onde fica | O que faz |
|---|---|---|
| Servidor | Em um computador da rede | Mostra o site, guarda os dados e cria as ordens |
| Site | No navegador de quem administra | É por onde você trabalha |
| Agente | Em cada computador gerenciado | Conversa com o servidor e executa as ordens |
| Configurador do servidor | No próprio servidor | Muda rede, pastas e cópias, e ajuda quando o site não abre |
| Mídia de boot | Em uma ISO montada por você | Liga o computador para receber o Windows. Em testes |

## O caminho de uma ordem

1. Você pede algo no site, como instalar um programa.
2. O servidor confere a sua permissão, assina a ordem e guarda na fila.
3. O agente procura o servidor, recebe a ordem e confere a assinatura.
4. O agente executa e devolve o resultado.
5. O site mostra o resultado, e a ação fica nos registros.

Se o computador estiver desligado, a ordem espera até ele voltar ou até o prazo acabar.

## Quem procura quem

O agente é quem procura o servidor. Por padrão, isso acontece a cada 60 segundos. Os computadores gerenciados não precisam ficar com uma porta aberta.

A única exceção é a [cópia entre computadores](../programas/copia-entre-computadores.md). Ela abre uma porta só durante a distribuição e só para a mesma rede. Por essa porta passam arquivos, nunca ordens.

## Como o agente reconhece o servidor

Na instalação, o agente recebe a **impressão digital** do certificado do servidor. Se o certificado for outro, o agente recusa a conexão.

## Como o servidor reconhece o computador

Cada agente cria uma chave própria no computador, protegida pelo chip TPM quando ele existe. O servidor guarda só a parte pública.

O número de série e o UUID servem para achar o cadastro certo depois de uma reinstalação. Eles nunca dão acesso sozinhos.

## Quando falta notícia

Um computador que ficou quieto aparece como **Sem contato**. Isso não é uma falha: ele pode estar só desligado.
