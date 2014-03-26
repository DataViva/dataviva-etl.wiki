# Entrada de Dados

Os arquivos são fornecidos em formato texto com delimitação de tab, portanto um TSV, e cada arquivo representa dados de um mês. 

A Secretaria de Fazendo de Minas Gerais é responsável por fornecer estes dados.

A estrutura de dados é composta por:

* Código Sub Item NCM 
* Código CNAE Destinatário 
* Código CNAE Rementente 
* Código Capítulo NCM
* Código Recolhimento Destinatário 
* Descrição Regime de Recolhimento Destinatário 
* Código Recolhimento Rementente 
* Descrição Regime de Recolhimento Remetente 
* Código CFOP
* Código CST 
* Descrição Tipo de Destinatário 
* Descrição Tipo de Remetente 
* Localidade Destinatário (Município) 
* Localidade Remetente(Município)
* Ano 
* Mês 
* Sigla UF do Destinatário 
* Sigla UF do Remetente 
* Situação Destinatário
* Situação Remetente 
* Valor Despesa
* Valor ICMS ST (Substituição tributária)
* Valor ICMS ST RET (Retido)
* Valor ICMS
* Valor IPI
* Valor PIS
* Valor COFINS
* Valor II (Imposto de Importação)
* Valor do Produto

Foi tomado como padrão que qualquer dado inexistente, portanto valor de vazio, virá com valor -1.

# Extração

O processo de extração realiza apenas o corte das variáveis utilizada e então grava o resultado na pasta abaixo, contendo o mesmo nome do arquivo original:

* \qvd\extrator\201301.txt.qvd

# Transformador

A transformação consiste apenas em unificar os dados para cada mês em um arquivo único.
Não existe qualquer conversão de classificação ou de cálculo utilizado neste processo.