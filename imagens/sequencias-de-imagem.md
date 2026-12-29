# Montar uma sequência de imagem

Aqui você monta o roteiro que instala o Windows e deixa o computador pronto.

<figure><img src="../.gitbook/assets/sequencias-imagem-lista.png" alt="Sequências de imagem organizadas nas pastas Administrativo e Laboratórios"><figcaption><p>As sequências, organizadas em pastas.</p></figcaption></figure>

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

## Criar

<figure><img src="../.gitbook/assets/montar-sequencia.gif" alt="Animação: criar uma sequência, escolher a imagem, adicionar um programa e salvar"><figcaption><p>Criar uma sequência, escolher a imagem, adicionar um programa e salvar.</p></figcaption></figure>

1. Abra **Implantação**, **Sequências de imagem**.
2. Clique em **Nova sequência**.
3. Dê um nome, escolha como começar e clique em **Criar sequência**.
4. Preencha as etapas.
5. Clique em **Salvar tudo**.
6. Clique em **Publicar versão N**.

<figure><img src="../.gitbook/assets/sequencia-nova.png" alt="Janela Nova sequência de imagem com os modelos prontos"><figcaption><p>A janela Nova sequência, com os modelos prontos.</p></figcaption></figure>

| Começar por | O que traz |
|---|---|
| **Em branco** | Nenhuma etapa |
| **Windows completo** | Conferir computador, Preparar o disco, Aplicar imagem, Injetar drivers, Entrar no domínio, um grupo para os seus programas e Instalar atualizações |
| **Windows completo com usuário local** | O mesmo, com a etapa Criar usuário local |
| **Só o Windows** | Conferir computador, Preparar o disco e Aplicar imagem |
| Seus modelos | O que você guardou |

## Editar o roteiro

<figure><img src="../.gitbook/assets/sequencia-editor.png" alt="Sequência Windows 11 das salas com o roteiro à esquerda e os detalhes à direita"><figcaption><p>Uma sequência aberta para leitura.</p></figcaption></figure>

Abra a sequência e clique em **Editar**. O roteiro fica à esquerda, e os detalhes da etapa escolhida, à direita.

As etapas rodam de cima para baixo. Arraste para mudar a ordem ou para pôr dentro de um grupo. Também dá para escolher o grupo no campo **Dentro do grupo**.

<figure><img src="../.gitbook/assets/sequencia-editando.png" alt="Editor com os botões Etapa, Grupo e Salvar tudo"><figcaption><p>A mesma sequência em edição.</p></figcaption></figure>

| Botão | O que faz |
|---|---|
| **Etapa** | Adiciona uma etapa nova ou uma etapa padrão |
| **Grupo** | Junta etapas. As condições do grupo valem para todas |
| **Versões** | Mostra as anteriores. Restaurar cria uma versão nova |
| **Guardar como modelo** | Cria um ponto de partida |
| **Excluir** | Tira a sequência |

<figure><img src="../.gitbook/assets/etapa-adicionar.png" alt="Janela Adicionar etapa com pesquisa e tipos de etapa"><figcaption><p>A janela Adicionar etapa.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/etapa-grupo.png" alt="Grupo Programas selecionado, com três etapas dentro"><figcaption><p>Um grupo com três etapas dentro.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/sequencia-versoes.png" alt="Janela Versões com a versão publicada e o botão Restaurar"><figcaption><p>A janela Versões.</p></figcaption></figure>

Se faltar algo, aparece **Corrija antes de publicar** com a lista. O que já começou segue na versão em que começou.

## Pastas

Use **Nova pasta** e **Nova subpasta** para organizar. Excluir uma pasta não apaga as sequências: elas sobem para a pasta de cima. Pastas vazias não aparecem na hora de implantar.

## Modelos

<figure><img src="../.gitbook/assets/sequencias-imagem-modelos.png" alt="Sequências de imagem, aba Modelos"><figcaption><p>A aba Modelos.</p></figcaption></figure>

A aba **Modelos** guarda os seus pontos de partida. Use **Novo modelo**, ou **Guardar como modelo** em uma sequência. Mudar o modelo depois não muda as sequências criadas a partir dele.

## Etapas padrão

<figure><img src="../.gitbook/assets/sequencias-imagem-etapas-padrao.png" alt="Sequências de imagem, aba Etapas padrão"><figcaption><p>A aba Etapas padrão.</p></figcaption></figure>

Uma etapa padrão é guardada uma vez e usada em vários roteiros.

1. Abra a etapa e clique em **Guardar como etapa padrão**.
2. Em outra sequência, clique em **Etapa** e escolha em **Suas etapas padrão**.

A aba **Etapas padrão** mostra todas. Ali também dá para criar uma com **Nova etapa padrão**.

Ao mudar uma etapa padrão, a tela mostra **Onde esta etapa já é usada**. Marque **Mudar também onde ela já é usada** para atualizar as sequências. As ajustadas à mão não mudam.

## Simular

<figure><img src="../.gitbook/assets/sequencia-simular.png" alt="Simulação na SALA-01 indicando quais etapas rodariam"><figcaption><p>A simulação mostra quais etapas rodariam no computador escolhido.</p></figcaption></figure>

Escolha um computador em **Simular em um computador** para ver quais etapas rodariam nele. Nada é enviado.

## Próximo passo

Veja os [campos comuns das etapas](etapas/README.md) e a página de cada uma.
