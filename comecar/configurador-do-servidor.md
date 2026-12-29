# Usar o configurador do servidor

Com o configurador, você muda a rede, as pastas e as cópias do servidor, mesmo quando o site não abre.

No próprio servidor, abra o menu Iniciar e escolha **Opidac - Configurador do servidor**.

As mudanças só valem depois de **Conferir e aplicar**. **Descartar** desfaz o que ainda não foi aplicado. F5 lê a situação de novo.

## Situação

Mostra se o servidor está funcionando, o endereço, a última cópia do banco e o espaço nos discos.

| Botão | O que faz |
|---|---|
| **Abrir o painel** | Abre o site |
| **Ligar o servidor** | Aparece quando o servidor está parado |
| **Reiniciar** | O site fica fora por alguns segundos |
| **Parar** | O site sai do ar, e nenhum computador recebe ordens até você ligar de novo |
| **Trocar a porta** | Leva para a página **Rede** |
| **Tentar de novo** | Aparece quando não deu para ler a situação |

## Rede

| Campo | O que é | Valores |
|---|---|---|
| **Nome do servidor na rede** | O nome que os computadores usam para achar o servidor | Até 253 caracteres |
| **Porta** | Porta HTTPS do site e dos agentes | De 1 a 65535 |
| **Liberar no firewall do Windows, só para a rede local** | Cria ou tira a regra do firewall | Ligado ou desligado |

{% hint style="danger" %}
Trocar o nome ou a porta tira o contato dos computadores que já têm o agente, até eles receberem o endereço novo. Escolha os dois antes de instalar os agentes.
{% endhint %}

## Pastas

Muda o lugar de **Dados do servidor** ou de **Imagens e pacotes**.

1. Clique em **Mover** e escolha uma pasta vazia.
2. Clique em **Conferir e aplicar** e confirme.
3. Espere a cópia terminar. O servidor fica parado, e com muitas imagens isso pode levar horas.
4. Confira se tudo funciona e só depois apague a pasta antiga. O Opidac não apaga por você.

## Cópias

Faz e restaura cópias do banco. Veja [Cópias de segurança](../administracao/copias-de-seguranca.md).

## Certificado

Mostra o tipo, a validade, os nomes e a impressão digital.

| Botão | Para que serve |
|---|---|
| **Copiar a impressão digital** | Conferir o servidor na instalação do agente ou na mídia de boot |
| **Salvar o certificado** | Gera um arquivo `.cer`, sem a chave secreta. Instale nos computadores de quem usa o site para o navegador parar de avisar |

## Acesso

| Botão | Para que serve |
|---|---|
| **Gerar código** | Cria o código do primeiro administrador. Só funciona antes da primeira configuração |
| **Criar senha provisória** | Ajuda um administrador que esqueceu a senha. Fecha as sessões abertas da pessoa e fica na auditoria |

O código e a senha aparecem uma vez só.

## Diagnóstico

Confere o serviço, a porta, o firewall, o certificado, o banco, a auditoria, o espaço em disco e a última cópia.

| Botão | O que faz |
|---|---|
| **Conferir de novo** | Repete a conferência. Com um banco grande, pode levar alguns minutos |
| **Ver os últimos erros** | Mostra avisos e erros do Opidac guardados pelo Windows |
| **Salvar relatório** | Gera um arquivo de texto |

O relatório traz nomes, pastas e problemas do servidor. Confira antes de enviar a alguém. As mensagens estão em [Problemas com o servidor](../solucao-de-problemas/servidor.md).
