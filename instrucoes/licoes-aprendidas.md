# Lições Aprendidas — AdvPL/TLPP no Protheus

Erros reais encontrados em projetos de customização Protheus e como foram resolvidos.
O objetivo é economizar horas de depuração de quem vem depois — e dar aos agentes de IA
(Claude Code, Copilot, Cursor etc.) contexto que a documentação oficial nem sempre deixa claro.

O conteúdo está dividido em duas partes:

1. **Regras gerais** — comportamento da linguagem/framework, válido em qualquer ambiente.
2. **Comportamentos observados em um build específico** (AppServer `7.00.240223P`, SQL Server) —
   foram confirmados naquele ambiente, mas **podem não se repetir no seu**. Valide antes de adotar.

> Contribuições são bem-vindas: abra um PR acrescentando o erro, a causa e a correção.

---

## Parte 1 — Regras gerais

### `Try/Catch` não existe em `.prw` (AdvPL puro)

`Try/Catch` é construção exclusiva do TLPP. Em `.prw` sem `#include "tlpp-core.th"` gera
`Invalid use of Try..Catch section in ADVPL source file`. Em AdvPL, use:

```advpl
Begin Sequence
    // bloco protegido
Recover Using oError
    FWLogMsg("ERROR", , "EP", "NOMEROTINA", , "01", oError:Description, 0, 0, {})
End Sequence
```

### Nomes de função: os 10 primeiros caracteres precisam ser únicos

O RPO considera apenas os 10 primeiros caracteres do nome da função. Duas funções com o mesmo
prefixo de 10 caracteres geram `Redefinition of function XXXXXXXXXX` na compilação — mesmo em
arquivos diferentes.

### Nunca consultar outra tabela dentro de `Begin Transaction`/`RecLock`

Funções que fazem `DbSelectArea` internamente (`PlsQuery`, `TCQuery`, rotinas de numeração,
até `UsrRetName` em alguns casos) trocam a área corrente. O `MsUnlock()` seguinte falha com
`Work area not in use`. **Resolva todas as consultas antes de abrir a transação.**

### `MSExecAuto` + gravação própria: mesma transação e retorno honesto

```advpl
cNomUsr := AllTrim(UsrRetName(RetCodUsr()))   // consultas ANTES da transação

lMsErroAuto := .F.
lOk := .F.
Begin Transaction
    MSExecAuto({|x,y| FINA050(x,y)}, aVetSE2, 3)
    If lMsErroAuto
        DisarmTransaction()
    Else
        DbSelectArea("ZZ1")
        DbSetOrder(1)
        If DbSeek(xFilial("ZZ1") + cChave) .And. RecLock("ZZ1", .F.)
            ZZ1->ZZ1_STATUS := "P"
            MsUnlock()
            lOk := .T.
        Else
            DisarmTransaction()
        EndIf
    EndIf
End Transaction
Return lOk   // nunca Return .T. fixo: o RecLock pode falhar depois do ExecAuto ter sucesso
```

- Use `xFilial("<ALIAS>")`, nunca `cFilAnt`, ao montar chaves.
- `E2_CONTA` pode ser obrigatório no `FINA050` dependendo da configuração — trate isso na tela
  antes de chamar o ExecAuto.

### `TCSetField` só depois que o cursor existe

`TCSetField` atua sobre um alias **já aberto**. Chamar antes da query gera `Alias does not exist`.

```advpl
PlsQuery(cQuery, "QRYTMP")                // 1. abre o cursor
TCSetField("QRYTMP", "DTDIGIT", "D")      // 2. ajusta o tipo
DbSelectArea("QRYTMP")
```

### `%nolock%` só é expandido por `ChangeQuery`/`BeginSQL`

`%nolock%` não é tratado por `PlsQuery()`. Para portabilidade entre bancos, monte a query e
retorne `ChangeQuery(cSql)`, ou use `BeginSQL ... EndSQL`.

### Datas `CHAR(8)` no SQL: proteja o `CONVERT`

Campos de data do Protheus (`F1_DTDIGIT`, `CT2_DATA`...) são `CHAR(8)` `AAAAMMDD`. Um `BETWEEN`
compara strings e deixa passar valores inválidos (`'20250230'`), que quebram
`CONVERT(DATE, ...)` (Msg 241). Em SQL Server antigo (sem `TRY_CONVERT`):

