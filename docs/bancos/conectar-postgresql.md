# Conectar ao PostgreSQL

O PostgreSQL é o único banco com conexão direta. Com ela você importa um banco sem script e compara o modelo com o banco real, podendo executar a atualização. Nos outros bancos, use o script DDL ([Importar](importar.md)).

## Campos

![Janela de conexão ao PostgreSQL com perfil, servidor, banco, usuário e schemas](../assets/tela-conexao.png#only-dark){ .km-shot }
![Janela de conexão ao PostgreSQL com perfil, servidor, banco, usuário e schemas](../assets/tela-conexao-claro.png#only-light){ .km-shot }

| Campo | O que informar |
|---|---|
| Servidor | nome ou IP do servidor |
| Porta | normalmente `5432` |
| Banco | nome do banco |
| Usuário | usuário com permissão de leitura do catálogo |
| Senha | pode ser guardada no cofre do sistema |
| Schemas | quais ler (vazio: todos) |

## Perfis

**Salvar perfil** guarda a conexão neste computador para usar de novo: servidor, banco, usuário, schemas, SSL, parâmetros, o comando pós-conexão e o túnel SSH. A senha nunca entra no perfil; ela fica no cofre do sistema, se você pedir. O perfil também não vai para o projeto: cada pessoa da equipe tem os seus, com os caminhos de certificado da própria máquina.

- **Duplicar** e **Excluir** ficam ao lado da lista de perfis;
- **Padrão para** importar, comparar ou validar abre a janela já com aquele perfil (validar: [Validar no servidor](../guia/validacao.md#validar-no-servidor));
- no terminal, `kimball connections` lista os perfis e `kimball drift modelo.dbml --profile NOME` usa um.

## Onde a senha fica

Se você escolher guardar a senha, ela vai para o cofre do sistema operacional. Ela nunca vai para o arquivo do projeto nem para o perfil. Um arquivo de perfis com uma senha escrita nele é recusado.

## SSL

Em **SSL, parâmetros e sessão**:

| Modo | O que faz |
|---|---|
| `disable` | sem criptografia |
| `prefer` (padrão) | usa SSL quando o servidor oferece |
| `require` | exige SSL, sem conferir o certificado |
| `verify-ca` | exige SSL e confere o certificado com a CA informada |
| `verify-full` | como `verify-ca` e confere também o nome do servidor (vazia, usa as CAs do sistema) |

Certificado e chave do cliente (PEM; a chave em PKCS#8 sem senha) são lidos onde estão, nunca copiados. Lista de revogação (CRL) não é conferida pelo conector: mantenha a CA atualizada.

**Testar conexão** mostra a versão, o usuário efetivo, a codificação, a ordenação e se a conexão é criptografada.

## Parâmetros e comando pós-conexão

- **Parâmetros** (`chave=valor` por linha): `application_name`, `options`, `statement_timeout` (segundos), `keepalives`, `keepalives_idle`, `target_session_attrs`, `channel_binding`.
- **Tempo limite:** segundos para o servidor responder (padrão 10).
- **Comando pós-conexão:** um ajuste de sessão que roda logo depois de conectar, como `SET ROLE leitor` ou `SET search_path = vendas`. Só `SET` e `RESET` são aceitos, um comando por vez.

## Túnel SSH

Quando o banco só é alcançado por um servidor intermediário (bastion), abra **Túnel SSH** e marque **Conectar por um túnel SSH (bastion)**:

| Campo | O que pôr |
|---|---|
| Bastion e porta SSH | o servidor intermediário (porta 22 por padrão) |
| Usuário SSH | seu usuário no bastion |
| Autenticação | senha ou chave privada (OpenSSH ou PEM, com ou sem senha) |

![Comparar com o perfil dw-dev: SSL ajustado e túnel SSH por bastion.empresa.com](../assets/tela-conexao-ssh.png#only-dark){ .km-shot }
![Comparar com o perfil dw-dev: SSL ajustado e túnel SSH por bastion.empresa.com](../assets/tela-conexao-ssh-claro.png#only-light){ .km-shot }

A chave privada é lida onde está, nunca copiada para o projeto nem para o perfil. A senha do bastion, ou a senha da chave, pode ficar no cofre do sistema.

Na primeira conexão, o Kimball mostra a impressão digital da chave do bastion (`SHA256:...`). Confira com quem administra o servidor antes de clicar em **Confiar**: ela fica guardada no perfil e é conferida a cada conexão. Se a chave mudar, a conexão é recusada. Sem perfil, vale o arquivo `known_hosts` do SSH.

O túnel abre só neste computador (`127.0.0.1`) e fecha quando a operação termina. SSL, quando pedido, continua valendo de ponta a ponta, conferindo o nome do servidor do banco.

## O que é lido

O Kimball lê a estrutura do banco: tabelas, colunas, chaves, índices, enums, comentários e views (inclusive as materializadas), com as dependências de cada view tiradas do catálogo. Os dados das tabelas não são lidos.

## Só alguns schemas

No campo de schemas, `*` e `?` valem (`vendas, stg_*`), e o filtro roda no próprio servidor: o que fica de fora nem é lido. **Filtros** abre os demais campos (objetos a incluir ou deixar de fora, tipos de objeto, dependências). Veja [Filtrar o que entra](importar.md#filtrar-o-que-entra).

## Onde usar a conexão

- **Importar → Banco PostgreSQL conectado:** abre o banco como um modelo novo. Com um modelo aberto, dá também para **Adicionar ao modelo aberto** ([Importar para o modelo aberto](importar.md#importar-para-o-modelo-aberto)) ou reimportar com **Manter layout e metadados do modelo aberto** ([Reimportar sem perder o diagrama](importar.md#reimportar-sem-perder-o-diagrama)).
- **Exportar → Comparar com banco PostgreSQL conectado:** mostra cada diferença entre o banco e o modelo e permite executar a atualização. Veja [Comparar e atualizar](comparar-e-atualizar.md).
