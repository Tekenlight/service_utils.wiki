An interface to achieve SELECT, INSERT, UPDATE and DELETE of a single record of a table in RDBMS (currently only Postgresql).

In order to use TAO, a table spec (an XML complying to [table definition spec](https://github.com/Tekenlight/service_utils/wiki/tbldef))  coded and the tool gtbl run with table-spec as argument. With this a set of lua classes get generated with SQL statements and other details

TAO uses the generated lua classes to provide an inteface to the calling program.

## Salient features of TAO:

* Each table will have a set of non-null key columns
* Supports logical DELETE / UNDELETE operations, when soft\_del is specified in the table spec as true, an additional column del\_flg of type boolean will be added to the table schema
* Supports __write consistency through optimistic locking__. When update\_fields in the table spec is specified as true, additional three columns are generated, update\_uid (id of the user who has done the most recent update), update\_time (time of last update) and version. The program desiring to update a record, must first select the record and then send the updated object back, the update method will increment the version and use the old version in the where clause. Thus any updates to the
  record in between select and update will result in error (RECORD NOT FOUND) and can be considered as a timestamp error.
* Supports additional audit columns creation\_uid (id of the user who inserted the record) and creation\_time (timestamp of insertion)
* TBD: Caching of already selected records and updated records in a transaction.

## tao\_factory
The caller instantiates a factory object and uses the factory to create table specific TAO classes, which are further used to perform the SELECT, INSERT, UPDATE and DELETE operations
```
local tao_factory = require('service_utils.orm.tao_factory');
```

### tao\_factory.open(context, db\_name, table\_name);
> #### DESCRIPTION:
> Constructs the table access object for the specified table name in the specified db
> 
> #### PARAMETERS:
> context: table, [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)    
> db\_name: string, name of the database as configured in [db\_params.lua](https://github.com/Tekenlight/service_utils/wiki/db_params)   
> table\_name: string, name of the table as specified in table spec.  
>
> #### RETURN:
> table\_access\_object: table, handle to perform operations on a single record of the specified table.   

> #### ERROR:
> Throws exception if anything goes wrong


## table\_access\_object:
A lua object created for a given table name and database

```
local table_access_object = tao_factory.open(context, db_name, table_name);
```

### table\_access\_object:select(context, ...);
> #### DESCRIPTION:
> Performs SELECT operation on the table using the key passed in the variable arguments of the function
>
> #### PARAMETERS:
> context: table, [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)    
> ...: vararg .Set of key columns passed in the same order as specified in the table spec, note key columns must not be nil  
>
> #### RETURN:
> record\_obj: table, if record is found the object is returned, else, nil is returned
> error\_msg: string, nil if record is selected and error message in case of any error
>
> #### ERROR:
> Throws exceptions if any

### table\_access\_object:selupd(context, ...);
> #### DESCRIPTION:
> Performs SELUPD operation on the table using the key passed in the variable arguments of the function
> The selected record will be locked for update at the end of this operation.
>
> #### PARAMETERS:
> context: table, [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)    
> ...: vararg .Set of key columns passed in the same order as specified in the table spec, note key columns must not be nil  
>
> #### RETURN:
> record\_obj: table, if record is found the object is returned, else, nil is returned
> error\_msg: string, nil if record is selected and error message in case of any error
>
> #### ERROR:
> Throws exceptions if any

### table\_access\_object:insert(context, obj);
> #### DESCRIPTION:
> Inserts a record in the table
> The columns in the table schema will be copied from the second argument based on the presence of the columns in the passed object. If a particular column is not present, that column will be NULL in the inserted record.
>
> #### PARAMETERS:
> context: table, [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)    
> obj: table, the lua object which is being used in the calling program  
>
> #### RETURN:
> status: boolean, true if successful  
> msg: string, will contain error message in case status is returned as false  
> ret: integer, 0 => successful, -1 => duplicate record, -2 => any other error
>
> #### ERROR:
> Duplicate Record found for <Key column>.

### table\_access\_object:update(context, obj, col\_map);;
> #### DESCRIPTION:
> Updates a record in the table using the data in the 2nd argument (obj), the third argument is used to map the table column names with the attribute name as present in the obj (2nd argument)
>
> #### PARAMETERS:
> context: table, [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)    
> obj: table, the lua object which is being used in the calling program  
> col\_map: table, containing the map between table column names to attribute name (field path) in the obj  
>
> #### RETURN:
> status: boolean, true if successful  
> msg: string, if status is false (unsuccessful update) the error message is returned here  
> ret: integer, 0 => where clause did not match any record, >0 => number of records updated, -1 => error condition
>
> #### ERROR:
> Any exceptions are thrown

### table\_access\_object:delete(context, obj);
> #### DESCRIPTION:
> Deletes the specified record from the database table
>
> #### PARAMETERS:
> context: table, [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)    
> obj: table, the lua object which is being used in the calling program  
>
> #### RETURN:
> status: boolean, true if successful  
> msg: string, if status is false (unsuccessful delete) the error message is returned here  
> ret: integer, 0 => where clause did not match any record, >0 => number of records deleted, -1 => error condition
>
> #### ERROR:
> Record not found for <key\_column>.

### table\_access\_object:logdel(context, obj);
> #### DESCRIPTION:
> Logically deletes (sets deleted flag to true) the specified record from the database table
>
> #### PARAMETERS:
> context: table, [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)    
> obj: table, the lua object which is being used in the calling program  
>
> #### RETURN:
> status: boolean, true if successful  
> msg: string, if status is false (unsuccessful logdel) the error message is returned here  
> ret: integer, 0 => where clause did not match any record, >0 => number of records deleted, -1 => error condition
>
> #### ERROR:
> Record not found for <key\_column>.

### table\_access\_object:undelete(context, obj);
> #### DESCRIPTION:
> Logically undeletes (sets deleted flag to false) the specified record from the database table
>
> #### PARAMETERS:
> context: table, [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)    
> obj: table, the lua object which is being used in the calling program  
>
> #### RETURN:
> status: boolean, true if successful  
> msg: string, if status is false (unsuccessful undelete) the error message is returned here  
> ret: integer, 0 => where clause did not match any record, >0 => number of records deleted, -1 => error condition
>
> #### ERROR:
> Record not found for <key\_column>.