```sql
SELECT CONVERT(DATE, F1_DTDIGIT, 112) AS DTDIGIT
  FROM ...
 WHERE ...
   AND ISDATE(F1_DTDIGIT) = 1
```

### Mensagens dentro do Model MVC: só `Help()`

Em `ModelDef`, pré/pós-validações e commits, `MsgStop`/`MsgInfo`/`MsgYesNo`/`Alert` não
aparecem para o usuário. Use:

```advpl
Help(,, "Help",, "Mensagem para o usuário", 1, 0)
```

Em telas `MSDIALOG` comuns, os `Msg*` funcionam normalmente.

### `MPFormModel:SetBeforeCommit` não existe

Gera `Cannot find method MPFORMMODEL:SETBEFORECOMMIT`. A pós-validação (antigo `TudoOk`) é o
**3º parâmetro do construtor**:

```advpl
oModel := MPFormModel():New("ZZ1MODEL", /*bPre*/, {|oModel| PosValid(oModel)})
```

### `FWMSExcel` não tem `:Destroy()`

Chamar `:Destroy()` dá erro em runtime. Libere com `FreeObj(oExcel)`. Antes de abrir no Excel,
verifique `ApOleClient("MsExcel")`.

```advpl
oXls := FWMSExcel():New()
oXls:AddWorkSheet(cAba)
oXls:AddTable(cAba, cTitulo)
oXls:AddColumn(cAba, cTitulo, "COLUNA", 1, 1, .F.)
oXls:AddRow(cAba, cTitulo, {xValor})
oXls:Activate()
oXls:GetXMLFile(cArquivo)
FreeObj(oXls)

If ApOleClient("MsExcel")
    oApp := MsExcel():New()
    oApp:WorkBooks:Open(cArquivo)
    oApp:SetVisible(.T.)
    oApp:Destroy()     // MsExcel tem Destroy; FWMSExcel não
EndIf
```

### `FWmBrowse`: filtro por expressão é `SetFilterDefault`

- `SetPFilter` não existe.
- `SetFilter(cCampo, cTop, cBot)` é filtro de **navegação** (3 parâmetros), não de expressão.
- Use `SetFilterDefault(cExpr)` e `AllTrim()` nas comparações para evitar falha por padding:

```advpl
cExpr := ""
For nI := 1 To Len(aCCs)
    cExpr += If(Empty(cExpr), "", " .Or. ") + "AllTrim(ZZ1_CC)=='" + aCCs[nI] + "'"
Next
If !Empty(cExpr)
    oBrowse:SetFilterDefault(cExpr)
EndIf
```

### `GetMV` x `SuperGetMV`

`GetMV("MV_XXX")` para parâmetro inexistente abre popup de Help e retorna `Nil`. Prefira
`SuperGetMV("MV_XXX", .F., <valor padrão>)`.

### Sempre testar o retorno de `Pergunte()`

`If Pergunte(cPerg, .T.)` — `.F.` significa que o usuário cancelou. Sem o teste, o relatório
roda com `MV_PAR*` inválidos.

### Telas responsivas: `MsAdvSize`/`MsObjSize` em vez de pixels fixos

```advpl
aSize    := MsAdvSize(.F.)
aInfo    := {aSize[1], aSize[2], aSize[3], aSize[4], 3, 3}
aObjects := {{100, 100, .T., .T.}}
aPosObj  := MsObjSize(aInfo, aObjects, .T.)
// posicione os controles a partir de aPosObj[1,1..4]
```

### `ParamBox`: `MV_PARxx` volta com espaços — limpe antes de concatenar na query

