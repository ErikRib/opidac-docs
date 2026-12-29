# Criar e executar um script

Aqui você publica um `.bat`, `.cmd` ou `.ps1` e o executa em vários computadores.

{% hint style="danger" %}
Um script roda com poder total em cada computador. Leia o conteúdo antes de publicar e antes de executar.
{% endhint %}

Só quem tem o perfil **Administrador da plataforma** publica e executa scripts.

<figure><img src="../.gitbook/assets/script-pagina.png" alt="Script Ajustar energia com a versão publicada"><figcaption><p>A página de um script publicado.</p></figcaption></figure>

## Publicar

1. Em **Conteúdo**, **Programas**, clique em **Novo item**.
2. Em **Finalidade**, escolha **Script**.
3. Envie o arquivo ou a pasta e escolha qual arquivo executa.
4. Leia o conteúdo que aparece na tela.
5. Preencha a execução e publique.

| Campo | O que faz | Valores | Padrão |
|---|---|---|---|
| **Parâmetros (opcional)** | Vão para o script, separados por espaço | Use aspas quando houver espaço. Use `{senha}` para um valor secreto | Vazio |
| **Códigos de sucesso** | Qualquer outro código conta como falha | De 1 a 20 números | 0, 3010, 1641 |
| **Pasta de trabalho (opcional)** | Onde o script é executado. Só aparece com o tipo **Pasta** | Uma subpasta do conteúdo | A pasta do conteúdo |
| **Tempo máximo** | Depois disso, o script é encerrado | De 1 a 240 minutos | 30 minutos |

Não escreva senha no script: quem administra o Opidac consegue ler o conteúdo.

Em `.bat` e `.cmd`, o parâmetro não pode ter os sinais `% ! ^ & | < >`.

## Formato do arquivo

| Tipo | Como salvar |
|---|---|
| `.ps1` com acentos | UTF-8 com BOM |
| `.bat` e `.cmd` | UTF-8 sem BOM ou ANSI |

O script pode ter até 256 KB e não pode ter caracteres invisíveis.

## Executar

1. Abra **Implantação**, **Implantar**, e clique em **Implantar programa**.
2. Escolha o script, os computadores e a hora.
3. Em **Executar script**, leia o conteúdo mostrado.
4. Marque **Conferi o conteúdo do script**.
5. Clique em **Executar**.

Um script não tem conferência: vale o código de saída. Se o tempo acabar, o resultado fica como desconhecido, porque parte do trabalho pode ter sido feita. O agente nunca repete um script sozinho.
