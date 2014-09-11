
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