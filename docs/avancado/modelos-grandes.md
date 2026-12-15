# Modelos grandes no canvas

Recursos para trabalhar num diagrama com centenas de tabelas: escolher várias de uma vez, proteger o que não pode
mudar, destacar um pedaço do modelo e desenhar as linhas sem passar por cima das tabelas.

## Selecionar vários objetos

![Quatro tabelas selecionadas, uma protegida com cadeado, e a barra de ações rápidas](../assets/tela-selecao-multipla.png#only-dark){ .km-shot }
![Quatro tabelas selecionadas, uma protegida com cadeado, e a barra de ações rápidas](../assets/tela-selecao-multipla-claro.png#only-light){ .km-shot }

| Gesto | O que faz |
|---|---|
| Shift + clique | soma (ou tira) a tabela, view, nota ou relação da seleção |
| Shift + arrastar no vazio | seleciona o que o retângulo cobre |
| Ctrl A | seleciona tudo (com uma cena aberta, só ela) |
| 1, 2 ou 3 com duas tabelas | cria a relação 1:1, 1:N ou N:N |

Pelo `Ctrl K` ou pelo menu **Mais** da tabela também dá para selecionar:

- as tabelas do mesmo schema;
- os membros do grupo da tabela;
- as tabelas vizinhas (ligadas por uma relação);
- as relações da tabela;
- tudo de um tipo: tabelas, views, notas, relações, tabelas externas, protegidas e stubs.

Com dois ou mais objetos, uma barra mostra quantos estão selecionados e as ações rápidas: **Relacionar** (com
duas tabelas), **Grupo**, **Schema**, **Camada**, **Cena**, **Dono**, **Permissões**, **Desligar DDL**,
**Proteger**, **Copiar** e **Apagar**. Cada ação é um passo de desfazer. Arrastar uma das tabelas move todas.

Na relação criada pela seleção, a primeira tabela escolhida é a referenciada (a que tem a chave primária), como no
arrasto. Copiar, recortar, colar, duplicar e apagar valem para a seleção inteira: as tabelas de um grupo vão para
outro modelo num passo só. Veja [Copiar, colar e duplicar](copiar-e-colar.md).

## Proteger

`Ctrl L` ou **Mais › Proteger** põe um cadeado na tabela e escreve `locked: true` no DBML:

```dbml
Table dw.dim_cliente [locked: true] {
  id bigint [pk]
}

TableGroup dimensoes [locked: true] {
  dw.dim_cliente
}
```

Uma tabela protegida não muda, não se move e não é apagada: no app, no terminal e pela IA da IDE. Uma mudança que a
alcançaria, mesmo em cascata (apagar a tabela pai de uma relação que criou colunas nela, mudar um tipo que se
propaga para a chave estrangeira dela), é recusada inteira, antes de gravar, dizendo qual tabela está protegida.

- Um grupo protegido protege as tabelas dele.
- A cópia colada ou duplicada nasce sem proteção.
- Para editar, primeiro desproteja (`Ctrl L` de novo).
- O editor DBML continua livre: apagar a chave ali também desprotege.
- A proteção não vai para o script, para a comparação nem para a conversão, em nenhum banco.

No terminal e na IA:

```bash
kimball protect vendas.dbml dw.dim_cliente group:dimensoes schema:stage
kimball unprotect vendas.dbml dw.dim_cliente
```

A ferramenta MCP é `protect_objects` (`protect: false` desprotege).

## Foco

![Foco nas vizinhas de vendas.pedido com o resto esmaecido e as opções do foco abertas](../assets/tela-foco.png#only-dark){ .km-shot }
![Foco nas vizinhas de vendas.pedido com o resto esmaecido e as opções do foco abertas](../assets/tela-foco-claro.png#only-light){ .km-shot }

O botão **Foco** (ao lado de Camadas) ou a tecla `F` realça uma parte do modelo e esmaece o resto:

- **Seleção:** o que está selecionado.
- **Vizinhas:** a tabela e quem se liga a ela (só as relações, só as tabelas pares ou ambas).
- **Tipo, grupo ou busca:** tudo de um tipo, os membros de um grupo ou os resultados do `Ctrl F`.

A opacidade do que fica de fora vai de 5 % a 70 % (padrão 20 %). O foco é só visual: fica no
`.layout.json`, não entra no desfazer e vale na imagem exportada. Esc ou **Limpar** tira.

```bash
kimball view vendas.dbml --focus neighbors:dw.fato_vendas --neighbors both --opacity 0.3
```

## Linhas

![Relações em linhas ortogonais desviando das tabelas](../assets/tela-linhas-ortogonais.png#only-dark){ .km-shot }
![Relações em linhas ortogonais desviando das tabelas](../assets/tela-linhas-ortogonais-claro.png#only-light){ .km-shot }

Pelo `Ctrl K` › **Linhas**, as relações do arquivo podem ser curvas (padrão), retas ou ortogonais.

- As **ortogonais** desviam das tabelas e das áreas de grupo e saltam num pequeno arco onde cruzam
  outra linha. Enquanto você arrasta uma tabela, as linhas dela viram um cotovelo simples e o
  traçado volta quando você solta.
- Com a relação selecionada, **arraste a alça** para ajustar: o trecho do meio na ortogonal, um ponto
  de dobra na reta e na curva. Clique duplo na alça (ou **Descartar ajuste da linha**) volta ao
  automático; `Ctrl K` › **Descartar ajustes de todas as linhas** limpa todos.
- Acima de **2.000 relações** o diagrama usa retas: o roteamento deixaria o canvas lento.

O estilo e os ajustes ficam no `.layout.json`; a imagem exportada usa o mesmo traçado.

```bash
kimball view vendas.dbml --edges orthogonal
kimball view vendas.dbml --reset-routes
```
