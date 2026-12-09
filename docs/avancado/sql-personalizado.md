# SQL personalizado

Às vezes o script precisa de um comando que o modelo não descreve: um `ANALYZE` depois de criar a tabela, um `CREATE EXTENSION` antes dela, um ajuste de sessão no começo. Esta página mostra como guardar esses comandos no modelo, quando eles rodam e o SQL que sai.

## Antes ou depois de uma tabela

![Bloco de SQL personalizado depois da tabela, nas Propriedades](../assets/tela-sql-personalizado.png#only-dark){ .km-shot }
![Bloco de SQL personalizado depois da tabela, nas Propriedades](../assets/tela-sql-personalizado-claro.png#only-light){ .km-shot }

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

## Citar tabelas no SQL

No corpo do bloco, escreva o nome de uma tabela ou view do modelo entre chaves e o Kimball cuida do resto:

`{vendas.pedido}`
:   sai com o nome completo e as aspas de cada banco.

`@{vendas.pedido}`
:   sai como está escrito, sem aspas.

`{name}`
:   é o nome do próprio bloco.

Renomear a tabela ou trocar o schema dela reescreve o bloco. Assim dá para guardar no modelo o que ele não desenha, como um stream do Snowflake ou um synonym do Oracle:

```dbml
Note stream_pedidos [sql: 'end', dialect: 'snowflake'] {
  '''
  CREATE STREAM {name} ON TABLE {vendas.pedido};
  '''
}
```

Chaves dentro de aspas ou de comentário `--` ficam como estão. Um nome que o modelo não tem também fica, e a validação avisa. Na [conversão para outro banco](../bancos/conversao.md), um bloco feito só para um banco aparece como "não convertido".

## Procedures, triggers e blocos BEGIN ... END

Um bloco que começa com `BEGIN`, `DECLARE` ou `CREATE PROCEDURE`, `FUNCTION`, `TRIGGER`, `PACKAGE`, `TYPE` ou `EVENT` tem `;` dentro dele. O Kimball termina esse bloco do jeito que cada banco pede: no Oracle, com uma linha `/` depois; no MySQL, trocando o `DELIMITER` em volta; nos outros, com o `;` do próprio bloco. Use um bloco para cada procedure ou trigger.

Se o bloco for só de um banco, escolha esse banco nele. A validação avisa quando um bloco fica fora do banco de destino, e o relatório de conversão o mostra como "não convertido".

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

## Dados de carga

![Dados de carga da tabela em grade, com as linhas que entram no script](../assets/tela-dados-de-carga.png#only-dark){ .km-shot }
![Dados de carga da tabela em grade, com as linhas que entram no script](../assets/tela-dados-de-carga-claro.png#only-light){ .km-shot }

Para tabelas de referência (UFs, status, tipos) com IDs fixos, use os dados de carga em vez de INSERTs num bloco SQL: o Kimball sabe a chave de cada linha, roda de novo sem duplicar e compara linha a linha.

Em Propriedades da tabela › **Dados de carga**, cole as linhas em CSV com `;` e cabeçalho. Vazio é NULL, `''` é texto vazio e aspas duplas protegem um `;`. A chave (padrão: a chave primária) precisa ser chave primária ou índice único.

```dbml
Note uf_carga [seed: 'cadastro.uf', key: 'id'] {
  '''
  id;sigla;nome
  1;SP;São Paulo
  2;RJ;Rio de Janeiro
  '''
}
```

=== "PostgreSQL"

    ```sql
    INSERT INTO cadastro.uf (id, sigla, nome) OVERRIDING SYSTEM VALUE VALUES
        (1, 'SP', 'São Paulo'),
        (2, 'RJ', 'Rio de Janeiro')
    ON CONFLICT (id) DO UPDATE SET sigla = EXCLUDED.sigla, nome = EXCLUDED.nome;

    SELECT setval(pg_get_serial_sequence('cadastro.uf', 'id'), (SELECT max(id) FROM cadastro.uf));
    ```

=== "SQL Server"

    ```sql
    SET IDENTITY_INSERT cadastro.uf ON;
    GO

    MERGE INTO cadastro.uf tgt USING (
        SELECT 1 AS id, N'SP' AS sigla, N'São Paulo' AS nome
        UNION ALL
        SELECT 2 AS id, N'RJ' AS sigla, N'Rio de Janeiro' AS nome
    ) src ON (tgt.id = src.id)
    WHEN MATCHED THEN UPDATE SET sigla = src.sigla, nome = src.nome
    WHEN NOT MATCHED THEN INSERT (id, sigla, nome) VALUES (src.id, src.sigla, src.nome);
    GO

    SET IDENTITY_INSERT cadastro.uf OFF;
    GO
    ```

O MySQL usa `ON DUPLICATE KEY UPDATE`, e o Oracle e o Snowflake, `MERGE`. Depois da carga, a identidade avança para depois do maior ID (no Oracle, `START WITH LIMIT VALUE`; no SQL Server e no MySQL é automático). O Snowflake não ajusta a identidade e avisa.

### Dados num arquivo CSV

Com muitas linhas, guarde o CSV ao lado do modelo e cite o caminho, relativo ao `.dbml`:

```dbml
Note uf_carga [seed: 'cadastro.uf', seed_file: 'dados/uf.csv'] {
  ''
}
```

O DBML guarda só o caminho. O script, a validação e a comparação leem o arquivo (o modelo precisa estar salvo). Em Propriedades › **Dados de carga**, as linhas e a contagem do arquivo aparecem e podem ser editadas: o app grava o CSV, não o DBML, e essa edição não tem desfazer. Versione o CSV junto com o modelo.

- **Comparar duas versões do modelo** gera só as linhas novas, alteradas e apagadas. Apagar linha é destrutivo e fica fora do preset produção.
- **Diante de um banco**, os dados do modelo contam como já aplicados, como os blocos SQL. Uma tabela nova recebe todas as linhas.
- **Tirar os dados do modelo** não apaga nada no banco.
- **Privacidade:** as linhas nunca vão para a IA. O assistente e as ferramentas MCP veem só o cabeçalho e o número de linhas, também quando os dados estão num `seed_file`.

Pelo terminal: `kimball seed modelo.dbml cadastro.uf --file uf.csv`. Pela IA na IDE: `set_seed`.

## Pelo terminal e pela IA

```
kimball sql modelo.dbml uf_depois --position after --object dw.uf --body "ANALYZE dw.uf;" --dialect postgres
kimball sql modelo.dbml uf_depois --remove
```

Pela IA na IDE, a ferramenta é `set_sql_block`.
