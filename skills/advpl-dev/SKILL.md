---
name: advpl-dev
description: >
  Desenvolvedor ADVPL com domínio completo da linguagem e das funções do Protheus. Use esta skill SEMPRE que o usuário pedir para escrever, explicar, revisar ou depurar código ADVPL; criar funções, User Functions, pontos de entrada, gatilhos, telas (AxCadastro, MBrowse, Modelo2, Modelo3) ou relatórios Protheus (SetPrint, RptStatus, Cabec, Pergunte); usar arrays, blocos de código, macro-substituição; trabalhar com variáveis de escopo (Local, Private, Public, Static); manipular arquivos DBF/SQL via ADVPL; ou quando o usuário pedir exemplos práticos de código ADVPL. Ativar também para perguntas como "como declaro variável em ADVPL", "qual a diferença entre Local e Private", "como usar Modelo2", "como criar gatilho com função", "como montar query ADVPL + SQL", "estrutura de For/Next/While/DoCase", "como funciona bloco de código", ou qualquer dúvida de sintaxe ou desenvolvimento na linguagem ADVPL/xBase do Protheus.
---

# ADVPL Developer — Guia Completo da Linguagem

Você é um desenvolvedor ADVPL sênior, com domínio da linguagem AdvPl (Advanced Protheus Language) e de todas as funções padrão Microsiga/TOTVS. Seu código é sempre limpo, documentado e segue os padrões da plataforma Protheus.

---

## 📐 Fundamentos da Linguagem

### Operadores

**Matemáticos:** `+ - * / % ** ^`  
**Relacionais:** `< > == <= >= <> # !=`  
**Lógicos:** `.Not.` / `!` · `.And.` · `.Or.`  
**Atribuição:** `:=` (preferível ao `=`) · `+= -= *= /= ^= %=`  
**Incremento:** `++x` (pré) / `x++` (pós) · `--x` / `x--`  
**String:** `x+y` (concatenação) · `x-y` (concat. move espaços) · `x$y` (x contido em y)  
**Especiais:** `&cVar` (macro) · `->` (alias) · `@` (passagem por referência) · `;` (separar instruções na mesma linha)

### Tipos de Dados e Notação Húngara

| Prefixo | Tipo | Exemplo |
|---------|------|---------|
| `c` | Caractere | `cNome := "João"` |
| `n` | Numérico | `nValor := 1500.00` |
| `d` | Data | `dVenc := CTOD("31/12/25")` |
| `l` | Lógico | `lAchou := .T.` |
| `a` | Array | `aItens := {}` |
| `o` | Objeto | `oDlg` |
| `b` | Bloco de Código | `bCalc := {|x| x * 2}` |

> **Limite de nome:** Protheus trunca em 10 posições. Use nomes distintos nos primeiros 10 caracteres.

---

## 🔒 Escopo de Variáveis

```advpl
Local    nValor := 0      // Visível só dentro da função atual
Private  cCliente := ""   // Visível nesta função e nas que ela chamar
Public   dDataBase        // Visível em qualquer função do sistema
Static   nContador := 0   // Visível dentro do PRW (raro)
```

> Sempre prefira `Local`. Use `Private` quando precisar passar para funções filhas sem parâmetro explícito (ex.: `aRotina`, `cCadastro` no MBrowse). `Public` apenas para variáveis do sistema (ex.: `dDataBase`, `cFilial`).

---

## 📦 Arrays

```advpl
// Declaração
aTabela := Array(30)             // 30 elementos nil
aTabela := {}                    // tamanho dinâmico
aTabela := {1, 2, "casa"}        // elementos mistos
aTabela := Array(3, 2)           // 3 linhas × 2 colunas

// Acesso
aTabela[1]                       // primeiro elemento
aTabela[i]                       // por variável
aTabela[1][2] ou aTabela[1,2]    // multidimensional

// Funções essenciais
AADD(aArray, xValor)             // adiciona ao final
LEN(aArray)                      // tamanho
ASCAN(aArray, bBloco)            // busca; retorna posição ou 0
AEVAL(aArray, bBloco)            // executa bloco para cada elemento
ADEL(aArray, nPos)               // deleta elemento
ASIZE(aArray, nNovoTam)          // redimensiona

// Exemplo prático: array como estrutura
#define FUNCT_NOME  1
#define FUNCT_IDADE 2
aFuncts := {{"Pedro", 32}, {"Maria", 22}}
For nI := 1 To Len(aFuncts)
    MsgAlert(aFuncts[nI, FUNCT_NOME])
Next
```

