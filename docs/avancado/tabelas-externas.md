# Tabelas externas

Uma tabela externa é lida de fora do banco: arquivos Parquet num bucket, CSV numa pasta, outro banco. O modelo diz de onde vêm os dados uma vez; cada banco recebe o SQL do jeito dele.

![Propriedades de uma tabela externa com a fonte e o caminho dos arquivos](../assets/tela-tabelas-externas.png#only-dark){ .km-shot }
![Propriedades de uma tabela externa com a fonte e o caminho dos arquivos](../assets/tela-tabelas-externas-claro.png#only-light){ .km-shot }

## Declarar a fonte

Pelo `Ctrl K` › **Nova fonte externa**, ou em Propriedades do projeto › **Fontes externas**. A fonte tem o local (`s3://...`), o formato e os ajustes de cada banco: o wrapper no PostgreSQL, a storage integration no Snowflake.

```dbml
Note lake_vendas [external_source: true, location: 's3://empresa-lake/vendas/', format: 'parquet',
  postgres_fdw: 'parquet_s3_fdw', postgres_options: 'region=sa-east-1', snowflake_storage_integration: 'int_lake'] {
  'Lake de vendas'
}
```

Senhas e chaves nunca vão no modelo. Uma opção que parece credencial é recusada; guarde-a no cofre do sistema ou no próprio banco.

## Marcar a tabela

Em Propriedades da tabela › **Externa**, escolha a fonte e o caminho dentro dela. No diagrama, a tabela ganha a marca **EXT**.

```dbml
Table stage.pedido_bruto [external: 'lake_vendas', location: 'pedidos/'] {
  id bigint [not null]
  total decimal(12,2)
  emitido_em timestamp
  Note: 'Pedidos crus do lake'
}
```

Chave primária, índices e chaves estrangeiras de uma tabela externa não vão para o banco: os dados estão nos arquivos.

## O SQL de cada banco

PostgreSQL (wrapper, servidor e foreign table):

```sql
CREATE EXTENSION IF NOT EXISTS parquet_s3_fdw;

CREATE SERVER IF NOT EXISTS lake_vendas FOREIGN DATA WRAPPER parquet_s3_fdw OPTIONS (region 'sa-east-1');

CREATE FOREIGN TABLE IF NOT EXISTS stage.pedido_bruto (
    id bigint NOT NULL,
    total numeric(12, 2),
    emitido_em timestamp
) SERVER lake_vendas OPTIONS (filename 's3://empresa-lake/vendas/pedidos/');
```

Snowflake (file format, stage e external table):

```sql
CREATE FILE FORMAT IF NOT EXISTS lake_vendas_format TYPE = PARQUET;

CREATE STAGE IF NOT EXISTS lake_vendas URL = 's3://empresa-lake/vendas/' STORAGE_INTEGRATION = int_lake FILE_FORMAT = lake_vendas_format COMMENT = 'Lake de vendas';

CREATE EXTERNAL TABLE IF NOT EXISTS stage.pedido_bruto (
    id BIGINT AS (VALUE:"id"::BIGINT),
    total NUMBER(12, 2) AS (VALUE:"total"::NUMBER(12, 2)),
    emitido_em TIMESTAMP_NTZ AS (VALUE:"emitido_em"::TIMESTAMP_NTZ)
) LOCATION = @lake_vendas/pedidos/ FILE_FORMAT = (FORMAT_NAME = 'lake_vendas_format') AUTO_REFRESH = FALSE COMMENT = 'Pedidos crus do lake';
```

SQL Server, MySQL e Oracle ainda não recebem tabelas externas: a tabela fica fora do script com um aviso.

## Comparar com o banco

Uma tabela externa alterada é recriada (`DROP` e `CREATE`) sem perder dados, porque eles estão nos arquivos. Uma fonte que só existe no banco nunca é apagada.

## No terminal e na IA

```bash
kimball add-external-source modelo.dbml lake_vendas --location s3://empresa-lake/vendas/ --format parquet postgres_fdw=parquet_s3_fdw
kimball set-external modelo.dbml stage.pedido_bruto lake_vendas --location pedidos/
```

Na IA da IDE: ferramentas `create_external_source` e `set_external`.
