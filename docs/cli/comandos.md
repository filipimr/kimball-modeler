# Referência de comandos

Todos os comandos e opções do `kimball`, agrupados por finalidade. Para ver a mesma lista no terminal, rode `kimball help`.

## Convenções

Bancos (`--dialect ID`, ou `-d ID`)
:   `postgres`, `sqlserver`, `snowflake`, `mysql`, `oracle`. Sem a opção, vale o `database_type` do bloco `Project` do modelo.

Versão (`--target-version V`)
:   Versão do banco de destino, por exemplo `16` no PostgreSQL ou `2022` no SQL Server. Sem a opção, vale a do modelo ou a versão padrão do banco.

Saída (`-o arquivo`, ou `--output arquivo`)
:   Grava o resultado no arquivo. Sem a opção, o resultado sai na tela.

Colunas
:   `nome:tipo[:pk][:nn][:uq][:inc]`: chave primária, NOT NULL, UNIQUE e autoincremento. Tipos com parênteses vão entre aspas: `"nome:varchar(200):nn"`.

Tabelas
:   `schema.tabela` ou só `tabela`, quando não há outra com o mesmo nome em outro schema.

### Códigos de saída

| Código | Significado |
|---|---|
| `0` | Deu certo. |
| `1` | Problemas encontrados: erros de validação (`validate`, `export`, `ddl`), arquivo fora do formato (`fmt --check`), diferenças (`diff`, `alter`). |
| `2` | Uso incorreto, erro ao ler ou gravar arquivo, revisão git que não existe. |
| `3` | Passo destrutivo sem aprovação no `kimball.allow`, com `--fail-on-destructive` (`diff`, `alter`, `migration`). |

Avisos de validação não mudam o código de saída. Só erros fazem `validate` sair com `1`. Os códigos são estáveis: um pipeline pode decidir por eles.

### Saída em JSON

`--json` vale em `validate`, `export`, `ddl`, `fmt`, `diff`, `alter`, `migration`, `drift`, `deps`, `show`, `dialects` e nos comandos de modelagem. `import`, `testdata`, `schema`, `sheet`, `lsp`, `mcp`, `mcp-config`, `skills` e `new` recusam a opção com código `2`, porque a saída deles já é um arquivo (DBML, SQL, CSV, JSON Schema) ou um servidor. Com `--json`, um erro também sai em JSON: `{"error": "...", "exit_code": 2}`. O formato do `diff` e do `alter` está em [Relatório da migração](relatorio.md).

## Modelar

Cada comando muda só o trecho afetado do `.dbml`. Comentários e formatação do resto ficam intactos.

