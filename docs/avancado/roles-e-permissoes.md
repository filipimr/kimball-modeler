# Roles e permissões

O modelo pode trazer as roles do banco e o que cada uma pode fazer em cada tabela. Esta página mostra como criar roles, conceder privilégios e o SQL que sai.

## Criar uma role

1. ++ctrl+k++ › **Nova role**, ou **+ role** nas Propriedades do projeto.
2. Marque login, se a role entra no banco, e escolha de quais roles ela é membro.

## Conceder permissões

![Permissões da tabela e matriz do schema com privilégios por role](../assets/tela-permissoes.png#only-dark){ .km-shot }
![Permissões da tabela e matriz do schema com privilégios por role](../assets/tela-permissoes-claro.png#only-light){ .km-shot }

1. Abra Propriedades da tabela › **Permissões**.
2. Escolha o privilégio e a role e clique em **+**.

schema
:   concede o mesmo em todas as tabelas do schema.

ligada/desligada
:   tira a permissão do script sem apagá-la do modelo.

Também vale escrever um revoke, como `revoke delete from public`.

## Permissões no schema inteiro

Logo abaixo das permissões da tabela fica a **matriz do schema**: uma linha por role e uma coluna por privilégio. Marcar `select` para `bi_reader` dá leitura em todas as tabelas do schema. A coluna **futuras** estende a permissão às tabelas criadas depois, o que poupa um GRANT a cada tabela nova do data warehouse.

Cada clique é um passo que o ++ctrl+z++ desfaz. Pelo terminal:

```bash
kimball grant modelo.dbml "dw.*" "select to bi_reader" --schema-wide --future
kimball grant modelo.dbml "dw.*" "none to bi_reader" --schema-wide      # tira a linha
```

Cada banco faz do seu jeito:

| Banco | Tabelas de agora | Tabelas futuras |
|---|---|---|
| PostgreSQL | `GRANT ... ON ALL TABLES IN SCHEMA` (mais `USAGE` no schema) | `ALTER DEFAULT PRIVILEGES`, para as tabelas criadas pela role que roda o script |
| Snowflake | `GRANT ... ON ALL TABLES IN SCHEMA ... TO ROLE` | `GRANT ... ON FUTURE TABLES IN SCHEMA` |
| SQL Server | `GRANT ... ON SCHEMA::dw` | já incluídas no grant do schema |
| MySQL | `GRANT ... ON dw.*` | já incluídas |
| Oracle 23ai | `GRANT SELECT ANY TABLE ON SCHEMA dw` | já incluídas |
| Oracle 19c e 21c | não existe: aviso, e a permissão fica fora do script | aviso |

Na comparação com o banco, revogar segue o preset: **produção** nunca revoga. Roles nunca são apagadas.

## No DBML

```dbml
Note bi_reader [role: true, schema_grants: 'dw: select with future'] {
  'Leitura para o BI'
}

Note etl_writer [role: true, login: true, member_of: 'bi_reader'] {
  'Carga do ETL'
}

Table dw.fato_venda [grants: 'select to bi_reader; insert, update to etl_writer'] {
  id bigint [pk]
}
```

Roles não têm schema. Em `grants`, as entradas são separadas por `;`:

| Forma | Exemplo |
|---|---|
| conceder | `select to bi_reader` |
| com repasse | `insert, update to etl_writer with grant option` |
| revogar | `revoke delete from public` |
| desligada | `off delete to etl_writer` |

`public` vale para todos; `all` são todos os privilégios de tabela do banco.

Na role, `schema_grants` guarda a matriz do schema: `dw: select, insert with future; stg: select`, uma entrada por schema. `with future` inclui as tabelas criadas depois.

## SQL gerado

=== "PostgreSQL"

    ```sql
    DO $$ BEGIN CREATE ROLE bi_reader NOLOGIN; EXCEPTION WHEN duplicate_object THEN NULL; END $$;
    DO $$ BEGIN CREATE ROLE etl_writer LOGIN; EXCEPTION WHEN duplicate_object THEN NULL; END $$;
    GRANT bi_reader TO etl_writer;
    ...
    GRANT SELECT ON TABLE dw.fato_venda TO bi_reader;
    GRANT INSERT, UPDATE ON TABLE dw.fato_venda TO etl_writer;
    ```

=== "SQL Server"

    ```sql
    IF DATABASE_PRINCIPAL_ID(N'bi_reader') IS NULL CREATE ROLE bi_reader;
    GO
    IF DATABASE_PRINCIPAL_ID(N'etl_writer') IS NULL CREATE ROLE etl_writer;
    GO
    ALTER ROLE bi_reader ADD MEMBER etl_writer;
    GO
    ...
    GRANT SELECT ON dw.fato_venda TO bi_reader;
    GO
    GRANT INSERT, UPDATE ON dw.fato_venda TO etl_writer;
    ```

=== "Snowflake"

    ```sql
    CREATE ROLE IF NOT EXISTS bi_reader COMMENT = 'Leitura para o BI';
    CREATE ROLE IF NOT EXISTS etl_writer COMMENT = 'Carga do ETL';
    GRANT ROLE bi_reader TO ROLE etl_writer;
    ...
    GRANT SELECT ON TABLE dw.fato_venda TO ROLE bi_reader;
    GRANT INSERT, UPDATE ON TABLE dw.fato_venda TO ROLE etl_writer;
    ```

## Dica para data warehouse

Uma role de leitura para o BI no schema inteiro, com as tabelas futuras marcadas, e uma de escrita para o ETL cobrem a maioria dos casos.
