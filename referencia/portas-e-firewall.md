# Portas e firewall

Aqui você vê o que precisa estar liberado na rede.

| Porta | Quem recebe | Para que serve | Quando |
|---|---|---|---|
| TCP 8443 | Servidor | Site, agentes e WinPE, em HTTPS | Sempre. Dá para mudar |
| UDP 9 | Computador desligado | Sinal para ligar (Wake-on-LAN) | Só quando alguém manda ligar. Dá para mudar |
| TCP 49731 | Computador ou WinPE | Cópia entre computadores vizinhos. Em testes | Só durante a cópia, para a mesma rede |

## Regra criada pelo instalador

O instalador cria no servidor a regra **Opidac - Servidor (HTTPS, rede local)**. Ela libera só a porta do Opidac, só para a rede local.

Se os computadores estão em outra rede, essa regra não basta. Crie uma regra própria para as faixas que você conhece, e não para qualquer endereço.

## Saídas dos computadores

| Destino | Para que serve |
|---|---|
| Servidor do Opidac, na porta configurada | Tudo o que o agente faz |
| Microsoft | Etapa Instalar atualizações, com o Windows Update |
| Seu servidor WSUS | A mesma etapa, com o WSUS |
| Controlador do domínio e DNS | Entrada no domínio |

O servidor do Opidac também precisa chegar ao controlador do domínio, se você usar o domínio.