| Comando | O que faz |
|---|---|
| `kimball new <arquivo.dbml> [--dialect ID] [--target-version V] [--name N]` | Cria um modelo novo só com o bloco `Project`. |
| `kimball show <arquivo.dbml> [tabela]` | Visão geral do modelo, ou os detalhes de uma tabela. |
| `kimball add-table <arquivo.dbml> <schema.tabela> [colunas ...] [--note T]` | Cria uma tabela, com colunas e descrição opcionais. |
| `kimball add-column <arquivo.dbml> <tabela> <coluna> [--note T]` | Acrescenta uma coluna. |
| `kimball drop-column <arquivo.dbml> <tabela> <coluna>` | Remove uma coluna. |
| `kimball rename-column <arquivo.dbml> <tabela> <coluna> <novo_nome>` | Renomeia a coluna; FKs, índices e dados seguem, e a comparação com o banco gera `RENAME`. |
| `kimball rename-table <arquivo.dbml> <tabela> <novo_nome>` | Renomeia a tabela e atualiza as referências (`schema.novo_nome` muda de schema). |
| `kimball drop-table <arquivo.dbml> <tabela>` | Remove a tabela e os relacionamentos dela. |
| `kimball link <arquivo.dbml> <pai> <filho> [--kind 1:1\|1:N\|N:N] [--optional] [--logical] [--identifying] [--fk-index MÉTODO\|none]` | Relaciona pai e filho e cria a coluna FK no filho. |
| `kimball convert-rel <arquivo.dbml> <tabela N:N\|nome-da-FK\|número> [--to tabela\|identificador\|comum]` | Converte uma relação: a N:N vira tabela comum; a FK entra na chave primária do filho (identificador) ou sai dela (comum). |
| `kimball deps <arquivo.dbml> <objeto> [--transitive]` | Quem usa o objeto (FKs, índices, blocos SQL, roles com permissão) e do que ele precisa. Aceita `role:nome` e `sql:bloco`. |
| `kimball set-ddl <arquivo.dbml> <objeto> on\|off [--dependents]` | Liga ou desliga a DDL de um objeto (stub). |
| `kimball protect\|unprotect <arquivo.dbml> <objeto>...` | Protege ou desprotege tabelas, grupos e schemas. |
| `kimball detach-rel <arquivo.dbml> <nome-da-FK\|número>` | Converte uma relação propagada em FK manual. |
| `kimball add-domain <arquivo.dbml> <schema.nome> --type <tipo> [--not-null] [--default V] [--rule nome=regra ...] [--note T]` | Cria um domínio. |
| `kimball add-sequence <arquivo.dbml> <schema.nome> [--type bigint] [--start N] [--increment N] [--owned-by tabela.coluna] [--note T]` | Cria uma sequence. |
| `kimball metadata extract <modelo.dbml> [-o metadados.json]` | Guarda posições, cores, notas, grupos, notas adesivas, blocos SQL, dados de carga, DDL desligado e visões do diagrama num JSON. |
| `kimball metadata apply <origem.dbml\|metadados.json> <alvo.dbml> [--items ...] [--replace] [--dry-run]` | Devolve esses metadados a um modelo lido de novo do banco, casando pelo nome e pelas renomeações do registro; relata o que ficou sem par. |
| `kimball changelog <arquivo.dbml> [--since AAAA-MM-DD] [--json] \| --clear` | Mostra ou apaga o registro de mudanças. `--filter [tipo:]padrão` e `--since` também valem em `diff`, `alter`, `migration` e `drift`, comparando só parte do modelo. |
| `kimball add-view <arquivo.dbml> <schema.nome> (--sql "SELECT ..." \| --file consulta.sql) [--dialect ID] [--materialized\|--not-materialized] [--depends-on a,b] [--note T] [--rename novo] \| --remove` | Cria ou altera uma view (o corpo daquele banco com `--dialect`); `{schema.tabela}` cita o modelo. |
| `kimball add-role <arquivo.dbml> <nome> [--login] [--member-of a,b] [--note T]` | Cria uma role (grupo de permissões). |
| `kimball grant <arquivo.dbml> <tabela\|schema.*> "privilégios to role" ... [--reset]` | Dá ou revoga permissões. |
| `kimball grant <arquivo.dbml> <schema.*> "privilégios to role" --schema-wide [--future]` | Permissão no schema inteiro, guardada na role (também nas tabelas futuras com `--future`; `none to role` tira). |
| `kimball sql <arquivo.dbml> <nome> --position before|after|start|end [--object tabela] (--body "SQL" | --file script.sql) [--run create|change|always] [--dialect ID] [--destructive] | --remove` | Grava SQL personalizado antes ou depois de uma tabela, ou no início ou fim do script. |
| `kimball seed <arquivo.dbml> <tabela> --file dados.csv [--key a,b] [--name nome] | --remove` | Grava os dados de carga de uma tabela (CSV com `;` e cabeçalho), ou os tira com `--remove`. |
| `kimball naming <arquivo.dbml> [--fk-column P] [--fk-name P] [--unique-name P] [--assoc-table P] [--fk-index-name P] [--rel FK] [--reapply [--dry-run]]` | Grava os padrões de nome do projeto (ou só de uma relação, com `--rel`). Sem opções, mostra os padrões em vigor e de onde vêm. `--reapply` renomeia o que não segue o padrão. |
| `kimball partition <arquivo.dbml> <tabela> --by "range (coluna)" [...]` | Particiona uma tabela, ou tira o particionamento com `--off`. |
| `kimball group-by-schema <arquivo.dbml> [schema ...] [--replace] [--dry-run]` | Cria um grupo colorido por schema. Tabela que já está em outro grupo só muda com `--replace`. |
| `kimball apply <arquivo.dbml> <operacoes.json\|-> [--dry-run]` | Aplica várias operações de uma vez, tudo ou nada. |

### link

