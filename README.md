# Advpl-protheus

Instruções e skills para desenvolver melhor em **AdvPL/TLPP** no **TOTVS Protheus** com apoio de
agentes de IA (Claude Code, GitHub Copilot, Cursor, Codex, Gemini CLI e outros).

Aqui **não há fontes de cliente**: só conhecimento reutilizável — padrões, lições aprendidas
com erros reais e skills que ensinam o agente a gerar, revisar e corrigir código Protheus.

## Conteúdo

```
instrucoes/
  CLAUDE.md                  → padrões AdvPL/TLPP (convenções, SonarQube, MVC, ProtheusDOC, TLPP)
  AGENTS.md                  → mesmo conteúdo, para agentes que leem AGENTS.md (Codex, Copilot...)
  licoes-aprendidas.md       → erros reais, causa e correção (regras gerais + comportamentos por build)
  template-CLAUDE-projeto.md → modelo de CLAUDE.md para o seu workspace
skills/
  advpl-dev/                 → referência da linguagem: sintaxe, +100 funções, Modelo2/3, relatórios
  advpl-tlpp/                → 20 skills: MVC, REST TLPP, FWRest, pontos de entrada, query builder,
                               code review, SQL review/otimização, refatoração, migração AdvPL→TLPP,
                               testes TIR, documentação, conversão UTF-8→CP-1252...
```

Veja [skills/advpl-tlpp/README.md](skills/advpl-tlpp/README.md) para a lista completa e
"qual skill usar".

## Como usar

### Claude Code

Na raiz do seu workspace Protheus:

```
.agents/
  instructions/   ← copie instrucoes/*
  skills/         ← copie skills/*
CLAUDE.md         ← a partir de instrucoes/template-CLAUDE-projeto.md
```

Para que o Claude Code carregue as skills automaticamente, copie as pastas de skill para
`.claude/skills/` do projeto (ou `~/.claude/skills/` para todos os projetos).

### Outros agentes

- **GitHub Copilot**: referencie `instrucoes/AGENTS.md` em `.github/copilot-instructions.md`.
- **Codex / Cursor / outros**: coloque `AGENTS.md` na raiz do workspace e aponte para `.agents/skills/`.

## Regras que valem sempre

- Fontes em **CP-1252**, nunca UTF-8 (skill `utf8-to-cp1252-conversion`).
- Notação húngara, `Local` sempre declarado, `xFilial()` em toda chave.
- Queries com `D_E_L_E_T_ = ' '` e filtro de filial; `%nolock%` via `ChangeQuery`/`BeginSQL`.
- Nada de consulta dentro de `Begin Transaction`/`RecLock`.
- IA erra: **todo código gerado passa por revisão humana e teste em homologação**.

## Contribuindo

Encontrou um erro novo, uma API que se comporta diferente no seu build ou uma forma melhor de
fazer algo? Abra uma issue ou PR — principalmente em
[instrucoes/licoes-aprendidas.md](instrucoes/licoes-aprendidas.md). Inclua o build do AppServer
e o banco quando o comportamento depender do ambiente. **Não envie fontes de cliente, dados,
senhas ou nomes de empresas.**

## Créditos e licenças

- `skills/advpl-tlpp/` e `instrucoes/CLAUDE.md`/`AGENTS.md`: baseados no kit
  [EngPro AdvPL/TLPP Skills](https://github.com/totvs/engpro-advpl-tlpp-skills) da Engenharia
  Protheus — TOTVS, licença MIT ([licencas/](licencas/LICENSE-TOTVS-engpro-advpl-tlpp-skills)).
- Demais conteúdos: © Max Ytetsu, licença MIT ([LICENSE](LICENSE)).

Protheus®, TOTVS® e Microsiga® são marcas registradas da TOTVS S.A. Este projeto é
independente e não é afiliado à TOTVS.
