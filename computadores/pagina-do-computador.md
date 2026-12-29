# Usar a página do computador

Aqui você vê os detalhes de um computador e manda ordens só para ele.

<figure><img src="../.gitbook/assets/computador-hardware.png" alt="Página do computador, aba Hardware, com fabricante, modelo, série e discos"><figcaption><p>A página de um computador, na aba Hardware.</p></figcaption></figure>

Na lista de computadores, clique no nome.

## Coluna da esquerda

| Parte | O que tem |
|---|---|
| **Uso e contato** | O último contato. Quem está usando o computador ainda não é coletado |
| **Ações** | Botões que dependem da sua permissão e da situação |
| **Resumo** | IP, sistema, grupos e data da inscrição |

## Ações

| Botão | O que faz |
|---|---|
| **Aprovar** e **Recusar** | Aparecem quando o computador espera por aprovação |
| **Instalar programa** | Instala uma versão publicada só neste computador |
| **Testar conexão** | Manda uma ordem que não muda nada, para ver se o agente responde |
| **Ligar (Wake-on-LAN)** | Manda o sinal para ligar. Veja [Ligar e reiniciar](ligar-e-reiniciar.md) |

Se houver um [link de suporte](../administracao/configuracoes-suporte.md) para o fabricante, ele também aparece.

<figure><img src="../.gitbook/assets/computador-instalar-programa.png" alt="Janela Instalar programa aberta na página do computador"><figcaption><p>A janela Instalar programa, aberta pela página do computador.</p></figcaption></figure>

## Editar informações

| Campo | O que faz |
|---|---|
| **Grupos** | Escolhe os grupos do computador |
| **Logo do fabricante** | PNG, JPEG ou WebP de até 5 MB. Vale para o fabricante |
| **Remover do inventário** | Tira o computador da lista. Dá para restaurar |

## Abas

| Aba | O que mostra |
|---|---|
| **Hardware** | Fabricante, modelo, número de série, UUID e armazenamento. Avisa **Pouco espaço** abaixo de 10% livres |
| **Rede** | Os endereços IP informados pelo agente, o IP visto pelo servidor e o endereço MAC |
| **Agente** | Versão, identificador e onde fica a chave: TPM ou software |
| **Software** | Ainda sem dados: o agente não coleta essa informação |
| **Segurança** | Ainda sem dados: o agente não coleta essa informação |
| **Ordens** | O que foi pedido a este computador e o resultado |

<figure><img src="../.gitbook/assets/computador-rede.png" alt="Página do computador, aba Rede, com IP e endereço MAC"><figcaption><p>A aba Rede.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/computador-agente.png" alt="Página do computador, aba Agente, com a versão instalada"><figcaption><p>A aba Agente.</p></figcaption></figure>

## Ordens

<figure><img src="../.gitbook/assets/computador-ordens.png" alt="Página do computador, aba Ordens, com uma instalação concluída"><figcaption><p>A aba Ordens, com uma instalação concluída.</p></figcaption></figure>

A aba aparece só para quem pode mandar ordens. As colunas são **Ordem**, **Situação**, **Resultado**, **Pedida por** e **Pedida em**.

Uma ordem que ainda não começou pode ser cancelada. As situações estão em [Estados](../referencia/estados.md#ordens).