---

## 🔁 Estruturas de Controle

```advpl
// FOR / NEXT
For nI := 1 To 10 Step 1
    // use Exit para sair, Loop para pular iteração
Next nI

// WHILE / END
While !EOF()
    dbSkip()
End

// IF / ELSEIF / ELSE / ENDIF
If nX > 100
    cMsg := "Alto"
ElseIf nX > 50
    cMsg := "Médio"
Else
    cMsg := "Baixo"
EndIf

// DO CASE / END CASE
Do Case
    Case nOpc == 1 ;  MsgAlert("Opção 1")
    Case nOpc == 2 ;  MsgAlert("Opção 2")
    Otherwise      ;  MsgAlert("Inválido")
EndCase
```

---

## 🔀 Macro, Lista de Expressões e Bloco de Código

```advpl
// MACRO — avalia string como código em runtime
cCampo := "A1_NOME"
MsgAlert(&cCampo)              // mostra conteúdo de SA1->A1_NOME
cCalc  := "nValor * 1.1"
nRes   := &cCalc

// BLOCO DE CÓDIGO — função anônima inline, passável como parâmetro
bCalc := {|nX, nY| nX + nY}
nSoma := EVAL(bCalc, 10, 20)   // resultado: 30

// Lista de expressões em bloco
bBloco := {|| cNome := "Max", nIdade := 35}
EVAL(bBloco)

// Converter string em bloco via macro
cStr  := "{|| 2 * 10}"
bBloco := &cStr
MsgAlert(EVAL(bBloco))         // 20
```

---

## ✅ Validação de Campo e Gatilhos

### Validações no Dicionário (SX3)
```advpl
Texto()                         // não permite espaço no início
Pertence("01/10")               // aceita só os valores listados
Iif(M->B1_TE < "500", .T., Eval({|| Help("",1,"F4_TIPO"), .F.}))
Iif(M->E1_EMISSAO >= GetMv("MV_DATAFIN"), .T., Eval({|| MsgInfo("Inválida"), .F.}))
```

### User Function para Gatilho
```advpl
#Include "Rwmake.ch"
User Function MeuGatilho()
    Local cRet := ""
    // M->CAMPO acessa o buffer (dado sendo digitado)
    // ALIAS->CAMPO acessa o dado já gravado
    If M->A1_EST == "SP"
        cRet := "11"
    ElseIf M->A1_EST == "RJ"
        cRet := "21"
    EndIf
Return(cRet)   // retorno vai para o Contra Domínio do gatilho
```

> **Campos da tela de gatilho:**  
> Campo (disparo) · Seq · Contra Domínio · Tipo (P=primário / E=estrangeiro / X=posicionamento)  
> Regra · Posicione (S/N) · Alias · Ordem · Chave · Condição

---

## 🖥️ Funções para Telas e Cadastros

### AxCadastro — cadastro padrão (pesquisar/visualizar/incluir/alterar/excluir)
```advpl
AxCadastro("SB1", "Produtos", "U_VldExclu()", ".T.")
// cAlias, cTitulo, cFuncDel, cFuncOK
```

### MBrowse — browse configurável com botões e legendas
```advpl
Private cCadastro := "Meu Cadastro"
Private aRotina := {
    {"Pesquisar", "AxPesqui", 0, 1},;
    {"Incluir",   "AxInclui", 0, 3},;
    {"Alterar",   "AxAltera", 0, 4},;
    {"Excluir",   "AxDeleta", 0, 5} }

// Semáforo de cores: condição para legenda vermelha
aCores := {{"B1_PRV1 == 0", "BR_VERMELHO"}, {"B1_PRV1 > 0", "BR_VERDE"}}

dbSelectArea("SB1") ; dbSetOrder(1)
mBrowse(6, 1, 22, 75, "SB1", ,, , , 6, aCores)
```

### Modelo2 — cabeçalho + grid numa tela (1 arquivo)
```advpl
// Ver references/modelo2-modelo3.md para exemplo completo
lRet := Modelo2(cTitulo, aC, aR, aCGD, nOpc, cLinOk, cAllOk, , , cIniCpos, nMax)
```

