# CLAUDE.md — <Nome do Projeto>

> Template para o `CLAUDE.md` (ou `AGENTS.md`) da raiz do seu workspace Protheus.
> Copie, preencha e apague o que não se aplica. Mantenha aqui **só o que é específico do seu
> ambiente**; os padrões gerais ficam em `.agents/instructions/CLAUDE.md`.

## Contexto

- Empresa/segmento: <...>
- Linguagem: AdvPL (`.prw`) / TLPP (`.tlpp`)
- Idioma das interações, comentários e commits: **Português Brasileiro**
- Codificação obrigatória dos fontes: **CP-1252** (nunca UTF-8)

## Padrões gerais

Leia antes de qualquer implementação, revisão ou refatoração:

- `.agents/instructions/CLAUDE.md` — convenções AdvPL/TLPP, SonarQube, MVC, ProtheusDOC
- `.agents/instructions/licoes-aprendidas.md` — erros reais e correções

## Ambiente

- Build do AppServer: <ex.: 7.00.240223P>
- Banco: <SQL Server / Oracle / PostgreSQL> — versão e nível de compatibilidade
- Compilação: TOTVS Developer Studio for VS Code (TDS-VSCode)
- Debug: `.vscode/launch.json`

## Estrutura do workspace

```
<Pasta>/      → <descrição>
```

## Tabelas customizadas

| Alias | Descrição | Índice 1 |
|---|---|---|
| `ZZ1` | <...> | `ZZ1_FILIAL+ZZ1_NUM` |

## Parâmetros (SX6) usados

| Parâmetro | Tipo | Descrição |
|---|---|---|
| `MV_XXXX` | C | <...> |

## APIs que não funcionam neste ambiente

| Indisponível | Substituto |
|---|---|
| <...> | <...> |

## Débitos técnicos e bugs conhecidos

| ID | Fonte | Problema | Correção |
|---|---|---|---|

## Testes

<Como testar: SmartClient manual, TIR, ambiente de homologação...>
