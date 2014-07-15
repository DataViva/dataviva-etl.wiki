## Aggs

* bra_id : 2,4,7,8 : We cant check len 2 with others.. just check 4 with 8. To compare 7 with 4,8 necessary to use table attrs_bra_pr
* hs_id: 2,4,6
* wld_id: 2, 5

### Report

* All testes OK

## Indicators

Here a analysis containing information about required information, aggregations and values domain, considering different aggs as bra_id, hs_id and wld_id.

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

### Report

* Found 29200064 Errors in checkValUSD for secex_ybp
* Found 7350 Errors in checkPCI for secex_yp
* Found 14483958 Errors in checkOpportunity for secex_ybp
* Found 329070 Errors in checkDistance for secex_ybp
* Found 432759 Errors in checkRCA for secex_ybp
* Found 1806 Errors in checkRCA for secex_yp
* Found 185625 Errors in checkGrowth for secex_ybp
* Found 2231 Errors in checkECI for secex_yb
* Found 1406 Errors in checkECI for secex_yw
* Found 213013 Errors in checkGrowth for secex_ybp


## Check with Data Sent

*  1- Export value for all HS;
* secex_yp

2- Export value for all Regions ( municipalities / Planning Regions / Mesoregions )
* secex_yb

3- Export value for all UF, remember UF is different of Municipalities, UF producer and Municipality       Exporter;
* secex_yb

4 - Export value for Municipality/Planning Regions/Mesoregions/UF   and HS;
* secex_yb

5 - Export value for Municipality/Planning Regions/Mesoregions/UF, HS and Country;
* secex_ybpw