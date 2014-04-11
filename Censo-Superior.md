> O Censo da Educação Superior reúne informações sobre as instituições de ensino superior, seus cursos de graduação presencial ou a distância, cursos sequenciais, vagas oferecidas, inscrições, matrículas, ingressantes e concluintes, além de informações sobre docentes, nas diferentes formas de organização acadêmica e categoria administrativa.

_Texto extraído de: http://inep.gov.br/web/censo-da-educacao-superior em 11/04/2014_

# Entrada de Dados

Censo da Educação Superior é fornecido por arquivos texto com formato de registro fixo, contendo um arquivo por ano. 

O órgão responsável por estes dados é o INEP - Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira

# Extração

O processo de extração realiza apenas o corte das variáveis utilizada e então grava o resultado na pasta abaixo, contendo o mesmo nome do arquivo original:

As bases de dados seguem um padrão de 2001 a 2008 e de 2009 a 2012 outro padrão, assim os arquivos de dados são:

### 2000 (Padrão igual a 2001, exceto a base de SEQUENCIAIS_COMPLE_DIS.txt)

1. FORMACAO_ESP_DISTANCIA.txt
2. FORMACAO_ESP_PRESENCIAL.txt
3. Graduacao_Distancia.txt
4. GRADUACAO_PRESENCIAL.txt
5. INSTITUICOES.txt
6. SEQUENCIAIS_COMPLE_DIS.txt
7. SEQUENCIAIS_COMPLE_PRESENCIAL.txt

### 2001 a 2008:

1. FORMACAO_ESP_DISTANCIA.txt
2. FORMACAO_ESP_PRESENCIAL.txt
3. Graduacao_Distancia.txt
4. GRADUACAO_PRESENCIAL.txt
5. INSTITUICOES.txt
6. SEQUENCIAIS_COMPLE_PRESENCIAL.txt

### 2009 a 2012:

1. CURSO.txt
2. VAGAS_INSCRITOS_EAD.txt (disponível apenas no ano de 2009)

# Transformador

A transformação é feita para iniciar a padronização das bases de dados e obter os resultados de número de vagas, inscritos, matriculados e ingressantes nos cursos superiores.

Para os anos de 2000 a 2008 há um script de transformação para cada ano, pois os manuais de extração de dados diferem ano a ano para este período, já no período de 2009 a 2012 o padrão é mais conciso e foi possível executar em apenas um script. Todos os scripts estão disponíveis em: https://github.com/mariohmol/datavivaetl/tree/master/censosuperior/qvs/transformador

# Saída

A descrição da saída de dados para o processo de está em:

* https://github.com/mariohmol/datavivaetl/blob/master/docs/Description_undergraduate.xlsx