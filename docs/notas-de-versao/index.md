# Notas de versão

Tudo o que mudou em cada versão do Kimball Modeler: recursos novos, correções e o que fazer para atualizar. Os instaladores de cada versão ficam nas [Releases do GitHub](https://github.com/filipimr/kimball-modeler/releases).

| Versão | Data | Tipo | Resumo |
| --- | --- | --- | --- |
| [0.18.0](0.18.0.md) | 15/12/2026 | Menor | Impressão em páginas: PNG e PDF paginados com número e posição, divisas no canvas, e o terminal desenhando as linhas como o app |
| [0.17.0](0.17.0.md) | 14/12/2026 | Menor | Canvas para modelos grandes: seleção múltipla e ações rápidas, proteção de tabelas, foco visual e linhas ortogonais |
| [0.16.0](0.16.0.md) | 14/12/2026 | Menor | Dados fora e banco declarado: tabelas externas, atributos do banco e extensões no modelo, copiar, colar e duplicar com dependências |
| [0.15.0](0.15.0.md) | 14/12/2026 | Menor | Código no banco: functions, procedures, triggers e segurança por linha no modelo, com o DDL nativo de cada banco e aviso onde ele não tem o recurso |
| [0.14.0](0.14.0.md) | 10/12/2026 | Menor | Achar e conectar: busca avançada no Ctrl K, perfis de conexão com SSL completo, túnel SSH e validação do DDL no servidor sem deixar rastro |
| [0.13.0](0.13.0.md) | 10/12/2026 | Menor | O diagrama para quem lê: tabelas recolhidas e por página, visão compacta com nomes de negócio, organização radial e hierárquica, cenas para modelos com milhares de tabelas |
| [0.12.0](0.12.0.md) | 08/12/2026 | Menor | Linux; relacionamentos identificadores; renomeações viram `RENAME`; views com linhagem; grupos e camadas por schema, importar para o modelo aberto e filtros na engenharia reversa |
| [0.8.1](0.8.1.md) | 01/12/2026 | Correção | Script do SQL Server roda no `sqlcmd` com índice filtrado |
| [0.8.0](0.8.0.md) | 01/12/2026 | Menor | Documentação conferida com o código em todos os bancos e correção ao acrescentar enum |
| [0.7.0](0.7.0.md) | 30/11/2026 | Menor | Dados de carga com chave e upsert por banco, padrões de nome no projeto (`cliente_id` em modelos novos), índice por prefixo e domínio nativo no Oracle 23ai |
| [0.6.0](0.6.0.md) | 30/11/2026 | Menor | Permissões como o DBA trabalha: matriz por schema com tabelas futuras, dependências com SQL, grants e roles, impacto ao apagar coluna ou índice; INC→SEQ com início e passo |
| [0.5.0](0.5.0.md) | 28/11/2026 | Menor | O dia a dia do DBA: presets da comparação no projeto, `kimball drift` contra o PostgreSQL, diagrama do que mudou e dicionário de dados pelo terminal |
| [0.4.0](0.4.0.md) | 28/11/2026 | Menor | Kimball no pipeline: relatório JSON com risco por passo, `--fail-on-destructive`, migração para Flyway/Liquibase/sqitch/dbmate; SQL personalizado, opções físicas neutras e expressões traduzidas entre bancos |
| [0.2.1](0.2.1.md) | 28/11/2026 | Correção | Script de alteração sem passos falsos e em transação; DDL válido em SQL Server, MySQL, Oracle e Snowflake; erros antes do banco |
| [0.2.0](0.2.0.md) | 26/11/2026 | Menor | Telemetria anônima de uso (pode ser desligada); Exportar no modo DBML e com o Assistente aberto; botão do Assistente |
| [0.1.1](0.1.1.md) | 25/11/2026 | Correção | MySQL e Oracle em Exportar, seletor de modelo do assistente e "Neste projeto" |
| [0.1.0](0.1.0.md) | 25/11/2026 | Inicial | Primeira versão pública |

## Como as versões são numeradas

O Kimball segue o [versionamento semântico](https://semver.org/lang/pt-BR/) (`MAIOR.MENOR.CORREÇÃO`):

- **Correção** (0.1.**1**): só conserta problemas. Atualize sem medo; seus arquivos continuam iguais.
- **Menor** (0.**2**.0): traz recursos novos sem quebrar o que já existe.
- **Maior** (**1**.0.0): pode mudar formatos ou comportamentos. As notas sempre explicam o que fazer.

Uma versão publicada nunca é substituída: cada correção sai como uma versão nova.

## Como atualizar

O app confere se há versão nova ao abrir e avisa. A atualização é baixada pela internet com HTTPS, e o app confere a assinatura antes de instalar. Detalhes por sistema em [Instalação e atualizações](../instalacao.md).

Achou um problema? Abra uma [Issue](https://github.com/filipimr/kimball-modeler/issues) com a versão (Configurações › Sobre) e os passos para repetir.