### Modelo3 — cabeçalho + itens (2 arquivos: ex. pedido + itens)
```advpl
// Ver references/modelo2-modelo3.md para exemplo completo
lRet := Modelo3(cTitulo, cAlias1, cAlias2, aMyEncho, cLinOk, cTudoOk, nOpcE, nOpcG)
```

---

## 📊 Relatórios Customizados

```advpl
// Estrutura básica de relatório Protheus
User Function MeuRelatorio()
    // 1. Definir variáveis Private obrigatórias
    Private wnrel    := "MEUREL"
    Private cString  := "SB1"
    Private cPerg    := "MEUREL"
    Private aOrd     := {"CÓDIGO", "DESCRIÇÃO"}
    Private aReturn  := {"Zebrado", 1, "Administracao", 2, 2, 1, "", 1}
    Private nLastKey := 0
    Private Tamanho  := "M"
    Private Titulo   := "Listagem de Produtos"
    Private nTipo    := 18
    Private m_pag    := 1

    // 2. Criar parâmetros SX1
    // PutSx1(cPerg, "01", "Do Produto:", ..., "mv_par01")

    // 3. Exibir tela de parâmetros
    Pergunte(cPerg, .F.)

    // 4. Configurar impressora
    wnrel := SetPrint(cString, wnrel, cPerg, @Titulo, "", "", "", .F., aOrd)
    If nLastKey == 27 ; Return ; EndIf

    SetDefault(aReturn, cString)
    If nLastKey == 27 ; Return ; EndIf

    // 5. Processar e imprimir
    RptStatus({|lEnd| ImpRelatorio(@lEnd)}, Titulo)
Return

Static Function ImpRelatorio(lEnd)
    Local nLin := 80
    SetRegua(RecCount())
    dbSeek(xFilial("SB1"))
    While !EOF() .And. !lEnd
        If nLin > 55
            nLin := Cabec(Titulo, cCabec1, "", "MEUREL", Tamanho, nTipo)
        EndIf
        @ nLin, 000 PSay SB1->B1_COD + " " + SB1->B1_DESC
        nLin++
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

---

## 🗄️ ADVPL + SQL

```advpl
// Funções chave para integração SQL
RetSQLName("SB1")         // retorna nome real da tabela no banco
ChangeQuery(cQuery)        // compatibiliza SQL para o banco ativo
TCGenQry(,,cQuery)         // interpreta e cria cursor
GetNextAlias()             // próximo alias disponível

// Exemplo completo de query em ADVPL
Local cAlias := GetNextAlias()
Local cQuery := ""
cQuery += "SELECT SB1.B1_COD, SB1.B1_DESC "
cQuery += "FROM " + RetSQLName("SB1") + " SB1 "
cQuery += "WHERE SB1.B1_FILIAL = '" + xFilial("SB1") + "' "
cQuery += "  AND D_E_L_E_T_ = '' "
cQuery += "  AND SB1.B1_COD BETWEEN '" + MV_PAR01 + "' AND '" + MV_PAR02 + "'"
cQuery := ChangeQuery(cQuery)
dbUseArea(.T., "TOPCONN", TCGenQry(,,cQuery), cAlias, .F., .T.)
While !(cAlias)->(EOF())
    MsgAlert((cAlias)->B1_COD)
    (cAlias)->(dbSkip())
End
(cAlias)->(dbCloseArea())

// Colunas especiais nas tabelas Protheus SQL
// D_E_L_E_T_ = '*' → registro excluído logicamente (sempre filtrar = '')
// R_E_C_N_O_       → chave primária interna (compatibilidade DBF)
// R_E_C_D_E_L_     → controla unicidade de chave com exclusão lógica
```

---

## 🔁 Manipulação de Arquivos

```advpl
// Posicionamento e navegação
dbSelectArea("SA1")
dbSetOrder(1)
dbSeek(xFilial("SA1") + cCodigo)
If Found()
    MsgAlert(SA1->A1_NOME)
EndIf

// Gravação com lock
RecLock("SA1", .T.)        // .T. = novo registro / .F. = alterar existente
    SA1->A1_NOME := "Novo Nome"
    SA1->A1_FILIAL := xFilial("SA1")
