# Atualizar ou desinstalar

Aqui você troca a versão do servidor ou do agente, ou remove um dos dois.

## Atualizar o servidor

1. Faça uma [cópia do banco](../administracao/copias-de-seguranca.md).
2. Feche o configurador do servidor.
3. Rode o instalador da versão nova no mesmo computador.
4. Confira a página **Atualizar o servidor** e continue.

O servidor fica fora do ar por alguns instantes. Os dados, a porta, o nome e a pasta de imagens continuam os mesmos. Um `appsettings.json` alterado por você também é mantido.

O instalador recusa uma versão mais antiga que a instalada. Se a troca falhar, ele tenta voltar para a versão anterior e diz o que aconteceu.

## Atualizar o agente

Rode o instalador novo no computador. Ele continua sendo o mesmo no site e não precisa de código. Se a versão nova não ligar, a de antes volta.

## Desinstalar o servidor

{% hint style="danger" %}
A opção **Apagar também os dados: banco, chaves, conteúdo e cópias** não tem volta. Usuários, computadores, auditoria, chaves e cópias do banco são perdidos, e os agentes precisam ser inscritos de novo.
{% endhint %}

1. Abra a lista de aplicativos instalados do Windows.
2. Desinstale o servidor Opidac.
3. Deixe a opção de apagar os dados desmarcada para poder instalar de novo depois.

## Desinstalar o agente

O desinstalador pergunta se deve apagar também a identidade do computador:

| Resposta | O que acontece |
|---|---|
| Não | Uma instalação nova continua como o mesmo computador no site |
| Sim | O computador precisa de um código novo para se ligar ao servidor. Não tem volta |
