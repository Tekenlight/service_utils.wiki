An interface to achieve SELECT, INSERT, UPDATE and DELETE of a single record of a table in RDBMS (currently only Postgresql).

It is required to develop a table spec (an XML complying to [table definition spec](https://github.com/Tekenlight/service_utils/wiki/tbldef))and run the tool gtbl. With this a set of lua classes get generated with SQL statements and other details.

TAO uses the generated lua classes to provide an inteface to the calling program.

## Salient features of TAO:

* Each table will have a set of non-null key columns
* Supports logical DELETE / UNDELETE operations, when soft\_del is specified in the table spec as true, an additional column del\_flg of type boolean will be added to the table schema
* Supports write consistency by optimistic locing. When update\_fields in the table spec is specified as true, additional three columns are generated, update\_uid (id of the user who has done the most recent update), update\_time (time of last update) and version. The program desiring to update a record, must first select the record and then send the updated object back, the update method will increment the version and use the old version in the where clause. Thus any updates to the
  record in between select and update will result in error (RECORD NOT FOUND) and can be considered as a timestamp error.
* Supports additional audit columns creation\_uid (id of the user who inserted the record) and creation\_time (timestamp of insertion)






### single_crud.fetch :
 >  ##### DESCRIPTION :  
 > It fetches single record out of a table inside a given database. It creates a postgresql statement based on the query_params passed by the user and the primary key column
 > ##### PARAMETERS :
 > connection : table \
 > context(user_context) : table \
 > query_params : table
 > ##### RETURN :
 > true and object(single record) or false and error_message
 > ##### ERROR : 
 > Record not found for <key_column>.

### single_crud.add :
 >  ##### DESCRIPTION :  
 > It adds single record into a table. It adds the given object and insert into a table of a given database by creating a query statement
 > ##### PARAMETERS :
 > connection : table \
 > context(user_context) : table \
 > obj(object to be added) : table
 > ##### RETURN :
 > true or false and error message
 > ##### ERROR : 
 > Duplicate Record found for <Key column>.

### single_crud.modify : 
 >  ##### DESCRIPTION :  
 > This function modifies a particular record by identifyng it through the input object's key_column and then changing all the updated
 > columns in the table. After the successful modification of the record the version of the record is increamented by 1.
 > ##### PARAMETERS :
 > connection : table \
 > context : table \
 > obj(object to be modified) : table
 > ##### RETURN :
 > true or false and error message
 > ##### ERROR : 
 > Record not found for <key_column>.

### single_crud.delete : 
 >  ##### DESCRIPTION :  
 > This function deletes the record physically or logically based on the soft_del attribute passed by the user in the xml file of the table.
 > ##### PARAMETERS :
 > connection : table \
 > context : table \
 > obj(object to be deleted) : table
 > ##### RETURN :
 > true or false and error message
 > ##### ERROR : 
 > Record not found for <key_column>.

### single_crud.undelete : 
 >  ##### DESCRIPTION :  
 > This function undeletes a record if the soft_delete is true in the table.
 > ##### PARAMETERS :
 > connection : table \
 > context : table \
 > obj(object to be undeleted) : table
 > ##### RETURN :
 > true or false and error message
 > ##### ERROR : 
 > Record not found for <key_column>. \
 > [\<Database\>.\<table\>] does not support soft delete(If the table does not have the option for soft delete)