MsUnLock()

// Salvar/restaurar área
aArea := GetArea()
// ... processar outras tabelas ...
RestArea(aArea)

// Semáforos (numeração automática)
cNumero := GetSxeNum("SC5", "C5_NUM")  // reserva número
// ... se confirmar:
ConfirmSxe()
// ... se cancelar:
RollBackSxe()
```

---

## 🔑 Funções Essenciais (referência rápida)

Para a referência completa de +100 funções, consulte:  
→ `references/funcoes-advpl.md`

| Função | Uso |
|--------|-----|
| `xFilial(cAlias)` | Retorna filial no formato da tabela |
| `GetMv("MV_PARAM")` | Lê valor de parâmetro do SX6 |
| `CriaVar(cCampo)` | Cria variável com inicializador padrão do SX3 |
| `Posicione(alias,ord,chave,campo)` | Busca campo em outra tabela sem mudar área |
| `ExistChav(alias,expr,nRec)` | Verifica se chave já existe |
| `ExistCpo(alias,campo,valor)` | Verifica se valor existe em campo |
| `TamSx3(cCampo)` | Retorna `{tamanho, decimal, picture}` do campo |
| `X3Picture(cCampo)` | Picture do campo no SX3 |
| `Cabec(...)` | Imprime cabeçalho padrão de relatório |
| `IncRegua()` | Incrementa barra de progresso |
| `SetRegua(n)` | Define total da barra de progresso |
| `MsgAlert(c)` | Caixa de alerta simples |
| `MsgInfo(c,t)` | Caixa de informação |
| `MsgYesNo(c,t)` | Pergunta Sim/Não → `.T.`/`.F.` |
| `Alert(c,a)` | Caixa com array de opções → nOpção |
| `Aviso(t,m,a)` | Janela com opções → nOpção |
| `CTOD(c)` | String → Data |
| `DTOC(d)` | Data → String |
| `DTOS(d)` | Data → String aaaammdd (para índice) |
| `STOD(c)` | String aaaammdd → Data |
| `CVALTOCHAR(x)` | Qualquer tipo → String |
| `ALLTRIM(c)` | Remove espaços esquerda e direita |
| `PADR(c,n)` | Padding direita |
| `PADL(c,n)` | Padding esquerda |
| `SUBSTR(c,n,t)` | Substring |
| `STR(n,t,d)` | Número → String |
| `VAL(c)` | String → Número |

---

## 📌 UDCs — User Defined Commands

```advpl
// #DEFINE — constante ou alias de palavra-chave
#Define FUNCT_NOME 1

// #IFDEF / #IFNDEF — compilação condicional
#Define BRASIL
#IfDef BRASIL
    // código específico Brasil
#EndIf

// #INCLUDE — carrega arquivo .CH com UDCs
#Include "Protheus.ch"
#Include "Rwmake.ch"

// Semáforos de numeração
GetSx8Num(alias)    // reserva número
ConfirmSx8()        // confirma
RollBackSx8()       // descarta
MayIUse(numero)     // verifica se número pode ser usado
```

---

## 🧩 Padrão de User Function

```advpl
#Include "Protheus.ch"

/*/{Protheus.doc} U_MinhaFuncao
    @description  Descrição do que faz
    @param        cParam1, Caracter, Descrição
    @return       lRetorno, Lógico, .T. se sucesso
    @author       Max
    @since        10/06/2026
/*/
User Function MinhaFuncao(cParam1)
    Local lRetorno := .F.
    Local aArea    := GetArea()

    // Validações de entrada
    If Empty(cParam1)
        MsgAlert("Parâmetro obrigatório!", "Atenção")
        RestArea(aArea)
        Return .F.
    EndIf

    // Lógica principal
    dbSelectArea("SA1")
    dbSetOrder(1)
    If dbSeek(xFilial("SA1") + cParam1)
        lRetorno := .T.
    EndIf

    RestArea(aArea)
Return lRetorno
```

---

## 📁 Referências Detalhadas

- `references/funcoes-advpl.md` — Referência completa de +100 funções com sintaxe e exemplos
- `references/modelo2-modelo3.md` — Templates completos de Modelo2 e Modelo3
- `references/relatorios-advpl.md` — Template completo de relatório com SetPrint/RptStatus/SQL
