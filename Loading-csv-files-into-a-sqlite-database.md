This page provides more information on how to use the utility scripts to load csv text files into a sqlite database.

## Python script to load sqlite database:

A python script is available at: https://github.com/ushnisha/jobshop-minimal/blob/master/scripts/load_sqlite_db.py

This script requires 3 arguments.

> 1. Path to the file that contains the list of tables that must be loaded (and the sequence in which they must be loaded).  A sample file for this is available at: https://github.com/ushnisha/jobshop-minimal/blob/master/scripts/load_sequence.dat  

> 2. Path to the sqlite database file.  The python script assumes that the database schema has already been created in the database.  

> 3. Path to the directory containing the csv text files with suitable data.  Any of the tests/testXXXX directories can be used as a template for creating your data.  

For example, you could run this python script from the root directory of the project as follows (spacing exaggerated to separate the parameters for easy reading):

> **python&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scripts/load_sqlite_db.py&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scripts/load_sequence.txt&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;db/jobshop.db&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tests/test0001**

to load the test plan named _test0001_ into the database.  

You could then invoke the application by running the following command:

> **java&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-jar&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lib/JobShop.jar&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;jobshop_options.opt**

where the file jobshop_options.txt contains the following lines:
> input_mode,DATABASE  
> db_connection_string,"jdbc:sqlite:<full path to the database file>"  

## Shell script to load sqlite database:

A shell script is also provided in case you are more comfortable using shell scripts as opposed to python scripts.  This approach uses the native loader facility of sqlite and it is possible that for large datasets, this method could be faster that the python script.  No benchmarking tests have been run; so this is just a hypothesis at this time.

The shell script is available at: https://github.com/ushnisha/jobshop-minimal/blob/master/scripts/load_sqlite_db.sh

It requires 3 arguments:

> 1. Path to the root directory of the jobshop-minimal project  
> 2. Path to the directory containing the csv data files  
> 3. Path to the database file location  

For example, you could run this shell script as follows from the root directory of the project (spacing exaggerated to separate the parameters for easy reading):

> **scripts/load_sqlite_db.sh&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tests/test0001&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;db/jobshop.db**

and it will load the dataset into the sqlite database.  You can then run the jobshop-minimal application as described earlier.

The output of the application is automatically written to the _testplan_ table in the database and you can extract this information using any custom method you prefer.