# Montar a mídia de boot

Ao terminar, você tem uma ISO que liga o computador pelo Opidac.

<figure><img src="../.gitbook/assets/imagem-de-boot.png" alt="Aba Imagem de boot avisando que a geração pelo site ainda não está disponível"><figcaption><p>A aba Imagem de boot, em Conteúdo, Imagens.</p></figcaption></figure>

{% hint style="warning" %}
Em testes. Gerar a imagem de boot pelo site ainda não está disponível: hoje ela é montada por um script que está no código do projeto.
{% endhint %}

## O que você precisa

- Um Windows de 64 bits com 5 GB livres e acesso de administrador.
- O [Windows ADK](https://learn.microsoft.com/windows-hardware/get-started/adk-install), com a opção Deployment Tools.
- O complemento Windows PE add-on for the Windows ADK, da mesma versão.
- O programa de boot do Opidac, compilado do código do projeto.
- A impressão digital do servidor. Copie no [configurador](../comecar/configurador-do-servidor.md#certificado).

Esses componentes da Microsoft têm licença própria. O Opidac não os distribui, e a ISO gerada não deve ser publicada.

## Montar

1. Confira os pré-requisitos. Este comando não cria nada:

   ```powershell
   .\scripts\imagem\Montar-Iso-Boot.ps1 -Servidor https://<NOME_DO_SERVIDOR>:8443 -ImpressaoDigital <IMPRESSAO_DIGITAL> -Certificado 2023 -Conferir
   ```

2. Abra o PowerShell como administrador e repita sem `-Conferir`.
3. Para instalar o Windows com esta mídia, acrescente `-AplicarImagem`.

{% hint style="danger" %}
Uma mídia montada com `-AplicarImagem` pode apagar o disco do computador. Mesmo assim, nada começa sem uma autorização. Sem essa opção, a mídia só faz o diagnóstico.
{% endhint %}

## Opções

| Opção | O que faz | Padrão |
|---|---|---|
| `-Servidor` | Endereço que o computador enxerga pela rede. Começa com `https://`. `localhost` é recusado | Obrigatório |
| `-ImpressaoDigital` | 64 caracteres do certificado do servidor | Obrigatório |
| `-Certificado` | `2011` ou `2023`. Veja abaixo | Obrigatório |
| `-AplicarImagem` | Deixa a mídia instalar o Windows | Desligado |
| `-P2PImagem` | Deixa copiar entre vizinhos. Exige `-AplicarImagem` | Desligado |
| `-Destino` | Caminho da ISO. Uma existente nunca é substituída | A pasta de trabalho |
| `-PastaTrabalho` | Onde o trabalho acontece. Disco interno NTFS, sem espaços nem acentos | `C:\Opidac-Imagem` |
| `-FusoHorario` | Fuso mostrado no WinPE | O deste computador |
| `-Executavel` | Caminho do programa de boot | O compilado na pasta do projeto |
| `-ManterTrabalho` | Guarda a pasta de trabalho para investigar um problema | Desligado |
| `-GerarWds` | Salva também um `boot.wim` para um WDS que você já tenha. Só diagnóstico. Não combina com `-AplicarImagem` | Desligado |
| `-Conferir` | Só confere e sai | Desligado |

## Certificado 2011 ou 2023

Com a Inicialização Segura ligada, o computador só aceita uma mídia assinada com um certificado que ele conhece.

| Opção | Para quais computadores |
|---|---|
| `2023` | Os que já receberam o certificado novo da Microsoft |
| `2011` | Os que ainda não receberam. Não serve para os que já bloquearam o antigo |

Para descobrir, use este comando como administrador em um Windows já instalado. `True` quer dizer que o de 2023 serve:

```powershell
[Text.Encoding]::ASCII.GetString((Get-SecureBootUEFI db).bytes) -match 'Windows UEFI CA 2023'
```

Se a tela recusar a mídia, gere outra com o outro certificado. Não desligue a Inicialização Segura.

## Quando montar de novo

- O certificado do servidor mudou.
- O endereço ou a porta do servidor mudou.
- O site pede uma imagem de boot mais nova.
