# Medidas DAX

Todas as medidas ficam na tabela `Producao`, organizadas em pastas. Este arquivo foi gerado a partir do modelo do painel v2 (`painel_v2_analise.SemanticModel`).

## 1 Base

### Prêmio

Soma do valor de prêmio dos produtos (assistências e seguros) vendidos.

```dax
Prêmio = SUM ( Producao[ValorPremio] )
```

### Qtd Vendas

Quantidade de produtos vendidos (linhas da base de produção).

```dax
Qtd Vendas = COUNTROWS ( Producao )
```

### Qtd Financiamentos

Quantidade de financiamentos de veículos realizados.

```dax
Qtd Financiamentos = COUNTROWS ( Financiamentos )
```

### Última Data

```dax
Última Data = CALCULATE ( MAX ( Producao[Emissao] ), ALL ( Producao ) )
```

## 2 Ticket

### Ticket Médio

Prêmio médio por produto vendido: Prêmio ÷ Qtd Vendas.

```dax
Ticket Médio = DIVIDE ( [Prêmio], [Qtd Vendas] )
```

### Prêmio por Financiamento

```dax
Prêmio por Financiamento = DIVIDE ( [Prêmio], [Qtd Financiamentos] )
```

## 3 Comissão

### Comissão Agentes

Comissão paga aos agentes: soma de prêmio × taxa de comissão do produto.

```dax
Comissão Agentes = SUMX ( Producao, Producao[ValorPremio] * RELATED ( Produtos[TaxaComissaoAgente] ) )
```

### % Comissão s/ Prêmio

```dax
% Comissão s/ Prêmio = DIVIDE ( [Comissão Agentes], [Prêmio] )
```

## 4 Penetração

### Penetração Grupo

Produtos vendidos do grupo ÷ financiamentos. O denominador não é filtrado por produto, pois Financiamentos não se relaciona com Produtos.

```dax
Penetração Grupo = DIVIDE ( [Qtd Vendas], [Qtd Financiamentos] )
```

### Penetração Total (prod. por fin.)

Média de produtos vendidos por financiamento.

```dax
Penetração Total (prod. por fin.) = DIVIDE ( [Qtd Vendas], [Qtd Financiamentos] )
```

## 5 Ano anterior

### Prêmio LY

Prêmio no mesmo período do ano anterior. Fica em branco quando a base não tem o ano anterior (ex.: 2023).

```dax
Prêmio LY =
VAR _Ult = [Última Data]
VAR _Ini = MIN ( Datas[Datas] )
VAR _Fim = MIN ( MAX ( Datas[Datas] ), _Ult )
VAR _PrimeiraData = CALCULATE ( MIN ( Datas[Datas] ), ALL ( Datas ) )
RETURN
    IF (
        EDATE ( _Ini, -12 ) < _PrimeiraData,
        BLANK (),  -- não existe ano anterior completo na base
    CALCULATE (
        [Prêmio],
        REMOVEFILTERS ( Datas ),
        DATESBETWEEN ( Datas[Datas], EDATE ( _Ini, -12 ), EDATE ( _Fim, -12 ) )
    )
    )
```

### Comissão LY

```dax
Comissão LY =
VAR _Ult = [Última Data]
VAR _Ini = MIN ( Datas[Datas] )
VAR _Fim = MIN ( MAX ( Datas[Datas] ), _Ult )
VAR _PrimeiraData = CALCULATE ( MIN ( Datas[Datas] ), ALL ( Datas ) )
RETURN
    IF (
        EDATE ( _Ini, -12 ) < _PrimeiraData,
        BLANK (),  -- não existe ano anterior completo na base
    CALCULATE (
        [Comissão Agentes],
        REMOVEFILTERS ( Datas ),
        DATESBETWEEN ( Datas[Datas], EDATE ( _Ini, -12 ), EDATE ( _Fim, -12 ) )
    )
    )
```

### Qtd Vendas LY

```dax
Qtd Vendas LY =
VAR _Ult = [Última Data]
VAR _Ini = MIN ( Datas[Datas] )
VAR _Fim = MIN ( MAX ( Datas[Datas] ), _Ult )
VAR _PrimeiraData = CALCULATE ( MIN ( Datas[Datas] ), ALL ( Datas ) )
RETURN
    IF (
        EDATE ( _Ini, -12 ) < _PrimeiraData,
        BLANK (),  -- não existe ano anterior completo na base
    CALCULATE (
        [Qtd Vendas],
        REMOVEFILTERS ( Datas ),
        DATESBETWEEN ( Datas[Datas], EDATE ( _Ini, -12 ), EDATE ( _Fim, -12 ) )
    )
    )
```

### Qtd Financiamentos LY

```dax
Qtd Financiamentos LY =
VAR _Ult = [Última Data]
VAR _Ini = MIN ( Datas[Datas] )
VAR _Fim = MIN ( MAX ( Datas[Datas] ), _Ult )
VAR _PrimeiraData = CALCULATE ( MIN ( Datas[Datas] ), ALL ( Datas ) )
RETURN
    IF (
        EDATE ( _Ini, -12 ) < _PrimeiraData,
        BLANK (),  -- não existe ano anterior completo na base
    CALCULATE (
        [Qtd Financiamentos],
        REMOVEFILTERS ( Datas ),
        DATESBETWEEN ( Datas[Datas], EDATE ( _Ini, -12 ), EDATE ( _Fim, -12 ) )
    )
    )
```

