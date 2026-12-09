# Relacionamentos

Esta página explica como ligar tabelas, o que o Kimball cria em cada tipo de relação e como ajustar as ações da chave estrangeira.

## Criar uma relação

Selecione a tabela pai e arraste a **alça laranja** até a tabela filha. Ou escolha a ferramenta pelo teclado e clique nas duas tabelas:

| Tecla | Relação | O que nasce |
|---|---|---|
| ++1++ | 1:1 | coluna FK na filha |
| ++2++ | 1:N | coluna FK na filha (ex.: `cliente_id`) |
| ++3++ | N:N | tabela associativa `many_a_has_many_b`, com as duas FKs |

As colunas criadas por uma relação são **propagadas**: o tipo acompanha a chave do pai, o nome aparece em itálico e elas somem quando a relação é apagada.

## Como fica no DBML

```dbml
Table vendas.pedido_produto [associative: true] {
  id_pedido bigint [pk, not null]
  sku_produto varchar(30) [pk, not null]
  quantidade int [not null, default: 1]
}

Ref pedido_fk: vendas.pedido_produto.id_pedido > vendas.pedido.id [propagated: true]
Ref produto_fk: vendas.pedido_produto.sku_produto > vendas.produto.sku [propagated: true, update: cascade]
```

`[propagated: true]` marca a relação dona das colunas; `[associative: true]` marca a tabela criada por um N:N. Os dois são DBML válido em qualquer leitor.

## Ações padrão

Relações novas usam ON UPDATE CASCADE. Ao apagar, a FK obrigatória usa ON DELETE RESTRICT e a opcional, SET NULL. O padrão segue o banco do projeto: no Oracle, que não tem ON UPDATE, a relação nasce sem ele; no SQL Server, que recusa cascata em ciclo, autorrelacionamento e cascata por dois caminhos nascem com NO ACTION, e um aviso explica o motivo. Troque o padrão em **Configurações** › Ações das FKs novas, ou fixe no projeto:

```dbml
Project loja {
  database_type: 'PostgreSQL'
  fk_on_delete: 'cascade'
  fk_on_update: 'no action'
}
```

## Popover da relação

Clique na linha: ela fica laranja com três contas, as duas colunas acendem e um popover deixa trocar a cardinalidade, a ação ao apagar, o **Índice da FK** e o nome da FK.

## Propriedades da relação

ON DELETE / ON UPDATE
:   `cascade`, `restrict`, `set null`, `set default` ou `no action`.

Adiamento
:   a FK é conferida só no commit. Útil em cargas que inserem filhos antes dos pais.

MATCH
:   MATCH FULL, para FKs de várias colunas.

Adiamento e MATCH aparecem quando o banco de destino tem. O que o banco não tem fica fora do SQL e aparece em [Problemas](validacao.md).

## Índice da FK

Sem índice, apagar o pai e juntar as tabelas varre a filha inteira. **Índice da FK** cria `{tabela_pai}_idx` nas colunas da FK, com o método do banco. O índice acompanha a relação e some com ela. O padrão fica em **Configurações** ou em `fk_index: 'btree'` no bloco `Project`. No Snowflake, que não tem índices, a escolha fica guardada e nada é gerado. FK escrita à mão sem índice gera um aviso.

## Tabela ligada a ela mesma

