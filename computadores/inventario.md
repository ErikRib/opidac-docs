# Ver o inventário

Aqui você encontra um computador, filtra a lista e age em vários de uma vez.

<figure><img src="../.gitbook/assets/computadores-lista.png" alt="Lista de computadores com situação, grupo, IP, último contato e sistema"><figcaption><p>A lista de computadores.</p></figcaption></figure>

Abra **Inventário**, **Computadores**.

## Colunas

| Coluna | O que mostra |
|---|---|
| **Nome** | Nome do computador no Windows |
| **Situação** | Se ele está em contato e liberado |
| **Grupos** | Os grupos em que ele está |
| **IP** | Endereço na rede |
| **Último contato** | Quando o agente falou com o servidor |
| **Sistema** | Windows instalado |
| **Modelo** | Modelo informado pelo fabricante |
| **Espaço livre** | Espaço livre em disco |

Cada coluna tem um filtro no título. As situações estão em [Estados](../referencia/estados.md#computadores).

<figure><img src="../.gitbook/assets/computadores-filtro-situacao.png" alt="Filtro Situação com Online, Sem contato e Aguardando aprovação"><figcaption><p>O filtro da coluna Situação.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/filtrar-computador.gif" alt="Animação: filtrar computadores online, pesquisar recepcao e abrir RECEPCAO-02"><figcaption><p>Filtrar quem está online, pesquisar pelo nome e abrir a página do computador.</p></figcaption></figure>

## Agir em vários computadores

Marque os computadores e escolha a ação.

| Ação | O que acontece |
|---|---|
| **Aprovar** | Libera o acesso no próximo contato |
| **Recusar** | Tira o acesso, e o computador sai da lista |
| **Adicionar** ou **Retirar** | Muda os grupos |
| **Remover do inventário** | O computador sai da lista e dos grupos, e o agente perde o acesso |

## Restaurar um computador removido

Remover não apaga o cadastro.

1. Marque **Mostrar removidos**.
2. Escolha o computador e clique em **Restaurar**.
3. Aprove de novo. Ele volta como **Aguardando aprovação**.

Se aparecer **Não há instalação para restaurar. Inscreva o agente de novo.**, instale o agente com um código novo.
