# Etapa Conferir computador

Com esta etapa, um computador que não serve é recusado antes de o disco ser apagado.

<figure><img src="../../.gitbook/assets/etapa-conferir.png" alt="Etapa Conferir computador com memória, disco, TPM e Inicialização Segura"><figcaption><p>A etapa Conferir computador, na edição de uma sequência.</p></figcaption></figure>

{% hint style="warning" %}
A implantação de imagens está em testes em laboratório.
{% endhint %}

{% hint style="info" %}
Deixe esta etapa antes de **Aplicar imagem**.
{% endhint %}

## Campos

| Campo | O que confere | Padrão |
|---|---|---|
| **Memória mínima** | Memória instalada, em GB | 4 GB, parar |
| **Tamanho mínimo do disco** | O disco inteiro, em GB, porque ele será apagado | 64 GB, parar |
| **TPM 2.0** | Peça de segurança que o Windows 11 exige. Às vezes só está desligada na BIOS | Parar |
| **Suporte à Inicialização Segura** | Se o computador tem o recurso. Ele não precisa estar ligado | Parar |
| **Processador aceito pelo Windows 11** | A geração do processador. Alguns poucos modelos antigos aceitos pela Microsoft aparecem como não aceitos | Só avisar |
| **Notebook na tomada** | Evita a bateria acabar no meio. Computador de mesa passa direto | Parar |

Cada linha tem três opções: **Parar se não passar**, **Só avisar** e **Não conferir**.

**Voltar ao padrão do Windows 11** desfaz as mudanças.

## Se não passar

O Opidac confere tudo antes de parar e mostra a lista inteira na tela do computador e em **Registros**. Nada foi apagado.

| Mensagem | O que fazer |
|---|---|
| TPM 2.0: não encontrado ou desligado na BIOS | Ligue o TPM na BIOS |
| Inicialização Segura: este computador não tem suporte | Use outro computador ou mude a conferência |
| Processador: não é aceito pelo Windows 11 | Confira a lista da Microsoft |
| Energia: o notebook está fora da tomada | Ligue o carregador e tente de novo |