![Tabela ligada a ela mesma no canvas, com a relação em laço e a coluna da FK na própria tabela](../assets/tela-autorrelacionamento.png#only-dark){ .km-shot }
![Tabela ligada a ela mesma no canvas, com a relação em laço e a coluna da FK na própria tabela](../assets/tela-autorrelacionamento-claro.png#only-light){ .km-shot }

Para hierarquias (funcionário → gestor), com ++1++, ++2++ ou ++3++ faça ++shift++ + clique na tabela, ou use **Mais** › Ligar à própria tabela. A FK nasce opcional, porque as raízes não têm pai, e a relação aparece como um laço à direita. Se a FK virar obrigatória, o Kimball avisa que a primeira linha nunca poderá ser inserida.

## Relacionamento identificador

![Relação identificadora selecionada: a FK entra na chave primária da tabela filha](../assets/tela-relacionamento-identificador.png#only-dark){ .km-shot }
![Relação identificadora selecionada: a FK entra na chave primária da tabela filha](../assets/tela-relacionamento-identificador-claro.png#only-light){ .km-shot }

Para entidades fracas, como o item de um pedido, marque **Identificador** no popover da relação ou em Propriedades. As colunas da FK passam a fazer parte da chave primária da filha, ficam obrigatórias e a FK usa ON DELETE CASCADE: a filha não existe sem o pai. A linha da relação fica mais grossa.

Desmarcar devolve à filha só a chave que era dela. Não vale para uma tabela ligada a ela mesma. No DBML:

```dbml
Table vendas.pedido_item {
  pedido_id bigint [pk, not null]
  linha int [pk, not null]
  quantidade int [not null]
}

Ref: vendas.pedido_item.pedido_id > vendas.pedido.id [propagated: true, identifying: true, delete: cascade]
```

No PostgreSQL, a chave e a FK saem assim:

```sql
CONSTRAINT pedido_item_pk PRIMARY KEY (pedido_id, linha)

ALTER TABLE vendas.pedido_item ADD CONSTRAINT pedido_item_pedido_id_fk FOREIGN KEY (pedido_id) REFERENCES vendas.pedido (id) ON DELETE CASCADE;
```

!!! note
    O CASCADE segue o banco do projeto, como nas [ações padrão](#acoes-padrao). Relações que já existiam não mudam.

## Converter N:N em tabela

A tabela criada por uma N:N só tem as duas FKs. Para dar a ela colunas próprias (peso, vigência), índices ou relações, use **Converter em tabela** no popover da relação N:N. Ela vira uma tabela comum, ligada às duas pontas por relações identificadoras. O script do banco não muda.

## Padrões de nome da relação

Em Propriedades da relação, **Padrões desta relação** definem o nome da coluna, da FK, do UNIQUE e do índice só para ela. Campo vazio usa o padrão do projeto.

Em modelos novos, a coluna da FK segue `{tabela_pai}_{coluna_pk}` (ex.: `cliente_id`), que Propriedades do projeto mostra como `{st}_{sc}`. Os padrões do projeto ficam em Propriedades do projeto › Padrões de nome.

### Reaplicar padrões

![Prévia de Reaplicar padrões, com cada coluna id_cliente e o novo nome cliente_id](../assets/tela-reaplicar-padroes.png#only-dark){ .km-shot }
![Prévia de Reaplicar padrões, com cada coluna id_cliente e o novo nome cliente_id](../assets/tela-reaplicar-padroes-claro.png#only-light){ .km-shot }

Mudou um padrão e quer que o modelo siga? Em Propriedades do projeto, **Reaplicar padrões** lista as colunas FK, constraints e índices de FK que não seguem os padrões atuais. Desmarque o que deve ficar e clique em **Renomear**. É um passo de desfazer.

As renomeações ficam registradas no `<modelo>.changelog.jsonl`, e a [comparação com o banco](../bancos/comparar-e-atualizar.md) gera `RENAME` no lugar de apagar e criar: os dados ficam.

## Converter em FK manual

Para editar as colunas da FK por conta própria (nome, tipo, nulo), use **Converter em FK manual** no popover ou em Propriedades. A relação continua desenhada; depois, apagá-la remove só a FK. **Desfazer** volta atrás.

## Ler o desenho

| Sinal | Significado |
|---|---|
| chave amarela | chave primária |
| elo laranja | chave estrangeira (itálico: criada pela relação) |
| linha mais grossa | relacionamento identificador |
| linha tracejada | FK lógica, sem constraint no SQL |
| pé de galinha | lado "muitos" |

**Configurações** › Relacionamentos troca o pé de galinha por linha simples.

## Apagar uma relação

Selecione a linha e aperte ++del++. As colunas que ela criou vão junto, e **Desfazer** devolve tudo.
