# Importar um banco

A engenharia reversa transforma um banco existente num modelo novo, com tabelas, colunas, chaves, índices, relacionamentos e views. Abra **Importar** na tela inicial ou no topo e escolha a fonte. Para juntar uma fonte a um modelo que já existe, veja [Importar para o modelo aberto](#importar-para-o-modelo-aberto).

## Fontes aceitas

| Fonte | O que você entrega |
|---|---|
| **Script SQL / DDL** | o script de criação do banco |
| **Modelo Físico XML (.pdm)** | o arquivo do modelo salvo em XML |
| **Planilha** | `.xlsx`, `.xls`, `.ods` ou `.csv`, uma linha por coluna |
| **Banco PostgreSQL conectado** | servidor, porta, banco e usuário ([Conectar ao PostgreSQL](conectar-postgresql.md)) |

Dá para importar vários arquivos de uma vez: eles viram um só modelo.

## Script SQL / DDL

Gere o script só com a estrutura (sem dados):

| Banco | Como gerar |
|---|---|
| PostgreSQL | `pg_dump --schema-only` |
| SQL Server | "Generate Scripts" do SSMS |
| Snowflake | `GET_DDL` |
| MySQL | `mysqldump --no-data` |
| Oracle | saída de `DBMS_METADATA.GET_DDL` |

## Modelo Físico XML (.pdm)

Traz tabelas, colunas, chaves, índices, relacionamentos e comentários. Os nomes de negócio vão para as notas, e as tabelas ficam na mesma posição do diagrama original. O arquivo precisa estar salvo em XML.

## Planilha

Uma linha por coluna. Cabeçalhos em português ou inglês.

| tabela | coluna | tipo | pk | nulo | padrao | descricao | referencia |
|---|---|---|---|---|---|---|---|
| vendas.cliente | id | bigint | sim | não | | Código do cliente | |
| vendas.pedido | id | bigint | sim | não | | | |
| vendas.pedido | cliente_id | bigint | | não | | | vendas.cliente.id |
| vendas.pedido | criado_em | timestamp | | não | now() | | |

A coluna `referencia` usa o formato `schema.tabela.coluna` e cria o relacionamento. A aba Colunas do dicionário exportado em Excel volta por aqui.

## Filtrar o que entra

![Folha Importar com os filtros de exclusão stg_* e *_bkp](../assets/tela-filtros-importacao.png#only-dark){ .km-shot }
![Folha Importar com os filtros de exclusão stg_* e *_bkp](../assets/tela-filtros-importacao-claro.png#only-light){ .km-shot }

Num banco grande, traga só parte dele. Na folha **Importar**, abra **Filtros da importação**:

- **Schemas:** `vendas, stg_*` (`*` e `?` valem; vazio traz todos).
- **Só estes objetos** e **Deixar de fora:** `[tipo:]padrão`, como `table:vendas.*` ou `*_bkp`.
- **Tipos de objeto:** tabelas, views, enums, sequences, domínios, roles e blocos SQL (nenhum marcado traz todos).
- **Dependências:** as tabelas que as chaves e views mantidas usam vêm junto, mesmo de outro schema. Desmarcado, a
  relação é cortada e aparece no relatório. O que você deixou de fora pelo nome nunca volta.
- **O que o leitor não entende** (CREATE SYNONYM, publicações, funções) pode virar um bloco SQL no fim do script,
  só para o banco de origem.

O mesmo filtro vale para script, planilha, `.pdm` e a [conexão com o PostgreSQL](conectar-postgresql.md), onde os
schemas são filtrados no próprio servidor. O filtro fica guardado no seu computador, nunca no projeto.

## Importar para o modelo aberto

Para trazer uma fonte nova (staging, outro sistema) para o modelo que já está aberto, sem refazê-lo:

- script, planilha ou `.pdm`: ++ctrl+k++ › **Importar para o modelo aberto**;
- PostgreSQL: marque **Adicionar ao modelo aberto** na conexão.

O que é novo entra; o que já existe igual fica como está. Um nome que já existe com outra estrutura aparece numa lista, e você escolhe para cada um:

| Escolha | O que acontece |
|---|---|
| **Importar com outro nome** (padrão) | entra como `cliente_2` |
| **Manter o do modelo** | o importado é descartado |
| **Usar o importado** | substitui o do modelo; nota e cor do modelo ficam |

Nada é sobrescrito sem você escolher. As tabelas novas ganham lugar sem mexer nas outras, os comentários do DBML ficam e tudo é um único passo de desfazer (++ctrl+z++).

## Reimportar sem perder o diagrama

Quando o banco mudou e você quer o modelo igual a ele de novo, reimporte mantendo o trabalho feito no diagrama:

- conexão com o PostgreSQL, com um modelo aberto: deixe marcada **Manter layout e metadados do modelo aberto**;
- script: ++ctrl+k++ › **Reimportar script SQL mantendo layout e metadados**.

O modelo passa a ser o que está no banco, mas posições, cores, notas, grupos, notas adesivas, blocos SQL e dados de carga voltam, casados pelo nome e pelas renomeações do [registro de mudanças](comparar-e-atualizar.md#renomeacoes). Um aviso lista o que ficou sem par, e **Desfazer** volta tudo.

## Pelo terminal

```bash
kimball import script.sql --dialect postgres -o modelo.dbml
kimball import dump.sql --dialect mysql -o modelo.dbml
kimball import modelo.pdm -o modelo.dbml
kimball import planilha.xlsx -o modelo.dbml
kimball import dump.sql --schemas vendas,stg_* --exclude '*_bkp' --unknown-as-sql -o modelo.dbml
kimball import staging.sql --into modelo.dbml --on-conflict rename
kimball metadata apply antigo.dbml novo.dbml
```

`--into` junta ao modelo existente (`--on-conflict rename`, `keep` ou `replace`; `--dry-run` só mostra). `kimball metadata apply` devolve o layout e os metadados de um modelo (ou de um `kimball metadata extract`) a outro lido de novo do banco. Os filtros são `--schemas`, `--filter`, `--exclude`, `--kinds`, `--no-deps` e `--unknown-as-sql`.

Por exemplo, este script:

```sql title="banco.sql"
CREATE TABLE cliente (
  id bigint PRIMARY KEY,
  nome varchar(100) NOT NULL,
  fax varchar(20)
);
```

vira:

```dbml
Project banco {
  database_type: 'PostgreSQL'
}

Table cliente {
  id bigint [pk]
  nome varchar(100) [not null]
  fax varchar(20)
}
```
