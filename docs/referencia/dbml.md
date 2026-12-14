# DBML no Kimball

O modelo do Kimball é um arquivo DBML, a linguagem aberta de definição de bancos de dados. Esta página resume o que o Kimball lê e escreve, incluindo as marcações próprias dele. As marcações próprias são configurações comuns entre colchetes, então o arquivo continua sendo DBML válido.

Você não precisa escrever nada disso à mão: o diagrama grava o texto por você. A página serve para quem prefere o editor ou revisa o arquivo no Git.

## Projeto e banco de destino

```dbml
Project loja {
  database_type: 'PostgreSQL'   // PostgreSQL, SQL Server, Snowflake, MySQL ou Oracle
  target_version: '16'
  Note: 'Modelo da loja'
}
```

A pílula do banco, no topo do app, grava `database_type` e `target_version`. As versões aceitas estão em [Bancos de dados](../bancos/index.md).

## Tabelas, colunas, índices e regras

```dbml
Table cadastro.cliente [headercolor: #3B82F6, note: 'Clientes'] {
  id bigint [pk, increment]
  documento varchar(14) [not null, unique, note: 'CPF ou CNPJ sem máscara']
  status cadastro.status_cliente [not null, default: 'ativo']
  limite_credito decimal(15, 2) [default: 0, check: `limite_credito >= 0`]
  criado_em timestamptz [not null, default: `now()`]

  indexes {
    (documento) [unique, name: 'ux_cliente_documento']
    (status, criado_em) [name: 'ix_cliente_status_criado']
  }
}
```

Configurações de coluna: `pk`, `not null`, `null`, `unique`, `increment`, `default: ...`, `note: '...'`, `check: `...`` e `ref: > tabela.coluna`. Expressões ficam entre crases.

