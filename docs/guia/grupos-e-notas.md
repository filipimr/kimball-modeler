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

Em ++ctrl+k++ há outros três jeitos de organizar:

- **Organizar: radial (fato no centro):** a tabela com mais relacionamentos fica no meio e as vizinhas em anel. Num star schema, a fato no centro e as dimensões em volta.
- **Organizar: hierárquico por FK:** os pais em cima, as tabelas que apontam para eles embaixo.
- **Organizar: por grupo ou schema:** um bloco por grupo (ou por schema), sem sobreposição.

![Organização radial: a tabela fato no centro e as dimensões em volta](../assets/tela-arranjo-radial.png#only-dark){ .km-shot }
![Organização radial: a tabela fato no centro e as dimensões em volta](../assets/tela-arranjo-radial-claro.png#only-light){ .km-shot }

Organizar, mover tabelas e mover notas entram no histórico: ++ctrl+z++ desfaz.

## Recolher e paginar tabelas

![Staging recolhido ao nome, dimensões só com as chaves e a fato com todas as colunas](../assets/tela-recolher.png#only-dark){ .km-shot }
![Staging recolhido ao nome, dimensões só com as chaves e a fato com todas as colunas](../assets/tela-recolher-claro.png#only-light){ .km-shot }

O botão ao lado da contagem de colunas, no cabeçalho da tabela, alterna entre **todas as colunas**, **só as chaves** (PK e FK) e **só o nome**. O mesmo está em **Mais**, e em ++ctrl+k++ há **Recolher todas**. Uma tabela com mais de 30 colunas mostra uma página por vez, com ‹ › no rodapé. Relacionamentos para colunas que não aparecem saem do cabeçalho da tabela. As exportações saem como está na tela.

## Visão compacta para a área de negócio

![Visão compacta: tabelas e colunas com nomes de negócio, sem tipos](../assets/tela-visao-compacta.png#only-dark){ .km-shot }
![Visão compacta: tabelas e colunas com nomes de negócio, sem tipos](../assets/tela-visao-compacta-claro.png#only-light){ .km-shot }

++shift+c++ troca os nomes físicos pelos nomes de negócio e esconde os tipos e as marcas de chave. O nome de negócio é o campo **Nome de negócio** em Propriedades; no DBML:

```dbml
Table dw.fato_vendas [alias: 'Vendas'] {
  vl_liquido decimal(12,2) [alias: 'Valor líquido']
  qt_itens int [note: 'Quantidade de itens']
}
```

Sem `alias`, vale a primeira linha do comentário (`note`); sem comentário, o nome físico. O nome de negócio nunca vai para o script SQL. Exporte o diagrama com a visão compacta ligada e a imagem sai só com nomes de negócio.

## Cenas

![Popover de cenas com uma cena por schema e a cena dw aberta](../assets/tela-cenas.png#only-dark){ .km-shot }
![Popover de cenas com uma cena por schema e a cena dw aberta](../assets/tela-cenas-claro.png#only-light){ .km-shot }

Num modelo com milhares de tabelas, o botão **Cenas** (ao lado de Camadas) divide o modelo em partes:

- **Uma por schema**, ou **Até N tabelas** por cena (de 500 a 2.500), mantendo juntas as tabelas relacionadas;
- com uma tabela selecionada, **Mover** a leva para outra cena (ou para uma nova, com o nome que você digitar).

O canvas desenha só a cena aberta, e cada cena guarda as posições dela. Relacionamentos com a outra ponta em outra cena não são desenhados: o popover conta e lista esses **cruzados**, e um clique abre a outra cena na tabela. **Modelo inteiro** volta a mostrar tudo. Como as camadas, as cenas ficam no arquivo de layout, nunca no DBML.

## Zoom

O controle fica no canto inferior esquerdo e vai de 10% a 500%. Também funcionam ++ctrl++ + roda do mouse e ++ctrl+equal++ / ++ctrl+minus++. Segure ++space++ e arraste para mover a vista.

As posições das tabelas ficam num arquivo `.layout.json` ao lado do `.dbml`, nunca no texto do modelo.

## Paleta Ctrl K

++ctrl+k++ acha tabelas, colunas e relações e leva até elas. Também roda comandos, como **Novo domínio**, **Nova sequence** e **Nova role**.

### Busca avançada

Em ++ctrl+k++, o botão **Filtros** (++alt+f++) busca além do nome:

- **Texto:** contém, curinga (`*` e `?`) ou expressão regular; **Exato** compara o atributo inteiro e **Aa** diferencia maiúsculas;
- **Procurar em:** nome, nome de negócio, nota, schema, tipo, default, tabela da FK ou colunas da tabela (sem escolha, nome e nome de negócio);
- **Tipo:** tabelas, colunas, views, relações, enums, grupos, domínios, sequences, roles, notas;
- **Onde:** schemas (aceita `stg_*`), grupo, camada ou cena;
- **Coluna:** tipo da coluna e com ou sem nota. `decimal` acha também `numeric(12,2)`.

![Paleta Ctrl K com os filtros abertos: colunas numeric sem nota, sete encontradas](../assets/tela-busca-avancada.png#only-dark){ .km-shot }
![Paleta Ctrl K com os filtros abertos: colunas numeric sem nota, sete encontradas](../assets/tela-busca-avancada-claro.png#only-light){ .km-shot }

Exemplo: colunas `decimal` sem nota, para completar a documentação. ++enter++ leva até o objeto; se ele estiver em outra cena, a cena abre antes.

No terminal, a mesma busca: `kimball find modelo.dbml --type decimal --without-note`.

## Dependências

![Dependências da tabela selecionada destacadas no canvas](../assets/tela-dependencias.png#only-dark){ .km-shot }
![Dependências da tabela selecionada destacadas no canvas](../assets/tela-dependencias-claro.png#only-light){ .km-shot }

Antes de mudar algo, veja o que quebra. Em Propriedades, aba **Associações** (ou **Mais** › Dependências), escolha a tabela, uma coluna ou um índice:

- quem usa o objeto: FKs, índices, checks, views, colunas propagadas;
- do que ele precisa;
- **Incluir indiretos** segue a cadeia inteira;
- clique duplo leva até o objeto.