O `ParamBox` devolve o `MV_PARxx` com o tamanho do `Space(n)` usado como valor inicial.
Concatenado direto na query, ele leva os espaços e o filtro opcional costuma ser montado
dentro de um `If !Empty(MV_PARxx)` — que só roda quando o usuário preenche, então um erro
de sintaxe nesse trecho só aparece **quando o filtro é informado** (ex.: "dá erro quando
coloca o lote"). Ao montar o trecho:

```advpl
If !Empty(MV_PAR03)
    cQry += " AND U06_LOTECT = '" + StrTran(AllTrim(MV_PAR03), "'", "''") + "' "
EndIf
```

- `AllTrim` evita depender do tamanho do `Space()` (que pode não bater com o campo).
- `StrTran(..., "'", "''")` impede que um apóstrofo digitado quebre a query (injeção de SQL).
- Teste o relatório **com e sem** cada filtro opcional preenchido.

### `D_E_L_E_T_` no `JOIN` precisa ser do alias que está sendo juntado

Em `INNER JOIN SC6 ON ... AND SB8.D_E_L_E_T_ = ' '` o filtro de exclusão aponta para a
tabela errada: a query compila e roda, mas traz itens **excluídos** da `SC6` (linhas
duplicadas ou fantasmas no relatório). Em cada `JOIN`, o `D_E_L_E_T_` é sempre do alias do
próprio `JOIN` (`... JOIN SC6 ON ... AND SC6.D_E_L_E_T_ = ' '`). Ao copiar uma linha de
`JOIN` para criar outra, revise o alias do `D_E_L_E_T_`.

### Bugs clássicos encontrados em auditoria

| Sintoma | Causa | Correção |
|---|---|---|
| SQL inválido só quando um filtro é informado | Faltou `=` na concatenação (`AND CAMPO '" + MV_PAR03 + "'`) | Revisar cada trecho condicional da query |
| `BREAK` com comportamento imprevisível | `BREAK` fora de `Begin Sequence` | Usar `Return` |
| Vazamento de memória em relatórios | Objeto `FWMSExcel` não liberado | `FreeObj()` após `GetXMLFile` |
| Variável com escopo indefinido em PE MVC | Atribuição sem `Local` | Declarar `Local` |
| Relatório traz itens excluídos / linhas duplicadas | `D_E_L_E_T_` do `JOIN` com alias de outra tabela | Usar o alias do próprio `JOIN` |
| Colisão entre usuários simultâneos | Tabela temporária com nome fixo | Sufixo de sessão/`GetNextAlias()` |
| `Sleep()` fixo antes de `Activate()` | "Gambiarra" de timing | Remover; tratar a causa real |

---

## Parte 2 — Observado no build 7.00.240223P (validar no seu ambiente)

Estes itens foram reproduzidos em **um** ambiente. Em outros builds/configurações o
comportamento pode ser diferente — use como pista de diagnóstico, não como regra.

| Sintoma / API | O que aconteceu | Contorno usado |
|---|---|---|
| `QuotedStr()` | Não disponível | `"'" + cValor + "'"` |
| `GetSXENum` / `SXENumAut` / `SXENumDel` | Não disponíveis | Maior chave via `DbSeek(xFilial()+Replicate("Z",n))` + `DbSkip(-1)`, ou `SELECT MAX()` |
| `AxInclude()` | Não disponível | `MSDIALOG` próprio + função de gravação |
| `TMailMessage` / `TSmtpClient` | `invalid class` em runtime | `TWFProcess():New()` + `WFSendMail()`; e-mail do usuário via `UsrRetMail()` |
| Variável `cNomeUsr` | `variable does not exist` | `UsrRetName(RetCodUsr())` |
| `FWExecView(..., MODEL_OPERATION_INSERT)` via `VIEWDEF` | Compila, não dá erro e **não abre nada** (VIEW funcionava) | `MSDIALOG` próprio para inclusão |
| `User Function` chamando outra `User Function` por nome | `NOFUNCW` ("Opção não disponível"), mesmo com nome ≤ 10 caracteres e no mesmo arquivo | Compartilhar lógica via `Static Function` no mesmo fonte; `User Function` só como `Action` de `MenuDef` |
| `FWMarkBrowse` aberto como `Action` de outra rotina | Exibia o `MenuDef` da rotina pai, não o próprio | `MsNewGetDados()` com coluna `"@BMP"` de marcação |
| `WITH (NOLOCK)` literal em query de `PlsQuery()` | `Incorrect syntax near the keyword 'WHERE'` | Omitir o hint ou usar `ChangeQuery`/`BeginSQL` com `%nolock%` |
| `FWmBrowse:AddLegend` com `"CYAN"`/`"AQUA"` | Linha sem cor | Usar `"GREEN"`, `"YELLOW"`, `"BLUE"`, `"RED"` |
| `TRY_CONVERT` no SQL Server | Não suportado (nível de compatibilidade < 110) | `ISDATE()` + `CONVERT()` |
| Campos que "deveriam existir" (`E2_TIPOPAG`, `F1_USERGI`) | Não existiam no dicionário | Conferir SX3 antes; log de inclusão via tabela de auditoria |

> **Lição de método**: no caso do `NOFUNCW`, a primeira hipótese (nome longo demais) parecia
> razoável e estava errada — renomear não resolveu. Teste cada hipótese isoladamente antes de
> registrá-la como causa raiz.
