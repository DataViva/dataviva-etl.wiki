Processos, Guia e padrões utilizados no Desenvolvimento das bases de dados entre a fonte original e o início dos cálculos do Dataviva.


# Guia

## Diretório

O diretório pode conter a seguinte estrutura:

### QVS

Scripts Qlikview com o processo de ETL para os passos de: Extração, Transformação, Normalização, Agrupamento e Leitura.

* Main.qvs
   * Script com o include de todos os arquivos QVS e também com parâmetros para a execução, como a escolha de qual etapa (se deseja executar a estração, transformação..) entre outros.
* Extrator.qvs
    * Todo o script da etapa de Extração
* Tranformador.qvs
    * Todo o script da etapa de Extração
* Agrupar.qvs
* Extrator

Tome este padrão de diretório apenas como exemplo, não é necessário seguir à risca. O único requisito é que todo o script esteja em arquivos .QVS, pois assim é possível ter versionamento de código.

### QVD

Arquivos QVD são próprios do Qlikview e são formas de gravar dados, Durante o processo de ETL é recomendado que seja guardado 

### DOC

Alguns arquivos podem ser utilizados para realizar conversões, os DE-PARA, ou até mesmo existem outros documentos que são utilizados como referência. Muito comum colocar aqui arquivos de LEIAME com instruções de como usar a base de dados original.

### DADOS

Por fim temos a pasta com dados, contendo 

## Processo

Todo o processo deve ser escrito utilizando a ferramenta Qlikview e acompanhando os padrões descritos aqui. Nenhum processo manual deve ser realizado, ou seja, da forma como os dados são obtidos do responsável ele deve ser utilizado nos processos seguintes.

### Extração

Apenas pega as informações da fonte original, no máximo faz um corte de campos a ser utilizado e grava o resultado no formato QVD e na pasta QVD\Extracao.

### Transformação

Mudanças de nomes, agrupamentos e outras operações de transformação dos dados. O resultado deve ser um arquivo QVD na pasta QVD\Transformacao.

### Normalização

 Uma etapa da transformação que deixa todas as informações com classificações iguais. Como por exemplo uma base tem um a classificação de ocupação de 2002 e outra base usa a de 2007. Portanto fazem os um DE-PARA convertendo todas as bases para a classificação de 2007.

### Agrupamento

 Muitos dados estão segmentados por ano, ou até mesmo dentro de um ano há subgrupos. Sendo assim esta etapa agrupa dados em apenas um.

### Homologação

Esta é a etapa mais importante do processo, onde é feita a validação de todos os dados. 
O ideal é que a homologação seja feita utilizando uma outra fonte de dados, que tenha dados consolidados ou de alguma forma que possa validar com o microdados.

#### Exemplo 

No caso do Censo Superior temos informações de microdados, ou seja, a quantidade de vagas para cada universidade existente. Mas existe uma outra fonte de dados, que mostra o número total de vagas por estado. Portanto deve ser feito um agrupamento dos dados obtidos neste processo e então comparar com a outra fonte de dados.

Uma dica de como realizar a homologação é:
1. Crie uma tabela contendo os dados somados, obtidos por meio da etapa final de ETL.
1. Crie uma outra tabela obtendo os dados por meio da outra fonte de dados. O ideal é que este script pegue os dados diretamente da fonte, sem ter que realizar nenhum processo manual nesta fonte.
1. Faça uma Join da primeira tabela com a segunda, e crie um novo campo onde é feito uma subtração do valor original com o valor da nova fonte.
1. Por fim faça um filtro obtendo todos os casos onde a subtração de um campo pelo outro deu diferente de zero.

Por fim um passo onde converte estes dados finais em um padrão TXT a ser enviado para a equipe realizar cálculos.

# Tecnologia

Utilizamos o Qlikview para realizar todo o processo de ETL (Extract , Transform and Load). Todos os scripts ficam em arquivos texto com o código puro, com a extensão .QVS. Existem arquivos .QVW com a inclusão de arquivos de Script QVS e alguns gráficos/tabelas que ajudam no processo de homologação.

## Geral

Existem algumas dicas e funcionalidades mais utilizadas que vamos incluir aqui como referência.

* Include: criamos todos os scripts em arquivos QVS, separado do arquivo compilado QVW. Para incluir estes scripts no QVW é utilizado o comando Include.

* NumSum(): Muito necessário para realizar somas de variáveis que podem vir com vazio, assim ele ignora estes valores durante a soma sem prejudicar o resultado final.

## Mapas

Os mapas são muito utilizados, principalmente em casos onde é necessário realizar uma transformação de classificação. Por exemplo, no caso dos dados de emprego temos alguns anos com classificação de ocupação (CBO) de 2002 e outros anos com CBO de 2007. 

Assim criamos um Mapa que serve como um DE-PARA, ou seja, um determinado código X da CBO 2002 deve ser o código Y da CBO 2007. Assim a base de dados de 2002, com originalmente CBO de 2002, passaria a ter a classificação CBO 2007, sendo possível comparar dados de 2002 com 2007, por exemplo.

Forma de aplicar um Mapa:
* ApplyMap('MapCNAEClassxISIC',valor)

# Priorização

Em linhas gerais priorizamos o desenvolvimento do Dataviva, principalmente de atividades de manutenção, em:
1. Erros de Dados/Calculos (informação errada no site)
	1.1 Erro de Definição de Regra de Calculo
	1.2 Erro de implementação da regra 
	1.3 Erro de visualização
2. Falta de informação 
	2.1 não existe complexidade, rca e outros onde deveria existir)
	2.2 Falta informar ao usuário que tal indicador realmente nao existe pelos fatores X,Y ,Z
3. Problemas de Navegação
4. Melhorias Gerais
