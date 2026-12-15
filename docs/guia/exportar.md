# Exportar

Esta página lista tudo o que sai do modelo: SQL, script de alteração, dicionário, esquemas e imagens do diagrama.

## Exportar (Ctrl E)

O botão laranja **Exportar** no topo (++ctrl+e++) abre a folha com as opções:

| Cartão | Para quê |
|---|---|
| Script DDL | criar o banco do zero |
| Diagrama | PNG, SVG, PDF ou Markdown do canvas |
| Dicionário | HTML (imprime em PDF), Word (.rtf), Excel (.xlsx) ou CSV |
| JSON Schema e XSD | contratos para APIs e integrações |
| Banco × modelo | script de alteração: **Comparar com o script do banco (.sql)** ou **Comparar com PostgreSQL conectado** ([comparar e atualizar o banco](../bancos/comparar-e-atualizar.md)) |
| Mais | **Dados de teste** (INSERTs ou um CSV por tabela), **Converter para outro banco** e **Arquivo .dbml** (uma cópia do modelo) |

## Script DDL

![Folha Exportar com o script DDL do modelo e a escolha do banco](../assets/tela-exportar-ddl.png#only-dark){ .km-shot }
![Folha Exportar com o script DDL do modelo e a escolha do banco](../assets/tela-exportar-ddl-claro.png#only-light){ .km-shot }

A prévia mostra o SQL do modelo inteiro e dá para ver em outro banco sem trocar o destino do projeto.

Dialeto
:   o do projeto ou qualquer banco suportado, em cada versão: PostgreSQL (12 a 18), SQL Server (2016 a 2025), Snowflake, MySQL (8.0, 8.4 e 9.0) e Oracle (19c, 21c e 23ai).

Formato
:   script único, um arquivo por objeto (`001_schema_vendas.sql`, `002_table_...`), um por tipo (schemas, enums, tabelas, índices, chaves estrangeiras) ou cada tabela com seus índices. Rodados em ordem de nome, criam o banco.

DROP antes de criar
:   recria o banco.

CASCADE e IF NOT EXISTS
:   só aparecem no banco que os tem (PostgreSQL).

Comentários numa linha
:   junta os comentários.

**Salvar na pasta…** grava os arquivos. Use uma pasta vazia: arquivos antigos com outros números continuariam lá. **Script de DROP…** salva só os DROP, dependentes primeiro. Todo arquivo traz um cabeçalho com o banco e, se o `Project` tiver, nome, `version` e `author`.

## Script de alteração

Em **Banco × modelo**, escolha o script do banco atual. Sai só o que muda para ele ficar igual ao modelo, com os passos destrutivos marcados. Nada é executado.

## Dicionário de dados

O Excel tem as abas Tabelas, Colunas e Relacionamentos. A aba Colunas pode voltar pelo [Importar](../bancos/importar.md).

## Exportar diagrama (Ctrl Shift E)

![Exportar diagrama com a prévia e as opções de formato](../assets/tela-exportar-diagrama.png#only-dark){ .km-shot }
![Exportar diagrama com a prévia e as opções de formato](../assets/tela-exportar-diagrama-claro.png#only-light){ .km-shot }

**Exportar** › Diagrama… ou ++ctrl+shift+e++. A imagem segue o tamanho do diagrama, não o da janela: entram todas as tabelas do recorte, mesmo as que estão fora da tela. A prévia mostra o resultado e o tamanho em pixels.

| Formato | Opções |
|---|---|
| PNG, JPG | 1×, 2× ou 3× de nitidez; imagens grandes demais para a memória são reduzidas sozinhas |
| SVG | no tamanho do diagrama |
| PDF | tamanho do diagrama, ou A4, A3 ou Carta, em pé ou deitada conforme o desenho; com título e banco de destino |
| Markdown | diagrama Mermaid, a imagem PNG ao lado e o dicionário de dados |

O que exportar
:   o diagrama inteiro, a tabela selecionada e as ligadas, um grupo, um schema, uma camada ou só as camadas visíveis.

Cores
:   como na tela, claro (para imprimir) ou escuro.

### Dividir em páginas

No PNG e no PDF, **Dividir em páginas** corta o diagrama em folhas de papel, para imprimir ou montar na parede:

| Opção | Valores |
|---|---|
| Papel | A4, A3, Carta ou Ofício |
| Orientação | paisagem (padrão) ou retrato |
| Margens | de 0 a 40 mm (padrão 10 mm) |
| Escala | de 25 % a 100 %; abaixo de 100 % cabe mais diagrama em cada folha |

O PNG grava um arquivo por folha (`diagrama_p1.png`, `diagrama_p2.png`…) e o PDF uma página por folha. Cada folha traz no rodapé "Página 3 de 12 · linha 1, coluna 3". Folhas em branco não são gravadas, mas a numeração continua a da grade: colocadas lado a lado, as folhas remontam o diagrama. A tabela que cai numa divisa aparece no aviso do fim da exportação.

O botão **Páginas**, ao lado de Foco no canvas, mostra as divisas tracejadas das folhas, o número de cada uma e um contorno laranja nas tabelas que cruzam uma divisa, para arrumar o desenho antes de imprimir. Papel, margens e escala ficam guardados com o arquivo de layout do modelo.

## Pelo terminal

`kimball export` gera o DDL sem abrir o app e `kimball export-diagram --page all -o diagrama.svg` grava as folhas do diagrama em SVG. Veja [Comandos](../cli/comandos.md).
