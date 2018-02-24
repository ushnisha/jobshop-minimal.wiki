The usage for this application is:

`java -jar lib/JobShop.jar <path to option file>`

The option file is a simple text file that contains a list of option keys and values, one per line.  The key and value are separated by the pipe (|) sign.

## Option File Specified:

If the option file is specified, then the following option combinations are recommended based on the two main supported usage scenarios.

### Reading data from flatfiles:

> **input_mode** -> FLATFILE  
> **datadir**    -> "path to the directory containing the csv input files"  (*without the double quotes!*)  

For example:
> input_mode|FLATFILE  
> datadir|/home/user/projects/jobshop-minimal/tests/test0001  

### Reading from a database:

> **input_mode** -> DATABASE  
> **db_connection_string** -> "suitable jdbc connection string"    (*without the double quotes!*)  
> **db_username** -> "username"    (*without the double quotes!*)  
> **db_password** -> "password"    (*without the double quotes!*)  

A sqlite example:

> input_mode|DATABASE  
> db_connection_string|jdbc:sqlite:/home/user/projects/jobshop-minimal/db/jobshop.db  
> db_username|  
> db_password|  

* In the above example, we are using a sqlite3 database, and therefore the db_username and db_password fields are not required in the option file.  However, for databases that support authenticated access, you will need to configure these options suitably.  

A mysql example:

> input_mode|DATABASE  
> db_connection_string|jdbc:mysql://localhost/jobshop?useSLL=false  
> db_username|jobshop  
> db_password|minimalisbest  

* Please be advised that placing passwords in a clear text file is always a security problem based on the file permissions and the people who have access to the machine on which you run this program.

* Since the separator is the pipe sign, the option names/values may not contain a pipe sign.

* For more details on how to configure the connection string for the database of your choice, contact your database administrator or refer to the documentation of the jdbc driver provider.


If we use a database, then it is the responsibility of the user to also modify the "manifest.txt" file and add the appropriate jdbc driver for that database to the Class-Name option, and copy the jdbc driver file to the "lib" subdirectory in the root folder of the project before building the project.  For example, the default manifest.txt provided with this project is listed below:

> Main-Class: com.ushnisha.JobShop.JobShop  
> Class-Path: sqlite-jdbc-3.16.1.jar postgresql-42.1.4.jar mysql-connector-java-5.1.45-bin.jar  

The sqlite3 jdbc driver library provided by https://github.com/xerial/sqlite-jdbc is used in the example above.  Please refer to the official websites for mysql and postgresql to search for appropriate jdbc drivers for these databases.  These files are never included with this project and you will need to obtain them on your own and place them as described above.

### Logging data and logging level:

Two options are provided to log data for debugging purposes.

> **logdir** --> Path to a directory where we create a log file called *jobshop.log*  
> **debug_level** --> Level of debugging data that is printed to the log file.  It is one of NONE, MINIMAL, STANDARD, DETAILED, and MAXIMAL.  

If the logdir option is not specified, we write the jobshop.log to the directory from which the program is run.

If the debug_level option is not specified or is not one of the valid choices, it defaults to MINIMAL.

### Data cleansing:

> **cleandata** --> Must be set to either true or false (defaults to false) - used only when loading flat files.  

If set to true, we try to clean the dataset and identify "good" and "bad" data records and write to suitable ".good" and ".bad" files in the log directory.  This option is especially useful when we want to load flat files into a database.  It is a good way to identify data integrity constraints and fix them.  The ".good" files can be used to load into a database although there is no guarantee that the data in these files will respect all database integrity constraints.

Also note that "good" and "bad" are vague terms; depending on the order in which data records are processed, the classification of the record as "good" or "bad" can change.  This is just a starting point to sort out your data problems - and by no means the end of your data cleansing effort.

### Visualizing the plan:

>**export_json** --> Must be set to either true or false (defaults to false).

If set to true, exports a .json file to the logdir location (filename format is jobshop_export_&lt;planID&gt;_&lt;timestamp&gt;.json).  This file can be imported into the browser utility jobshop.html (available in the utils/ folder) to visualize the plan.

### Plan/Testplan output:

>**output_mode** --> Must be set to either TESTPLAN or PRODUCTION (defaults to PRODUCTION).

If set to TESTPLAN, a file called jobshop.testplan.out is written to the logdir and can be compared against a suitable expect file.  If set to PRODUCTION, then we do not write this file.  However, in either case, we always write formatted plan data to flatfiles in the logdir (jobshop.demand.out, jobshop.taskplan.out, jobshop.workcenterutil.out) for easy import into a spreadsheet and further analysis.


## Option File NOT Specified:

If the option file is not specified, then we automatically look in the "data" subdirectory in the root folder of the project and try to load csv flatfiles from it.  However, we strongly recommend that you use the option file with one of the option combinations described above.

