# Ferramentas MCP

O servidor `kimball mcp` oferece 62 ferramentas, agrupadas abaixo pelo que fazem. Você não precisa chamá-las pelo nome: peça em linguagem natural e a IA escolhe. Esta página serve para saber o que a IA consegue fazer e o que cada modo de trava libera.

Toda ferramenta aceita o argumento `file` para trabalhar num `.dbml` diferente do padrão (com `--locked`, só o arquivo travado).

## Ler o modelo

| Ferramenta | O que faz |
|---|---|
| `model_overview` | Projeto, banco de destino, tabelas, relacionamentos (com número), enums, grupos e problemas. |
| `table_show` | Colunas, índices, regras, propriedades e relacionamentos de uma tabela. |
| `search_objects` | Busca avançada: texto (contém, curinga ou regex) no nome, nota, tipo, default e outros atributos, com filtros por tipo de objeto, schema, grupo, camada, cena, nota e tipo de coluna. Diz a cena de cada resultado. |
| `object_dependencies` | Quem usa um objeto e do que ele precisa, para saber o que quebra antes de mudar. |
| `dbml_read` | O texto DBML completo. |
| `validate` | Erros e avisos para o banco de destino, ou outro banco informado. |
| `diagram_view` | O diagrama em palavras: grupos, posições, cores, notas e visões salvas. |

## Editar o modelo

| Ferramenta | O que faz |
|---|---|
| `new_model` | Cria um `.dbml` novo só com o bloco Project. Não sobrescreve. |
| `set_project` | Muda o nome do projeto, o banco de destino e a versão, e os padrões de nome (`naming`: `fk_column`, `fk_name`, `unique_name`, `assoc_table`, `fk_index`), também só para uma relação (`relationship`). `reapply` renomeia o que não segue os padrões. Sem argumentos, mostra os padrões em vigor. |
| `create_table` | Cria uma tabela com colunas, descrição e cor. |
| `set_table_note` | Define ou apaga a descrição de uma tabela. |
| `rename_table` | Renomeia a tabela e atualiza as referências. |
| `delete_table` | Remove a tabela e os relacionamentos dela. |
| `add_column` | Acrescenta uma coluna. |
| `update_column` | Muda só os campos informados de uma coluna (`name` renomeia). |
| `delete_column` | Remove uma coluna. |
| `create_relationship` | Relaciona pai e filho e cria a coluna FK no filho. `1:1`, `1:N` ou `N:N` (tabela associativa), opcional, lógico, identificador (`identifying`: a FK entra na chave primária do filho), ações e índice da FK. |
| `link_columns` | Liga colunas que já existem, sem criar colunas. |
| `delete_relationship` | Remove um relacionamento pelo número mostrado em `model_overview`. |
| `detach_relationship` | Converte uma relação propagada em FK manual. |
| `convert_relationship` | Converte uma N:N em tabela comum (mesmo DDL), ou faz a FK de uma relação 1:1/1:N entrar na chave primária do filho (identificadora) ou sair dela (comum). |
| `protect_objects` | Protege ou desprotege tabelas, grupos e schemas: protegido não muda, não se move e não é apagado, nem em cascata. |
| `set_ddl_enabled` | Liga ou desliga a DDL de um objeto (stub), opcionalmente também nos dependentes. |
| `create_enum` | Cria um tipo enumerado. |
| `add_check` | Acrescenta uma regra CHECK à tabela. |
| `set_group` | Cria ou atualiza um grupo de tabelas, com cor. |
| `set_layers` | Camadas do diagrama: lista, cria uma por schema, mostra ou oculta. Só visual: grava no arquivo de layout, nunca no modelo. |
| `set_diagram_view` | Como o diagrama aparece: recolhe tabelas (só chaves, só o nome), liga a visão compacta (nomes de negócio, sem tipos), colunas por página e cenas (por schema ou por limite). Só visual: grava no arquivo de layout. |
| `arrange_diagram` | Organiza o diagrama: radial (fato no centro), hierárquico por FK ou por grupo/schema; todas as tabelas ou só as pedidas. |
| `groups_from_schemas` | Um grupo colorido por schema, numa ação só. Tabela que já está em outro grupo fica nele e é listada, a não ser que você peça para mover. |
| `create_domain` | Cria um domínio: tipo base, NOT NULL, default e regras com `VALUE`. |
| `create_sequence` | Cria uma sequence, opcionalmente dona de uma coluna. |
| `create_view` | Cria uma view, ou o corpo dela para um banco (`dialect`). O SQL cita o modelo como `{schema.tabela}`. Não executa nada em banco. |
| `update_view` | Altera só os campos dados de um corpo da view; `rename` chega a todos os corpos e a quem a cita; `remove` tira o corpo. |
| `create_role` | Cria uma role (grupo de permissões). |
| `set_permissions` | GRANT e REVOKE por tabela ou para o schema inteiro; com `schema_wide`, a linha da role na matriz do schema (e `future` para as tabelas criadas depois). |
| `set_sql_block` | Grava SQL personalizado antes ou depois de uma tabela, ou no início ou fim do script. |
| `set_seed` | Grava os dados de carga de uma tabela (CSV com `;` e cabeçalho, `key`), ou os tira com `remove`. Só escreve: as linhas nunca voltam para a IA, que vê só o cabeçalho e o número de linhas. |
| `set_partitioning` | Particiona por range, list ou hash, ou tira o particionamento. |
| `apply_operations` | Várias operações de uma vez, tudo ou nada. |
| `dbml_write` | Troca o texto inteiro. Recusa DBML com erro de sintaxe. |

