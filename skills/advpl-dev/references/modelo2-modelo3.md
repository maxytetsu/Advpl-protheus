# Templates: Modelo2 e Modelo3

---

## Modelo2 — Cabeçalho + Grid (1 arquivo)

> Ideal para: cadastros com cabeçalho + linhas em uma mesma tabela  
> Exemplo de uso: orçamento, solicitação, lista de itens

### Estrutura do array aC (Cabeçalho)
```
{cVarMemoria, {nLinha, nColuna}, cTitulo, cPicture, cValidacao, cF3, lEditavel}
```

### Template completo

```advpl
#Include "Protheus.ch"

User Function MeuMod2(cAlias, nReg, nOpc)
    Local lRet     := .F.
    Local i        := 0

    // Variáveis obrigatórias Private para Modelo2
    Private cTitulo   := cCadastro
    Private aC        := {}         // campos do cabeçalho
    Private aR        := {}         // campos do rodapé (opcional)
    Private aCGD      := {}         // coordenadas da getdados
    Private cLinOk    := "AllwaysTrue()"
    Private cAllOk    := "U_Mod2TudOk()"
    Private aGetsGD   := {}
    Private bF4       := {|| }
    Private cIniCpos  := "+Z4_ITEM"   // campo que incrementa ao Enter
    Private nMax      := 99
    Private aCordW    := {}
    Private lDelGetD  := .T.
    Private aHeader   := {}           // estrutura do dicionário
    Private aCOLS     := {}           // dados das linhas
    Private nCount    := 0
    Private bCampo    := {|nField| FieldName(nField)}
    Private dData     := dDataBase
    Private cNumero   := Space(6)
    Private aAlt      := {}

    // 1. Criar variáveis de memória M->
    dbSelectArea(cAlias)
    For i := 1 To FCount()
        M->&(Eval(bCampo, i)) := CriaVar(FieldName(i), .T.)
    Next

    // 2. Montar aHeader a partir do dicionário
    dbSelectArea("SX3")
    dbSetOrder(1)
    dbSeek(cAlias)
    While !EOF() .And. SX3->X3_ARQUIVO == cAlias
        If X3Uso(X3_USADO) .And. cNivel >= X3_NIVEL
            AADD(aHeader, {TRIM(X3_TITULO), X3_CAMPO, X3_PICTURE,;
                           X3_TAMANHO, X3_DECIMAL, X3_VALID,;
                           X3_USADO, X3_TIPO, X3_ARQUIVO, X3_CONTEXT})
        EndIf
        dbSkip()
    End
    dbSelectArea(cAlias)
    dbSetOrder(1)

    // 3. Montar aCOLS (alterar/excluir) ou criar linha inicial (incluir)
    If nOpc <> 3
        cNumero := (cAlias)->Z4_NUMERO
        dbSeek(xFilial(cAlias) + cNumero)
        While !EOF() .And. (cAlias)->(Z4_FILIAL + Z4_NUMERO) == xFilial(cAlias) + cNumero
            AADD(aCOLS, Array(Len(aHeader) + 1))
            nCount++
            For i := 1 To Len(aHeader)
                If aHeader[i,10] <> "V"
                    aCOLS[nCount, i] := FieldGet(FieldPos(aHeader[i,2]))
                Else
                    aCOLS[nCount, i] := CriaVar(aHeader[i,2], .T.)
                EndIf
            Next i
            aCOLS[nCount, Len(aHeader) + 1] := .F.   // flag deletado
            AADD(aAlt, RecNo())
            dbSelectArea(cAlias)
            dbSkip()
        End
    Else
        cNumero := GetSxeNum(cAlias, "Z4_NUMERO")
        AADD(aCOLS, Array(Len(aHeader) + 1))
        For i := 1 To Len(aHeader)
            aCOLS[1, i] := CriaVar(aHeader[i,2])
        Next i
        aCOLS[1, Len(aHeader) + 1] := .F.
        aCOLS[1, ASCAN(aHeader, {|x| TRIM(x[2]) == "Z4_ITEM"})] := "01"
    EndIf

    // 4. Definir cabeçalho
    AADD(aC, {"cNumero", {15,10},  "Número",       "@!",       , , .F.})
    AADD(aC, {"dData",   {15,80},  "Data Emissão", "99/99/99", , , (nOpc == 3)})

    // 5. Coordenadas da GetDados
    aCGD := {34, 5, 128, 315}

    // 6. Executar Modelo2
    lRet := Modelo2(cTitulo, aC, aR, aCGD, nOpc, cLinOk, cAllOk, , , cIniCpos, nMax)

    // 7. Gravar se confirmado
    If lRet
        If nOpc == 3
            If MsgYesNo("Confirma inclusão?", cTitulo)
                Processar({|| Md2Inclu(cAlias)}, cTitulo, "Gravando...")
            EndIf
        ElseIf nOpc == 4
            If MsgYesNo("Confirma alteração?", cTitulo)
                Processar({|| Md2Alter(cAlias)}, cTitulo, "Alterando...")
            EndIf
        ElseIf nOpc == 5
            If MsgYesNo("Confirma exclusão?", cTitulo)
                Processar({|| Md2Exclu(cAlias)}, cTitulo, "Excluindo...")
            EndIf
        EndIf
    Else
        RollBackSX8()
    EndIf
Return

//--------------------------------------------------------------------
Static Function Md2Inclu(cAlias)
    Local i := 0, y := 0
    ProcRegua(Len(aCOLS))
    dbSelectArea(cAlias)
    dbSetOrder(1)
    For i := 1 To Len(aCOLS)
        IncProc()
        If !aCOLS[i, Len(aHeader) + 1]
            RecLock(cAlias, .T.)
            For y := 1 To Len(aHeader)
                FieldPut(FieldPos(TRIM(aHeader[y,2])), aCOLS[i,y])
            Next y
            (cAlias)->Z4_FILIAL := xFilial(cAlias)
            (cAlias)->Z4_NUMERO := cNumero
            (cAlias)->Z4_EMISSAO := dData
            MsUnLock()
        EndIf
    Next i
Return

//--------------------------------------------------------------------
Static Function Md2Alter(cAlias)
    Local i := 0, y := 0
    ProcRegua(Len(aCOLS))
    dbSelectArea(cAlias)
    For i := 1 To Len(aCOLS)
        If i <= Len(aAlt)
            dbGoTo(aAlt[i])
            RecLock(cAlias, .F.)
            If aCOLS[i, Len(aHeader) + 1]
                dbDelete()
            Else
                For y := 1 To Len(aHeader)
                    FieldPut(FieldPos(TRIM(aHeader[y,2])), aCOLS[i,y])
                Next y
            EndIf
            MsUnLock()
        Else
            If !aCOLS[i, Len(aHeader) + 1]
                RecLock(cAlias, .T.)
                For y := 1 To Len(aHeader)
                    FieldPut(FieldPos(TRIM(aHeader[y,2])), aCOLS[i,y])
                Next y
                (cAlias)->Z4_FILIAL  := xFilial(cAlias)
                (cAlias)->Z4_NUMERO  := cNumero
                (cAlias)->Z4_EMISSAO := dData
                MsUnLock()
            EndIf
        EndIf
        IncProc()
    Next i
Return

//--------------------------------------------------------------------
Static Function Md2Exclu(cAlias)
    ProcRegua(Len(aCOLS))
    dbSelectArea(cAlias)
    dbSetOrder(1)
    dbSeek(xFilial(cAlias) + cNumero)
    While !EOF() .And. (cAlias)->Z4_FILIAL == xFilial(cAlias) .And. (cAlias)->Z4_NUMERO == cNumero
        IncProc()
        RecLock(cAlias, .F.)
        dbDelete()
        MsUnLock()
        dbSkip()
    End
Return

//--------------------------------------------------------------------
User Function Mod2TudOk()
    Local lRet := .T., i := 0, nDel := 0
    For i := 1 To Len(aCOLS)
        If aCOLS[i, Len(aHeader) + 1]
            nDel++
        EndIf
    Next i
    If nDel == Len(aCOLS)
        MsgInfo("Use a opção Excluir para remover todos os itens.", cTitulo)
        lRet := .F.
    EndIf
Return lRet
```

