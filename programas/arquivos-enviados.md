# Enviar arquivos ao servidor

Aqui você guarda no servidor os instaladores, scripts, imagens e drivers.

<figure><img src="../.gitbook/assets/arquivos-enviados.png" alt="Lista de arquivos enviados com tamanho, SHA-256 e quem enviou"><figcaption><p>Os arquivos guardados no servidor.</p></figcaption></figure>

Você também pode enviar direto ao criar um item. Esta tela serve para ver tudo o que está guardado.

## Enviar pelo navegador

1. Abra **Conteúdo**, **Programas**, e clique em **Arquivos enviados**.
2. Clique em **Enviar arquivo** e escolha o arquivo.
3. Acompanhe na lista. Dá para usar **Pausar**, **Continuar** e **Cancelar**.

Se a conexão cair, escolha o mesmo arquivo de novo: o envio continua de onde parou. Um envio parado por 24 horas é apagado.

Se o arquivo já estiver guardado, a tela mostra **Já está no servidor**.

## Importar da pasta de entrada

Serve para arquivos grandes demais para o navegador.

1. No servidor, um administrador coloca o arquivo na pasta de entrada. O caminho aparece na janela.
2. Clique em **Importar do servidor**.
3. Marque o arquivo.
4. Escolha **Mover para o repositório** ou **Copiar para o repositório**.

Mover tira o arquivo da pasta de entrada. Copiar deixa o original lá.

## Limites

| Limite | Valor padrão |
|---|---|
| Tamanho de um arquivo | 500 GB. Muda em [Configurações](../administracao/configuracoes-rede-e-arquivos.md) |
| Programa | 150 GB, fixo |
| Script | 256 KB, fixo |
| Imagem | 500 GB, fixo |
| Envios abertos por pessoa | 3 |
| Espaço que o servidor nunca ocupa | 10 GB |

## Outras ações

| Ação | O que faz |
|---|---|
| **Detalhes e nome** | Mostra os dados do arquivo e deixa trocar o nome |
| **Copiar SHA-256** | Copia o resumo, para comparar com o do fabricante |
| **Excluir** | Apaga o arquivo. Não funciona se algum programa, imagem, sequência ou etapa padrão o usa |

**Indisponível** quer dizer que o arquivo sumiu do disco do servidor. Para recuperar, envie o mesmo arquivo de novo.
