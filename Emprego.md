Como padrão o Script inicial é o Main.qvs e existe ainda o Doc.txt, onde ficam alguns outros códigos que foram usados no passado e estão como referência.

* Map.qvs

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

## Final

A homologação final fica então 