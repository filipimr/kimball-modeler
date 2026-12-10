# Validação

O Kimball confere o modelo contra o banco e a versão de destino enquanto você trabalha. Esta página mostra onde ver os problemas e como corrigi-los.

## Pílula de validação

Ao lado da pílula do banco, no topo, fica o resumo: "Sem problemas", "N avisos" ou "N erros". Clique nela para abrir a folha **Problemas**. O aviso também aparece na linha da coluna e no editor DBML.

## Erros e avisos

| Tipo | O que significa | Exemplo |
|---|---|---|
| Erro | o banco não aceita; bloqueia a exportação | CHECK no Snowflake |
| Aviso | o SQL sai, mas algo se perde ou merece atenção | perda de tipo, FK sem índice |

Trocar o banco de destino muda a validação: um modelo sem problemas no PostgreSQL pode ter erros no Snowflake.

## Folha Problemas

![Folha Problemas com erros e avisos e o botão Aplicar correção](../assets/tela-problemas.png#only-dark){ .km-shot }
![Folha Problemas com erros e avisos e o botão Aplicar correção](../assets/tela-problemas-claro.png#only-light){ .km-shot }

Cada item leva até a linha do problema.

## Aplicar correção

Os casos seguros trazem **Aplicar correção**. Um clique aplica, e **Desfazer** volta.

| Problema |
|---|
| UNIQUE que repete a chave primária |
| FK com SET NULL em coluna que não aceita nulo |
| índice ou FK com o mesmo nome de outro objeto do schema |

## Validar antes de salvar, exportar e comparar

Em **Configurações** › Validação, a opção "Validar antes de salvar, exportar e comparar" vem ligada. Com ela, salvar avisa dos erros, e exportar o DDL e comparar com o banco esperam a correção.

## Validar no servidor

O Kimball confere o modelo sozinho, mas só o banco enxerga alguns erros: uma view que cita uma coluna que não existe, um default que o banco recusa, um bloco SQL escrito à mão. **Validar no servidor**, no pé da folha Problemas, roda o DDL do modelo num PostgreSQL conectado e desfaz tudo no fim.

1. Escolha a conexão (o perfil marcado como **Padrão para validar** já vem preenchido).
2. Confira o SQL: ele aparece entre `BEGIN` e `ROLLBACK`, exatamente como vai rodar.
3. Confirme. Cada objeto roda à parte, e nada fica no banco.

O resultado aparece em **No servidor**, na mesma folha:

![Folha Problemas com a seção No servidor: a view vendas_por_regiao cita uma coluna que não existe e a role bi_reader já existe](../assets/tela-validar-servidor.png#only-dark){ .km-shot }
![Folha Problemas com a seção No servidor: a view vendas_por_regiao cita uma coluna que não existe e a role bi_reader já existe](../assets/tela-validar-servidor-claro.png#only-light){ .km-shot }

| O que aparece | Quer dizer |
|---|---|
| erro, com o código do banco (`servidor.42703`) | o banco recusou o objeto; **Ir para a linha** leva ao DBML |
| "já existe no servidor" | o objeto já está no banco; o resto é validado por cima dele |
| fora da validação | dados (`INSERT`, `setval`) e comandos que não rodam numa transação (`COMMIT`, `VACUUM`, `CREATE INDEX CONCURRENTLY`) não são enviados |

Dados ficam de fora porque sequências avançam mesmo quando a transação é desfeita. O DDL trava as tabelas que já existem até o fim da validação; o Kimball espera no máximo 5 segundos por um lock e 60 por comando. Prefira um banco de desenvolvimento.

Na comparação com o banco, **Validar no servidor** faz o mesmo com os passos marcados, antes de **Executar no banco**.

Hoje vale para PostgreSQL. Bancos que não desfazem DDL numa transação, como MySQL, Oracle e Snowflake, vão usar um schema temporário, que é apagado no fim (planejado).

## Corrigir com o assistente

Na folha Problemas, **Corrigir com o assistente** manda o problema para o [assistente de IA](../assistente/index.md). A correção volta como proposta no canvas e só entra no modelo quando você clica em **Aplicar**.

## No terminal

`kimball validate` faz a mesma conferência sem abrir o app, útil em CI. Veja [Comandos](../cli/comandos.md).
