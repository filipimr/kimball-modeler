# Uso em CI/CD

Com o `kimball` no pipeline, cada pull request que mexe no modelo é conferido antes do merge: formato, validação no banco de destino, o que muda em relação à branch de destino, o risco de cada passo e a migração pronta para a ferramenta do time. Passo destrutivo sem aprovação faz o pipeline falhar.

O `kimball` não se conecta a nenhum banco. Ele gera o script, o relatório e os arquivos de migração; quem aplica é a ferramenta que o time já usa (Flyway, Liquibase, sqitch, dbmate), num passo seguinte do deploy.

A Release traz o `kimball` para Windows e para Linux. Os exemplos usam um runner Windows e PowerShell; num runner Linux, baixe o `kimball-x86_64-unknown-linux-gnu` (veja [Linha de comando](index.md)) e rode os mesmos comandos.

## O que conferir

| Passo | Comando | Falha quando |
|---|---|---|
| Formatação | `kimball fmt modelo.dbml --check` | o arquivo não está formatado (`1`) |
| Validação | `kimball validate modelo.dbml --json` | há erro para o banco de destino (`1`) |
| DDL | `kimball export modelo.dbml -o criar.sql` | o modelo tem erros (`1`) |
| Mudanças e risco | `kimball diff modelo.dbml --base origin/main --json --fail-on-destructive` | há passo destrutivo fora do `kimball.allow` (`3`) |
| Migração | `kimball migration modelo.dbml --base origin/main --tool flyway -o db/migration` | arquivo já existe ou erro de uso (`2`) |

