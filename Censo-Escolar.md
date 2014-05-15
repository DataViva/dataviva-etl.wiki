# Entrada de Dados

Censo Escolar é fornecido por arquivos texto com formato de registro fixo, contendo um arquivo por ano. 

O órgão responsável por estes dados é o INEP - Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira.
 
Fonte: [http://portal.inep.gov.br/basica-levantamentos-microdados](http://portal.inep.gov.br/basica-levantamentos-microdados)

# Extração

O processo de extração realiza apenas o corte das variáveis utilizada e então grava o resultado na pasta abaixo. Cada arquivo leva como nome o ano referente às informações extraídas.

* \censoescolar\qvs\extrator\2007.qvs
* \censoescolar\qvs\extrator\2008.qvs
* \censoescolar\qvs\extrator\2009.qvs
* \censoescolar\qvs\extrator\2010.qvs
* \censoescolar\qvs\extrator\2011.qvs
* \censoescolar\qvs\extrator\2012.qvs
* \censoescolar\qvs\extrator\2013.qvs


# Transformador

Na transformação foram aplicadas algumas regras para chegarmos ao padrão ideal. Seguem abaixo:

### Código dos Cursos Profissionalizantes

- Foi aplicado um mapa que regulariza os códigos dos cursos nos anos 2007 e 2008. Estes código foram alterados e padronizados a partir de 2009.

[https://github.com/mariohmol/datavivaetl/blob/master/censoescolar/Mapa_curso_profissionalizante.xlsx](https://github.com/mariohmol/datavivaetl/blob/master/censoescolar/Mapa_curso_profissionalizante.xlsx)

### Modalidade de Ensino

- Foram mantidos apenas os alunos cuja modalidade de ensino é "Ensino Regular".

### Etapa de Ensino

Foi aplicado um mapa onde agrupamos os alunos pela etapa de ensino. Segue abaixo a relação de etapas.

* ID 1 para as etapas de id: 30, 31, 32, 33 e 34 (Ensino Médio Integrado)
* ID 2 para as etapas de id: 39, 40 e 64 (Educação Profissional: Concomitante e Subsequente)

Os arquivos foram nomeados com o ano referente às informações contidas no arquivo.

* \censoescolar\qvs\transformador\2007.qvs
* \censoescolar\qvs\transformador\2008.qvs
* \censoescolar\qvs\transformador\2009.qvs
* \censoescolar\qvs\transformador\2010.qvs
* \censoescolar\qvs\transformador\2011.qvs
* \censoescolar\qvs\transformador\2012.qvs
* \censoescolar\qvs\transformador\2013.qvs
* \censoescolar\qvs\transformador\ConcatTipoEnsino.qvs

# Saída

Foram agrupadas todas as informações distribuídas em arquivos por ano pelo processo de transformação. O arquivo final de agrupamento pode ser visto nos endereços abaixo.

* \censoescolar\qvs\transformador\CensoEscolarFinal.qvs
* \censoescolar\CensoEscolarFinal.qvw

## Campos

* Then, “integrated” is a course with high school and technician together, “professional” is a course only technician.
* In “Integrated” the time of course are 4 years, in general, while “Professional”, are 2 years.
