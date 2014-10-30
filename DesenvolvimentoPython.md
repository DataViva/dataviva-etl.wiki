# Init

The project starts at base folder on datavivaetl/ containing 2 files:
* config.py : all configurations used from folders to databases connected
* helpers.py : all functions used in the ETL process. Here you will find a function related to every function used in Qlikview, so you can convert qlikview scripts using this file. 


# Configuration

To start the project open config.py and see that DATA_DIR points to "dados/" , so you need to put all data files in this folder, like the example above:
* dados/censoescolar/2012/TS_MATRICULA_AC.txt

# Running

To run a script you have to open terminal console ( in windows CMD) and go to the datavivaetl/ folder.
See this example to how you can run it:
* python -m censoescolar.step_1_extract

# Test Framework

We are some modules to test, as Pytest and Allure Framework, for Testing Report:
* http://allure.qatools.ru/
* https://github.com/allure-framework/allure-core

Is not possible to use this framework using Windows 32 or Python 32 bits. So install suing a python 64bits version. So install the Allure for Python:
* pip install https://github.com/allure-framework/allure-python/archive/master.zip

There is a module in this framework to build the HTML Report:
* https://github.com/allure-framework/allure-cli

To install over Windows, unzip the Win version, include this folder in PATH ( System Variables ), the you will be able to run as 
* https://github.com/allure-framework/allure-cli#windows-and-other-unix

* https://github.com/allure-framework/allure-cli/releases/tag/allure-cli-2.1


# Development

Every function necessary to do same work that exists in Qlikview are in helpers.py. 
Here some examples:


## SIMPLE COMPUTED COLUMNS
    
    df["novo"]=df["ANO_CENSO"] + df["NUM_IDADE"]



## COMPLEX COMPUTED COLUMNS

    Day that you need to create a new column that the value is a calc using others values in the same row, you can  use as above.
    In this example we are converting string F and M for sex type and puting a number in place
    
    First you need to declare the transform function:
    def sexo_to_number(entrada):
        x = entrada["TP_SEXO"]
        if x=="F":
            return 1
        else:
            return 2        
    
    Then you apply in the Dataframe:
    df["NOVOANO"] = df.apply(sexo_to_number,axis=1)


## MAP COMPUTED COLUMNS

    When you need to create a new column as a map, like a key value, you can use:
        
    df["A1"], df["A2"] = zip(*df["ANO_CENSO"].map(calculate))

    def calculate(x):
        return x*2, x*3

## MERGE
   If you have 2 dataframes and wants to make a join, you can:
   df2.merge(df1)
   
   Example: 
   * http://stackoverflow.com/questions/17450857/using-python-pandas-lookup-another-dataframe-and-return-corresponding-values
   
