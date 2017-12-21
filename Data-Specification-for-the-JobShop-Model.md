In this page, we discuss the various data tables/files that are used to create the JobShop Model.  Please note that this specification is undergoing changes and the material in this Wiki may not match the latest data schema/specification.  You can report any errors/mismatches by opening a github issue on this repository.

The specification described in this page describes a database schema and the corresponding csv text files that are used to specify the test plan data.

The latest sqlite ddl is available at: https://github.com/ushnisha/jobshop-minimal/blob/master/db/jobshop_schema_sqlite.ddl

The csv text files used in the test plans mirror the schema described above.  The header row contains the names of each of the columns as specified in the schema and the flat files can be used to load the data into a sqlite database using the loading script provided at: https://github.com/ushnisha/jobshop-minimal/blob/master/scripts/load_sqlite_db.sh

The csv data files must have exact matching names and the columns/data specified in exactly the same order as used in the test plans; it must also have an identical header row for the above script to work correctly.  The headers rows are listed below for reference:

> **calendar.csv**:  #calendarid,calendartype  
> **calendarshift.csv**:  #calendarid,shiftid,shiftstart,shiftend,shiftnumber,value  
> **demand.csv**:  #planid,demandid,customerid,skuid,duedate,duequantity,priority  
> **plan.csv**:  #planid,planstart,planend  
> **planparameter.csv**:  #planid,paramname,paramvalue  
> **sku.csv**:  #skuid,description  
> **task.csv**:  #taskid,skuid,setup_time,per_unit_time,min_lot_size,max_lot_size,is_delivery_task  
> **taskprecedence.csv**:  #taskid,skuid,predecessor  
> **taskworkcenterassn.csv**:  #taskid,skuid,workcenterid,priority  
> **workcenter.csv**:  #workcenterid,efficiency_calendar,max_setups_per_shift,criticality_index  


A data integrity test of the csv text data can be performed by loading this data into a sqlite database; any errors in the data will throw an appropriate SQL error.

Please refer to the wiki article on how to load data into a sqlite database.

