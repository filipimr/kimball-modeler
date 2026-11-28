# SQL personalizado

Às vezes o script precisa de um comando que o modelo não descreve: um `ANALYZE` depois de criar a tabela, um `CREATE EXTENSION` antes dela, um ajuste de sessão no começo. Esta página mostra como guardar esses comandos no modelo, quando eles rodam e o SQL que sai.

## Antes ou depois de uma tabela

1. Abra Propriedades da tabela › **SQL personalizado** e clique em **+ SQL**.
2. Escolha **antes da tabela** ou **depois da tabela** e escreva o SQL.

Os botões **INSERT**, **SELECT**, **UPDATE** e **DELETE** acrescentam um comando que já usa as colunas da tabela. O UPDATE e o DELETE vêm com um `WHERE` para você ajustar.

A tabela mostra o selo **SQL** no diagrama.

## No início ou no fim do script

Em Propriedades do projeto › **SQL do script**, o bloco vale para o script inteiro: **início do script** ou **fim do script**.

## Quando o bloco roda

Ao gerar o script de criação, todos os blocos entram. No script que atualiza um banco que já existe (**Atualizar o banco**), cada bloco segue o que você escolheu:

só na criação
:   roda quando a tabela é criada. É o padrão dos blocos antes e depois da tabela.

criação e quando mudar
:   também roda quando o texto do bloco muda, ao comparar duas versões do modelo.

em todo script
:   roda sempre. É o padrão dos blocos de início e fim, e o comando precisa poder rodar de novo sem erro.

## Só para um banco

Escolha um banco no bloco e ele só entra no script desse banco. Use isso para comandos que só um banco tem, como `ANALYZE` ou `SET` de sessão no PostgreSQL.

## Procedures, triggers e blocos BEGIN ... END

Um bloco que começa com `BEGIN`, `DECLARE` ou `CREATE PROCEDURE`, `FUNCTION`, `TRIGGER`, `PACKAGE`, `TYPE` ou `EVENT` tem `;` dentro dele. O Kimball termina esse bloco do jeito que cada banco pede: no Oracle, com uma linha `/` depois; no MySQL, trocando o `DELIMITER` em volta; nos outros, com o `;` do próprio bloco. Use um bloco para cada procedure ou trigger.

Se o bloco for só de um banco, escolha esse banco nele. A validação avisa quando um bloco fica fora do banco de destino, e também no relatório de conversão.

## Comandos que apagam dados

Um bloco com `DROP`, `TRUNCATE`, `ALTER ... DROP`, ou `UPDATE` e `DELETE` sem `WHERE` aparece como **destrutivo**. Ele fica fora do script de produção até você marcar **pode rodar em produção (confirmo)**.

## No DBML

```dbml
Note sessao [sql: 'start', dialect: 'postgres'] {
  '''
  SET client_min_messages = warning;
  '''
}

Note uf_depois [sql: 'after', object: 'dw.uf'] {
  '''
  INSERT INTO dw.uf (id, sigla) VALUES (1, 'AC');
  INSERT INTO dw.uf (id, sigla) VALUES (2, 'AL');
  '''
}
```

| Configuração | Valores |
|---|---|
| `sql` | `before` ou `after` (com `object: 'schema.tabela'`), `start` ou `end` |
| `run` | `create`, `change` ou `always` |
| `dialect` | `postgres`, `sqlserver`, `snowflake`, `mysql` ou `oracle` |
| `destructive` | `true` confirma os comandos destrutivos em produção |

## SQL gerado

O bloco vai para o script como foi escrito, com um `;` no fim. O bloco depois da tabela sai depois dela e dos índices.

=== "PostgreSQL"

    ```sql
    SET client_min_messages = warning;

    CREATE SCHEMA IF NOT EXISTS dw;

    CREATE TABLE dw.uf (
        id integer NOT NULL,
        sigla char(2),
        CONSTRAINT uf_pk PRIMARY KEY (id)
    );

    INSERT INTO dw.uf (id, sigla) VALUES (1, 'AC');
    INSERT INTO dw.uf (id, sigla) VALUES (2, 'AL');
    ```

=== "SQL Server"

    ```sql
    IF SCHEMA_ID(N'dw') IS NULL EXEC(N'CREATE SCHEMA dw');
    GO

    CREATE TABLE dw.uf (
        id int NOT NULL,
        sigla nchar(2),
        CONSTRAINT uf_pk PRIMARY KEY (id)
    );
    GO

    INSERT INTO dw.uf (id, sigla) VALUES (1, 'AC');
    INSERT INTO dw.uf (id, sigla) VALUES (2, 'AL');
    GO
    ```

O bloco `sessao` é só do PostgreSQL, por isso não aparece no SQL Server.

## Pelo terminal e pela IA

```
kimball sql modelo.dbml uf_depois --position after --object dw.uf --body "ANALYZE dw.uf;" --dialect postgres
kimball sql modelo.dbml uf_depois --remove
```

Pela IA na IDE, a ferramenta é `set_sql_block`.
