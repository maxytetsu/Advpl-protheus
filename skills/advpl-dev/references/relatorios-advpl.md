# Template Completo: Relatórios ADVPL com SetPrint + RptStatus + SQL

---

## Estrutura padrão de relatório

```advpl
#Include "Protheus.ch"

/*/{Protheus.doc} U_RelProdutos
    @description  Listagem de produtos com filtros
    @author       Max
    @since        10/06/2026
/*/
User Function RelProdutos()
    // ─── Variáveis Private obrigatórias ─────────────────────────────
    Private wnrel        := "RELPROD"
    Private cString      := "SB1"
    Private cPerg        := "RELPROD"
    Private aOrd         := {"CÓDIGO", "DESCRIÇÃO", "TIPO", "GRUPO"}
    Private aReturn      := {"Zebrado", 1, "Administracao", 2, 2, 1, "", 1}
    Private nLastKey     := 0
    Private Tamanho      := "M"    // P=80, M=132, G=220
    Private Titulo       := "Listagem de Produtos"
    Private nTipo        := 18     // 15=condensado, 18=normal
    Private m_pag        := 1
    Private lAbortPrint  := .F.
    Private nLimite      := 132
    Private cNomeProg    := "RELPROD"

    Local cDesc1 := "Relatório de produtos cadastrados"
    Local cDesc2 := "Filtrado por código e tipo"
    Local cDesc3 := ""
    Local cCabec1 := "CÓDIGO          DESCRIÇÃO                    TIPO GRUPO"
    Local cCabec2 := ""

    // ─── 1. Criar parâmetros SX1 ────────────────────────────────────
    AjustaRelprodSx1()

    // ─── 2. Tela de parâmetros ──────────────────────────────────────
    Pergunte(cPerg, .F.)

    // ─── 3. Configurar impressora ───────────────────────────────────
    wnrel := SetPrint(cString, cNomeProg, cPerg, @Titulo, cDesc1, cDesc2, cDesc3,;
                      .F., aOrd, .F., Tamanho, .F., .F.)
    If nLastKey == 27
        Return
    EndIf

    SetDefault(aReturn, cString)
    If nLastKey == 27
        Return
    EndIf

    nTipo := Iif(aReturn[4] == 1, 15, 18)

    // ─── 4. Processar ───────────────────────────────────────────────
    RptStatus({|lEnd| RunRelprod(cCabec1, cCabec2, @lEnd)}, Titulo)
Return

//─────────────────────────────────────────────────────────────────────
Static Function RunRelprod(cCabec1, cCabec2, lEnd)
    Local cAliasQry  := GetNextAlias()
    Local cQuery     := ""
    Local nLin       := 80
    Local nOrdem     := aReturn[8]

    // ─── Montar SQL ─────────────────────────────────────────────────
    cQuery := "SELECT SB1.B1_COD, SB1.B1_DESC, SB1.B1_TIPO, SB1.B1_GRUPO "
    cQuery += "FROM " + RetSQLName("SB1") + " SB1 "
    cQuery += "WHERE SB1.B1_FILIAL = '" + xFilial("SB1") + "' "
    cQuery += "  AND SB1.B1_COD  BETWEEN '" + MV_PAR01 + "' AND '" + MV_PAR02 + "' "
    cQuery += "  AND SB1.B1_TIPO BETWEEN '" + MV_PAR03 + "' AND '" + MV_PAR04 + "' "
    cQuery += "  AND D_E_L_E_T_ = '' "
    cQuery += "ORDER BY "

    Do Case
        Case nOrdem == 1 ; cQuery += "SB1.B1_FILIAL, SB1.B1_COD"
        Case nOrdem == 2 ; cQuery += "SB1.B1_FILIAL, SB1.B1_DESC"
        Case nOrdem == 3 ; cQuery += "SB1.B1_FILIAL, SB1.B1_TIPO"
        Case nOrdem == 4 ; cQuery += "SB1.B1_FILIAL, SB1.B1_GRUPO"
    EndCase

    cQuery := ChangeQuery(cQuery)
    dbUseArea(.T., "TOPCONN", TCGenQry(,, cQuery), cAliasQry, .F., .T.)

    SetRegua((cAliasQry)->(RecCount()))

    // ─── Imprimir ───────────────────────────────────────────────────
    While !(cAliasQry)->(EOF()) .And. !lEnd
        If lAbortPrint
            @ 000,000 PSay "***CANCELADO PELO OPERADOR!"
            Exit
        EndIf

        If nLin > 55
            nLin := Cabec(Titulo, cCabec1, cCabec2, cNomeProg, Tamanho, nTipo)
        EndIf

        nLin++
        @ nLin,000 PSay (cAliasQry)->B1_COD + "  " +;
                        PADR((cAliasQry)->B1_DESC, 30) + "  " +;
                        (cAliasQry)->B1_TIPO + "  " +;
                        (cAliasQry)->B1_GRUPO

        (cAliasQry)->(dbSkip())
        IncRegua()
    End

    (cAliasQry)->(dbCloseArea())

    // ─── Finalizar impressão ─────────────────────────────────────────
    If aReturn[5] == 1
        dbCommitAll()
        SET PRINTER TO
        OurSpool(wnrel)
    EndIf
    MS_Flush()
Return

//─────────────────────────────────────────────────────────────────────
Static Function AjustaRelprodSx1()
    PutSx1(cPerg, "01", "Do Produto:", "", "", "mv_ch1", "C", 15, 0, 1, "G", "", "", "", "", "mv_par01")
    PutSx1(cPerg, "02", "Até Produto:", "", "", "mv_ch2", "C", 15, 0, 1, "G", "", "", "", "", "mv_par02")
    PutSx1(cPerg, "03", "Do Tipo:", "", "", "mv_ch3", "C", 2, 0, 1, "G", "", "", "", "", "mv_par03")
    PutSx1(cPerg, "04", "Até Tipo:", "", "", "mv_ch4", "C", 2, 0, 1, "G", "", "", "", "", "mv_par04")
Return .T.
```

---

## Variáveis aReturn — significado das posições

| Posição | Descrição |
|---------|-----------|
| [1] | Modo: "Zebrado" / "Simples" |
| [2] | Cópias |
| [3] | Usuário (informativo) |
| [4] | Tipo: 1=condensado / 2=normal |
| [5] | Destino: 1=impressora / 2=tela |
| [6] | Formato: 1=P / 2=M / 3=G |
| [7] | Porta (para impressão direta) |
| [8] | Ordem selecionada (1..n do aOrd) |

---

## Relatório sem SQL (DBF nativo)

```advpl
Static Function RunRelDBF(cCabec1, cCabec2, lEnd)
    Local nLin := 80

    dbSelectArea("SB1")
    dbSetOrder(1)
    dbSeek(xFilial("SB1") + MV_PAR01, .T.)

    SetRegua(RecCount())

    While !EOF() .And. !lEnd .And. SB1->B1_COD <= MV_PAR02
        If lAbortPrint
            @ 000,000 PSay "***CANCELADO"
            Exit
        EndIf

        If nLin > 55
            nLin := Cabec(Titulo, cCabec1, cCabec2, cNomeProg, Tamanho, nTipo)
        EndIf

        nLin++
        @ nLin,000 PSay SB1->B1_COD + "  " + SB1->B1_DESC

        IncRegua()
        dbSkip()
    End

    If aReturn[5] == 1
        SET PRINTER TO
        OurSpool(wnrel)
    EndIf
    MS_Flush()
Return
```
