# Entrada de Dados

Os arquivos são fornecidos em formato texto com delimitação de tab, portanto um TSV, e cada arquivo representa dados de um ano. 

O órgão responsável por estes dados é a SECEX - Secretaria de Comércio Exterior do Ministério do Desenvolvimento, Indústria e Comércio Exterior (MDIC). Os dados são fornecidos por meio de convênio que garante a informação mais desagregada, mas para este projeto é feita uma agregação.

* http://infosecex.mdic.gov.br/

# Extração

O processo de extração realiza apenas o corte das variáveis utilizada e então grava o resultado na pasta abaixo, contendo o mesmo nome do arquivo original:

* \qvd\extrator\2013.txt.qvd

# Transformador

A transformação consiste apenas em unificar os dados para cada mês em um arquivo único.
Existem conversões de NCM a ser desenvolvido.

Documentação em construção pois o processo de ETL ainda não foi escrito.