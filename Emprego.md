Como padrão o Script inicial é o Main.qvs e existe ainda o Doc.txt, onde ficam alguns outros códigos que foram usados no passado e estão como referência.

* Map.qvs

# Histórico

A estratégia para a normalização e formatação das Bases de Dados da RAIS partiu da criação de um processo automatizado através de rotinas (scripts) utilizando o programa QlikView. Essas rotinas podem ser encontradas no arquivo “Bases MTE.qvw”, localizado em “\Banco de dados\MTE”.

O primeiro passo para a normalização dos dados da RAIS foi identificar quais variáveis seriam utilizadas no projeto e se essas variáveis existiam em todos os bancos de dados. As variáveis que foram utilizadas são as seguintes: Município; Atividade Econômica; Ocupação; Remuneração Média; PIS e CNPJ.

O segundo passo foi identificar se as classificações para Atividade Econômica e Ocupação eram as mesmas em todos os períodos da base de dados. Percebemos que as bases apresentaram mudanças nas classificações ao longo do tempo. Tivemos então que homogeneizar as bases quanto às mudanças nas classificações.

Quanto a Classificação de Ocupações, a base de dados da RAIS segue a Classificação Brasileira de Ocupações (CBO), foi necessário converter a “CBO versão de 1994” para a “CBO versão de 2002”. Isso só ocorreu com o bando de dados do ano de 2002. O arquivo para essa conversão, “Conversion_CBO94_CBO2002.xlxs”, pode ser encontrado em “\Banco de dados\Correspondências das Classificações\CBO”.

Para atividades econômicas, a classificação encontrada na RAIS é a Classificação Nacional de Atividades Econômicas (CNAE). As bases também estavam diferentes, de 2002 a 2005 utiliza-se a CNAE versão de 1995 (também conhecida como CNAE 1.0). Já de 2006 a 2012 a classificação utilizada foi a CNAE 2.0. Foi então feita uma conversão da CNAE 1.0 para a CNAE 2.0. O arquivo para essa conversão, “RAIS_MERGE_CNAE95.xlxs”, pode ser encontrado em “\Banco de dados\Correspondências das Classificações\ISIC”.

Feita a homogeneização das bases de dados para as mesmas classificações, a deixar saber, CNAE2.0 e CBO2002, o terceiro passo foi transformar a classificação CNAE2.0 na classificação internacional de atividades econômicas, International Standard Industrial Classification of All Economic Activities, Rev.4 (ISIC ver.4). O arquivo utilizado para essa conversão foi “Support Table_MTE.xlxs”, localizado em “\Banco de dados\Correspondências das Classificações\ISIC”.

Nessa última etapa foi identificado um problema, pois alguns códigos CNAEs que estavam sendo utilizados para a correspondência com a classificação ISIC estavam em branco, no banco de dados há duas variáveis para identificação da classificação econômica, CNAE classe e a CNAE subclasse. A CNAE subclasse foi utilizada para essa conversão, para os casos que essa variável estava em branco, buscamos os códigos na CNAE classe e os utilizamos para fazer a conversão para ISIC. Esses códigos identificados e seu ISIC correspondente encontram-se no arquivo “CNAExISIC-ClassesRepetidas.xlxs”, localizado em “\Banco de dados\Correspondências das Classificações\ISIC”..


# Entrada de Dados

Censo da Educação Superior é fornecido por arquivos texto com formato de registro fixo, contendo um arquivo por ano. 

O órgão responsável por estes dados é a MTE - Ministério do Trabalho e Emprego. 

# Extração

O processo de extração realiza apenas o corte das variáveis utilizada e então grava o resultado na pasta abaixo, contendo o mesmo nome do arquivo original:

* \qvd\extrator\201301.txt.qvd

O script é apenas um, portanto não foi necessário realizar um por ano:
* Extracao.qvs

# Transformador

A transformação não tem qualquer operação de cálculo ou filtro, consiste apenas em realizar a conversão da classificação de NCM (Nomenclatura Comum do MERCOSUL ).