As edições mudam só o trecho afetado do arquivo. `dbml_write` é a exceção e fica para mudanças grandes.

## Gerar

| Ferramenta | O que faz |
|---|---|
| `generate_ddl` | Script de criação para o banco de destino ou outro, inteiro, dividido em arquivos, só os DROP, ou o código de alguns objetos. Não executa nada. |
| `test_data` | INSERTs de dados de teste coerentes com chaves e enums. |

## Comparar e importar

| Ferramenta | O que faz |
|---|---|
| `diff_models` | Diferenças entre outro `.dbml` ou o modelo numa revisão git (`git_rev`) e o modelo atual; `filter` e `since` comparam só parte. |
| `model_changelog` | O registro de mudanças do modelo: o que foi criado, alterado, apagado ou renomeado e quando. Só leitura. |
| `alter_script` | Compara o script do banco atual com o modelo e devolve o ALTER; `filter` e `since` comparam só parte. Não executa nada. |
| `import_sql` | Converte um script DDL em DBML, opcionalmente gravando num arquivo novo (`save_as`). Com `merge`, importa para o modelo aberto: o que é novo entra, o igual fica e, num nome que já existe, `on_conflict` decide (outro nome, manter ou usar o importado). Filtros: `schemas`, `filter` e `exclude` (`[tipo:]padrão`), `kinds`, `dependencies` e `unknown_as_sql` (o que o leitor não entende vira bloco SQL no fim do script). |

## Bancos

| Ferramenta | O que faz |
|---|---|
| `list_dialects` | Bancos de destino, versões e versão padrão. |
| `dialect_info` | O que o banco aceita naquela versão e como os tipos comuns são traduzidos. |
| `convert_report` | O que muda ao levar o modelo para outro banco: tipos adaptados, perdas e validação. |

## Skills

| Ferramenta | O que faz |
|---|---|
| `read_skill` | Lê um guia do Kimball: convenções de modelagem relacional e dimensional, referência de DBML, uso do app, CLI e engenharia reversa. |

Veja [Skills](skills.md).

## O que fica disponível com cada trava

| Modo | Ferramentas |
|---|---|
| Sem trava | Todas as 47. |
| `--locked` | Todas, menos `new_model`, `dbml_write` e `diff_models`. `import_sql` funciona, mas sem `save_as`. |
| `--locked --read-only` | Só as que não mudam nada: `model_overview`, `table_show`, `search_objects`, `object_dependencies`, `dbml_read`, `validate`, `diagram_view`, `generate_ddl`, `test_data`, `alter_script`, `model_changelog`, `list_dialects`, `dialect_info`, `convert_report` e `read_skill`. |

As ferramentas que só leem vêm marcadas como somente leitura, e as que removem ou trocam conteúdo (`delete_table`, `delete_column`, `delete_relationship`, `update_view`, `set_seed`, `dbml_write`, `apply_operations`) como destrutivas. Se a sua IDE estiver configurada para isso, ela pede confirmação antes das destrutivas. Destrutivo aqui quer dizer que remove do modelo, nunca do banco.

## Prompt

Além das ferramentas, o servidor oferece o prompt `modelar`, que recebe o assunto a modelar e traz as convenções do Kimball. Veja [IA na IDE](index.md#o-prompt-modelar).
