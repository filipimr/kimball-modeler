# Comparar e atualizar o banco

A comparação mostra a diferença entre um banco existente e o seu modelo e gera o script que leva o banco ao modelo. Você escolhe passo a passo o que entra.

![Comparação pintada no canvas: coluna renomeada, coluna nova e uma tabela a remover, com o DROP desmarcado](../assets/tela-diff-e-alter.png#only-dark){ .km-shot }
![Comparação pintada no canvas: coluna renomeada, coluna nova e uma tabela a remover, com o DROP desmarcado](../assets/tela-diff-e-alter-claro.png#only-light){ .km-shot }

## Como comparar

1. Abra a folha **Atualizar o banco**.
2. Escolha o banco atual: o script DDL dele ou, no PostgreSQL, a conexão ([Conectar ao PostgreSQL](conectar-postgresql.md)).
3. Revise os passos. O canvas fica pintado com as diferenças.
4. Salve o script (`alteracao.sql`) ou, com PostgreSQL conectado, **Executar no banco**.

## Cores no canvas

| Cor | Significa |
|---|---|
| Verde | novo no modelo |
| Amarelo | alterado ou recriado |
| Vermelho tracejado | removido |

## Passos seguros e destrutivos

Passos seguros já vêm marcados. Passos destrutivos (apagam ou recriam objetos) vêm desmarcados: marque só o que você quer mesmo. Cada passo tem uma classificação:

`Direct`
:   o banco faz a mudança direto (`ALTER`).

`Rebuild`
:   o objeto precisa ser recriado.

`Unsupported`
:   o banco não consegue fazer essa mudança; resolva à mão.

| Tecla | O que faz |
|---|---|
| ++j++ / ++k++ | próximo / anterior |
| ++enter++ | inclui ou tira o passo |

## Renomeações

Renomear uma coluna ou uma tabela no Kimball não apaga nada no banco. Cada renomeação feita pelo app, pelo terminal ou pelo MCP fica registrada em `<modelo>.changelog.jsonl`, ao lado do `.dbml` (o app grava ao salvar). A comparação lê esse arquivo e gera `RENAME`:

| Banco | Coluna | Tabela | Tabela para outro schema |
|---|---|---|---|
| PostgreSQL | `RENAME COLUMN` | `RENAME TO` | `SET SCHEMA` |
| SQL Server | `sp_rename` | `sp_rename` | `ALTER SCHEMA ... TRANSFER` |
| Snowflake | `RENAME COLUMN` | `RENAME TO` | `RENAME TO outro.tabela` |
| MySQL | `RENAME COLUMN` | `RENAME TO` | `RENAME TABLE` |
| Oracle | `RENAME COLUMN` | `RENAME TO` | recria no outro schema copiando as linhas (passo com recriação) |

Versione o `.changelog.jsonl` junto com o modelo (no Git, no mesmo commit do `.dbml`): sem ele, a comparação não sabe das renomeações e volta a remover e criar. Uma renomeação que o banco já tem é ignorada. Isso vale também para as renomeações de **Reaplicar padrões**.

Quando o modelo foi editado à mão (sem registro), a folha mostra **Possíveis renomeações**: uma coluna saiu e outra do mesmo tipo entrou, ou uma tabela com as mesmas colunas trocou de nome. Clique **É renomeação** para confirmar; sem isso, a comparação continua removendo e criando, e os dados da coluna se perdem.

Pelo terminal, `kimball rename-column` renomeia a coluna junto com FKs, índices e dados de carga e registra a renomeação.

## Views

As views entram na comparação como as tabelas:

| Mudança | Passo |
|---|---|
| corpo diferente | `CREATE OR REPLACE VIEW` (no SQL Server, `CREATE OR ALTER VIEW`) |
| view materializada alterada | recriada |
| view que existe só no banco | `DROP VIEW`, destrutivo e desmarcado |

O SELECT que o banco reescreve (caixa, aspas, parênteses, conversões) não aparece como mudança.

## Comparar só uma parte

Em modelos grandes, **Comparar só** na folha deixa a comparação bem mais rápida:

- **o que mudou desde** uma data: só os objetos citados no registro de mudanças depois dela (as edições ainda não salvas contam);
- **um filtro**: só os objetos que casam, como `dw.*` ou `table:vendas.ped*`.

O registro de mudanças (`<modelo>.changelog.jsonl`) guarda, além das renomeações, cada tabela, view, enum, sequence, domínio, role ou bloco SQL criado, alterado ou apagado, com a data. Nunca guarda dados nem SQL. Ele aparece na folha com **Ver** e **Limpar** (Limpar tem Desfazer). No terminal: `kimball changelog`, e `--since` / `--filter` em `diff`, `alter`, `migration` e `drift`.

## Executar no banco

Com PostgreSQL conectado, **Executar no banco** pede uma confirmação que lista os passos destrutivos e roda tudo numa única transação. Se algo falhar, nada muda.

Antes de executar, **Validar no servidor** roda os passos marcados numa transação que é sempre desfeita e mostra o que o banco achou de cada um. Veja [Validar no servidor](../guia/validacao.md#validar-no-servidor).

## Presets

Escolha um preset na folha, ou ajuste as opções:

| Preset | O que falta no modelo |
|---|---|
| **desenvolvimento** | é apagado, com CASCADE |
| **homologação** | só colunas e constraints são apagadas |
| **produção** | nada é apagado (bom para modelo parcial contra o banco inteiro) |

Opções: ignorar comentários, ignorar propriedades físicas, o que fazer com o que falta no modelo, DROP em cascata (só nos bancos que têm), **Manter permissões do banco** (não revoga o que o banco concede e o modelo não lista), **Proteger dados** (blocos de SQL personalizado com DROP, TRUNCATE ou DELETE/UPDATE sem WHERE ficam fora) e a versão do banco. O preset **produção** já liga as duas proteções.

**Salvar como…**, **Renomear**, **Excluir** e **Restaurar padrão** cuidam dos presets do projeto, gravados em `modelo.presets.json`, ao lado do modelo. Versione esse arquivo no git: o time, o terminal e o pipeline passam a usar os mesmos presets. Salve o modelo antes de criar um preset. O Kimball lembra o último preset usado e abre a próxima comparação com ele.

!!! note "Presets de versões anteriores"
    Até a 0.4.0, os presets ficavam só no computador. Eles continuam aparecendo em **Deste computador**; escolha um e clique em **Levar para o projeto** para gravá-lo em `modelo.presets.json`.

## Pelo terminal

`kimball alter` compara o script do banco com o modelo. Nada é executado.

```bash
kimball alter banco.sql modelo.dbml --dialect postgres --preset desenvolvimento
```

```sql title="alteracao.sql"
-- Script de alteração gerado pelo Kimball Modeler
-- Destino: PostgreSQL 16
-- Leva o banco descrito no script de origem ao modelo atual.
-- Revise antes de rodar: passos [destrutivo] apagam ou recriam objetos.

-- [Direct] alterar tipo de cliente.nome: varchar(100) → varchar(120)
ALTER TABLE cliente ALTER COLUMN nome TYPE varchar(120) USING nome::varchar(120);

-- [Direct] adicionar coluna cliente.email
ALTER TABLE cliente ADD COLUMN email varchar(254);

-- [Direct] [destrutivo] remover coluna cliente.fax
ALTER TABLE cliente DROP COLUMN fax CASCADE;
```

Com `--preset producao`, o `DROP COLUMN` não sai. `--preset` também vale em `kimball diff` e `kimball migration`, com os presets do projeto; um `modelo.presets.json` inválido para o comando com código 2, em vez de cair no padrão. Para comparar duas versões do modelo, use `kimball diff antes.dbml depois.dbml` (com `--json` para CI). Veja [Comandos](../cli/comandos.md).


Para confirmar uma possível renomeação no terminal: `kimball alter banco.sql modelo.dbml --rename cliente.nome=nome_completo` (tabela: `--rename-table de=para`). Vale também em `diff`, `drift` e `migration`.
