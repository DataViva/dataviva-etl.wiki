## Aggs

* bra_id : 2,4,7,8 : We cant check len 2 with others.. just check 4 with 8. To compare 7 with 4,8 necessary to use table attrs_bra_pr
* isic_id: 2,4,6 ? 
* cbo_id: 2, 5 ?

### Report

* ?

## Indicators

Here a analysis containing information about required information, aggregations and values domain, considering different aggs as bra_id, isic_id and cbo_id.


### For Industries:

* "Occupation Diversity" and "Effective Occupation Diversity" for all ISIC, regions and all years
  *  range: >0
  *  required when value employees > 0 for each industry

* "Location Diversity" and "Effective Location Diversity" for all ISIC, regions and all years
  *  range: >0
  *  required when value employees > 0 for each location

* "Domestic RCA" for all ISIC, regions and all years
  *  range: >0
  *  required when value employees > 0 for each industry, else domestic rca must be null

* Distance: For all ISIC and all locations and all years
  *  range: (0;1)
  *  required always when Length ISIC = 4, else must be Null

* "Opportunity": For all ISIC and all locations and all years
(-...;+...) in general, (-3;+3)
  *  required always when Length ISIC = 4, else must be Null

* "Growth's": for number of employes, wage
  *  range: (-...,+...)
  *  Anual: 2000 is Null, growth_val cant be null, growth_pct can be null if number of employes or wage from last year is 0
  *  5 Anual: 2000/2003 is Null, growth_val cant be null, growth_pct can be null if number of employes or wage from past 5 year is 0



### For Occupations:

* "Industry Diversity" and "Effective Industry Diversity" for all ISIC, regions and all years
  *  range: >0
  *  required when value employees > 0 for each occupation

* "Location Diversity" and "Effective Location Diversity" for all ISIC, regions and all years
  *  range: >0
  *  required when value employees > 0 for each location

* Growth's: for number of employes, wage
  *  range: (-...,+...)
  *  Anual: 2000 is Null, growth_val cant be null, growth_pct can be null if number of employes or wage from last year is 0
  *  5 Anual: 2000/2003 is Null, growth_val cant be null, growth_pct can be null if number of employes or wage from past 5 year is 0

* "Importante" for all occupations
  *  range: (0;1)
  *  required when value employees > 0 for each industry

* "Required" for all occupations
  *  range: >0
  *  required when value employees > 0 for each industry and "Importante" >= 0.20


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



### Report

?

## Check with Data Sent

*  1- Export value for all ISIC;
* rais_yi

*  2- Export value for all municipalities ;
* rais_yb

*  3- Export value for all CBO;
* rais_yo


### Report

* CBO
  * ERROR in CBO (2012): 2011.0 / 2011 - Value in CSV 16575691 <> Value in DV 16560639 - Difference: 15052
  * ERROR in CBO (2012): 2030.0 / 2030 - Value in CSV 25705426 <> Value in DV 25118529 - Difference: 586897
  * ERROR in CBO (2012): 2111.0 / 2111 - Value in CSV 14745183 <> Value in DV 13848551 - Difference: 896632
  * ERROR in CBO (2012): 3121.0 / 3121 - Value in CSV 177678826 <> Value in DV 177675357 - Difference: 3469
