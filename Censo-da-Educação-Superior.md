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

Ao final, os bancos anuais foram agrupados em um único arquivo com os seguintes campos:

1. ANO
2. CO_ORGANIZACAO_ACADEMICA
3. CO_MUNICIPIO_CURSO
4. CO_IES
5. CO_GRAU_ACADEMICO
6. CO_CATEGORIA_ADMINISTRATIVA
7. CO_OCDE
8. NO_OCDE
9. CO_MODALIDADE_ENSINO
10. CO_NIVEL_ACADEMICO
11. VAGAS
12. MATRICULADOS
13. CONCLUINTES
14. INGRESSANTES


# Saída

A descrição da saída de dados pode ser visualizada nas páginas abaixo, ou nesta [planilha](https://github.com/mariohmol/datavivaetl/blob/master/docs/Description_undergraduate.xlsx?raw=true):

- [Cursos](https://github.com/mariohmol/datavivaetl/wiki/Nomes-de-Cursos---INEP---Censo-da-Educa%C3%A7%C3%A3o-Superior)
- [Nível](https://github.com/mariohmol/datavivaetl/wiki/N%C3%ADvel-de-gradua%C3%A7%C3%A3o---INEP---Censo-da-Educa%C3%A7%C3%A3o-Superior)
- [Modalidade](https://github.com/mariohmol/datavivaetl/wiki/Modalidade---INEP---Censo-da-Educa%C3%A7%C3%A3o-Superior)
- [Categoria Administrativa](https://github.com/mariohmol/datavivaetl/wiki/Categoria-Administrativa---INEP---Censo-da-Educa%C3%A7%C3%A3o-Superior)
- [Grau](https://github.com/mariohmol/datavivaetl/wiki/Grau---INEP---Censo-da-Educa%C3%A7%C3%A3o-Superior)
- [Organização Acadêmica](https://github.com/mariohmol/datavivaetl/wiki/Organiza%C3%A7%C3%A3o-Acad%C3%AAmica---INEP---Censo-da-Educa%C3%A7%C3%A3o-Superior)

O arquivo final gerado tem o formato CSV que pode ser facilmente aberto no Excel ou outro software de planilhas.