In this page, we discuss the various data tables/files that are used to create the JobShop Model.  Please note that this specification is undergoing changes and the material in this Wiki may not match the latest data schema/specification.  You can report any errors/mismatches by opening a github issue on this repository.

The specification described in this page describes a database schema and the corresponding csv text files that are used to specify the test plan data.

The latest SQL schema for sqlite, mysql and postgresql are available in the "db" folder.

The csv text files used in the test plans mirror the schema described above.  The header row contains the names of each of the columns in the exact same order as specified in the schema.

The flat files can be used to load the data into a database using the loading scripts provided in the scripts folder.  Please refer to the wiki article at: https://github.com/ushnisha/jobshop-minimal/wiki/Loading-csv-files-into-a-database for details on how to load the csv files into a database of your choice.

The csv data files must have exact matching names and the columns/data specified in exactly the same order as used in the test plans; it must also have an identical header row for the helper/loader scripts to work correctly.  The headers rows are listed below for reference:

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
>**relworkorder.csv**: #planid,workorderid,lotid,skuid,taskid,startdate,enddate,quantity,workcenterid,demandid

Details to watch for when creating/modifying data files:

1. Since the current format is CSV, text/string values must not have commas in them

2. All date related fields are represented as Timestamps and the currently supported format is: YYYY-MM-DD HH:MI:SS.  Please be sure to always reformat dates and timestamps using the above format if you use Excel or other spreadsheets to create/modify the data files - they have a tendency to change these to their own default formats which will not work when reading the dataset from flat files.

3. Boolean values are represented as CHAR(1) and the supported values are "Y", "y", "T", "t", "1" which represent TRUE and everything else is FALSE.

A data integrity test of the csv text data can be performed by loading this data into a database; any errors in the data will throw an appropriate SQL error.