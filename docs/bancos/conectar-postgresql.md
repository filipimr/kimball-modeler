# Conectar ao PostgreSQL

O PostgreSQL é o único banco com conexão direta. Com ela você importa um banco sem script e compara o modelo com o banco real, podendo executar a atualização. Nos outros bancos, use o script DDL ([Importar](importar.md)).

## Campos

![Janela de conexão ao PostgreSQL com servidor, banco, usuário e schemas](../assets/tela-conexao.png#only-dark){ .km-shot }
![Janela de conexão ao PostgreSQL com servidor, banco, usuário e schemas](../assets/tela-conexao-claro.png#only-light){ .km-shot }

| Campo | O que informar |
|---|---|
| Servidor | nome ou IP do servidor |
| Porta | normalmente `5432` |
| Banco | nome do banco |
| Usuário | usuário com permissão de leitura do catálogo |
| Senha | pode ser guardada no cofre do sistema |
| Exigir SSL | marque se o servidor exige conexão segura |

## Onde a senha fica

Se você escolher guardar a senha, ela vai para o cofre do sistema operacional. Ela nunca vai para o arquivo do projeto.

## SSL

A conexão usa SSL quando o servidor oferece. Marque **Exigir SSL** se o servidor pedir conexão segura.

## O que é lido

O Kimball lê a estrutura do banco: tabelas, colunas, chaves, índices, enums, comentários e views (inclusive as materializadas), com as dependências de cada view tiradas do catálogo. Os dados das tabelas não são lidos.

## Só alguns schemas

No campo de schemas, `*` e `?` valem (`vendas, stg_*`), e o filtro roda no próprio servidor: o que fica de fora nem é lido. **Filtros** abre os demais campos (objetos a incluir ou deixar de fora, tipos de objeto, dependências). Veja [Filtrar o que entra](importar.md#filtrar-o-que-entra).

## Onde usar a conexão

- **Importar → Banco PostgreSQL conectado:** abre o banco como um modelo novo. Com um modelo aberto, dá também para **Adicionar ao modelo aberto** ([Importar para o modelo aberto](importar.md#importar-para-o-modelo-aberto)) ou reimportar com **Manter layout e metadados do modelo aberto** ([Reimportar sem perder o diagrama](importar.md#reimportar-sem-perder-o-diagrama)).
- **Exportar → Comparar com banco PostgreSQL conectado:** mostra cada diferença entre o banco e o modelo e permite executar a atualização. Veja [Comparar e atualizar](comparar-e-atualizar.md).
