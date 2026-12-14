# Copiar, colar e duplicar

Dá para levar tabelas e o que elas usam de um modelo para outro, ou criar uma cópia no mesmo modelo.

![Menu Mais da tabela com Duplicar e Copiar com dependências](../assets/tela-copiar-e-colar.png#only-dark){ .km-shot }
![Menu Mais da tabela com Duplicar e Copiar com dependências](../assets/tela-copiar-e-colar-claro.png#only-light){ .km-shot }

## Atalhos

| Atalho | O que faz |
|---|---|
| Ctrl C | copia a seleção |
| Ctrl Shift C | copia a seleção com o que ela precisa |
| Ctrl X | recorta (copia com dependências e apaga) |
| Ctrl V | cola |
| Ctrl D | duplica no mesmo modelo |

**Duplicar** e **Copiar com dependências** também estão no menu **Mais** da tabela.

## O que vai junto

- **Só a seleção:** a tabela com seus índices, regras, triggers e políticas, e as relações entre as tabelas copiadas.
- **Com dependências:** também os enums, domínios, sequences, partials, extensões, a fonte de uma tabela externa e as rotinas que os triggers executam ou que os valores padrão chamam.

A tabela pai de uma chave estrangeira não vai junto, para não arrastar meio modelo. A chave fica quando o modelo de destino já tem a tabela pai; quando não tem, ela aparece no aviso.

## Ao colar

- Uma tabela cujo nome já existe entra como `nome_2`.
- Um enum ou domínio igual ao que já existe é reaproveitado; um diferente entra com outro nome e as colunas coladas passam a usá-lo.
- A cópia no mesmo modelo aparece 40 px abaixo e à direita; vinda de outro modelo, à direita do diagrama.
- Tudo entra num passo só: **Desfazer** volta como estava.

A área de transferência leva DBML. Você pode colar o trecho em outra janela do Kimball ou num editor de texto.

## No terminal e na IA

```bash
kimball copy vendas.dbml novo.dbml --object vendas.pedido --with-deps
kimball duplicate vendas.dbml --object vendas.pedido
```

Na IA da IDE: ferramenta `copy_objects`.
