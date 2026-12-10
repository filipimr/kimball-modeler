# Roadmap

O que já está no app e o que vem a seguir. Os itens planejados não têm data e podem mudar de ordem. Para pedir um recurso, [abra uma issue](https://github.com/filipimr/kimball-modeler/issues).

## Disponível

- Windows e Linux (`.deb`, `.rpm` e `.AppImage`), com atualização automática assinada.
- Diagrama e DBML sincronizados, com editor que entende DBML.
- Relacionamentos 1:1, 1:N, N:N e autorrelação, com FK e índice criados sozinhos; relacionamento identificador (a FK na chave primária do filho) e conversão de N:N em tabela comum.
- Validação e DDL para PostgreSQL 12 a 18, SQL Server 2016 a 2025, Snowflake, MySQL 8.0 a 9.0 e Oracle 19c a 23ai, com correção em um clique.
- Views e views materializadas, com o corpo de cada banco e a linhagem no diagrama.
- Domínios (nativos no PostgreSQL e no Oracle 23ai), sequences, colunas geradas, índices avançados (com prefixo), particionamento, roles e permissões.
- Blocos de SQL personalizado que citam o modelo (`{schema.tabela}`) e acompanham renomeações: objetos SQL genéricos.
- Dados de carga com chave, upsert por banco e comparação linha a linha, no modelo ou num CSV ao lado dele.
- Padrões de nome no projeto ou por relacionamento, com "Reaplicar padrões" e prévia; os mesmos no app, no terminal e na IA.
- Camadas do diagrama e grupos criados a partir dos schemas.
- Importação de scripts SQL/DDL, planilhas e Modelo Físico XML (.pdm), com filtros por schema, objeto e tipo, e importação para o modelo aberto.
- Reimportar o banco mantendo posições, cores, notas e grupos do diagrama.
- Conexão direta com PostgreSQL: engenharia reversa, comparação e execução, com perfis de conexão, SSL completo e túnel SSH.
- Registro de mudanças do modelo: renomeações viram `RENAME` no script de alteração, e a comparação pode olhar só o que mudou desde uma data ou só alguns objetos.
- Comparação com o banco, presets de ambiente e execução numa transação; migrações para Flyway, Liquibase, sqitch e dbmate.
- Exportação de diagramas, dicionário de dados, JSON Schema, XSD e dados de teste.
- CLI, servidor MCP com 50 ferramentas e 5 skills.
- Assistente de IA com o seu provedor, e Claude Code pela assinatura.

## Planejado

- Pacotes para macOS na página de downloads.
- Instaladores do Windows com assinatura de código.
- Login de conta pelo navegador nos provedores do assistente.
- Conexão direta com SQL Server, Snowflake, MySQL e Oracle.
- Novos bancos: BigQuery, Databricks e Redshift.
- Integração com dbt e ODCS v3.
- Camadas conceitual, lógica e física.
- Funções, procedures e triggers no modelo.
