# Colunas e índices avançados

Esta página cobre de onde vem o valor de uma coluna (default, autoincremento, coluna gerada) e as opções avançadas de índice.

## Valor da coluna (fx)

![Propriedades da tabela com a escolha de onde vem o valor da coluna](../assets/tela-valor-da-coluna.png#only-dark){ .km-shot }
![Propriedades da tabela com a escolha de onde vem o valor da coluna](../assets/tela-valor-da-coluna-claro.png#only-light){ .km-shot }

Em Propriedades da tabela, o botão **fx** na linha da coluna escolhe de onde vem o valor. É uma opção por coluna:

informado na gravação
:   a aplicação manda o valor.

default
:   um valor ou expressão: `0`, `'ativo'`, `now()`, `nextval('schema.seq')`.

autoincremento
:   início, passo e **ALWAYS** (o banco recusa valor informado; só no PostgreSQL).

gerada
:   calculada pelo banco a partir de colunas da própria tabela (`quantidade * preco`), armazenada ou virtual. A virtual exige PostgreSQL 18 ou mais novo.

A coluna gerada mostra **GEN** no lugar de **fx**. Renomear uma coluna reescreve as expressões que a usam.

```dbml
Table vendas.item {
  id bigint [pk, increment, identity: 'always', identity_start: 1000]
  quantidade numeric(12,3) [not null]
  preco numeric(15,2) [not null]
  valor_total numeric(15,2) [not null, generated: 'quantidade * preco']
}
```

Para a virtual, acrescente `generated_storage: 'virtual'`. Ter duas fontes de valor na mesma coluna (por exemplo `default` e `generated`) é erro.

=== "PostgreSQL"

    ```sql
    id bigint GENERATED ALWAYS AS IDENTITY (START WITH 1000) NOT NULL,
    ...
    valor_total numeric(15, 2) GENERATED ALWAYS AS (quantidade * preco) STORED NOT NULL,
    ```

=== "SQL Server"

    ```sql
    id bigint IDENTITY(1000,1) NOT NULL,
    ...
    valor_total AS (CAST((quantidade * preco) AS decimal(15, 2))) PERSISTED NOT NULL,
    ```

=== "Snowflake"

    O Snowflake não tem coluna gerada: `valor_total` sai como coluna comum, com aviso. Calcule na carga ou numa view.

## Índices avançados

![Propriedades da tabela com as opções avançadas de um índice](../assets/tela-indices.png#only-dark){ .km-shot }
![Propriedades da tabela com as opções avançadas de um índice](../assets/tela-indices-claro.png#only-light){ .km-shot }

Em Propriedades da tabela, o botão **opções** no índice abre:

| Opção | O que faz |
|---|---|
| só as linhas onde… | índice parcial; no SQL Server, índice filtrado |
| colunas incluídas | INCLUDE: índice de cobertura |
| DESC, NULLS FIRST/LAST | ordem por elemento |
| collation, classe de operador | por elemento |
| CONCURRENTLY | cria o índice sem travar a tabela (PostgreSQL) |
| n (por coluna) | índice por prefixo: só os primeiros n caracteres |

No DBML as opções ficam na linha do índice: `where`, `include`, `order`, `collate`, `opclass`, `concurrently` e `length`.

```dbml
Table vendas.item {
  id bigint [pk]
  quantidade numeric(12,3) [not null]
  preco numeric(15,2) [not null]
  ativo boolean [not null]

  indexes {
    (quantidade) [name: 'ix_item_ativo', where: 'ativo', include: 'preco']
  }
}
```

```sql title="PostgreSQL e SQL Server"
CREATE INDEX ix_item_ativo ON vendas.item (quantidade) INCLUDE (preco) WHERE ativo;
```

!!! warning "Extensão do Kimball"
    Essas opções de índice são próprias do Kimball. Outros leitores de DBML recusam arquivos que as usam. O que o banco de destino não tem aparece como fora do DDL, e o modelo guarda a opção assim mesmo.

### Índice por prefixo

`length: 'coluna n'` indexa só os primeiros n caracteres da coluna. O MySQL exige isso em TEXT e BLOB (erro sem ele) e avisa quando a chave passa de 3072 bytes (no utf8mb4, cada caractere conta 4). Os outros bancos indexam o valor inteiro e mostram uma nota; o índice vale igual.

```dbml
Table vendas.produto {
  id bigint [pk]
  descricao varchar(1000) [not null]

  indexes {
    descricao [name: 'ix_produto_descricao', length: 'descricao 100']
  }
}
```

```sql title="MySQL 8.4"
CREATE INDEX ix_produto_descricao ON vendas.produto (descricao(100));
```