Nome de negócio, para a [visão compacta](../guia/grupos-e-notas.md#visao-compacta-para-a-area-de-negocio): `alias: '...'` na tabela e na coluna (`Table dw.fato_vendas [alias: 'Vendas']`, `vl_liquido decimal(12,2) [alias: 'Valor líquido']`). Ele não entra no script SQL.

## Relacionamentos

```dbml
Ref fk_endereco_cliente: cadastro.endereco.cliente_id > cadastro.cliente.id [delete: cascade, update: cascade]
```

| Operador | Significado |
|---|---|
| `>` | muitos para um (filho > pai) |
| `<` | um para muitos |
| `-` | um para um |
| `<>` | muitos para muitos |

Ações em `delete:` e `update:`: `cascade`, `restrict`, `set null`, `set default` e `no action`. Veja [Relacionamentos](../guia/relacionamentos.md).

## Enum, grupos e notas

```dbml
Enum cadastro.status_cliente {
  ativo [note: 'contrato vigente']
  inativo
  "em análise"
}

TableGroup vendas [color: #22C55E] {
  vendas.pedido
  vendas.pedido_item
}

Note leia_me {
  'Post-it no canvas'
}
```

## Marcações próprias do Kimball

| Onde | Marcação | Para quê |
|---|---|---|
| Ref | `propagated: true` | as colunas FK do filho foram criadas pela relação e a acompanham (apagar a relação apaga as colunas) |
| Ref | `fk_index: 'btree'` | a relação mantém um índice nas colunas FK do filho |
| Ref | `deferrable` ou `deferrable: deferred` | FK adiável, conferida no commit (onde o banco tem) |
| Ref | `match: full` | MATCH FULL, em FK de várias colunas |
| Ref | `fk_constraint: false` | FK lógica: aparece no diagrama e na documentação, sem constraint no DDL |
| Ref | `inactive` | só desenho e documentação |
| Ref | `identifying: true` | relacionamento identificador: as colunas FK fazem parte da chave primária do filho |
| Ref | `naming_fk_column: '...'` (e os outros `naming_*`) | padrão de nome só desta relação |
| Table | `associative: true` | tabela associativa criada por uma relação N:N |
| Table | `headercolor: #RRGGBB` | cor da tabela no diagrama |
| Table, Enum, Ref, Index | `ddl: false` | stub: fica no modelo, sem CREATE, e a comparação com o banco ignora |
| Project | `fk_on_delete`, `fk_on_update`, `fk_index` | padrões das relações novas do projeto |
| Project | `naming_fk_column`, `naming_fk_name`, `naming_unique`, `naming_assoc_table`, `naming_fk_index` | padrões de nome do projeto (marcadores `{st}`, `{sc}`, `{dt}`; o padrão da coluna FK é `{st}_{sc}`, que gera `cliente_id`) |
| Project | `disabled_ddl: 'comment'` | stubs saem comentados no script em vez de omitidos |
| Project | `expand_domains: true` | expande os domínios em colunas comuns em qualquer banco |

Os recursos maiores têm página própria, com exemplos:

| Recurso | Marcações principais | Página |
|---|---|---|
| Domínios | `Note nome [domain: true, type: ..., check_<regra>: ...]` | [Domínios e sequences](../avancado/dominios-e-sequences.md) |
| Views | `Note nome [view: 'schema.nome', dialect: ..., materialized: true, depends_on: ...]` | [Views](../guia/views.md) |
| Sequences | `Note nome [sequence: true, start: ..., owned_by: ...]` | [Domínios e sequences](../avancado/dominios-e-sequences.md) |
| Colunas geradas e identidade | `generated`, `generated_storage`, `identity`, `identity_start` | [Valores de coluna e índices](../avancado/colunas-e-indices.md) |
| Índices avançados | `where`, `include`, `order`, `collate`, `opclass`, `concurrently` | [Valores de coluna e índices](../avancado/colunas-e-indices.md) |
| Particionamento | `partition_by`, `partitions` | [Particionamento](../avancado/particionamento.md) |
| Roles e permissões | `Note nome [role: true]`, `grants` | [Roles e permissões](../avancado/roles-e-permissoes.md) |
| Banco e extensões | `db_*`, `default_*`, `script_*` no Project; `Note x [extension: 'postgis']` | [Banco e extensões](../avancado/banco-e-extensoes.md) |
| Tabelas externas | `Note x [external_source: true, location, format]`; `Table t [external: 'x', location: '...']` | [Tabelas externas](../avancado/tabelas-externas.md) |
| SQL personalizado | `Note nome [sql: 'after', object: 'schema.tabela']` | [SQL personalizado](../avancado/sql-personalizado.md) |
| Dados de carga | `Note nome [seed: 'schema.tabela', key: 'id']`, ou `seed_file: 'dados/uf.csv'` para ler um CSV ao lado do modelo | [Dados de carga](../avancado/sql-personalizado.md#dados-de-carga) |
| Stubs | `ddl: false` | [Tabelas stub e código por objeto](../avancado/stubs-e-codigo.md) |

## Views e relacionamento identificador

Uma view é um bloco `Note` com `view:`. O corpo cita tabelas e views do modelo entre chaves, e o nome acompanha renomeações. Um segundo bloco com `dialect:` dá o corpo de um banco específico; `materialized: true` faz dela uma view materializada onde o banco tem.

```dbml
Table vendas.item {
  id int [pk]
  pedido_id bigint [pk, not null]
}

Ref pedido_fk: vendas.item.pedido_id > vendas.pedido.id [delete: cascade, update: cascade, propagated: true, identifying: true]

Note view_dw_v_pedido [view: 'dw.v_pedido'] {
  '''
    SELECT id, total FROM {vendas.pedido}
  '''
}

Note view_dw_v_pedido_postgres [view: 'dw.v_pedido', materialized: true, dialect: 'postgres'] {
  '''
    SELECT id FROM {vendas.pedido}
  '''
}
```

## Opções físicas

Opções que existem em mais de um banco têm nome neutro, e cada banco as escreve do seu jeito:

| Propriedade | Onde | Como sai |
|---|---|---|
| `cluster_by` | tabela | `CLUSTER BY (...)` no Snowflake; aviso nos outros |
| `collate` | coluna (e tabela no MySQL) | `COLLATE nome`, com o nome do próprio banco |
| `tablespace` | tabela e índice | `TABLESPACE x` (PostgreSQL, Oracle, MySQL), `ON [x]` (SQL Server) |
| `fillfactor` | tabela, índice e chave primária | `WITH (fillfactor = N)`, `PCTFREE` no Oracle |
| `interval` | tabela com partição range | `INTERVAL (...)` no Oracle; nos outros, aviso de que as próximas partições precisam ser criadas |

Opções que só existem num banco levam o prefixo dele. Cada banco usa as suas e ignora as dos outros, então o mesmo arquivo serve para todos. Os nomes antigos com prefixo das opções neutras continuam sendo lidos.

```dbml
Table vendas.pedido [cluster_by: 'criado_em', mysql_engine: 'InnoDB'] {
  id bigint [pk]
  criado_em timestamp
}
```

| Banco | Propriedades |
|---|---|
| PostgreSQL | `postgres_unlogged`, `postgres_where` e `postgres_include` (índice) |
| SQL Server | `sqlserver_data_compression`, `sqlserver_clustered_pk`, `sqlserver_include` e `sqlserver_where` (índice) |
| Snowflake | `snowflake_transient`, `snowflake_data_retention_days`, `snowflake_change_tracking` |
| MySQL | `mysql_engine`, `mysql_charset`, `mysql_row_format`, `mysql_auto_increment` |
| Oracle | `oracle_compress`, `oracle_blockchain`, `oracle_immutable`, `oracle_hashing`, `oracle_no_drop_days`, `oracle_no_delete_days` |

O autocompletar do editor (++ctrl+space++) sugere as propriedades do banco de destino. No terminal, `kimball dialects` lista o que cada banco suporta.

## Posições do diagrama

As posições das tabelas não ficam no DBML. Elas vão para o arquivo `modelo.layout.json`, ao lado do modelo. Tabelas sem posição (escritas à mão ou criadas por outra ferramenta) são encaixadas sozinhas pelo app.
