# Guia: primeiro programa em um grupo

Ao terminar, um programa está instalado em todos os computadores de um grupo.

## 1. Ligue a instalação

1. Siga [Ligar a instalação de programas](../administracao/arquivo-de-configuracao.md).
2. Reinicie o servidor.

## 2. Teste o instalador à mão

1. Em um computador de teste, rode o instalador com os [parâmetros silenciosos](../programas/receitas-silenciosas.md).
2. Veja se ele termina sem janela.
3. Anote o tempo e o nome que aparece na lista do Windows.
4. Desinstale, para testar pelo Opidac.

## 3. Publique

1. Siga [Criar e publicar um programa](../programas/criar-um-programa.md).
2. Na conferência, use o nome que você anotou.
3. Clique em **Publicar**.

## 4. Teste em um computador

1. Abra a página do computador de teste.
2. Clique em **Instalar programa** e escolha a versão.
3. Espere a situação **Concluída**.

Se falhar, leia o log em **Registros** antes de seguir.

## 5. Crie o grupo

1. Siga [Organizar em grupos](../computadores/grupos.md).
2. Comece com poucos computadores.

## 6. Implante

{% hint style="danger" %}
Se o programa pedir, os computadores reiniciam com 10 segundos de aviso.
{% endhint %}

1. Em **Implantar**, clique em **Implantar programa**.
2. Escolha a versão e, em **Marcar um grupo inteiro (opcional)**, o seu grupo.
3. Escolha um horário sem uso e confira.
4. Confirme.

## Conferir

- Os computadores aparecem como **Concluída**.
- Quem estava desligado fica em **Aguardando** até voltar ou até o prazo acabar.
- Quem falhou fica na lista até alguém clicar em **Já verifiquei**.
