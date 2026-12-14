# Banco e extensões

O modelo pode dizer como o banco é criado, quem é o dono dos objetos e quais extensões ele precisa. Esta página mostra onde preencher cada coisa e o SQL que sai.

![Propriedades do projeto com os atributos do banco, os objetos padrão e a extensão postgis](../assets/tela-banco-e-extensoes.png#only-dark){ .km-shot }
![Propriedades do projeto com os atributos do banco, os objetos padrão e a extensão postgis](../assets/tela-banco-e-extensoes-claro.png#only-light){ .km-shot }

## Atributos do banco

Em Propriedades do projeto › **Banco** ficam dono, codificação, collation, ctype, banco modelo e limite de conexões. O app mostra só os que o banco de destino tem.

Eles saem no topo do script, num `CREATE DATABASE` comentado. O script roda dentro do banco; o `CREATE DATABASE` roda antes, conectado a outro banco (no PostgreSQL ele não roda dentro de uma transação).

```sql
-- Autor: Time de dados
-- Modelo de lojas com localização
-- Banco (rode antes, conectado a outro banco):
-- CREATE DATABASE geo ENCODING 'UTF8' CONNECTION LIMIT 50;
```

## Objetos padrão

schema de tabela nova
:   a tabela criada sem schema vai para ele, no app, no terminal e na IA. Nada já criado muda de lugar.

dono dos objetos
:   cada schema, tabela, view e sequence criados recebem esse dono: `ALTER ... OWNER TO` no PostgreSQL, `ALTER AUTHORIZATION` no SQL Server e `GRANT OWNERSHIP` no Snowflake. No MySQL e no Oracle os objetos pertencem ao schema, e o aviso diz.

autor e comentário
:   aparecem no topo do script e de cada arquivo exportado.

## Extensões

++ctrl+k++ › **Nova extensão**, ou **+ extensão** nas Propriedades do projeto. Informe o nome (`postgis`, `pg_trgm`, `uuid-ossp`) e, se quiser, o schema e a versão.

No PostgreSQL a extensão sai antes das tabelas:

```sql
CREATE EXTENSION IF NOT EXISTS citext SCHEMA public;

CREATE TABLE geo.loja (
    id bigint NOT NULL,
    email citext NOT NULL,
```

Os tipos de extensões conhecidas (`geometry`, `geography`, `citext`, `hstore`, `ltree`, `vector`) saem como você escreveu. Uma coluna `geometry` sem a extensão PostGIS declarada ganha o aviso **extension-missing**, com a correção que a declara. Nos outros bancos a extensão fica fora do script, com aviso.

Na comparação com o banco, a extensão que falta vira `CREATE EXTENSION`, e uma versão nova vira `ALTER EXTENSION ... UPDATE`. Uma extensão que só o banco tem nunca é apagada.

## No DBML

```dbml
Project geo {
  database_type: 'PostgreSQL'
  db_encoding: 'UTF8'
  db_connection_limit: '50'
  default_schema: 'vendas'
  default_owner: 'app_admin'
  script_author: 'Time de dados'
}

Note postgis [extension: 'postgis', schema: 'public', version: '3.4'] {
  'Tipos geográficos'
}
```

A chave `owner` do projeto continua sendo o time dono dos dados; o dono no banco é `db_owner`.

## Pelo terminal e pela IA

```bash
kimball set-database modelo.dbml db_encoding=UTF8 default_schema=vendas default_owner=app_admin
kimball add-extension modelo.dbml postgis --schema public --version 3.4
```

Na IA da IDE: `set_database` e `create_extension`.