### Ticket LY

```dax
Ticket LY = DIVIDE ( [Prêmio LY], [Qtd Vendas LY] )
```

### Penetração LY

```dax
Penetração LY = DIVIDE ( [Qtd Vendas LY], [Qtd Financiamentos LY] )
```

## 6 Variação

### Δ Prêmio %

Variação percentual do prêmio contra o mesmo período do ano anterior.

```dax
Δ Prêmio % = DIVIDE ( [Prêmio] - [Prêmio LY], [Prêmio LY] )
```

### Δ Prêmio Texto

```dax
Δ Prêmio Texto =
VAR _d = [Δ Prêmio %]
RETURN IF ( ISBLANK ( _d ), "Sem ano anterior para comparar", IF ( _d >= 0, "▲ +", "▼ −" ) & FORMAT ( ABS ( _d ), "0.0%" ) & "  vs. ano anterior" )
```

### Δ Comissão %

```dax
Δ Comissão % = DIVIDE ( [Comissão Agentes] - [Comissão LY], [Comissão LY] )
```

### Δ Comissão Texto

```dax
Δ Comissão Texto =
VAR _d = [Δ Comissão %]
RETURN IF ( ISBLANK ( _d ), "Sem ano anterior para comparar", IF ( _d >= 0, "▲ +", "▼ −" ) & FORMAT ( ABS ( _d ), "0.0%" ) & "  vs. ano anterior" )
```

### Δ Ticket %

```dax
Δ Ticket % = DIVIDE ( [Ticket Médio] - [Ticket LY], [Ticket LY] )
```

### Δ Ticket Texto

```dax
Δ Ticket Texto =
VAR _d = [Δ Ticket %]
RETURN IF ( ISBLANK ( _d ), "Sem ano anterior para comparar", IF ( _d >= 0, "▲ +", "▼ −" ) & FORMAT ( ABS ( _d ), "0.0%" ) & "  vs. ano anterior" )
```

### Δ Financiamentos %

```dax
Δ Financiamentos % = DIVIDE ( [Qtd Financiamentos] - [Qtd Financiamentos LY], [Qtd Financiamentos LY] )
```

### Δ Financiamentos Texto

```dax
Δ Financiamentos Texto =
VAR _d = [Δ Financiamentos %]
RETURN IF ( ISBLANK ( _d ), "Sem ano anterior para comparar", IF ( _d >= 0, "▲ +", "▼ −" ) & FORMAT ( ABS ( _d ), "0.0%" ) & "  vs. ano anterior" )
```

### Δ Vendas %

```dax
Δ Vendas % = DIVIDE ( [Qtd Vendas] - [Qtd Vendas LY], [Qtd Vendas LY] )
```

### Δ Vendas Texto

```dax
Δ Vendas Texto =
VAR _d = [Δ Vendas %]
RETURN IF ( ISBLANK ( _d ), "Sem ano anterior para comparar", IF ( _d >= 0, "▲ +", "▼ −" ) & FORMAT ( ABS ( _d ), "0.0%" ) & "  vs. ano anterior" )
```

### Cor Δ Prêmio

```dax
Cor Δ Prêmio = VAR _d = [Δ Prêmio %] RETURN IF ( ISBLANK ( _d ), "#46556E", IF ( _d >= 0, "#17653F", "#A3271F" ) )
```

### Cor Δ Comissão

```dax
Cor Δ Comissão = VAR _d = [Δ Comissão %] RETURN IF ( ISBLANK ( _d ), "#46556E", IF ( _d >= 0, "#17653F", "#A3271F" ) )
```

### Cor Δ Ticket

```dax
Cor Δ Ticket = VAR _d = [Δ Ticket %] RETURN IF ( ISBLANK ( _d ), "#46556E", IF ( _d >= 0, "#17653F", "#A3271F" ) )
```

### Cor Δ Financiamentos

```dax
Cor Δ Financiamentos = VAR _d = [Δ Financiamentos %] RETURN IF ( ISBLANK ( _d ), "#46556E", IF ( _d >= 0, "#17653F", "#A3271F" ) )
```

### Cor Δ Vendas

```dax
Cor Δ Vendas = VAR _d = [Δ Vendas %] RETURN IF ( ISBLANK ( _d ), "#46556E", IF ( _d >= 0, "#17653F", "#A3271F" ) )
```

## 7 Ranking

### Ranking Prêmio

Posição do agente no ranking de prêmio, considerando os filtros aplicados.

```dax
Ranking Prêmio = RANKX ( ALLSELECTED ( Agentes[AgenteNome] ), [Prêmio] )
```

### Cor Prod/Fin

```dax
Cor Prod/Fin = IF ( [Penetração Total (prod. por fin.)] < 3, "#A3271F", "#16263F" )
```

## 8 Texto

### Subtítulo

