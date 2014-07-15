 	

Como padrão o inicio dos scripts fica no arquivo Main.qvs, e os demais são especificados nas etapas abaixo.

# Histórico

A estratégia para a normalização e formatação das Bases de Dados da SECEX seguiu lógica similar a do banco de dados da RAIS com a criação de um processo automatizado através de rotinas (scripts) utilizando o programa QlikView. Essas rotinas podem ser encontradas no arquivo “Bases SECEX.qvw”, localizado em “\Banco de dados\MDIC”.

O primeiro passo na normalização dos dados do SECEX foi identificar quais variáveis seriam utilizadas no projeto e se essas variáveis existiam em todos os bancos de dados. As variáveis comuns nos bancos que foram utilizadas são as seguintes: município exportador, estado produtor, valor exportado, país de destino.

O segundo passo foi identificar se a classificação de produtos, Nomenclatura Comum do MERCOSUL, (NCM) era a mesma em todos os períodos da base de dados. Percebemos que as bases apresentaram mudanças na classificação ao longo do tempo:

	De 2000 a 2001, utiliza-se NCM de 1996
	De 2002 a 2006, utiliza-se NCM de 2002.
	De 2007 a 2001, utiliza-se NCM de 2007.
	Em 2012, o NCM de 2012.

Tivemos então que homogeneizar as bases quanto às mudanças na classificação NCM. O NCM de referência foi o de 2007, sendo assim, todas as bases de dados deveriam ser transformadas para o NCM de 2007.

Sendo assim, o passo seguinte foi jogar a classificação dos bancos de 2000 e 2001 para o NCM de 2002. Isso foi feito com o arquivo “NCM_Todos_Anos.xlxs” que está localizado em “\Banco de dados\Correspondências das Classificações\HS” utilizando a planilha “1996x2002”. Em seguida utilizamos o mesmo arquivo, desta vez a planilha “2002x2007”, localizado em “\Banco de dados\Correspondências das Classificações\HS”, para deixar os bancos de 2000 e 2001 com a classificação de 2007.

Em seguida, foi a vez dos bancos de 2002 a 2006 ficarem com a mesma classificação de 2007. A priori, esperava-se que os bancos de 2002 a 2006 estivessem com a classificação NCM 2002, mas isso não ocorreu, alguns códigos NCM 1996 estavam nesses bancos. Foi preciso então corrigir esse problema. Primeiro, foi aplicado a tabela de correlação (De-Para) para jogar os códigos de NCM 1996 que existiam nesses bancos de dados para NCM 2002 utilizando a planilha “1996x2002_em_2002” do arquivo “NCM_Todos_Anos.xlxs” localizado em “\Banco de dados\Correspondências das Classificações\HS”, em seguida foi aplicado mais uma tabela de correlação, dessa vez para transformar o banco de dados como um todo para o NCM 2007.

Ocorreu o mesmo problema para os bancos de dados de 2007 a 2011, esperava-se que todos os códigos já estivessem no padrão NCM 2007, no entanto, havia códigos no padrão NCM 1996 e NCM 2002. Foi então aplicado tabelas de correlação para corrigir esses problemas. Primeiro, jogar os NCMs 1996 em NCMs 2002 utilizando a planilha “1996x2002_em_2007” do arquivo “NCM_Todos_Anos.xlxs” localizado em “\Banco de dados\Correspondências das Classificações\HS”. Em seguida foi aplicada a correlação para jogar os códigos NCM 2002 em NCM 2007, isso foi feito utilizando a planilha “2002x2007_em_2007” que está no mesmo arquivo.

Por fim o banco de dados de 2012. Esse banco apresentou o mesmo problema dos demais bancos, ou seja, continha códigos de classificações anteriores. Além disso, devíamos transformar o código NCM 2012 para NCM 2007, já que o padrão adotado era o de 2007. Com isso, foi aplicada então uma tabela de correspondência do NCM 1996 para NCM 2002 utilizando a planilha “1996x2002_em_2012” do arquivo “NCM_Todos_Anos.xlxs” localizado em “\Banco de dados\Correspondências das Classificações\HS”, em seguida foi aplicado a tabela “2002x2007_em_2012”, do mesmo arquivo, para transformar os NCM 2002 em NCM 2007. Por fim, foi a vez de transformar os NCM 2012 para NCM 2007, isso foi feito utilizando a planilha “2012x2007” que está mesmo arquivo.

Para checar se todos os anos estavam no padrão NCM 2007 utilizamos a planilha “2007” do arquivo “NCM_Todos_Anos.xlxs” localizado em “\Banco de dados\Correspondências das Classificações\HS”, que contém a classificação NCM de 2007 para conferir se todos os códigos dos bancos finais existiam nessa tabela. Foram encontrados alguns erros pontuais, e os corrigimos utilizando a tabela “erros_finais” que está no mesmo arquivo. Nos arquivos de 2000 e 2001, foram utilizados as colunas A e B dessa tabela (“erros_finais”) para corrigir os códigos NCM 1996 para NCM 2002. As colunas C e D foram utilizadas para corrigir os bancos de dados de 2002 a 2006. Por fim, as colunas E e F foram utilizadas para corrigir os bancos de dados de 2007 a 2011.


# Entrada de Dados

Os arquivos são fornecidos em formato texto com formato de registro fixo, contendo um arquivo por ano. 


