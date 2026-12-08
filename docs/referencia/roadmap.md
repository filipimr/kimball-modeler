# Roadmap

O que já está no app e o que vem a seguir. Os itens planejados não têm data e podem mudar de ordem. Para pedir um recurso, [abra uma issue](https://github.com/filipimr/kimball-modeler/issues).

## Disponível

- Diagrama e DBML sincronizados, com editor que entende DBML.
- Relacionamentos 1:1, 1:N, N:N e autorrelação, com FK e índice criados sozinhos.
- Validação e DDL para PostgreSQL 12 a 18, SQL Server 2016 a 2025, Snowflake, MySQL 8.0 a 9.0 e Oracle 19c a 23ai, com correção em um clique.
- Domínios (nativos no PostgreSQL e no Oracle 23ai), sequences, colunas geradas, índices avançados (com prefixo), particionamento, roles e permissões.
- Dados de carga com chave, upsert por banco e comparação linha a linha.
- Padrões de nome no projeto, os mesmos no app, no terminal e na IA.
- Importação de scripts SQL/DDL, planilhas e Modelo Físico XML (.pdm), e conexão com PostgreSQL.
- Comparação com o banco, presets de ambiente e execução numa transação.
- Exportação de diagramas, dicionário de dados, JSON Schema, XSD e dados de teste.
- CLI, servidor MCP com 47 ferramentas e 5 skills.
- Assistente de IA com o seu provedor, e Claude Code pela assinatura.
- Atualização automática assinada.

## Planejado

- Pacotes para macOS na página de downloads.
- Instaladores do Windows com assinatura de código.
- Login de conta pelo navegador nos provedores do assistente.
- Conexão direta com SQL Server, Snowflake, MySQL e Oracle.
- Novos bancos: BigQuery, Databricks e Redshift.
- Integração com dbt e ODCS v3.
- Camadas conceitual, lógica e física.
- Funções, procedures e triggers no modelo (views chegam na 0.11.0).
- Dados de carga lidos de um arquivo CSV ao lado do modelo.
- Padrão de nome escolhido por relacionamento e "Reaplicar padrões" com prévia das renomeações.
