# Editor DBML

O texto DBML é a fonte do modelo. Esta página mostra como trabalhar no editor, como ele conversa com o canvas e o que acontece quando outro programa muda o arquivo.

## Modos de visualização

| Atalho | Modo |
|---|---|
| ++ctrl+1++ | Diagrama: só o canvas |
| ++ctrl+2++ | Dividido: canvas e editor à direita |
| ++ctrl+3++ | DBML: só o editor |
| ++ctrl+backslash++ | alterna entre Diagrama e Dividido |

No modo Dividido, arraste a divisória para mudar a largura do editor (também com ++arrow-left++ / ++arrow-right++); clique duplo nela volta a 500 px. A tabela selecionada no canvas acende no editor.

## Ajuda enquanto você digita

![Editor DBML com a lista de tipos sugeridos aberta ao digitar uma coluna](../assets/tela-editor-dbml.png#only-dark){ .km-shot }
![Editor DBML com a lista de tipos sugeridos aberta ao digitar uma coluna](../assets/tela-editor-dbml-claro.png#only-light){ .km-shot }

| Atalho | O que faz |
|---|---|
| ++ctrl+space++ | sugere palavras, tipos e colunas, também dentro de `Ref` |
| ++f12++ | vai para a definição |
| ++f2++ | renomeia em todo o arquivo |
| ++shift+alt+f++ | formata o arquivo |

Erros aparecem sublinhados, com a linha e a coluna.

```dbml
Table cliente {
  id bigint [pk, increment]
  nome varchar(200) [not null]
}

Table pedido {
  id bigint [pk]
  cliente_id bigint [ref: > cliente.id]
}
```

## Canvas e texto sincronizados

O que você digita aparece no canvas. O que você muda no canvas reescreve só o trecho afetado: comentários, ordem e formatação do resto do arquivo ficam como estavam. ++ctrl+z++ usa o mesmo histórico no editor e no canvas.

## Mudanças feitas fora do app

Uma IA na IDE (pelo [MCP](../mcp/index.md)), o [terminal](../cli/index.md) ou outro editor podem mudar o arquivo aberto. O app confere a cada 2 segundos:

- **sem alterações não salvas no app:** recarrega sozinho e avisa; ++ctrl+z++ volta ao que estava;
- **com alterações não salvas:** pergunta se carrega a versão do arquivo ou mantém a sua. Mesmo carregando, o que você tinha continua no desfazer.

## Propriedades físicas

Opções físicas vão entre colchetes. As que existem em mais de um banco têm nome neutro (`cluster_by`, `collate`, `tablespace`, `fillfactor`, `interval`) e cada banco as escreve do seu jeito; onde o banco não tem, um aviso diz que ficam fora do DDL. As de um banco só levam o prefixo dele. O arquivo continua válido em qualquer leitor de DBML.

```dbml
Table dw.fato_venda [cluster_by: 'data_venda', fillfactor: 90] {
  id bigint [pk]
  data_venda date [not null]
}
```

| Prefixo | Exemplos |
|---|---|
| `postgres_` | `postgres_unlogged` |
| `sqlserver_` | `sqlserver_data_compression`, `sqlserver_clustered_pk` |
| `snowflake_` | `snowflake_transient`, `snowflake_data_retention_days` |
| `mysql_` | `mysql_engine`, `mysql_charset`, `mysql_row_format` |
| `oracle_` | `oracle_compress`, `oracle_blockchain` |

Os nomes antigos com prefixo (`snowflake_cluster_by`, `sqlserver_filegroup`, `postgres_collate`...) continuam valendo; ao editar a tabela, o Kimball grava o nome neutro.

O autocompletar do editor mostra a lista completa. A sintaxe inteira está na [referência de DBML](../referencia/dbml.md).
