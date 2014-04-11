> O Censo da Educação Superior reúne informações sobre as instituições de ensino superior, seus cursos de graduação presencial ou a distância, cursos sequenciais, vagas oferecidas, inscrições, matrículas, ingressantes e concluintes, além de informações sobre docentes, nas diferentes formas de organização acadêmica e categoria administrativa.

_Texto extraído de: http://inep.gov.br/web/censo-da-educacao-superior em 11/04/2014_

# Entrada de Dados

Censo da Educação Superior é fornecido por arquivos texto com formato de registro fixo, contendo um arquivo por ano. 

O órgão responsável por estes dados é a MTE - Ministério do Trabalho e Emprego, através do SISTEMA NACIONAL DE AVALIAÇÃO DA EDUCAÇÃO SUPERIOR. 

# Extração

O processo de extração realiza apenas o corte das variáveis utilizada e então grava o resultado na pasta abaixo, contendo o mesmo nome do arquivo original:

* \qvd\extrator\201301.txt.qvd


# Transformador

A transformação não tem qualquer operação de cálculo ou filtro, consiste apenas em realizar a conversão da classificação de NCM (Nomenclatura Comum do MERCOSUL ).

# Saída

A descrição da saída de dados para o processo de está em:

* https://github.com/mariohmol/datavivaetl/blob/master/docs/Description_undergraduate.xlsx