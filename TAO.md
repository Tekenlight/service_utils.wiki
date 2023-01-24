An interface to achieve SELECT, INSERT, UPDATE and DELETE of a single record of a table in RDBMS (currently only Postgresql).

It is required to develop a table spec (an XML complying to [table definition spec](https://github.com/Tekenlight/service_utils/wiki/tbldef))and run the tool gtbl. With this a set of lua classes get generated with SQL statements and other details.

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

### table\_access\_object:insert(context, obj, col\_map);
>  #### DESCRIPTION:  
> It adds single record into a table. It adds the given object and insert into a table of a given database by creating a query statement
>
> #### PARAMETERS:
> connection: table   
> context(user\_context): table   
> obj(object to be added): table
>
> #### RETURN:
> true or false and error message
>
> #### ERROR: 
> Duplicate Record found for <Key column>.

### table\_access\_object:modify;
>  #### DESCRIPTION:  
> This function modifies a particular record by identifyng it through the input object's key\_column and then changing all the updated
> columns in the table. After the successful modification of the record the version of the record is increamented by 1.
> #### PARAMETERS:
> connection: table   
> context: table   
> obj(object to be modified): table
> #### RETURN:
> true or false and error message
> #### ERROR: 
> Record not found for <key_column>.

### table\_access\_object:delete;
>  #### DESCRIPTION:  
> This function deletes the record physically or logically based on the soft\_del attribute passed by the user in the xml file of the table.
> #### PARAMETERS:
> connection: table   
> context: table   
> obj(object to be deleted): table
> #### RETURN:
> true or false and error message
> #### ERROR: 
> Record not found for <key\_column>.

### table\_access\_object:undelete;
>  #### DESCRIPTION:  
> This function undeletes a record if the soft\_delete is true in the table.
> #### PARAMETERS:
> connection: table   
> context: table   
> obj(object to be undeleted): table
> #### RETURN:
> true or false and error message
> #### ERROR: 
> Record not found for <key\_column>.   
> [\<Database\>.\<table\>] does not support soft delete(If the table does not have the option for soft delete)

