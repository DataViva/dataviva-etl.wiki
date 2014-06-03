# Entrada de Dados

Os arquivos são fornecidos em formato texto com delimitação de tab, portanto um TSV, e cada arquivo representa dados de um ano. 

O órgão responsável por estes dados é a SECEX - Secretaria de Comércio Exterior do Ministério do Desenvolvimento, Indústria e Comércio Exterior (MDIC). Os dados são fornecidos por meio de convênio que garante a informação mais desagregada, mas para este projeto é feita uma agregação.

* http://infosecex.mdic.gov.br/

# Extração

O processo de extração realiza apenas o corte das variáveis utilizada, realizando a leitura de todos os anos ao mesmo tempo e guardando o resultado final em um arquivo QVD:
* \MDIC\Importação\Dados Originais\EPEMG_BRIM20.qvd

# Transformador

A transformação consiste em primeiramente realizar a conversão de diferentes formatos de HS em um padrão único, o HS 2007.

* 2000 a 2001: HS1996 -> HS2002 -> HS 2007
* 2002 a 2006: HS2002 -> HS 2007
* 2007 a 2011: HS 2007
* 2012 a 2014: HS2012 -> HS200

Existe ainda correções de código onde o usuário do MDIC informou errado, portanto realizamos um correção por meio de maps como:
* HS2002xHS2007_em2007 (Corrigindo HS2002 para 2007 em ano como 2007, onde deveria ter apenas HS2007)
* HS2002xHS2007_em2012 (Corrigindo HS2002 para 2007 em ano como 2012, onde deveria ter apenas HS2007)

Depois fazemos uma checagem para garantir que, em todos os anos, o valor de HS seja compatível com a tabela de 2007, se houver alguma informação fora esta será apresentada com o um 'X' para validação futura.

Por fim é realizada a unificação dos dados de todos os anos em um arquivo único.

A checagem final dos dados é a comparação da base de entrada com os dados da saída.