# Homologação

Arquivos do processo de homologação, que serão detalhados mais abaixo:

* CheckDados.qvs
* CheckMap.qvs
* Correcoes.qvs
* Homologacao.qvs

## CheckDados

O objetivo deste CheckDados.qvs é fazer diferentes agregações para termos valores totalizadores que possam ser comparado com outras bases. São gerados os seguintes arquivos no formato CSV, para cada ano:

* ValoresTotaisInicialCBO
* ValoresTotaisISIC 
* ValoresTotaisCNAE
* ValoresTotaisCNAEClasse
* ValoresTotais
* ValoresTotaisMunicipioISIC
* CNAE
* OCUPACOES

## CheckMap

Neste script fazemos o levantamento em toda a base de dados se existe algum mapeamento errado, ou seja, alguma classificação inexistente. NO caso temos classificações de ISIC e CNAE, se houver algum dado de emprego com classificação inexistente, este processo deve encontrar.

Os mapeamentos de erros levantados são, para cada ano:

* MapeamentosErrados
* MapeamentosErradosISIC
* MapeamentosErradosCNAE
* MapeamentosErradosOCU

## Correcoes

Com os mapeamentos de erro em mãos, a equipe faz uma análise e encontrou então correções forçadas para aplicar no ano de 2007. No caso o erro aqui foi a classificação de ocupação declarado erroneamento pela empresa, sendo assim para um determinado empregado em uma determinada empresa (Employee_ID&Establishment_ID), forçamos o valor de CBO. Este caso ficou bem conhecido, são declarações de emprego sobre legisladores.

# Envio dos Dados

* i)	Employee_ID	PIS/PASEP dos empregados ativosem 31/12
* ii)	Establishment_ID	CNPJ completo do estabelecimento onde o indivíduo trabalha
* iii)	Year	Período de referência (ano)
* iv)	Municipality_ID	Código de identificação do município
* v)	EconomicActivity_ID_CNAE	Código CNAE de atividade produtiva
* vi)	WageReceived	Salário do mês de dezembro
* vii)	BrazilianOcupation_ID	Código Brasileiro de Ocupações
* viii)	EconomicAtivity_ID_ISIC	Código ISIC de atividade produtiva
* ix)	AverageMonthlyWage	Salário do Mensal Médio

# Homologação no Dataviva

Aqui estão scripts que podem fazer a homologação dos dados direto no banco do dataviva:

ISIC tests:

1.	select year, sum(wage), sum(num_emp), sum(num_est) from rais_yi where isic_id = "c" group by year
2.	select year, sum(wage), sum(num_emp), sum(num_est) from rais_yi where isic_id like "c%" and length(isic_id) = 3 group by year
3.	select year, sum(wage), sum(num_emp), sum(num_est) from rais_yi where isic_id like "c%" and length(isic_id) = 5 group by year
CBO tests:

1.	select year, sum(wage), sum(num_emp), sum(num_est) from rais_yo where cbo_id = "4" group by year
2.	select year, sum(wage), sum(num_emp), sum(num_est) from rais_yo where cbo_id like "4%" and length(cbo_id) = 2 group by year
3.	select year, sum(wage), sum(num_emp), sum(num_est) from rais_yo where cbo_id like "4%" and length(cbo_id) = 4 group by year



GEO tests:

RAIS -- 

1.	select year, sum(wage), sum(num_emp), sum(num_est) from rais_yb where bra_id = "mg" group by year
2.	select year, sum(wage), sum(num_emp), sum(num_est) from rais_yb where bra_id like "mg%" and length(bra_id) = 4 group by year
3.	select year, sum(wage), sum(num_emp), sum(num_est) from rais_yb where bra_id like "mg%" and length(bra_id) = 7 group by year
4.	select year, sum(val_usd) from secex_yb where bra_id like "mg%" and length(bra_id) = 8 group by year
