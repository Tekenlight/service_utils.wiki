## single\_crud:
An interface to achieve CREATE, READ, UPDATE and DELETE of a single record business entity represented by a table record in RDBMS

In order to use single\_crud, a table spec (an XML complying to [table definition spec](https://github.com/Tekenlight/service_utils/wiki/tbldef))  coded and the tool gtbl run with table-spec as argument. With this a set of lua classes get generated with SQL statements and other details

single\_crud uses the generated lua classes to provide an inteface to the calling program.

## Salient features of single\_crud:

* Built over TAO, thus it supports all the features of TAO (logical delete, optimistic locking etc.)
* The instantiation requires a schema definition (namespace, name) which will be used to map columns of the table to the elements in the iput object
* Encapsulates TAO and exposes methods add, fetch, modify, delete (CRUD)
* TBD: Audit of operations on the record of a table.
* TBD: Support for maker-checker (workflow)

## crud\_factory
The caller instantiates a factory object and uses the factory to create table specific CRUD classes, which are further used to perform the ADD, MODIFY, FETCH, DELETE and UNDELETE operations
```
local single_crud = require('service_utils.orm.single_crud_factory');
```

### signgle\_crud\_factory.open({msg\_ns, msg\_elem\_name, db\_name, tbl\_name});
> #### DESCRIPTION:
> Constructs the single record crud object for the specified table name in the specified db
> 
> #### PARAMETERS:
> crud\_params: table, members are
>               msg\_ns: string, namespace of the element declaration in the schema  
>               msg\_elem\_name: string, name of the element declaration in the schema  
>               db\_name: string, name of the database   
>               tbl\_name: string, name of the database table   
>
> #### RETURN:
> single\_crud\_object: table, handle to perform operations on a single record of the specified table.   

> #### ERROR:
> Throws exception if anything goes wrong


## single\_crud\_object:
A lua object created for a given table name and database

```
local table_access_object = tao_factory.open(context, db_name, table_name);
```

### single\_crud\_object:select(context, ...);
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

### single\_crud\_object:selupd(context, ...);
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

### single\_crud\_object:insert(context, obj);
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

### single\_crud\_object:updat(context, obj, col\_map);;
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

### single\_crud\_object:delete(context, obj);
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

### single\_crud\_object:logdel(context, obj);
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

### single\_crud\_object:undelete(context, obj);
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