---

## Modelo3 — Cabeçalho + Itens (2 arquivos)

> Ideal para: documentos com cabeçalho e itens em tabelas separadas  
> Exemplo de uso: pedido de venda (SC5 + SC6), nota fiscal, orçamento

### Sintaxe
```advpl
Modelo3(cTitulo, cAlias1, cAlias2, aMyEncho, cLinOk, cTudoOk, nOpcE, nOpcG,
        cFs2, aMyEncho, cLinOk, cTudoOk, nOpcE, nOpcG, cFieldOk, lVirtual, nLinhas, aAltEnchoice)
```

### Parâmetros principais
| Parâmetro | Descrição |
|-----------|-----------|
| `cTitulo`  | Título da janela |
| `cAlias1`  | Alias do cabeçalho (ex.: "SC5") |
| `cAlias2`  | Alias dos itens (ex.: "SC6") |
| `aMyEncho` | Array de campos do Enchoice (cabeçalho visual) |
| `cLinOk`   | Validação por linha de item |
| `cTudoOk`  | Validação na confirmação total |
| `nOpcE`    | Modo da Enchoice: 3=inclui / 4=altera / 5=exclui |
| `nOpcG`    | Modo da GetDados: 3=inclui / 4=altera |

### Template simplificado
```advpl
#Include "Protheus.ch"

User Function MeuMod3(cAlias, nReg, nOpc)
    Local lRet := .F.

    Private cTitulo  := cCadastro
    Private cLinOk   := "AllwaysTrue()"
    Private cAllOk   := "U_Mod3TudOk()"
    Private aHeader  := {}
    Private aCOLS    := {}

    // Montar aHeader dos itens a partir do SX3
    dbSelectArea("SX3")
    dbSetOrder(1)
    MsSeek("SC6")
    While !EOF() .And. X3_ARQUIVO == "SC6"
        If X3Uso(X3_USADO) .And. cNivel >= X3_NIVEL
            AADD(aHeader, {TRIM(X3Titulo()), X3_CAMPO, X3_PICTURE,;
                           X3_TAMANHO, X3_DECIMAL, X3_VALID,;
                           X3_USADO, X3_TIPO, X3_ARQUIVO, X3_CONTEXT})
        EndIf
        dbSkip()
    End

    AADD(aCOLS, Array(Len(aHeader) + 1))

    lRet := Modelo3(cTitulo, "SC5", "SC6", , cLinOk, cAllOk, nOpc, nOpc)

    If lRet
        // Lógica de gravação customizada
    Else
        RollBackSX8()
    EndIf
Return

User Function Mod3TudOk()
    // Validação geral antes de confirmar
Return .T.
```