```dax
Subtítulo = "Base até " & FORMAT ( [Última Data], "dd/mm/yyyy" ) & " · " & FORMAT ( [Qtd Financiamentos], "#,0" ) & " financiamentos"
```

## 9 Análise v2

### Δ Penetração (p.p.)

Diferença, em pontos percentuais, entre a penetração do período e a do mesmo período do ano anterior.

```dax
Δ Penetração (p.p.) =
VAR _LY = [Penetração LY]
RETURN IF ( ISBLANK ( _LY ), BLANK (), [Penetração Grupo] - _LY )
```

### Insight Crescimento

Frase que compara a variação do prêmio com a variação dos financiamentos.

```dax
Insight Crescimento =
VAR _dP = [Δ Prêmio %]
VAR _dF = [Δ Financiamentos %]
RETURN
    IF (
        ISBLANK ( _dP ),
        "Selecione 2024 ou 2025 para comparar com o mesmo período do ano anterior.",
        "O prêmio " & IF ( _dP >= 0, "cresceu ", "caiu " ) & FORMAT ( ABS ( _dP ), "0%" )
            & " enquanto os financiamentos " & IF ( _dF >= 0, "cresceram ", "caíram " ) & FORMAT ( ABS ( _dF ), "0%" )
            & IF ( _dP > _dF, ". Ou seja, cada financiamento passou a gerar mais prêmio.", "." )
    )
```

### Insight Penetração

Frase que aponta o grupo de produto com a maior alta de penetração e a evolução do ticket médio.

```dax
Insight Penetração =
VAR _t =
    ADDCOLUMNS (
        VALUES ( Produtos[Grupo Produto] ),
        "@atual", [Penetração Grupo],
        "@ly", [Penetração LY]
    )
VAR _top = TOPN ( 1, FILTER ( _t, NOT ISBLANK ( [@ly] ) ), [@atual] - [@ly], DESC )
VAR _grupo = MAXX ( _top, Produtos[Grupo Produto] )
VAR _de = MAXX ( _top, [@ly] )
VAR _para = MAXX ( _top, [@atual] )
RETURN
    IF (
        ISBLANK ( [Penetração LY] ),
        "Sem ano anterior na base para comparar a penetração.",
        "Maior avanço de penetração: " & _grupo & ", de " & FORMAT ( _de, "0%" ) & " para " & FORMAT ( _para, "0%" )
            & " dos financiamentos. Ticket médio: de R$ " & FORMAT ( [Ticket LY], "#,0" ) & " para R$ " & FORMAT ( [Ticket Médio], "#,0" ) & "."
    )
```

### Insight Oportunidade

Agentes com volume de financiamentos acima da mediana e produtos por financiamento abaixo da mediana, e o prêmio potencial se atingissem a mediana.

```dax
Insight Oportunidade =
VAR _ag =
    ADDCOLUMNS (
        VALUES ( Agentes[AgenteNome] ),
        "@fin", [Qtd Financiamentos],
        "@pf", [Penetração Total (prod. por fin.)]
    )
VAR _medFin = MEDIANX ( _ag, [@fin] )
VAR _medPf = MEDIANX ( _ag, [@pf] )
VAR _alvo = FILTER ( _ag, [@fin] >= _medFin && [@pf] < _medPf )
VAR _n = COUNTROWS ( _alvo )
VAR _nomes = CONCATENATEX ( TOPN ( 3, _alvo, [@fin], DESC ), Agentes[AgenteNome], ", ", [@fin], DESC )
VAR _ganho = SUMX ( _alvo, ( _medPf - [@pf] ) * [@fin] ) * [Ticket Médio]
RETURN
    IF (
        _n = 0,
        "Nenhum agente com alto volume e baixa venda cruzada no filtro atual.",
        _n & " agentes com muitos financiamentos vendem pouco por financiamento (ex.: " & _nomes
            & "). Na mediana de " & FORMAT ( _medPf, "0.0" ) & " produtos por financiamento, seriam +R$ "
            & FORMAT ( _ganho / 1000000, "0.0" ) & " mi em prêmio."
    )
```

### Mediana Prod/Fin

Mediana de produtos por financiamento entre os agentes (linha de referência do gráfico de dispersão).

```dax
Mediana Prod/Fin = MEDIANX ( ALLSELECTED ( Agentes[AgenteNome] ), [Penetração Total (prod. por fin.)] )
```

### Cor Agente Oportunidade

Laranja para agentes com financiamentos acima da mediana e produtos por financiamento abaixo da mediana (os mesmos da frase de oportunidade); azul para os demais.

```dax
Cor Agente Oportunidade =
VAR _ag =
    ADDCOLUMNS (
        ALLSELECTED ( Agentes[AgenteNome] ),
        "@fin", [Qtd Financiamentos],
        "@pf", [Penetração Total (prod. por fin.)]
    )
VAR _medFin = MEDIANX ( _ag, [@fin] )
VAR _medPf = MEDIANX ( _ag, [@pf] )
RETURN
    IF (
        [Qtd Financiamentos] >= _medFin && [Penetração Total (prod. por fin.)] < _medPf,
        "#E07A1F",
        "#1F4E8C"
    )
```