O pai é o lado 1, o filho recebe a coluna FK (por exemplo `cliente_id`, ou o padrão do projeto: veja [naming](#naming)).

`--kind 1:1|1:N|N:N`
:   Cardinalidade. O padrão é `1:N`. `N:N` cria a tabela associativa.

`--optional`
:   A FK aceita nulo: o filho pode existir sem o pai.

`--logical`
:   Só documenta a relação, sem constraint no banco.

`--identifying`
:   Relacionamento identificador: a coluna FK entra na chave primária do filho, com ON DELETE CASCADE.

`--fk-index btree|hash|...|none`
:   Cria um índice nas colunas da FK com o método informado, ou nenhum com `none`.

```bash
kimball link vendas.dbml cliente pedido
kimball link vendas.dbml cliente pedido --fk-index btree
kimball link vendas.dbml produto pedido --kind N:N
kimball link vendas.dbml pedido item_pedido --identifying
```

### convert-rel

Recebe a tabela N:N, o nome da FK ou o número da relação mostrado por `kimball show`. Numa N:N, transforma a relação numa tabela comum, com o mesmo DDL, que aceita colunas próprias. Numa FK, `--to identificador` põe as colunas dela na chave primária do filho e `--to comum` as tira de lá.

```bash
kimball convert-rel vendas.dbml many_pedido_has_many_produto
kimball convert-rel vendas.dbml pedido_fk --to identificador
```

### deps

Aceita `tabela`, `tabela.coluna`, `enum:nome` ou o nome de uma FK. Com `--transitive`, segue a cadeia e mostra também os dependentes indiretos.

```bash
kimball deps vendas.dbml cliente.id --transitive
```

### set-ddl

Um objeto com a DDL desligada continua no modelo (para FKs e documentação), mas não entra no script nem na comparação com o banco. `--dependents` aplica a mesma escolha a quem usa o objeto. Veja [Stubs e código](../avancado/stubs-e-codigo.md).

```bash
kimball set-ddl vendas.dbml stg_vendas off
```

### protect e unprotect

Um objeto protegido (`locked: true` no DBML) não muda, não se move e não é apagado pelo app, pelo terminal ou pela IA. Uma mudança que o alcançaria, mesmo em cascata (apagar a tabela pai de uma protegida), é recusada inteira, antes de gravar qualquer coisa. Aceita o nome da tabela, `group:nome` (o grupo protege as tabelas dele) e `schema:nome` (todas as tabelas do schema). Nada disso vai para o script.

```bash
kimball protect vendas.dbml dim_cliente group:fatos
kimball unprotect vendas.dbml dim_cliente
```

### detach-rel

Recebe o nome da FK ou o número da relação mostrado por `kimball show`. As colunas, o unique e o índice viram objetos comuns, editáveis.

```bash
kimball detach-rel vendas.dbml cliente_fk
```

### add-domain, add-sequence, add-role

Em `--rule`, `VALUE` representa o valor da coluna. A opção pode se repetir.

```bash
kimball add-domain   vendas.dbml cadastro.email --type "varchar(254)" --rule "formato=VALUE LIKE '%@%'"
kimball add-sequence vendas.dbml vendas.seq_pedido --start 1000 --owned-by vendas.pedido.id
kimball add-role     vendas.dbml bi_reader --note "Leitura para o BI"
kimball add-view     vendas.dbml dw.v_pedido --sql "SELECT id, total FROM {vendas.pedido}"
kimball add-view     vendas.dbml dw.v_pedido --dialect postgres --materialized
```

Detalhes em [Domínios e sequences](../avancado/dominios-e-sequences.md) e [Roles e permissões](../avancado/roles-e-permissoes.md). Para SQL personalizado, veja [SQL personalizado](../avancado/sql-personalizado.md).

### grant

Cada texto tem a forma `"privilégios to role"`, com `with grant option` opcional no fim. Também aceita `off` e `revoke`. `--reset` troca as permissões do alvo em vez de somar. Use `schema.*` para o schema inteiro.

```bash
kimball grant vendas.dbml "vendas.*" "select to bi_reader"
kimball grant vendas.dbml "vendas.*" "select to bi_reader" --schema-wide --future
kimball grant vendas.dbml pedido "select, insert to etl with grant option"
```

### partition

`--by "range (coluna)"`
:   Tipo e chave: `range`, `list` ou `hash`.

`--monthly AAAA-MM:N`
:   Uma partição range por mês, a partir do mês informado, por N meses.

`--hash N`
:   N partições hash.

`--part "nome: limite"`
:   Uma partição escrita à mão. Pode se repetir.

`--with-default`
:   Acrescenta a partição padrão.

`--off`
:   Tira o particionamento.

```bash
kimball partition vendas.dbml pedido --by "range (emitido_em)" --monthly 2026-01:12 --with-default
kimball partition vendas.dbml pedido --off
```

### seed

Grava as linhas fixas de uma tabela de referência (UFs, status, tipos). Veja [Dados de carga](../avancado/sql-personalizado.md#dados-de-carga).

`--file dados.csv`
:   CSV com `;` e cabeçalho na primeira linha. Vazio é NULL, `''` é texto vazio, aspas duplas protegem um `;`.

`--key a,b`
:   Colunas que identificam a linha. Padrão: a chave primária. Precisa ser chave primária ou índice único.

`--name nome`
:   Nome do bloco no DBML. Padrão: `<tabela>_carga`.

`--remove`
:   Tira os dados de carga da tabela. Não apaga nada no banco.

```bash
kimball seed vendas.dbml cadastro.uf --file uf.csv
kimball seed vendas.dbml cadastro.uf --remove
```

### naming

Grava no bloco `Project` como as relações nomeiam o que criam. Marcadores: `{sc}` coluna da chave do pai, `{st}` tabela pai, `{dt}` tabela filha. `''` tira o padrão do projeto.

| Opção | O que nomeia | Padrão |
|---|---|---|
| `--fk-column` | coluna FK | `{st}_{sc}` (`cliente_id`) |
| `--fk-name` | constraint FK | `{st}_fk` |
| `--unique-name` | UNIQUE do 1:1 | `{dt}_uq` |
| `--assoc-table` | tabela N:N | `many_{st}_has_many_{dt}` |
| `--fk-index-name` | índice da FK | `{st}_idx` |

Sem padrão no projeto vale o que as FKs do modelo já seguem (um modelo antigo com `id_cliente` continua nele), depois as Configurações do app, depois o padrão da tabela. `--rel FK` grava o padrão só naquela relação. Mudar o padrão não renomeia nada já criado: para isso há `--reapply`, que renomeia colunas FK, constraints e índices de FK (com `--dry-run`, só lista).

```bash
kimball naming vendas.dbml
kimball naming vendas.dbml --fk-column '{st}_{sc}' --fk-name '{st}_fk'
kimball naming vendas.dbml --reapply --dry-run
```

### apply

Lê uma lista de operações em JSON (o mesmo formato das edições do app) de um arquivo, ou da entrada padrão com `-`. Se uma operação falhar, nenhuma é gravada. `--dry-run` confere sem gravar.

```bash
kimball apply vendas.dbml operacoes.json --dry-run
```

### group-by-schema

Cria um grupo colorido para cada schema (todos, ou só os informados). `--dry-run` mostra sem gravar.

```bash
kimball group-by-schema vendas.dbml dw stg
```

### changelog

Toda edição pelo Kimball (app, CLI e MCP) fica registrada em `<modelo>.changelog.jsonl`, ao lado do modelo: o tipo, o `schema.nome` e a ação de cada objeto, nunca dados nem SQL. Versione o arquivo junto. `--since` mostra só desde a data (UTC) e `--clear` apaga o registro (renomeações voltam a remover e criar). Edição à mão fora do Kimball não entra.

```bash
kimball changelog vendas.dbml --since 2026-12-01 --json
```

## Gerar e validar

| Comando | O que faz |
|---|---|
| `kimball validate <arquivo.dbml> [--dialect ID] [--target-version V] [--json]` | Erros e avisos para o banco de destino. |
| `kimball export <arquivo.dbml> [--dialect ID] [--target-version V] [-o saida.sql] [--force] [--quiet] [--deny-warnings] [--json]` | Script DDL completo. |
| `kimball ddl <modelo.dbml> [opções]` | DDL com opções de divisão em arquivos, DROP e código de objetos. |
| `kimball fmt <arquivo.dbml> [--check \| --write]` | Formata o DBML. |
| `kimball testdata <arquivo.dbml> [--dialect ID] [--rows N] [--seed S] [-o dados.sql]` | INSERTs de dados de teste. |
| `kimball schema <arquivo.dbml> [--xsd] [-o saida]` | JSON Schema, ou XML Schema com `--xsd`. |
| `kimball sheet <arquivo.dbml> [-o dicionario.csv]` | Planilha de tabelas e colunas. |

### validate

Mostra cada problema com a linha do arquivo e um resumo com o total de erros e avisos. `--json` devolve a lista em JSON, para usar em scripts. Sai com `1` se houver erro.

```bash
kimball validate vendas.dbml
kimball validate vendas.dbml --dialect snowflake --json
```

### export

Gera o script de criação inteiro. Se o modelo tiver erros, não gera e sai com `1`. `--force` gera mesmo assim. Os avisos saem no stderr: `--quiet` os cala e `--deny-warnings` faz o comando falhar quando há aviso (também no `ddl`).

```bash
kimball export vendas.dbml -o criar.sql
kimball export vendas.dbml --dialect sqlserver --target-version 2019 -o criar.sql
```

### ddl

Para repositórios de migração. Sem opções, gera um script único, como o `export`.

`--split -o pasta`
:   Um arquivo por objeto, numerados na ordem de execução.

`--group-by-type -o pasta`
:   Um arquivo por tipo de objeto.

`--with-children -o pasta`
:   Um arquivo por tabela, com seus índices.

`--drop-script`
:   Só o script de DROP, dependentes primeiro.

`--drop-first`
:   DROP antes dos CREATE, para recriar o banco.

`--cascade`
:   CASCADE nos DROP, onde o banco aceita.

`--if-not-exists`
:   IF NOT EXISTS em tabelas e índices, onde o banco aceita.

`--one-line-comments`
:   Comentários numa linha só.

`--force`
:   Gera mesmo com erros de validação.

`--quiet`, `--deny-warnings`
:   Calam os avisos, ou fazem o comando falhar quando há aviso.

Para o código de alguns objetos, use `--object` (pode repetir) com `schema.tabela`, só `tabela` (quando o nome não se repete em outro schema) ou `enum:nome`, e escolha o alcance:

`--only`
:   Só o objeto.

`--with-children`
:   O objeto com índices e FKs (padrão).

`--with-deps`
:   O objeto e tudo de que ele depende.

```bash
kimball ddl vendas.dbml --split -o migracoes/
kimball ddl vendas.dbml --drop-script -o apagar.sql
kimball ddl vendas.dbml --object vendas.pedido --with-deps --dialect oracle
```

### fmt

Sem opção, mostra o arquivo formatado na tela. `--write` grava no próprio arquivo. `--check` não grava e sai com `1` se o arquivo não estiver formatado.

```bash
kimball fmt vendas.dbml --check
kimball fmt vendas.dbml --write
```

### testdata

`--rows` define as linhas por tabela (padrão 20). `--seed` fixa o gerador (padrão 42), para repetir os mesmos dados.

```bash
kimball testdata vendas.dbml --rows 100 -o dados.sql
```

## Comparar e importar

| Comando | O que faz |
|---|---|
| `kimball diff <antes.dbml> <depois.dbml> [--dialect ID] [--target-version V] [--preset NOME] [--rename T.C=NOVO] [--rename-table DE=PARA] [--json] [--fail-on-destructive] [--allow arquivo]` | Diferenças entre duas versões do modelo, com o plano de ALTER. |
| `kimball diff <modelo.dbml> --base <revisão git> [...]` | O mesmo, com o "antes" lido do git (por exemplo, `origin/main`). |
| `kimball alter <banco.sql> <modelo.dbml> [--dialect ID] [--preset desenvolvimento\|homologacao\|producao] [-o saida.sql] [--json] [--fail-on-destructive] [--rename T.C=NOVO] [--rename-table DE=PARA] [--allow arquivo]` | Script de alteração que leva o banco ao modelo. Renomeações registradas viram `RENAME`; `--rename` confirma uma possível renomeação. |
| `kimball migration <modelo.dbml> --base <revisão> \| --from <antes.dbml> --tool flyway\|liquibase\|sqitch\|dbmate -o pasta [--name N] [--version V] [--dialect ID] [--preset NOME] [--rename ...] [--fail-on-destructive] [--json]` | A migração no formato da ferramenta do time, com o script de volta. |
| `kimball drift <modelo.dbml> --conn postgres://usuario@servidor/banco [--json] [-o saida.sql] [--fail-on-drift] [--preset NOME] [--rename ...]` | O banco mudou fora do modelo? Lê só o catálogo (PostgreSQL). Na URL: `sslmode`, `sslrootcert`, `sslcert`, `sslkey`, `connect_timeout` e parâmetros do driver. |
| `kimball drift <modelo.dbml> --profile NOME [...]` | O mesmo, com um perfil de conexão salvo no app (SSL, parâmetros, comando pós-conexão). A senha vem de `KIMBALL_DB_PASSWORD`, `PGPASSWORD` ou do cofre. Se o perfil tem túnel SSH, ele abre sozinho; a senha do bastion ou da chave vem de `KIMBALL_SSH_SECRET` ou do cofre. |
| `kimball connections [--json]` | Lista os perfis de conexão deste computador. Nunca mostra senha (ela não fica no arquivo). |
| `kimball export-diagram <modelo.dbml> [--format svg\|mermaid] [--changed-since <revisão git> \| --from <antes.dbml>] [--layer NOME ...] [--scene NOME] [--group NOME ...] [--compact] [--page N\|all] [-o saida]` | O diagrama inteiro, só o que mudou (novo, alterado e removido marcados), só as camadas, grupos ou a cena pedidas; `--compact` desenha os nomes de negócio, sem tipos; `--page` divide em folhas do papel configurado. As linhas seguem o estilo do diagrama (ortogonais desviam das tabelas, como no app). |
| `kimball view <modelo.dbml> [--collapse none\|keys\|name [--table T ...]] [--compact\|--physical] [--page-size N] [--scenes none\|schema\|limit [--limit N]] [--scene NOME] [--json]` | Como o diagrama aparece, no `.layout.json`: tabelas recolhidas, visão compacta, colunas por página e cenas. |
| `kimball arrange <modelo.dbml> --mode radial\|hierarchical\|grouped [--table T ...]` | Organiza o diagrama: fato no centro, pais em cima por FK, ou um bloco por grupo ou schema. |
| `kimball find <modelo.dbml> [texto] [--mode text\|wildcard\|regex] [--exact] [--case] [--attr A,B] [--kinds K,L] [--schemas S] [--group G] [--layer L] [--scene C] [--with-note\|--without-note] [--type T] [--limit N] [--json]` | Busca avançada, só lê. Sem texto, só os filtros. `--attr`: name, alias, note, schema, type, default, fk, columns (padrão: nome e nome de negócio). `--type decimal` acha também `numeric(12,2)`. Cada resultado diz a cena. |
| `kimball layers <modelo.dbml> [--by-schema] [--show NOME] [--hide NOME] [--json]` | Camadas do diagrama, guardadas no `.layout.json`: lista, cria uma por schema, mostra ou oculta. |
| `kimball dict <modelo.dbml> [--format md\|html] [-o saida] [--split [--no-index]]` | Dicionário de dados em Markdown ou HTML; `--split -o pasta` grava um arquivo por tabela e um `index.md`. |
| `kimball import <script.sql...\|modelo.pdm\|planilha.xlsx\|.csv> [--dialect ID] [-o modelo.dbml]` | Engenharia reversa para DBML. |
| `kimball import <arquivos...> --into modelo.dbml [--on-conflict rename\|keep\|replace] [--dry-run]` | Importa para um modelo existente: o novo entra, o igual fica e, por padrão, o que conflita entra com outro nome. |
| `kimball import <arquivos...> [--schemas a,b] [--filter P] [--exclude P] [--kinds table,view] [--no-deps] [--unknown-as-sql]` | Só parte do script: schemas (com `*` e `?`), `[tipo:]padrão` para incluir ou deixar de fora, tipos; as tabelas que as chaves usam vêm junto (`--no-deps` corta e relata); o que o leitor não entende vira bloco SQL no fim. |

### Filtros e renomeações

Valem em `diff`, `alter`, `migration` e `drift`.

`--filter [tipo:]padrão`
:   Compara só os objetos que casam (pode repetir). `*` e `?` valem, sem diferenciar maiúsculas; sem ponto, vale para qualquer schema. Tipos: `table`, `view`, `enum`, `sequence`, `domain`, `role`, `sql`.

`--since AAAA-MM-DD[THH:MM]`
:   Compara só os objetos que o [registro de mudanças](#changelog) diz que mudaram desde a data (UTC). Com `--filter` junto, valem os dois.

`--rename tabela.coluna=novo`, `--rename-table de=para`
:   Confirmam uma possível renomeação, que vira `RENAME` em vez de remover e criar. As renomeações feitas no app, no MCP ou com `rename-column`/`rename-table` já ficam no registro e não precisam da opção.

```bash
kimball alter banco.sql vendas.dbml --filter "dw.*" --filter "table:vendas.ped*"
kimball diff vendas.dbml --base origin/main --since 2026-12-01
kimball alter banco.sql vendas.dbml --rename cliente.nome=nome_completo
```

### diff

Cada passo vem marcado como `Direct` (ALTER direto), `Rebuild` (exige recriar o objeto) ou `Unsupported` (o banco não permite), e `[destrutivo]` quando apaga dados. `--json` devolve o [relatório da migração](relatorio.md), com o risco de cada passo. Sai com `1` se houver diferença.

Com `--base`, o "antes" é o mesmo arquivo numa revisão do git: o `kimball` lê com `git show` e não mexe nos seus arquivos. Se o modelo não existia naquela revisão, tudo aparece como novo.

Com `--fail-on-destructive`, sai com `3` se algum passo destrutivo não estiver no `kimball.allow`, ao lado do modelo (ou no arquivo de `--allow`). A mensagem mostra o `id` de cada passo para você copiar para o arquivo.

```bash
kimball diff v1.dbml v2.dbml --dialect postgres
kimball diff modelo/vendas.dbml --base origin/main --json --fail-on-destructive
```

Com `--preset NOME`, o `diff` segue as regras de um preset, embutido ou do projeto (veja [alter](#alter)).

### alter

Compara o script do banco atual (por exemplo, a saída de `pg_dump --schema-only`) com o modelo e gera o ALTER. Não executa nada. `--preset` escolhe as regras da comparação: os três padrões ou um preset salvo em `modelo.presets.json`, ao lado do modelo. Sai com `1` se houver alteração. Veja [Comparar e atualizar](../bancos/comparar-e-atualizar.md).

Com `--json`, o relatório sai na tela e o SQL vai para o arquivo de `-o`.

```bash
kimball alter banco.sql vendas.dbml --preset producao -o alteracao.sql
kimball alter banco.sql vendas.dbml --json -o alteracao.sql --fail-on-destructive
```

### migration

Grava a mudança do modelo como uma migração da ferramenta que o time já usa. A ida compara o "antes" (`--base` no git ou `--from` num arquivo) com o modelo; a volta faz o caminho contrário.

| `--tool` | Arquivos em `-o` |
|---|---|
| `flyway` | `V<versão>__<nome>.sql` e o undo `U<versão>__<nome>.sql` |
| `liquibase` | `<versão>_<nome>.sql` em SQL formatado, com `-- rollback` |
| `sqitch` | `deploy/`, `revert/` e `verify/<nome>.sql`, mais a linha no fim do `sqitch.plan` |
| `dbmate` | `<versão>_<nome>.sql` com `-- migrate:up` e `-- migrate:down` |

- A versão padrão é a data e hora UTC (`20261128120000`); `--version` fixa outra. `--name` dá o nome.
- Flyway, Liquibase e dbmate abrem a transação; o arquivo vai sem `BEGIN`. No sqitch, o script traz `BEGIN` e `COMMIT` onde o banco tem DDL em transação. Um índice `concurrently` vai num arquivo ou changeset fora da transação.
- A volta avisa quando não devolve o que havia: uma coluna apagada volta vazia (restaure do backup) e um tipo encurtado pode cortar valores.
- Uma ferramenta sem suporte ao banco (dbmate com SQL Server, Oracle ou Snowflake; sqitch com SQL Server) recebe aviso.
- Nunca sobrescreve um arquivo. Com `--fail-on-destructive` e passo sem aprovação, não grava nada e sai com `3`. Gravou, sai com `0`.

```bash
kimball migration modelo/vendas.dbml --base origin/main --tool flyway -o db/migration --name inclui_pedido
kimball migration vendas.dbml --from v1.dbml --tool sqitch -o sqitch/
```

Com `--preset NOME`, a ida segue o preset; a volta só herda o que ele ignora (comentários e propriedades
físicas), para desfazer tudo o que a ida fez.

### drift

Compara o catálogo de um PostgreSQL com o modelo e mostra o que mudou fora dele, como um hotfix aplicado à mão.
Só lê: a sessão é somente leitura e nada roda no servidor.

```bash
export KIMBALL_DB_URL='postgres://leitura@db.interno:5432/vendas?sslmode=require'
export KIMBALL_DB_PASSWORD="$SEGREDO_DO_CI"
kimball drift modelo/vendas.dbml --json --fail-on-drift > drift.json
```

- A senha vem da URL, de `KIMBALL_DB_PASSWORD`, de `PGPASSWORD` ou do cofre do sistema (onde o app a salvou). Nunca de arquivo.
- Lê só os schemas do modelo; `?schemas=a,b` na URL escolhe outros.
- Sai com `0` mesmo com drift (o relatório é o resultado); com `--fail-on-drift`, `1` quando o banco difere. `2` quando a conexão falha.
- O relatório é o mesmo do `diff`, com `"command": "drift"` ([Relatório da migração](relatorio.md)).
- Outros bancos ainda não têm conexão: extraia o script do banco e use [alter](#alter).

Use um usuário só com permissão de leitura no catálogo: o Kimball não precisa de mais.

### export-diagram

Desenha o diagrama em SVG ou Mermaid. Com `--changed-since`, mostra só o que mudou desde uma revisão do git, e as tabelas ligadas a isso, com `(novo)`, `(alterado)` e `(removido)` marcados:

```bash
kimball export-diagram modelo/vendas.dbml --changed-since origin/main --format mermaid > mudou.mmd
kimball export-diagram modelo/vendas.dbml -o diagrama.svg
kimball export-diagram modelo/vendas.dbml --layer dw -o dw.svg
```

`--layer` (pode repetir) desenha só as tabelas das camadas pedidas. As camadas ficam no `.layout.json` e são gerenciadas com `kimball layers`:

```bash
kimball layers modelo/vendas.dbml --by-schema
kimball layers modelo/vendas.dbml --hide stg
```

Para a área de negócio, recolha as tabelas e use a visão compacta (nomes de `[alias: '...']` ou da primeira linha da nota); num modelo grande, exporte uma cena:

```bash
kimball view modelo/vendas.dbml --collapse keys
kimball export-diagram modelo/vendas.dbml --compact -o negocio.svg
kimball view modelo/vendas.dbml --scenes schema
kimball export-diagram modelo/vendas.dbml --scene dw -o dw.svg
kimball export-diagram modelo/vendas.dbml --page all -o folhas.svg
kimball arrange modelo/vendas.dbml --mode radial
```

O Mermaid aparece desenhado num comentário de pull request no GitHub, no GitLab e no Azure DevOps. O SVG segue o tema claro ou escuro de quem abre e usa as posições salvas no `.layout.json`. PNG e PDF saem pelo app, em **Exportar → Diagrama**.

### dict

Escreve o dicionário de dados: cada tabela com colunas, tipos, chaves, nulos, padrões e descrições, os índices e checks, os relacionamentos e os enums.

```bash
kimball dict modelo/vendas.dbml --format html -o dicionario.html
```

`--format md` (o padrão) gera Markdown, bom para versionar ao lado do modelo. A planilha `.xlsx` e o Word saem pelo app.

### import

Aceita um ou mais scripts SQL, um Modelo Físico XML (.pdm) ou uma planilha (.xlsx, .xls, .ods, .csv). Com `-o`, as posições do diagrama, quando existem no arquivo de origem, vão para `modelo.layout.json` ao lado. O que não foi reconhecido aparece como ignorado. Veja [Importar](../bancos/importar.md).

```bash
kimball import schema.sql --dialect postgres -o vendas.dbml
kimball import tabelas.xlsx -o vendas.dbml
kimball import novo.sql --into vendas.dbml --on-conflict keep --dry-run
kimball import banco.sql --schemas vendas,stg_* --exclude '*_bkp' --kinds table,view -o vendas.dbml
```

Com `--into`, o resultado entra no modelo existente pelas mesmas edições do app: com `rename` (padrão) o objeto em conflito entra com outro nome, `keep` mantém o do modelo e `replace` troca pelo importado. `--dry-run` só mostra.

Os filtros escolhem schemas (`--schemas`, com `*` e `?`), objetos (`[tipo:]padrão` em `--filter` e `--exclude`) e tipos (`--kinds`). As tabelas que as chaves usam vêm junto; `--no-deps` as corta e relata. `--unknown-as-sql` guarda o que o leitor não entende num bloco SQL no fim do modelo.

## IA

| Comando | O que faz |
|---|---|
| `kimball mcp [arquivo.dbml] [--locked [--read-only]]` | Servidor MCP para a IA da IDE. |
| `kimball mcp-config [arquivo.dbml]` | Mostra a configuração pronta para cada IDE. |
| `kimball skills list` | Lista as skills do Kimball para agentes de IA. |
| `kimball skills install [--global] [--dir pasta]` | Instala as skills num projeto ou para todos. |

`--locked` prende o servidor àquele arquivo e `--read-only` deixa só as ferramentas de leitura. Veja [IA na IDE (MCP)](../mcp/index.md) e [Skills](../mcp/skills.md).

```bash
kimball mcp-config vendas.dbml
kimball skills install --global
```

## Outros

| Comando | O que faz |
|---|---|
| `kimball lsp` | Servidor de linguagem DBML, para editores compatíveis com LSP. |
| `kimball dialects` | Bancos, versões e o que cada um aceita, em JSON. |
| `kimball help` | Lista os comandos. |
