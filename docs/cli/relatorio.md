# Relatório da migração

`kimball diff --json`, `kimball alter --json`, `kimball migration --json` e `kimball drift --json` descrevem cada passo da migração num JSON estável, feito para o pipeline decidir sem ler texto: o que o passo apaga, se reescreve a tabela, o que fica bloqueado enquanto ele roda e se ele volta atrás junto com o resto.

O formato tem versão (`schema_version`). Campos novos podem entrar sem mudar a versão; renomear ou tirar um campo sobe a versão. O JSON Schema está em [migration-report.schema.json](../assets/migration-report.schema.json).

## Exemplo

```bash
kimball diff modelo/vendas.dbml --base origin/main --json
```

```json
{
  "schema_version": 1,
  "command": "diff",
  "target": { "dialect": "postgres", "name": "PostgreSQL", "version": "16" },
  "transactional": true,
  "summary": {
    "steps": 2, "direct": 2, "rebuild": 0, "unsupported": 0,
    "destructive": 1, "blocked": 1, "data_loss": 1, "rewrites_table": 0
  },
  "steps": [
    {
      "number": 1,
      "id": "alter_column_type vendas.cliente.nome",
      "kind": "Direct",
      "change": "alter_column_type",
      "object_type": "column",
      "object": "vendas.cliente.nome",
      "description": "alterar tipo de vendas.cliente.nome: varchar(100) → varchar(200)",
      "statements": ["ALTER TABLE vendas.cliente ALTER COLUMN nome TYPE varchar(200) USING nome::varchar(200);"],
      "destructive": false,
      "allowed": false,
      "warnings": [],
      "risk": { "data_loss": "none", "rewrites_table": false, "locks": "reads_and_writes", "transactional": true }
    },
    {
      "number": 2,
      "id": "drop_column vendas.cliente.fax",
      "kind": "Direct",
      "change": "drop_column",
      "object_type": "column",
      "object": "vendas.cliente.fax",
      "description": "remover coluna vendas.cliente.fax",
      "statements": ["ALTER TABLE vendas.cliente DROP COLUMN fax;"],
      "destructive": true,
      "allowed": false,
      "warnings": [],
      "risk": { "data_loss": "certain", "rewrites_table": false, "locks": "reads_and_writes", "transactional": true }
    }
  ],
  "skipped": [],
  "warnings": []
}
```

## Campos de cada passo

| Campo | O que é |
|---|---|
| `number` | Posição no script, o mesmo número do comentário `-- 2.` |
| `id` | `<mudança> <objeto>`. Não muda entre execuções: é o que vai no `kimball.allow`. |
| `kind` | `Direct` (ALTER direto), `Rebuild` (recria o objeto copiando os dados) ou `Unsupported` (o banco não faz; sem SQL). |
| `change` | A mudança: `add_column`, `drop_column`, `alter_column_type`, `add_index`, `drop_table`... |
| `object_type`, `object` | Tipo e nome qualificado do objeto: `column` e `vendas.cliente.fax`. |
| `statements` | O SQL do passo, um comando por item. |
| `destructive` | Apaga ou recria algo. |
| `allowed` | O passo destrutivo está aprovado no `kimball.allow`. |
| `warnings` | O que o banco de destino não tem e fica de fora. |
| `risk.data_loss` | `none`; `possible` (tipo encurtado, valor de enum, recriação); `certain` (DROP de tabela, coluna ou partição). |
| `risk.rewrites_table` | O passo reescreve todas as linhas da tabela: demora e ocupa espaço em tabela grande. |
| `risk.locks` | O que espera na tabela enquanto o passo roda: `none`, `writes` (só escrita) ou `reads_and_writes`. |
| `risk.transactional` | Volta junto com o resto se um passo seguinte falhar. |

No topo, `summary.blocked` conta os destrutivos sem aprovação, `data_loss` os que apagam dado com certeza e `rewrites_table` os que reescrevem tabela. `skipped` lista o que o `alter` não entendeu no script do banco.

## O risco em cada banco

O risco depende do banco e da versão de destino:

| Banco | ALTER TABLE bloqueia | CREATE INDEX bloqueia | ADD COLUMN com DEFAULT | Aumentar um texto | DDL em transação |
|---|---|---|---|---|---|
| PostgreSQL | leitura e escrita | escrita (`concurrently`: nada) | não reescreve | não reescreve | sim |
| SQL Server | leitura e escrita | escrita | reescreve (só a edição Enterprise evita) | não reescreve | sim |
| MySQL | escrita | nada (online) | não reescreve | reescreve | não |
| Oracle | escrita | escrita | não reescreve | não reescreve | não |
| Snowflake | nada | (sem índices) | não reescreve | não reescreve | não |

Onde o banco não tem DDL em transação, `warnings` avisa: se um passo falhar, os anteriores ficam gravados. Os passos são numerados para você retomar de onde parou.

## Aprovar um passo destrutivo

Com `--fail-on-destructive`, o comando sai com `3` se houver passo destrutivo sem aprovação. Aprove no arquivo `kimball.allow`, ao lado do modelo, no mesmo pull request da mudança:

```text
# kimball.allow
drop_column vendas.cliente.fax      # PR 142: fax saiu de uso, dados arquivados
drop_table vendas.legado_*          # * no fim aprova um prefixo
```

Um `id` por linha; `#` começa um comentário. `--allow outro-arquivo` usa outro arquivo. A revisão do pull request vira a aprovação do DBA.
