# 1: Data Responsible Site x Raw Data

We are checking using the aggregate by month and year.

To get data from site, do:

* http://aliceweb.mdic.gov.br
* Go to: "Consultas" and fill the form like above
 * Exportação 1997 - 2014 NCM 8 dígitos
 * Apenas Total Geral
* Gerar Arquivo
 * Tipo Texto
* You will receive a email containg 2 files, put the biggest file into dados/exportacao/site/dados.txt. This file has the total exports grouped by month and year.

* Necessário especificar como obter os dados do site original
* Incluir estes arquivos do site original no github
* Descrever processo check entre os dois

# 2: Raw Data x Data Sent

Temos uma verificação dos dados por meio deste script:

https://github.com/DataViva/datavivaetl/blob/master/exportacao/qvs/CheckDados.qvs

O que fazemos aqui é:
1. Escolhe um ano para verificação
2. Pega o Data Sent, filtrar por este ano somando o valor de exportação por Cidade
3. Pegamos o Raw Data do ano especificado e somamos o valor por Cidade
4. Fazemos uma subtração do valor de Data Sent por Raw Data, e se tiver algum caso onde o valor é diferente de 0, temos um erro

# 3: Data Sent  x Dataviva

*  1- Export value for all HS;
* secex_yp

*  2- Export value for all municipalities ;
* secex_yb

*  3- Export value for all Destinations;
* secex_yw

Script:
* https://github.com/DataViva/datavivaetl/blob/master/exportacao/step_4_sent.py

### Report

* Not found in CSV a value for 3824 / 3824 - Exports of value  30712322.0 in the year 2000
* Not found in CSV a value for 3825 / 3825 - Exports of value  21507457.0 in the year 2000
* Not found in CSV a value for 4113 / 4113 - Exports of value  22651.0 in the year 2000
* Not found in CSV a value for 4807 / 4807 - Exports of value  1267436.0 in the year 2000
* Not found in CSV a value for 6004 / 6004 - Exports of value  9030059.0 in the year 2000
* Not found in CSV a value for 6005 / 6005 - Exports of value  1596620.0 in the year 2000
* Not found in CSV a value for 6006 / 6006 - Exports of value  8372927.0 in the year 2000
* Not found in CSV a value for 8486 / 8486 - Exports of value  291510.0 in the year 2000
* Not found in CSV a value for 3824 / 3824 - Exports of value  28944773.0 in the year 2001
* Not found in CSV a value for 3825 / 3825 - Exports of value  25570054.0 in the year 2001
* Not found in CSV a value for 4103 / 4103 - Exports of value  780344.0 in the year 2001
* Not found in CSV a value for 4113 / 4113 - Exports of value  286797.0 in the year 2001
* Not found in CSV a value for 4807 / 4807 - Exports of value  1230293.0 in the year 2001
* Not found in CSV a value for 6004 / 6004 - Exports of value  10738001.0 in the year 2001
* Not found in CSV a value for 6005 / 6005 - Exports of value  1972384.0 in the year 2001
* Not found in CSV a value for 6006 / 6006 - Exports of value  7287101.0 in the year 2001
* Not found in CSV a value for 8486 / 8486 - Exports of value  23287.0 in the year 2001
* Not found in CSV a value for 2853 / 2853 - Exports of value  896.0 in the year 2002
* Not found in CSV a value for 4103 / 4103 - Exports of value  94885.0 in the year 2002
* Not found in CSV a value for 8486 / 8486 - Exports of value  7802.0 in the year 2002
* Not found in CSV a value for 8486 / 8486 - Exports of value  25037.0 in the year 2003
* Not found in CSV a value for 8508 / 8508 - Exports of value  4761141.0 in the year 2003
* Not found in CSV a value for 2853 / 2853 - Exports of value  294.0 in the year 2004
* Not found in CSV a value for 4103 / 4103 - Exports of value  58791.0 in the year 2004
* Not found in CSV a value for 8486 / 8486 - Exports of value  13061.0 in the year 2004
* Not found in CSV a value for 8508 / 8508 - Exports of value  4821897.0 in the year 2004
* Not found in CSV a value for 2853 / 2853 - Exports of value  82868.0 in the year 2005
* Not found in CSV a value for 8486 / 8486 - Exports of value  175803.0 in the year 2005
* Not found in CSV a value for 8508 / 8508 - Exports of value  6202294.0 in the year 2005
* Not found in CSV a value for 2853 / 2853 - Exports of value  266.0 in the year 2006
* Not found in CSV a value for 8486 / 8486 - Exports of value  139719.0 in the year 2006
* Not found in CSV a value for 8508 / 8508 - Exports of value  6266581.0 in the year 2006
* Not found in CSV a value for 9501 / 9501 - Exports of value  108982.0 in the year 2007
* Not found in CSV a value for 9502 / 9502 - Exports of value  25706.0 in the year 2007


