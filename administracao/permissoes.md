# Perfis e permissões

Aqui você descobre o que cada perfil libera, para dar só o necessário a cada pessoa.

O que não está liberado é negado.

## Perfis

| Perfil | O que pode fazer |
|---|---|
| **Administrador da plataforma** | Tudo |
| **Técnico** | Consultar o inventário |
| **Leitor** | Consultar o inventário |
| **Auditor** | Consultar o inventário e a auditoria |

Hoje, **Técnico** e **Leitor** liberam o mesmo.

## Permissões

| Permissão | O que libera | De fábrica |
|---|---|---|
| `inventario.ver` | Ver computadores e grupos, e simular em um computador | Todos os perfis |
| `grupos.gerenciar` | Criar, editar e excluir grupos, e mudar quem está neles | Administrador |
| `inscricao.gerenciar` | Criar código de instalação, aprovar, recusar, remover e restaurar computadores | Administrador |
| `pacotes.gerenciar` | Enviar arquivos e montar programas, imagens, drivers, sequências e pacotes | Administrador |
| `pacotes.executar` | Implantar, mandar ordens, ligar computadores e ver a Visão geral e os Registros | Administrador |
| `usuarios.gerenciar` | Criar, editar, desativar usuários e gerar senha provisória | Administrador |
| `configuracoes.gerenciar` | Mudar as configurações, o domínio, os links e os logos | Administrador |
| `auditoria.ver` | Ver e exportar a auditoria | Administrador e Auditor |
| `servidores.gerenciar` | Conectar, aprovar, pausar e remover servidores de apoio | Administrador |

## Reservado ao Administrador da plataforma

Mesmo com as permissões acima, só esse perfil pode:

- publicar e executar scripts;
- importar imagens do Windows;
- importar drivers.

## Com senha provisória

Quem está com senha provisória não tem nenhuma permissão até trocar a senha.
