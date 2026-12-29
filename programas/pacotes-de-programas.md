# Montar um pacote de programas

Aqui você monta um roteiro com vários programas, comandos e condições.

<figure><img src="../.gitbook/assets/pacotes-lista.png" alt="Lista de pacotes de programas com um pacote publicado"><figcaption><p>A lista de pacotes.</p></figcaption></figure>

{% hint style="warning" %}
Hoje dá para montar, simular, publicar, exportar e importar um pacote. A tela **Implantar** ainda só oferece programas e scripts, então um pacote ainda não pode ser enviado aos computadores.
{% endhint %}

## Criar

1. Abra **Implantação**, **Pacotes de programas**.
2. Clique em **Novo pacote**.
3. Dê um nome e escolha como começar: em branco ou a partir de um dos seus modelos.
4. Adicione as [etapas](etapas-de-pacote.md).
5. Clique em **Salvar tudo**.
6. Clique em **Publicar versão N**.

Se houver algo errado, a tela mostra **Corrija antes de publicar** com a lista.

## Opções do pacote

<figure><img src="../.gitbook/assets/pacote-editando.png" alt="Pacote em edição com as opções e os botões de cada etapa"><figcaption><p>Um pacote em edição, com as opções e as etapas.</p></figcaption></figure>

| Campo | O que faz | Valores | Padrão |
|---|---|---|---|
| **Tempo máximo** | Limite do pacote inteiro | De 1 minuto a 24 horas | 30 minutos |
| **Ao terminar** | O que fazer no fim | **Não fazer nada**, **Reiniciar** ou **Desligar** | **Não fazer nada** |
| **Executar como** | De quem são os direitos | **Conta do sistema**: administrador, mesmo sem ninguém conectado. **Pessoa conectada**: com os direitos dela; sem ninguém, espera. **Escolher ao implantar** | **Conta do sistema** |
| **Ligar os computadores desligados antes de começar** | Manda o sinal pela rede. Quem não ligar fica esperando | Ligado ou desligado | Desligado |
| **Atualizar o inventário no fim** | Pede dados novos ao computador | Ligado ou desligado | Ligado |

## Botões

<figure><img src="../.gitbook/assets/pacote-pagina.png" alt="Pacote Programas da secretaria com opções e seis etapas"><figcaption><p>A página de um pacote publicado.</p></figcaption></figure>

| Botão | O que faz |
|---|---|
| **Editar** e **Cancelar** | Começa ou desiste da edição |
| **Versões** | Mostra as anteriores. Restaurar cria uma versão nova |
| **Guardar como modelo** | Cria um ponto de partida para outros pacotes |
| **Exportar** | Baixa um arquivo `.json`. Os instaladores e scripts não vão junto |
| **Importar** | Lê um arquivo exportado. Vira rascunho, e a tela mostra o que falta neste servidor |
| **Ativar** e **Desativar** | Um pacote desativado não pode ser implantado |
| **Excluir** | Tira o pacote |

{% hint style="warning" %}
Só importe arquivos de quem você confia: as etapas podem ter comandos.
{% endhint %}

## Simular em um computador

Escolha um computador em **Simular em um computador**. A tela mostra quais etapas rodariam. É só uma conta: nada é enviado.