## 4: Dataviva x Dataviva


## Aggs

* bra_id : 2,4,7,8 : We cant check len 2 with others.. just check 4 with 8. To compare 7 with 4,8 necessary to use table attrs_bra_pr
* hs_id: 2,4,6
* wld_id: 2, 5

Script:
* https://github.com/DataViva/datavivaetl/blob/master/exportacao/step_2_aggs.py

### Report

* All testes OK

Entering in checkBRA_ID
* secex_yb,secex_ybp,secex_ybw,

Entering in checkHS_ID
* secex_yp:2:4,secex_ybp:2:4,secex_ypw:2:4,secex_ybpw:2:4,
* secex_yp:4:6,secex_ybp:4:6,secex_ypw:4:6,secex_ybpw:4:6

Entering in checkWLD_ID
* secex_yw,secex_ybw,secex_ypw,secex_ybpw,

## Indicators

Here a analysis containing information about required information, aggregations and values domain, considering different aggs as bra_id, hs_id and wld_id.

### ECI
| | |
|---|---|
|table|secex_ymb|
|years|all|
|months|0|
|bra levels|2 (state), 8 (municipality)|
|value range|∞|

### HS Diversity
The HS diversity column is calculated for the ymb and ymw tables. After marginalizing over the hs_id column in the ymbp and ymwp tables, respectively, we do a count of all the products at the deepest (6 digit) level for a given year (month = 0) with export value > 0.

| | |
|---|---|
|tables|secex_ymb, secex_ymw|
|years|all|
|months|0|
|bra levels/wld levels|all|
|value range|1 &mdash; unique number of 6 digit hs_ids|

### Bra Diversity
The Bra diversity column is calculated for the ymp and ymw tables. After marginalizing over the bra_id column in the ymbp and ymbw tables, respectively, we do a count of all the municipalities (8 digit bra_ids) for a given year (month = 0) with export value > 0.

| | |
|---|---|
|tables|secex_ymp, secex_ymw|
|years|all|
|months|0|
|hs levels/wld levels|all|
|value range|1 &mdash; unique number of municipalities|

### Wld Diversity
The Bra diversity column is calculated for the ymb and ymp tables. After marginalizing over the wld_id column in the ymbw and ympw tables, respectively, we do a count of all the countries (5 digit wld_ids) for a given year (month = 0) with export value > 0.

| | |
|---|---|
|tables|secex_ymb, secex_ymp|
|years|all|
|months|0|
|bra levels/hs levels|all|
|value range|0 &mdash; unique number of countries|

### RCA
The share of exports in a region of a given product in relation to the participation of this product in the world trade.

| | |
|---|---|
|tables|secex_ymbp|
|years|all|
|months|0|
|bra level|2 (state), 8 (municipality)|
|hs level|6 (HS4)|
|export_val|> 0|
|value range|0 &mdash; ∞|

### Distance
A measure of how far the current production structure of a region is in relation to a given product, signifying the difficulty of this region to achieve a comparative advantage in this product.

| | |
|---|---|
|tables|secex_ymbp|
|years|all|
|months|0|
|bra level|2 (state), 8 (municipality)|
|hs level|6 (HS4)|
|value range|0 &mdash; 1|
|other restrictions|For the given year at least 1 location must have an export_val > 0|

