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