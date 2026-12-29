# Campos comuns das etapas

Aqui você vê a lista de etapas e os campos que todas têm.

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

## Etapas

| Etapa | O que faz | Onde roda |
|---|---|---|
| [Conferir computador](conferir-computador.md) | Vê se o computador aguenta a implantação | WinPE, antes de apagar |
| [Preparar o disco](preparar-o-disco.md) | Escolhe as partições | WinPE |
| [Aplicar imagem](aplicar-imagem.md) | Apaga o disco e coloca o Windows | WinPE |
| [Injetar drivers](injetar-drivers.md) | Coloca os drivers antes do primeiro início | WinPE |
| [Criar usuário local](criar-usuario-local.md) | Cria uma conta no Windows novo | Windows |
| [Entrar no domínio](entrar-no-dominio.md) | Coloca o computador no Active Directory | Windows |
| [Instalar atualizações](instalar-atualizacoes.md) | Instala atualizações | Windows |
| [Instalar programa](instalar-programa.md) | Instala uma versão publicada | Windows |
| [Reiniciar o computador](reiniciar-o-computador.md) | Reinicia e continua | Windows |

As etapas do Windows rodam com a permissão do sistema.

## Mudar uma etapa

<figure><img src="../../.gitbook/assets/editar-etapa.gif" alt="Animação: abrir Instalar atualizações, mudar as opções e salvar uma versão nova"><figcaption><p>Mudar as opções de uma etapa e salvar uma versão nova.</p></figcaption></figure>

1. Abra a sequência e clique em **Editar**.
2. Escolha a etapa.
3. Mude os campos nas abas.
4. Clique em **Salvar tudo**.
5. Publique a versão nova. Até lá, vale a versão publicada antes.

## Aba Configurar

| Campo | Valores |
|---|---|
| **Nome da etapa** | Até 200 caracteres, em uma linha. Obrigatório |
| **Descrição (opcional)** | Uma linha |
| **Dentro do grupo** | Um grupo da sequência ou **Fora de grupos** |

O resto depende da etapa.

## Aba Condições

<figure><img src="../../.gitbook/assets/etapa-aba-condicoes.png" alt="Aba Condições com o botão Adicionar condição"><figcaption><p>A aba Condições.</p></figcaption></figure>

Sem condição, a etapa roda sempre.

| Campo | Valores |
|---|---|
| O que olhar | Fabricante, Modelo, Nome do computador ou Sistema |
| Comparação | é igual a, não é igual a, contém, não contém |
| Valor | Até 200 caracteres |
| **Quando rodar** | **Todas valem** ou **Qualquer uma vale** |

Cada etapa pode ter até 10 condições. As do grupo também valem.

## Aba Opções

<figure><img src="../../.gitbook/assets/etapa-aba-opcoes.png" alt="Aba Opções com Etapa ligada e Se falhar"><figcaption><p>A aba Opções.</p></figcaption></figure>

| Campo | Valores | Padrão |
|---|---|---|
| **Etapa ligada** | Desligada, a etapa é pulada | Ligada |
| **Se falhar** | **Parar a sequência**, **Avisar e continuar** ou **Tentar de novo e depois parar** | Parar. Em Injetar drivers e Instalar atualizações, avisar |
| **Novas tentativas (1 a 5)** | Aparece com a opção de tentar de novo | Vazio |

## Aba Sobre

<figure><img src="../../.gitbook/assets/etapa-aba-sobre.png" alt="Aba Sobre explicando o que a etapa faz e onde roda"><figcaption><p>A aba Sobre.</p></figcaption></figure>

Diz o que a etapa faz e onde ela roda.
