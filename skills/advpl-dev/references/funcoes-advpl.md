# Referência de Funções ADVPL / Protheus

> Funções extraídas da apostila oficial Microsiga "Programação em ADVPL".  
> Organizado por categoria. Sintaxe, parâmetros e exemplos práticos.

---

## Índice

1. [Arrays](#arrays)
2. [Arquivos e Banco de Dados](#arquivos)
3. [Cadastros e Telas](#cadastros)
4. [Conversão de Tipos](#conversao)
5. [Data e Hora](#data)
6. [Impressão e Relatórios](#impressao)
7. [Mensagens e Interface](#mensagens)
8. [Numéricos e Validação](#numericos)
9. [Processamento e Controle](#processamento)
10. [Strings](#strings)
11. [SX e Dicionário](#sx)

---

## Arrays {#arrays}

### AADD()
Adiciona elemento ao final de um array.
```advpl
AADD(aArray, xValor) --> aArray
// Exemplo:
AADD(aFone, {"SP", "11"})
```

### ASCAN()
Busca elemento em array via bloco de código. Retorna posição ou 0.
```advpl
ASCAN(aArray, bBloco) --> nPos
nP := ASCAN(aFone, {|x| x[1] == "SP"})
```

### AEVAL()
Executa bloco para cada elemento do array.
```advpl
AEVAL(aArray, bBloco)
AEVAL(aNames, {|x| MsgAlert(x)})
```

---

## Arquivos e Banco de Dados {#arquivos}

### AbreExcl
Abre arquivo em modo exclusivo.
```advpl
AbreExcl(cAlias, cArq, cIndice, lTeste)
```

### ALIAS()
Retorna o alias da área de trabalho atual ou de uma área especificada.
```advpl
ALIAS([nAreaTrabalho]) --> cAlias
cAlias := ALIAS()          // área corrente
cAlias := ALIAS(5)         // área 5
```

### ChkFile
Abre arquivo verificando existência e índices; cria índices se necessário.
```advpl
ChkFile(cAlias, lExcl, newAlias) --> lRet
// lExcl: .T. = exclusivo, .F. = compartilhado
If !ChkFile("SA1", .T.)
    MsgAlert("Arquivo em uso!")
EndIf
```

### Close
Fecha (desativa) uma janela Dialog.
```advpl
Close(cVar)
@ 70,158 BmpButton TYPE 02 ACTION Close(oDlg)
```

### CloseOpen
Fecha lista de arquivos e abre outra lista.
```advpl
CloseOpen(aFecha, aAbre) --> lRet
aFecha := {"SA1", "SA2"}
aAbre  := {"SG1"}
If CloseOpen(aFecha, aAbre)
    // processamento
EndIf
```

### ClosesFile
Fecha todos os arquivos exceto SXs, SM2 e SM4 (e os que você proteger).
```advpl
ClosesFile(cAlias) --> lRet
ClosesFile("SA1/SA2/SA3")   // mantém SA1,SA2,SA3 abertos
```

### ConfirmSX8 / RollBackSX8
Confirma ou descarta número reservado pelo semáforo.
```advpl
cNum := GetSX8Num("SC5")
// ... se confirmar:
ConfirmSX8()
// ... se cancelar:
RollBackSX8()
```

### CriaTrab
Cria arquivo de trabalho temporário.
```advpl
CriaTrab(aArray, lDbf) --> cNomeArq
// lDbf: .T. cria DBF, .F. só fornece nome
aStru := {{"COD","C",6,0}, {"VALOR","N",14,2}}
cArq := CriaTrab(aStru, .T.)
USE &cArq ALIAS TRB NEW
```

### FOUND()
Retorna .T. se o último dbSeek encontrou o registro.
```advpl
dbSeek(xFilial("SA1") + cCod)
If FOUND()
    // registro encontrado
EndIf
```

### FCOUNT()
Retorna número de campos da área de trabalho corrente.
```advpl
nCampos := FCOUNT()
```

### GetArea() / RestArea()
Salva e restaura o estado completo da área de trabalho (alias, ordem, posição).
```advpl
aArea := GetArea()
// ... processamento em outras tabelas
RestArea(aArea)
```

### INDEXORD()
Retorna o número do índice ativo.
```advpl
nOrdem := INDEXORD()
```

### OpenFile / CloseFile
Abre / fecha arquivos do sistema.
```advpl
OpenFile(cEmpresa)
```

### Posicione
Posiciona em outra tabela e retorna valor de campo, sem alterar área corrente.
```advpl
Posicione(cAlias, nOrdem, cChave, cCampo) --> xValor
cNome := Posicione("SA1", 1, xFilial("SA1") + cCodCli + cLoja, "A1_NOME")
```

### ProxReg
Avança para o próximo registro válido (não deletado, mesma filial).
```advpl
ProxReg()
```

### RECNO()
Retorna o número do registro corrente.
```advpl
nRec := RECNO()
```

### RecLock / MsUnLock
Trava registro para gravação e libera.
```advpl
RecLock(cAlias, lNovo)  // .T. = novo, .F. = altera existente
    FieldPut(FieldPos("A1_NOME"), "Novo Nome")
MsUnLock()
```

### RetIndex
Retorna a expressão do índice ativo.
```advpl
cExpr := RetIndex()
```

### SET FILTER
Define filtro na área de trabalho corrente.
```advpl
SET FILTER TO X5_TABELA == "12" .And. Alltrim(X5_CHAVE) $ "SP/RJ/MG/ES"
SET FILTER TO            // limpa filtro
```

---

## Cadastros e Telas {#cadastros}

### AxCadastro
Browse padrão Microsiga com operações fixas (pesquisar/visualizar/incluir/alterar/excluir).
```advpl
AxCadastro(cAlias, cTitulo, cDel, cOk)
AxCadastro("SB1", "Produtos", "U_VldExclu()", ".T.")
// cDel: função de validação de exclusão
// cOk:  função de validação geral
```

### MBrowse
Browse configurável: até 10 botões, legendas por cor, filtros.
```advpl
mBrowse(nT, nL, nB, nR, cAlias, aFixe, cCpo, nPosI, cFun, nDefault, aColors, cTopFun, cBotFun)

// Mínimo necessário:
Private cCadastro := "Título"
Private aRotina   := {{"Pesquisar","AxPesqui",0,1}, {"Incluir","AxInclui",0,3}}
mBrowse(6, 1, 22, 75, "SB1")

// Com legenda:
mBrowse(6, 1, 22, 75, "SB1", , "B1_PRV1 == 0")  // vermelho quando vazio

// Com array de cores:
aCores := {{"B1_PRV1 == 0","BR_VERMELHO"}, {"B1_PRV1 > 0","BR_VERDE"}}
mBrowse(6, 1, 22, 75, "SB1", , , , , 6, aCores)
```

### MarkBrowse
Browse com marcação múltipla de registros.
```advpl
MarkBrowse(nT, nL, nB, nR, cAlias, cCampoMarca, ...)
```

### Modelo2
Tela com cabeçalho + grid (1 arquivo). Ideal para cadastros com linhas (ex.: orçamento).
```advpl
lRet := Modelo2(cTitulo, aC, aR, aCGD, nOpc, cLinOk, cTudoOk, aGetsGD, bF4, cIniCpos, nMax)
// aC:     array de campos do cabeçalho {cVarMem, {lin,col}, cTitulo, cPicture, cValid, cF3, lEdit}
// aR:     array de campos do rodapé (mesmo formato)
// aCGD:   coordenadas da getdados {nTop, nLeft, nBottom, nRight}
// nOpc:   3=inclui, 4=altera, 5=exclui, 6=altera sem incluir linhas
// cLinOk: validação por linha
// cTudoOk: validação na confirmação
// → Ver references/modelo2-modelo3.md para template completo
```

### Modelo3
Tela cabeçalho + itens em dois arquivos (ex.: pedido de venda).
```advpl
lRet := Modelo3(cTitulo, cAlias1, cAlias2, aMyEncho, cLinOk, cTudoOk, nOpcE, nOpcG, ...)
// → Ver references/modelo2-modelo3.md para template completo
```

### RegToMemory
Carrega registro para variáveis de memória M->.
```advpl
RegToMemory(cAlias, lNew)
```

### SetDlg
Define objeto da janela para ativação condicional.
```advpl
SetDlg(oDlg, cTitle)
```

### MontaF3
Monta consulta padrão (F3) para campo.
```advpl
MontaF3(cAlias, cOrdem, cExpr, cDescr, aFields)
```

---

## Conversão de Tipos {#conversao}

### CTOD()
String → Data.
```advpl
dVenc := CTOD("31/12/2025")
dVazio := CTOD(" / / ")   // data vazia
```

### DTOC()
Data → String no formato atual.
```advpl
cData := DTOC(DATE())   // "10/06/2026"
```

### DTOS()
Data → String aaaammdd (ideal para índices e concatenações).
```advpl
cIdx := DTOS(dVenc)     // "20251231"
```

### STOD()
String aaaammdd → Data.
```advpl
dData := STOD("20251231")
```

### CVALTOCHAR() / STR() / VAL()
```advpl
cStr  := CVALTOCHAR(nNumero)   // qualquer tipo → string
cStr  := STR(nVal, 10, 2)       // número → string com tamanho e decimais
nNum  := VAL("1500.00")         // string → número
```

### EMPTY()
Verifica se variável está vazia (nil, "", 0, .F., data vazia, array vazio).
```advpl
If EMPTY(cCampo)
    MsgAlert("Campo vazio!")
EndIf
```

---

## Data e Hora {#data}

### DATE()
Data do sistema.
```advpl
dHoje := DATE()
dAmanha := DATE() + 1
```

### DataValida
Verifica se data é válida para o contexto do sistema.
```advpl
DataValida(dData) --> lValido
```

### MesExtenso
Retorna o mês por extenso.
```advpl
cMes := MesExtenso(dData)   // "Junho"
```

---

## Impressão e Relatórios {#impressao}

### Cabec
Imprime cabeçalho padrão Protheus. Retorna última linha impressa.
```advpl
nLin := Cabec(cTitulo, cCabec1, cCabec2, cNomeProg, cTamanho, nTipo)
// cTamanho: "P"=80col / "M"=132col / "G"=220col
// nTipo: 15=condensado / 18=normal
```

### SetPrint
Exibe tela de configuração de impressora. Retorna nome do relatório.
```advpl
wnrel := SetPrint(cAlias, cNome, cPerg, @cTitulo, cDesc1, cDesc2, cDesc3, lDic, aOrd, ...)
```

### SetDefault
Aplica configurações escolhidas na tela SetPrint.
```advpl
SetDefault(aReturn, cAlias)
```

### Pergunte
Exibe tela de parâmetros definidos no SX1.
```advpl
Pergunte(cPerg, lRead)
// lRead: .F. = entrada de dados, .T. = só leitura
```

### PutSx1
Define um parâmetro no SX1 dinamicamente.
```advpl
PutSx1(cPerg, "01", "Do Produto:", "", "", "mv_ch1", "C", 15, 0, 0, "G", "", "", "", "", "mv_par01")
```

### SetRegua / IncRegua / IndRegua
Controla barra de progresso.
```advpl
SetRegua(nTotal)    // define total
IncRegua()          // incrementa 1
IndRegua(nValor)    // define valor absoluto
```

### RptStatus
Exibe janela de status durante processamento de relatório.
```advpl
RptStatus({|lEnd| MinhaFuncaoImpressao(@lEnd)}, cTitulo, cMsg, lSemPrint)
```

### OurSpool
Envia relatório para spool de impressão.
```advpl
If aReturn[5] == 1
    SET PRINTER TO
    OurSpool(wnrel)
EndIf
```

### AvalImp
Configura impressora via string de controle (relatórios sem Cabec).
```advpl
@ 00,00 PSay AvalImp(132)
```

### ImpCadast
Imprime cadastro padrão.
```advpl
ImpCadast(cAlias)
```

---

## Mensagens e Interface {#mensagens}

### MsgAlert
Caixa de alerta simples (OK).
```advpl
MsgAlert(cMsg)
MsgAlert("Produto não encontrado!", "Atenção")
```

### MsgInfo
Caixa de informação.
```advpl
MsgInfo(cMsg, cTitulo)
```

### MsgYesNo
Pergunta Sim/Não. Retorna .T. para Sim.
```advpl
If MsgYesNo("Confirma exclusão?", "Atenção")
    // excluir
EndIf
```

### MsgBox
Caixa com opções "OK" e opcionalmente "YESNO".
```advpl
nResp := MsgBox("Deseja excluir?", "Confirme", "YESNO")
// "OK" retorna 1; "YESNO": 1=Yes, 2=No
```

### Alert
Caixa com array de opções. Retorna número da opção escolhida.
```advpl
nOpc := Alert("O que deseja fazer?", {"Continuar","Cancelar","Ajuda"})
```

### Aviso
Janela com título, mensagem e opções.
```advpl
nResp := Aviso(cTitulo, cMensagem, aOpcoes)
```

### Help
Exibe help contextual de um campo.
```advpl
Help("", 1, "CAMPO_HELP")
```

---

## Numéricos e Validação {#numericos}

### Aleatorio
Retorna número aleatório entre nMin e nMax.
```advpl
nNum := Aleatorio(nMin, nMax)
```

### CGC
Valida CGC/CNPJ. Retorna .T. se válido.
```advpl
@10,16 GET cCGC Picture "@R 99.999.999/9999-99" Valid CGC(cCGC)
```

### Contar
Conta registros de acordo com condição.
```advpl
nQtd := Contar("SC1", "C1_DATPRF < dDataBase")
```

### ExistChav
Verifica se chave existe. Retorna .T. se encontrar.
```advpl
ExistChav(cAlias, cExpr, nRec) --> lExiste
If ExistChav("SA1", xFilial("SA1") + cCod + cLoja, 0)
    MsgAlert("Código já cadastrado!")
EndIf
```

### ExistCpo
Verifica se valor existe em campo de outra tabela.
```advpl
ExistCpo(cAlias, cCampo, cValor) --> lExiste
```

### NaoVazio / Obrigatorio
Valida campo obrigatório. Retorna .T. se preenchido.
```advpl
NaoVazio()    // valida GET corrente
Obrigatorio() // mesmo comportamento
```

### Negativo / Positivo
Valida se valor é negativo / positivo. Retorna .T.
```advpl
Negativo() ; Positivo()
```

### Pertence
Valida se valor pertence a lista. Retorna .T.
```advpl
Pertence("01/02/10")   // aceita "01", "02" ou "10"
```

### Somar
Soma campo de arquivo com filtro.
```advpl
nTotal := Somar("SD1", "D1_VALOR", "D1_PEDIDO == '" + cPed + "'")
```

### Texto
Valida que string não começa com espaço. Retorna .T.
```advpl
Texto()    // usada em Valid no SX3
```

### Vazio
Retorna .T. se valor está vazio (inverso de NaoVazio).
```advpl
Vazio()
```

---

## Processamento e Controle {#processamento}

### Execblock
Executa User Function compilada no RPO pelo nome (string).
```advpl
ExecBlock("MINHA_FUNC")
// equivale a: U_MINHA_FUNC()
```

### EVAL()
Executa bloco de código.
```advpl
nRes := EVAL(bBloco, param1, param2)
```

### Processar / Processa
Exibe janela de processamento com barra de progresso.
```advpl
Processar({|| MinhaFuncao()}, "Processando...", "Aguarde")
Processa({|| MinhaFuncao()}, "Título", "Mensagem")
```

### ProcRegua / IncProc
Controla progresso interno de processamento.
```advpl
ProcRegua(nTotal)
IncProc()
```

### GetSX8Num / ConfirmSX8 / RollBackSX8
Semáforo: reservar, confirmar ou cancelar numeração automática.
```advpl
cNum := GetSX8Num("SC5")       // reserva
// ...
ConfirmSX8()                    // confirma
// ou
RollBackSX8()                   // cancela
```

### GetSxeNum / ConfirmSxe / RollBackSxe
Variação do semáforo com campo específico.
```advpl
cNum := GetSxeNum("SZ4", "Z4_NUMERO")
ConfirmSxe()
RollBackSxe()
```

### Ms_Flush
Força gravação no banco de dados.
```advpl
MS_Flush()
```

### MsUnLock
Libera travamento de registro (equivale a dbUnLock + dbCommit).
```advpl
MsUnLock()
```

### PswAdmin
Verifica se usuário atual é administrador. Retorna .T.
```advpl
If PswAdmin()
    // acesso irrestrito
EndIf
```

---

## Strings {#strings}

### AllTrim / LTrim / RTrim
Remove espaços.
```advpl
cLimpo := ALLTRIM(cTexto)
cLimpo := LTRIM(cTexto)   // só esquerda
cLimpo := RTRIM(cTexto)   // só direita
```

### SUBSTR()
Extrai substring.
```advpl
cParte := SUBSTR(cString, nInicio, nTamanho)
cParte := SUBSTR("ABCDEF", 2, 3)   // "BCD"
```

### LEN()
Tamanho da string ou array.
```advpl
nTam := LEN(cString)
nQtd := LEN(aArray)
```

### LetterOrNum
Valida se string contém apenas letras e números.
```advpl
LetterOrNum(cStr) --> lValido
```

### Extenso
Valor numérico por extenso.
```advpl
cExt := Extenso(nValor)   // "Um mil e quinhentos reais"
```

### RetASC
Retorna código ASCII do caractere.
```advpl
nCod := RetASC(cChar)
```

### PesqPict / PesqPictQt
Aplica picture em valor.
```advpl
cFormatado := PesqPict(cCampo, xValor)
```

---

## SX e Dicionário {#sx}

### CriaVar
Cria variável com inicializador padrão do SX3.
```advpl
xVar := CriaVar(cCampo, lIniPad, cLado)
cNumNota := CriaVar("F2_DOC")
// lIniPad: .T. considera inicializador padrão
// cLado: "C"=center / "L"=left / "R"=right
```

### TamSX3
Retorna array com tamanho, decimal e picture do campo.
```advpl
aInfo := TamSx3(cCampo)
// aInfo[1]=tamanho, aInfo[2]=decimal, aInfo[3]=picture
```

### X3Picture
Retorna a picture do campo no SX3.
```advpl
cPict := X3Picture(cCampo)
```

### X3Descri / X3Titulo
Retorna descrição ou título do campo no idioma ativo.
```advpl
cDesc  := X3Descri(cCampo)
cTitulo := X3Titulo(cCampo)
```

### X3USO
Verifica se campo deve ser usado para o módulo/usuário ativo.
```advpl
If X3Uso(X3_USADO) .And. cNivel >= X3_NIVEL
    // incluir campo
EndIf
```

### XFilial
Retorna a filial formatada para a tabela especificada.
```advpl
xFilial("SA1")   // Ex.: "01" ou "  " dependendo do tamanho no SX3
```

### GetMv
Lê valor de parâmetro do SX6.
```advpl
dLimite := GetMv("MV_DATAFIN")
nPerc   := GetMv("MV_PERCDES")
```

### Tabela
Retorna descrição de item de tabela do SX5.
```advpl
cDesc := Tabela(cTabela, cChave)
cDesc := Tabela("12", "SP")   // "São Paulo"
```

### ExistIni
Verifica se parâmetro SX6 existe.
```advpl
If ExistIni("MV_PARAM")
    // parâmetro existe
EndIf
```

### Formula
Executa fórmula do SM4 pelo código.
```advpl
nResultado := Formula(cCodigoFormula)
```