No `diff`, diferença sai com `1`: num pull request isso é o esperado, então só o `3` (e o `2`, erro de uso) deve parar o pipeline. O formato do JSON está em [Relatório da migração](relatorio.md); os códigos de saída, na [referência de comandos](comandos.md#codigos-de-saida).

Os comandos de modelagem não reformatam o arquivo inteiro. Rode `kimball fmt modelo.dbml --write` uma vez antes de ligar o passo de formatação.

## Aprovar um passo destrutivo

Quando a mudança apaga algo de propósito, aprove no `kimball.allow`, ao lado do modelo, no mesmo pull request:

```text
# kimball.allow
drop_column vendas.cliente.fax      # PR 142: fax saiu de uso, dados arquivados
```

A mensagem do `diff` e o comentário do pull request mostram o `id` de cada passo para copiar. Assim a aprovação fica versionada e passa pela mesma revisão que a mudança.

## GitHub Actions

Copie o [script](#script-para-qualquer-ci) para `modelo/kimball-pr.ps1` e o workflow para `.github/workflows/modelo.yml`. Ele confere o modelo, comenta o resumo no pull request, anexa o relatório e as migrações como artefato e falha com passo destrutivo não aprovado.

```yaml title=".github/workflows/modelo.yml"
# .github/workflows/modelo.yml — confere cada pull request que mexe no modelo.
# Valida, gera o DDL e a migração, comenta o relatório no PR e falha se houver
# passo destrutivo fora do kimball.allow. O Kimball não se conecta ao banco:
# quem aplica a migração é a ferramenta do time, num passo seguinte do deploy.
name: Modelo de dados

on:
  pull_request:
    paths: ["modelo/**"]

permissions:
  contents: read
  pull-requests: write   # para comentar o relatório

jobs:
  kimball:
    runs-on: windows-latest
    defaults:
      run:
        shell: pwsh
    env:
      MODELO: modelo/vendas.dbml
      BASE: origin/${{ github.base_ref }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # o --base lê o modelo da branch de destino no histórico

      - name: Baixar o kimball
        run: |
          New-Item -ItemType Directory -Force bin | Out-Null
          Invoke-WebRequest "https://github.com/filipimr/kimball-modeler/releases/latest/download/kimball-x86_64-pc-windows-gnu.exe" -OutFile bin/kimball.exe
          "$PWD\bin" | Out-File -Append $env:GITHUB_PATH

      - name: Conferir o modelo
        id: kimball
        run: |
          ./modelo/kimball-pr.ps1 -Modelo $env:MODELO -Base $env:BASE -Ferramenta flyway -Saida kimball-saida
          "codigo=$LASTEXITCODE" | Out-File -Append $env:GITHUB_OUTPUT
          if ($LASTEXITCODE -notin 0, 3) { exit $LASTEXITCODE }
          exit 0

      - name: Comentar o relatório no pull request
        if: always() && hashFiles('kimball-saida/resumo.md') != ''
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh pr comment ${{ github.event.pull_request.number }} --edit-last --body-file kimball-saida/resumo.md
          if ($LASTEXITCODE -ne 0) { gh pr comment ${{ github.event.pull_request.number }} --body-file kimball-saida/resumo.md }

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: kimball
          path: kimball-saida/

      - name: Destrutivo sem aprovação
        if: steps.kimball.outputs.codigo == '3'
        run: |
          Write-Host "Há passo destrutivo fora do kimball.allow. Veja o comentário do PR."
          exit 3
```

`fetch-depth: 0` traz o histórico: o `--base` lê o modelo da branch de destino com `git show`, sem mexer nos arquivos. Sem o histórico, a revisão não existe e o comando sai com `2`. Se o modelo não existia na branch de destino, por ser novo, tudo aparece como novo.

Para fixar uma versão do `kimball` em vez de usar sempre a mais recente, troque `latest/download` por `download/<tag>` com a tag da Release.

## Script para qualquer CI

O mesmo fluxo em PowerShell, para Azure Pipelines, GitLab com runner Windows, Jenkins ou para rodar na sua máquina antes de abrir o pull request.

```powershell title="kimball-pr.ps1"
# Confere a mudança do modelo num pull request: formata, valida, compara com a
# base, gera o DDL e a migração, escreve o relatório e falha com passo
# destrutivo que não esteja aprovado no kimball.allow.
#
# Roda em qualquer CI com PowerShell (GitHub Actions, Azure Pipelines, GitLab,
# Jenkins) ou na sua máquina. Não se conecta a nenhum banco.
#
#   powershell -ExecutionPolicy Bypass -File kimball-pr.ps1 -Modelo modelo/vendas.dbml -Base origin/main
#
# Saída: 0 ok; 1 modelo com erro ou fora do formato; 2 erro de uso; 3 destrutivo não aprovado.
param(
  [string]$Modelo = "modelo/vendas.dbml",
  [string]$Base = "origin/main",
  [ValidateSet("flyway", "liquibase", "sqitch", "dbmate", "")]
  [string]$Ferramenta = "flyway",
  [string]$Saida = "kimball-saida",
  [string]$Kimball = "kimball"
)
$ErrorActionPreference = "Stop"
New-Item -ItemType Directory -Force $Saida | Out-Null

function Invoke-Kimball {
  & $Kimball @args | Out-Host
  return $LASTEXITCODE
}

# 1. Formatação e validação: erro aqui para o pipeline.
if ((Invoke-Kimball fmt $Modelo --check) -ne 0) { Write-Host "Rode: kimball fmt $Modelo --write"; exit 1 }
& $Kimball validate $Modelo --json | Out-File -Encoding utf8 "$Saida/validacao.json"
if ($LASTEXITCODE -ne 0) { Get-Content "$Saida/validacao.json"; exit 1 }

# 2. DDL completo do modelo (para revisão e para um banco novo).
if ((Invoke-Kimball export $Modelo -o "$Saida/criar.sql") -ne 0) { exit 1 }

# 3. O que muda em relação à base, com o risco de cada passo.
& $Kimball diff $Modelo --base $Base --json --fail-on-destructive | Out-File -Encoding utf8 "$Saida/relatorio.json"
$diff = $LASTEXITCODE
if ($diff -eq 2) { Get-Content "$Saida/relatorio.json"; exit 2 }
$r = Get-Content -Raw -Encoding utf8 "$Saida/relatorio.json" | ConvertFrom-Json

# 4. Resumo em Markdown para o comentário do pull request.
$s = $r.summary
$linhas = @(
  "### Modelo de dados: $($s.steps) passo(s) para $($r.target.name) $($r.target.version)",
  "",
  "Destrutivos: **$($s.destructive)** (sem aprovação: **$($s.blocked)**) · apagam dado: $($s.data_loss) · reescrevem tabela: $($s.rewrites_table) · em transação: $(if ($r.transactional) { 'sim' } else { 'não' })",
  ""
)
if ($s.steps -gt 0) {
  $linhas += "| # | Passo | Tipo | Dado | Trava | Aprovado |"
  $linhas += "|---|---|---|---|---|---|"
  foreach ($p in $r.steps) {
    $aprov = if (-not $p.destructive) { "" } elseif ($p.allowed) { "sim" } else { "**não**" }
    $linhas += "| $($p.number) | ``$($p.id)`` | $($p.kind) | $($p.risk.data_loss) | $($p.risk.locks) | $aprov |"
  }
}
foreach ($w in $r.warnings) { $linhas += "", "> aviso: $w" }
if ($s.blocked -gt 0) {
  $linhas += "", "Para aprovar, acrescente ao ``kimball.allow`` ao lado do modelo, neste pull request:", "", '```'
  $linhas += ($r.steps | Where-Object { $_.destructive -and -not $_.allowed } | ForEach-Object { $_.id })
  $linhas += '```'
}
$linhas -join "`n" | Out-File -Encoding utf8 "$Saida/resumo.md"
Get-Content "$Saida/resumo.md"

# 5. A migração no formato da ferramenta do time, com a volta (só se nada estiver bloqueado).
if ($Ferramenta -and $diff -ne 3 -and $s.steps -gt 0) {
  & $Kimball migration $Modelo --base $Base --tool $Ferramenta -o "$Saida/migracoes" --json | Out-File -Encoding utf8 "$Saida/migracao.json"
  if ($LASTEXITCODE -ne 0) { Get-Content "$Saida/migracao.json"; exit $LASTEXITCODE }
}

# 6. O resultado: 3 com destrutivo não aprovado, 0 no resto (diferença é o esperado num PR).
if ($diff -eq 3) { exit 3 }
exit 0
```

```powershell
powershell -ExecutionPolicy Bypass -File kimball-pr.ps1 -Modelo modelo/vendas.dbml -Base origin/main -Ferramenta flyway
```

Salve o script em UTF-8 com BOM: o Windows PowerShell 5 lê um script sem BOM como ANSI e estraga os acentos.

O resultado fica na pasta `kimball-saida`: `validacao.json`, `criar.sql`, `relatorio.json`, `resumo.md` e, sem bloqueio, `migracoes/` com a ida e a volta.

## Variações úteis

- **Diagrama no comentário do PR:** `kimball export-diagram modelo.dbml --changed-since origin/main --format mermaid` gera um bloco Mermaid com o que mudou; ponha-o entre ```` ```mermaid ```` no comentário. Veja [export-diagram](comandos.md#export-diagram).
- **Dicionário versionado:** `kimball dict modelo.dbml -o docs/dicionario.md` num passo do merge mantém o dicionário em dia.
- **Drift agendado:** um job diário com `kimball drift modelo.dbml --json --fail-on-drift`, a URL e a senha em segredos do CI, avisa quando alguém alterou o banco fora do modelo. Veja [drift](comandos.md#drift).
- **Outro banco de destino:** acrescente `--dialect sqlserver --target-version 2022` aos comandos.
- **Outra ferramenta:** `-Ferramenta liquibase`, `sqitch` ou `dbmate`. Veja [migration](comandos.md#migration).
- **Script de alteração contra o banco real:** com o DDL atual do banco salvo em arquivo, `kimball alter banco.sql modelo.dbml --preset producao --json -o alteracao.sql --fail-on-destructive`.
- **Repositório de DDL completo:** `kimball ddl modelo.dbml --split -o ddl/` gera um arquivo por objeto, na ordem de execução.
