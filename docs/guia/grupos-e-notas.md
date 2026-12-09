# Grupos, camadas, notas e navegação

Esta página cobre o que ajuda a organizar e percorrer um diagrama grande: grupos, camadas, notas, organização automática, zoom e busca.

## Grupos

Selecione uma tabela e aperte ++g++. O grupo aparece como uma área tracejada em volta das tabelas. No DBML é um `TableGroup`:

```dbml
TableGroup vendas [color: #22C55E] {
  vendas.pedido
  vendas.pedido_item
  Note: 'Fluxo de vendas'
}
```

Um grupo também serve de recorte ao [exportar o diagrama](exportar.md).

### Um grupo por schema

Num modelo importado, ++ctrl+k++ › **Um grupo por schema (com cores)** cria um grupo por schema, cada um com sua cor, numa ação só. A cor aparece no cabeçalho das tabelas.

Para só o schema de uma tabela, use **Mais** › Grupo a partir do schema na barra dela (ou ++ctrl+k++ com a tabela selecionada).

Se alguma tabela já estiver em outro grupo, o Kimball pergunta antes: **Mover para o grupo do schema** ou **Manter onde estão**. Um grupo que fica sem tabelas é removido. Tudo é um passo só: ++ctrl+z++ desfaz.

## Camadas

![Popover de camadas com uma camada por schema e a camada staging oculta](../assets/tela-camadas.png#only-dark){ .km-shot }
![Popover de camadas com uma camada por schema e a camada staging oculta](../assets/tela-camadas-claro.png#only-light){ .km-shot }

Num data warehouse grande, as camadas mostram só uma parte do diagrama (staging, dw, marts, um assunto). O botão **Camadas** fica ao lado do zoom.

| Ação | O que faz |
|---|---|
| **Uma por schema** | cria uma camada para cada schema |
| olho | mostra ou oculta a camada |
| **Mostrar todas** / **Ocultar todas** | muda todas de uma vez |
| **Nova camada** | cria uma camada; com uma tabela selecionada, ela já entra |
| clique duplo no nome | renomeia |
| caixa **seleção** | põe a tabela ou view selecionada na camada, ou a tira |

Um objeto pode estar em várias camadas e aparece se alguma delas estiver visível. O que não está em nenhuma fica na camada **Padrão**. As relações seguem as tabelas: só aparecem quando as duas pontas aparecem.

As camadas ficam no `.layout.json`, nunca no DBML. Criar, renomear e mudar quem está numa camada se desfaz com ++ctrl+z++; mostrar e ocultar não entra no histórico. Para gerar a imagem de uma camada só, veja [Exportar diagrama](exportar.md#exportar-diagrama-ctrl-shift-e).

!!! note
    Pelo terminal, `kimball layers` e `kimball export-diagram --layer` fazem o mesmo. Veja [Comandos](../cli/comandos.md).

## Notas

++n++ cria uma nota, um post-it no canvas. No DBML:

```dbml
Note leia_me [headercolor: #EAB308] {
  'Post-it no canvas'
}
```

Para escrever a nota de uma tabela, use **Mais** › nota na barra dela.

## Organizar e ajustar à tela

| Atalho | O que faz |
|---|---|
| ++shift+l++ | organiza o diagrama inteiro |
| ++shift+1++ | ajusta o zoom para caber tudo na tela |

Organizar, mover tabelas e mover notas entram no histórico: ++ctrl+z++ desfaz.

## Zoom

O controle fica no canto inferior esquerdo e vai de 10% a 500%. Também funcionam ++ctrl++ + roda do mouse e ++ctrl+equal++ / ++ctrl+minus++. Segure ++space++ e arraste para mover a vista.

As posições das tabelas ficam num arquivo `.layout.json` ao lado do `.dbml`, nunca no texto do modelo.

## Paleta Ctrl K

++ctrl+k++ acha tabelas, colunas e relações e leva até elas. Também roda comandos, como **Novo domínio**, **Nova sequence** e **Nova role**.

## Dependências

![Dependências da tabela selecionada destacadas no canvas](../assets/tela-dependencias.png#only-dark){ .km-shot }
![Dependências da tabela selecionada destacadas no canvas](../assets/tela-dependencias-claro.png#only-light){ .km-shot }

Antes de mudar algo, veja o que quebra. Em Propriedades, aba **Associações** (ou **Mais** › Dependências), escolha a tabela, uma coluna ou um índice:

- quem usa o objeto: FKs, índices, checks, views, colunas propagadas;
- do que ele precisa;
- **Incluir indiretos** segue a cadeia inteira;
- clique duplo leva até o objeto.
