Processos, Guia e padrões utilizados no Desenvolvimento

# Tecnologia


# Guia

## Diretório

O diretório pode conter a seguinte estrutura:

1. QVS: Scripts Qlikview com o processo de ETL para os passos de: Extração, Transformação, Normalização, Agrupamento e Leitura.


1.1 Extrator

    Qliview Scripts, a, that has the ETL process itself

    Qlikview (QVW)

    Helps to check data using dashboards and can run the QVS


* QVS:

## Processo


### Extração

Apenas pega as informações da fonte original, no máximo faz um corte de campos a ser utilizado

### Transformação

Mudanças de nomes, agrupamentos e outras operações de transformação dos dados.

### Normalização

 Uma etapa da transformação que deixa todas as informações com classificações iguais. Como por exemplo uma base tem um a classificação de ocupação de 2002 e outra base usa a de 2007. Portanto fazem os um DE-PARA convertendo todas as bases para a classificação de 2007.

### Agrupamento

 Muitos dados estão segmentados por ano, ou até mesmo dentro de um ano há subgrupos. Sendo assim esta etapa agrupa dados em apenas um.

### Leitura

Por fim um passo onde converte estes dados finais em um padrão TXT a ser enviado para a equipe realizar cálculos.