O órgão responsável por estes dados é a SECEX - Secretaria de Comércio Exterior do Ministério do Desenvolvimento, Indústria e Comércio Exterior (MDIC). Os dados são fornecidos por meio de convênio que garante a informação mais desagregada, mas para este projeto é feita uma agregação.

# Extração

O processo de extração realiza apenas o corte das variáveis utilizada, o arquivo de script é:

* Extracao.qvs

Então grava o resultado na pasta abaixo, contendo o mesmo nome do arquivo original:

* \qvd\extrator\201301.txt.qvd

Os campos utilizados na extração são:

* ANO, MES, NCM, PAIS, UF, PORTO, MUNICÍPIO, UNIDADE, QUANTIDADE, KGLIQUIDO, VALORFOB

De 2000 a 2011 o formato dos arquivos são iguais, somente para os dados de 2012 o arquivo muda de formato texto com separador | .

# Transformador

A transformação não tem qualquer operação de cálculo ou filtro, consiste apenas em realizar a conversão da classificação de NCM (Nomenclatura Comum do MERCOSUL ).

Nesta etapa fazemos a conversão de todos os NCM para o NCM 2007, ou seja, quem utilizar NCM1996, NCM2002 ou NCM 2012 deve passar a ter classificação NCM 2007.

O arquivo de script desta etapa é o:
* Transformacao.qvs

## NCM

Para isso fizemos uma análise e criamos diversos arquivos de DE-PARA, ou seja, de conversão de um determinado NCM para outro.

Outro problema comum com conversão é, durante a mudança de um padrão para outro, os usuários continuam fornecendo a classificação antiga. Por exemplo, em 2002 passou de NCM 1996 para NCM 2002. Mesmo assim, nos registros de 2002, existem registros com valores de NCM 1996. Para isso criamos DE-PARA que realizam a conversão de classificações errôneas.

Os DE-PARA construídos neste processo são:

* 'NCM1996xNCM2002'
    1. Converte classificação de 1996 para 2002
* 'NCM1996xNCM2002_erros'
* 'NCM1996xNCM2002_em2002'
    1. Após identificar classificações em 2002 que não existiam no NCM2002, fizemos uma de correção
* 'NCM2002xNCM2007'
    1. Converte classificação de 2002 para 2007
* 'NCM1996xNCM2002_em2007'
    1. Em 2007 é feita uma conversão de 1996 -> 2002 , nisso este DE-PARA corrige erros encontrados neste conversão
* 'NCM2002xNCM2007_em2007'
    1. Em 2007 é feita uma conversão de 2002 -> 2007 , nisso este DE-PARA corrige erros encontrados neste conversão.
* 'NCM2002xNCM2007_erros'
    1. Realiza a correção de erros encontrados na conversão de 2002 para 2007


Por fim é feito uma unificação de todos os anos em um arquivo único, MDIC.qvd. 


# Homologação

* Map.qvs
	
* Exportar.qvs 	

# CheckDados

Neste arquivo fazemos comparações entre valores encontrados nas diversas etapas do processo.
Durante o processo temos 3 grandes marcos, são eles:
* Dados Originais
* Dados Enviado para Cálculo
* Dados do Dataviva

Fazemos então duas comparações:
* DADOS ORIGINAL x ENVIADOS
* DADOS ENVIADOS x DATAVIVA

Assim este script faz uma comparação de valores agregados encontrados nestas 3 bases. Atualmente estes scripts estão comentados e não são utilizados, mas é uma boa estratégia para conferência dos dados. 

# Envio de Dados

* i)	Year	Mês que foram realizadas as exportações
* ii)	Month	Ano que foram realizadas as exportações
* iii)	Municipality_ID	Código de identificação do município exportador
* iv)	State_ID	Código de identificação da Unidade Federativa produtora
* v)	TransactedProduct_ID_NCM	Código de identificação do produto exportado
* vi)	TransactedProduct_ID_HS	Código de identificação do produto exportado
* vii)	DestinationCoutnry_ID: 	Código de identificação do destino do produto exportado
* viii)	TransactionAmount_US$_FOB	Valor (US$) do produto exportado, por destino final


# Banco Dataviva

Os scripts que podem fazer a homologação dos dados direto no banco do dataviva estão em:
* https://github.com/DataViva/datavivaetl/tree/master/exportacao

## Tables

* secex_yb - check bra_id aggs 
* secex_ybp - check bra_id,hs_id aggs 
* secex_ybpw - check bra_id,hs_id,wld aggs 
* secex_ybw - check bra_id,wld_idd aggs 
* secex_yp - check hs_id aggs
* secex_yw - check wld_id aggs 

## Aggs

* bra_id : 2,4,7,8 : We cant check len 2 with others.. just check 4 with 8. To compare 7 with 4,8 necessary to use table attrs_bra_pr
* hs_id: 2,4,6
* wld_id: 2, 5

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

*  2- Export value for all municipalities;

*  3- Export value for all Planning Regions;

*  4- Export value for all Mesoregions;

*  5- Export value for all UF, remember UF is different of Municipalities, UF producer and Municipality       Exporter;

*  6- Export value for Municipality and HS;

*  7- Export value for all Planning Regions and HS;

*  8- Export value for all Mesoregions and HS;

*  9- Export value for UF and HS;

*  10- Export value for Municipality, HS and Country;

*  11- Export value for all Planning Regions, HS and Country;

*  12- Export value for all Mesoregions, HS and Country;

*  13- Export value for UF, HS and Country;