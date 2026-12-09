# Views

Esta página mostra como desenhar views e views materializadas, escrever o SQL de cada banco e acompanhar a linhagem no diagrama.

## Criar uma view

| Como | O que nasce |
|---|---|
| ++w++ ou o botão de view no Toolbelt | uma view vazia |
| ++w++ com uma tabela selecionada | a view já com `SELECT colunas FROM {schema.tabela}` |
| **Mais** › Nova view a partir desta tabela | o mesmo, pela barra da tabela |
| ++ctrl+k++ › **Nova view** | uma view vazia (ou a partir da tabela selecionada) |

O ++ctrl+k++ também acha as views pelo nome.

## No canvas

![View no canvas ligada às tabelas de origem, com o SQL da view nas Propriedades](../assets/tela-views.png#only-dark){ .km-shot }
![View no canvas ligada às tabelas de origem, com o SQL da view nas Propriedades](../assets/tela-views-claro.png#only-light){ .km-shot }

A view é um cartão com faixa roxa e cantos mais redondos. As colunas do cartão são as que o SELECT nomeia: servem só para desenhar, quem decide é o banco.

Linhas tracejadas roxas são a **linhagem**: vão de cada tabela ou view lida até a view. Selecionar uma view realça tudo o que ela lê e tudo o que a lê.

## Propriedades

Clique duplo na view abre as Propriedades: nome, nota, o SQL, **Materializada**, o que a view usa e as dependências sugeridas.

### Um SQL por banco

O editor de SQL tem cor, autocompletar de `{` e uma aba por banco. O corpo de **Todos os bancos** vale para quem não tem corpo próprio. Use a aba de um banco para o que só ele aceita, como `TOP`, `QUALIFY` ou `LIMIT`.

### Referências que acompanham o modelo

Escreva `{schema.tabela}` para citar uma tabela ou view do modelo. O nome sai com as aspas de cada banco e muda junto quando a tabela é renomeada ou trocada de schema. A view entra na ordem do script e no impacto de apagar a tabela.

!!! note
    Prefira escrever as colunas em vez de `*`. O banco expande o `*`, e a comparação passa a mostrar a view como alterada.

### Dependências sugeridas

Nomes que o SQL cita sem `{}` aparecem em **Dependências sugeridas**, com o botão **Confirmar**. Nada vira dependência sozinho: só o que você confirma vai para `depends_on`.

### Materializada

A caixa **Materializada** só fica disponível onde o banco tem view materializada. Nos outros ela fica desabilitada, com o motivo, e a validação avisa que a view fica fora do script.

## No DBML

A view é um bloco `Note` com o atributo `view`. O DBML continua válido em qualquer leitor:

```dbml
Table vendas.pedido {
  id bigint [pk]
  total numeric(12,2) [not null]
  criado_em timestamp [not null]
}

Note view_dw_v_pedido [view: 'dw.v_pedido', materialized: true] {
  '''SELECT id, total FROM {vendas.pedido}'''
}
```

O corpo próprio de um banco é outro bloco com `dialect: 'postgres'` (ou o banco dele).

## SQL gerado

As views saem depois das tabelas, na ordem das dependências (view sobre view também). O exemplo acima, no PostgreSQL:

```sql
CREATE TABLE vendas.pedido (
    id bigint NOT NULL,
    total numeric(12, 2) NOT NULL,
    criado_em timestamp NOT NULL,
    CONSTRAINT pedido_pk PRIMARY KEY (id)
);

CREATE MATERIALIZED VIEW dw.v_pedido AS
SELECT id, total FROM vendas.pedido;
```

No SQL Server, que não tem view materializada, a view fica fora do script e a validação mostra o aviso `view-materialized-unsupported`.

## Comparar com o banco

| Mudança | Passo |
|---|---|
| corpo diferente | `CREATE OR REPLACE VIEW` (no SQL Server, `CREATE OR ALTER`) |
| view materializada diferente | recriada |
| view que só existe no banco | `DROP VIEW`, destrutivo e desmarcado |

O SELECT reescrito pelo banco (caixa, aspas, parênteses, conversões) não aparece como mudança. Veja [Comparar e atualizar](../bancos/comparar-e-atualizar.md).

## Importar

O leitor de SQL lê `CREATE [OR REPLACE] [MATERIALIZED] VIEW`. A conexão com o PostgreSQL traz views e materializadas com as dependências do catálogo. Veja [Importar](../bancos/importar.md).

## Pelo terminal e pela IA

`kimball add-view` cria, altera (`--sql`, `--file`, `--materialized`, `--depends-on`, `--rename`) ou remove (`--remove`) uma view; `--dialect` escolhe o corpo de um banco. No MCP, as ferramentas são `create_view` e `update_view`. Nenhuma executa nada no banco.
