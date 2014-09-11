 	

Como padrão o inicio dos scripts fica no arquivo Main.qvs, e os demais são especificados nas etapas abaixo.

Os processos de trabalho nas bases de dados de exportação são:
* [[Exportacao Prepare]]
* [[Exportacao Calculation]]
* [[Exportacao Check]]

# Histórico

A estratégia para a normalização e formatação das Bases de Dados da SECEX seguiu lógica similar a do banco de dados da RAIS com a criação de um processo automatizado através de rotinas (scripts) utilizando o programa QlikView. Essas rotinas podem ser encontradas no arquivo “Bases SECEX.qvw”, localizado em “\Banco de dados\MDIC”.

O primeiro passo na normalização dos dados do SECEX foi identificar quais variáveis seriam utilizadas no projeto e se essas variáveis existiam em todos os bancos de dados. As variáveis comuns nos bancos que foram utilizadas são as seguintes: município exportador, estado produtor, valor exportado, país de destino.

O segundo passo foi identificar se a classificação de produtos, Nomenclatura Comum do MERCOSUL, (NCM) era a mesma em todos os períodos da base de dados. Percebemos que as bases apresentaram mudanças na classificação ao longo do tempo:

*	De 2000 a 2001, utiliza-se NCM de 1996
*	De 2002 a 2006, utiliza-se NCM de 2002.
*	De 2007 a 2001, utiliza-se NCM de 2007.
*	Em 2012, o NCM de 2012.

Tivemos então que homogeneizar as bases quanto às mudanças na classificação NCM. O NCM de referência foi o de 2007, sendo assim, todas as bases de dados deveriam ser transformadas para o NCM de 2007.

Sendo assim, o passo seguinte foi jogar a classificação dos bancos de 2000 e 2001 para o NCM de 2002. Isso foi feito com o arquivo “NCM_Todos_Anos.xlxs” que está localizado em “\Banco de dados\Correspondências das Classificações\HS” utilizando a planilha “1996x2002”. Em seguida utilizamos o mesmo arquivo, desta vez a planilha “2002x2007”, localizado em “\Banco de dados\Correspondências das Classificações\HS”, para deixar os bancos de 2000 e 2001 com a classificação de 2007.

Em seguida, foi a vez dos bancos de 2002 a 2006 ficarem com a mesma classificação de 2007. A priori, esperava-se que os bancos de 2002 a 2006 estivessem com a classificação NCM 2002, mas isso não ocorreu, alguns códigos NCM 1996 estavam nesses bancos. Foi preciso então corrigir esse problema. Primeiro, foi aplicado a tabela de correlação (De-Para) para jogar os códigos de NCM 1996 que existiam nesses bancos de dados para NCM 2002 utilizando a planilha “1996x2002_em_2002” do arquivo “NCM_Todos_Anos.xlxs” localizado em “\Banco de dados\Correspondências das Classificações\HS”, em seguida foi aplicado mais uma tabela de correlação, dessa vez para transformar o banco de dados como um todo para o NCM 2007.

Ocorreu o mesmo problema para os bancos de dados de 2007 a 2011, esperava-se que todos os códigos já estivessem no padrão NCM 2007, no entanto, havia códigos no padrão NCM 1996 e NCM 2002. Foi então aplicado tabelas de correlação para corrigir esses problemas. Primeiro, jogar os NCMs 1996 em NCMs 2002 utilizando a planilha “1996x2002_em_2007” do arquivo “NCM_Todos_Anos.xlxs” localizado em “\Banco de dados\Correspondências das Classificações\HS”. Em seguida foi aplicada a correlação para jogar os códigos NCM 2002 em NCM 2007, isso foi feito utilizando a planilha “2002x2007_em_2007” que está no mesmo arquivo.

Por fim o banco de dados de 2012. Esse banco apresentou o mesmo problema dos demais bancos, ou seja, continha códigos de classificações anteriores. Além disso, devíamos transformar o código NCM 2012 para NCM 2007, já que o padrão adotado era o de 2007. Com isso, foi aplicada então uma tabela de correspondência do NCM 1996 para NCM 2002 utilizando a planilha “1996x2002_em_2012” do arquivo “NCM_Todos_Anos.xlxs” localizado em “\Banco de dados\Correspondências das Classificações\HS”, em seguida foi aplicado a tabela “2002x2007_em_2012”, do mesmo arquivo, para transformar os NCM 2002 em NCM 2007. Por fim, foi a vez de transformar os NCM 2012 para NCM 2007, isso foi feito utilizando a planilha “2012x2007” que está mesmo arquivo.

Para checar se todos os anos estavam no padrão NCM 2007 utilizamos a planilha “2007” do arquivo “NCM_Todos_Anos.xlxs” localizado em “\Banco de dados\Correspondências das Classificações\HS”, que contém a classificação NCM de 2007 para conferir se todos os códigos dos bancos finais existiam nessa tabela. Foram encontrados alguns erros pontuais, e os corrigimos utilizando a tabela “erros_finais” que está no mesmo arquivo. Nos arquivos de 2000 e 2001, foram utilizados as colunas A e B dessa tabela (“erros_finais”) para corrigir os códigos NCM 1996 para NCM 2002. As colunas C e D foram utilizadas para corrigir os bancos de dados de 2002 a 2006. Por fim, as colunas E e F foram utilizadas para corrigir os bancos de dados de 2007 a 2011.


# Entrada de Dados

Os arquivos são fornecidos em formato texto com formato de registro fixo, contendo um arquivo por ano. 


O órgão responsável por estes dados é a SECEX - Secretaria de Comércio Exterior do Ministério do Desenvolvimento, Indústria e Comércio Exterior (MDIC). Os dados são fornecidos por meio de convênio que garante a informação mais desagregada, mas para este projeto é feita uma agregação.