### Opportunity Gain
An index that measures the increase of economic complexity that a product will give a region, meaning, the contribution of a given product to the complexity of the region economy.

| | |
|---|---|
|tables|secex_ymbp|
|years|all|
|months|0|
|bra level|2 (state), 8 (municipality)|
|hs level|6 (HS4)|
|value range|∞|
|other restrictions|Because opp_gain requires knowing the complexity (PCI) of a product, this can only exist for products that have non null PCIs|

* ECI for all exports regions and all years
  *  (-...;+...) in general, (-3;+3)
  * required when value exports > 0 and region has at least one RCA >= 1
* Diversity (HS / WLD / BRA): too for Ocupations (CBO) and ISIC
  *   >=0
  * required always
* Val_usd: for all HS
  *   >= 0 , it cant be null
* Growth's: for val_usd, number of employes, wage
  *   (-...,+...)
  * Anual: 2000 is Null, growth_val cant be null, growth_pct can be null if val_usd from last year is 0
  * 5 Anual: 2000/2003 is Null, growth_val cant be null, growth_pct can be null if val_usd from past 5 year is 0
* RCA: For all HS and all locations
  *    >=0
  * when value exports > 0  RCA must be > 0, else rca must be null
* Distance: For all HS and all locations
  *    (0;1)
  * required always when Length HS = 6, else must be Null
*  Opportunity: For all HS and all locations
  *   (-...;+...) in general, (-3;+3)
  * required always when Length HS = 6, else must be Null
*  PCI: For all HS
  *    (-...;+...) in general, (-3;+3)
  * required always when Length HS = 6, else must be Null

There is a known problem about some products that does not have PCI, so those indicators can have wrong values if it happens:
* ECI
* Opportunity


Script:
* https://github.com/DataViva/datavivaetl/blob/master/exportacao/step_3_indicators.py

### Report

Found 29200064 Errors in checkValUSD for secex_ybp
* Fill with 0

Found 7350 Errors in checkPCI for secex_yp
* Missing PCI value

Found 14483958 Errors in checkOpportunity for secex_ybp
* Missing Opportunity and most of then because of PCI missing

Found 329070 Errors in checkDistance for secex_ybp
* All cases are about world distance missing

Found 432759 Errors in checkRCA for secex_ybp
Found 1806 Errors in checkRCA for secex_yp
* All HS 6 has RCA and some are missing rca_wld
* All HS 2 and 4 are missing RCA, better to show it than make a avg o rca's (like is today)


* Found 185625 Errors in checkGrowth for secex_ybp
* Found 2231 Errors in checkECI for secex_yb
* Found 1406 Errors in checkECI for secex_yw
* Found 213013 Errors in checkGrowth for secex_ybp

### Report DV2

* Found 116109 Errors in checkValUSD for secex_ymb
* Found 38225589 Errors in checkValUSD for secex_ymbp
* Found 60994732 Errors in checkValUSD for secex_ymbpw
* Found 3334462 Errors in checkValUSD for secex_ymbw
* Found 23602 Errors in checkValUSD for secex_ymp

* Found 1862 Errors in checkECI for secex_ymb
* Found 30718 Errors in checkECI for secex_ymw

* Found 233687 Errors in checkDiversity for secex_ymb
* Found 172498 Errors in checkDiversity for secex_ymp
* Found 31056 Errors in checkDiversity for secex_ymw

* Found 110600 Errors in checkGrowth_pct for secex_ymb
* Found 18023 Errors in checkGrowth for secex_ymw
* Found 98530 Errors in checkGrowth for secex_ymp
* Found 5790 Errors in checkGrowth_pct for secex_ymb
* Found 391 Errors in checkGrowth for secex_ymw
* Found 4862 Errors in checkGrowth for secex_ymp

* Found 175540 Errors in checkPCI for secex_ymp

* Found 22269738 Errors in checkOpportunity for secex_ymbp

* Found 9158527 Errors in checkDistance for secex_ymbp

* Found 4375593 Errors in checkRCA for secex_ymbp
* Found 157572 Errors in checkRCA for secex_ymp
