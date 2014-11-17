# 1: Data Site x Raw Data

We are checking data from the SECEX Website using the aggregate by month and year.

To get data from site, do:

* http://aliceweb.mdic.gov.br
* Go to: "Consultas" and fill the form like above
 * Exportação 1997 - 2014 NCM 8 dígitos
 * Apenas Total Geral
* Gerar Arquivo
 * Tipo Texto
* You will receive a email containg 2 files, put the biggest file into dados/exportacao/site/dados.txt. This file has the total exports grouped by month and year.

Then run the Script:
* https://github.com/DataViva/datavivaetl/blob/master/exportacao/check/step_5_site.py

## Reports

The errors reported above are relative to a difference between the MDIC Site and Raw Data.

<pre>
Error on 1/2007 : -19232312.0
Site: 10983867609
DV2: 11003099921.0
-----------------
Error on 1/2008 : -31980967.0
Site: 13276884351
DV2: 13308865318.0
-----------------
Error on 1/2012 : -881108.0
Site: 16140344319
DV2: 16141225427.0
-----------------
Error on 2/2007 : -83518768.0
Site: 10129505211
DV2: 10213023979.0
-----------------
Error on 2/2008 : 5596954.0
Site: 12799919840
DV2: 12794322886.0
-----------------
Error on 3/2007 : 17882570.0
Site: 12888955944
DV2: 12871073374.0
-----------------
Error on 3/2008 : 3141309.0
Site: 12612774542
DV2: 12609633233.0
-----------------
Error on 3/2011 : 16.0
Site: 19285976953
DV2: 19285976937.0
-----------------
Error on 4/2007 : -29234589.0
Site: 12446172314
DV2: 12475406903.0
-----------------
Error on 4/2008 : 6519893.0
Site: 14058430155
DV2: 14051910262.0
-----------------
Error on 5/2007 : -13296496.0
Site: 13647281258
DV2: 13660577754.0
-----------------
Error on 5/2008 : -28695743.0
Site: 19303363465
DV2: 19332059208.0
-----------------
Error on 5/2012 : -881109.0
Site: 23213925742
DV2: 23214806851.0
-----------------
Error on 6/2007 : 1094040.0
Site: 13118083296
DV2: 13116989256.0
-----------------
Error on 6/2008 : -47432494.0
Site: 18593307478
DV2: 18640739972.0
-----------------
Error on 7/2007 : 52761064.0
Site: 14119547669
DV2: 14066786605.0
-----------------
Error on 7/2008 : -178102959.0
Site: 20451410348
DV2: 20629513307.0
-----------------
Error on 8/2004 : 7125604.0
Site: 9073756285
DV2: 9066630681.0
-----------------
Error on 8/2007 : 24343734.0
Site: 15100028780
DV2: 15075685046.0
-----------------
Error on 8/2008 : 17911349.0
Site: 19746866637
DV2: 19728955288.0
-----------------
Error on 8/2011 : 5600.0
Site: 26158507329
DV2: 26158501729.0
-----------------
Error on 9/2006 : 75703.0
Site: 12576856844
DV2: 12576781141.0
-----------------
Error on 9/2007 : 49851879.0
Site: 14165675118
DV2: 14115823239.0
-----------------
Error on 9/2008 : 13623513.0
Site: 20017207512
DV2: 20003583999.0
-----------------
Error on 10/2007 : 12652516.0
Site: 15767821852
DV2: 15755169336.0
-----------------
Error on 10/2008 : 51083816.0
Site: 18512307590
DV2: 18461223774.0
-----------------
Error on 11/2004 : 300000.0
Site: 8177309337
DV2: 8177009337.0
-----------------
Error on 11/2006 : 68748.0
Site: 11896874788
DV2: 11896806040.0
-----------------
Error on 11/2007 : -3560482.0
Site: 14051330343
DV2: 14054890825.0
-----------------
Error on 11/2008 : 16729366.0
Site: 14752572586
DV2: 14735843220.0
-----------------
Error on 12/2003 : 13.0
Site: 6761034545
DV2: 6761034532.0
-----------------
Error on 12/2007 : 124210795.0
Site: 14230803436
DV2: 14106592641.0
-----------------
Error on 12/2008 : 18219150.0
Site: 13817398405
DV2: 13799179255.0

</pre>

# 2: Raw Data x Data Sent

Temos uma verificação dos dados por meio deste script:

https://github.com/DataViva/datavivaetl/blob/master/exportacao/qvs/CheckDados.qvs

O que fazemos aqui é:
* 1. Escolhe um ano para verificação
* 2. Pega o Data Sent, filtrar por este ano somando o valor de exportação por Cidade
* 3. Pegamos o Raw Data do ano especificado e somamos o valor por Cidade
* 4. Fazemos uma subtração do valor de Data Sent por Raw Data, e se tiver algum caso onde o valor é diferente de 0, temos um erro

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


# 4: Dataviva x Dataviva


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

### Report DV 1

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

VALUSD

* Found 116109 Errors in checkValUSD for secex_ymb
  * 2001	1	ac010002

* Found 38225589 Errors in checkValUSD for secex_ymbp
  * 2001	1	ac	02

* Found 60994732 Errors in checkValUSD for secex_ymbpw
* Found 3334462 Errors in checkValUSD for secex_ymbw
* Found 23602 Errors in checkValUSD for secex_ymp

ECI 

* Found 1862 Errors in checkECI for secex_ymb
  *  Missing just for month=0

* Found 30718 Errors in checkECI for secex_ymw (should consider month=0 ? )
  * 2001	1	af	

DIVERSITY

* Found 233687 Errors in checkDiversity for secex_ymb
  * 2001	1	ac

* Found 172498 Errors in checkDiversity for secex_ymp
  *  2001	1	01

* Found 31056 Errors in checkDiversity for secex_ymw
  *  2001	1	af

GROWTH

* Found 110600 Errors in checkGrowth_pct for secex_ymb
  * 2006	1	ac	2

* Found 18023 Errors in checkGrowth for secex_ymw
  * 2006	1	af

* Found 98530 Errors in checkGrowth for secex_ymp
* Found 5790 Errors in checkGrowth_pct for secex_ymb
* Found 391 Errors in checkGrowth for secex_ymw
* Found 4862 Errors in checkGrowth for secex_ymp

PCI

* Found 175540 Errors in checkPCI for secex_ymp
  * 2001	1	010101

OPPORTUNITY

* Found 22269738 Errors in checkOpportunity for secex_ymbp
  * 2001	1	ac	021101

DISTANCE

* Found 9158527 Errors in checkDistance for secex_ymbp
  * 2001	1	ac	021101

RCA 

* Found 4375593 Errors in checkRCA for secex_ymbp
  * 2001	1	ac	09

* Found 157572 Errors in checkRCA for secex_ymp
  * 2001	1	01
