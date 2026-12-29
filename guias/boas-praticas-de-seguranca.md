# Boas práticas de segurança

Aqui você encontra uma lista curta do que fazer para administrar o Opidac com segurança.

Quem controla o servidor controla os computadores gerenciados. Trate o servidor como um dos mais importantes da rede.

## Servidor

- Use um computador só para isso, com o Windows atualizado.
- Deixe poucas pessoas com acesso de administrador nele.
- Mantenha a porta liberada só para a rede local. Não publique o site na internet.
- Não mude as permissões das pastas do Opidac.
- Veja o **Diagnóstico** do configurador de tempos em tempos.

## Pessoas

- Uma conta para cada pessoa. Não divida contas.
- Dê o [perfil](../administracao/permissoes.md) mais simples que resolve.
- Tenha pelo menos dois administradores.
- Desative no mesmo dia quem saiu da equipe.
- Use uma frase longa como senha, diferente das outras.

## Computadores

- Mantenha **Aguardar aprovação**. Confira o nome e o modelo antes de aprovar.
- Crie códigos de instalação com o menor prazo e o menor número de usos.
- Recuse o que você não reconhece e descubra de onde veio.
- Trate **Duplicado** como algo para investigar.

## Programas e scripts

- Baixe instaladores só do site do fabricante.
- Compare o SHA-256 com o do fabricante, quando ele publica.
- Nunca escreva senha na linha de instalação. Use valores secretos.
- Leia um script inteiro antes de publicar.
- Teste em um computador antes de mandar para muitos.

## Imagens

Esta parte está em testes em laboratório.

- Deixe **Pedir login do Opidac** no WinPE.
- Guarde a mídia de boot em lugar controlado.
- Mantenha a Inicialização Segura ligada.
- Leia a lista de discos antes de autorizar.
- Use, no domínio, uma conta que só cria computadores na OU certa.

## Cópias e auditoria

- Guarde as cópias fora do disco do servidor.
- [Teste a restauração](testar-a-copia.md).
- Olhe a auditoria com frequência, principalmente **Tentativa de entrar** e **Inscrição de agente recusada**.

## Achou uma falha de segurança?

Não abra um relato público. Veja [Contribuir](../projeto/contribuir.md#falhas-de-seguranca).
