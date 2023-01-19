A lua class that contains access to the operating environment (user session, database connection) for an application service.

The content of user_context helps various infrastructural classes of service utils with easy-to-access information about the context of execution.

## Initialization
```
user_context = require('service_utils.common.user_context').new();
```

## <u>Pagination feature:</u>
It is a simple and effective way to make access to large record sets, more manageable.  
Server-side pagination is needed to enable faster retrieval of initial/incremental parts of large data sets.  
Pagination is achieved in service_utils by using the variables OFFSET and FETCH.

A request for a FRAME of records should have two header fields OFFSET and RECORDSPERFRAME, both integers

OFFSET: indicates the start index in the set of records of a database cursor, from where records have to be included.

RECORDSPERFRAME: indicates the number of records to be included in the output.

#### user_context.get_req_num_recs_per_frame(user_context):
  > ###### DESCRIPTION:
  >
  > Returns the number of records per frame as requested (default value: 1000). The value of the header field RECORDSPERFRAME when passed will be returned by this function
  >
  > ###### PARAMETERS:
  > user_context: table  
  >
  > ###### RETURN:
  > req_num_recs_per_frame: integer

### user_context.get_connection(user_context, db_name):
  > ###### DESCRIPTION:
  > If as part of the function definition in IDL spec, a database connection is mentioned, a connection handle to that database will be made available in the user_context. The method get_connection, retrieves a connection handle for a given DB (db_name), provided it exists
  >
  > ###### PARAMETERS:
  > user_context: table  
  > db_name: string  
  >
  > ###### RETURN:
  > conn: table, representative of the database connection in the module ev_postgres
 
### user_contect.commit(user_context, db_name):
  > ###### DESCRIPTION:
  >
  > Commits the transaction in using the connection held against db_name in the user_context.
  >
  > ###### PARAMETERS:
  > user_context: table  
  > db_name: string  
  >
  > ###### RETURN:
  > none
  >
  > ###### ERROR:
  > Throws error (which can be caught via pcall) in case of any errors

### rollback:
  > ###### DESCRIPTION:
  >
  > rollback() function is used to roll back the current transaction state if any error occurred during the execution of a transaction.
  >
  > ###### PARAMETERS:
  >
  > database name: string
  >
  > ###### RETURN:
  >
  > none
  >
  > ###### ERROR:
  >
  > self should not be nil. Db_name should not be nill
- ### get_seq_nextval:
  > ###### DESCRIPTION:
  >
  > The get_seq_nextval() function returns the next value in the sequence for that particular database and table by checking the current transaction state.
  >
  > ###### PARAMETERS:
  >
  > database name: string \
  > sequence name: string
  >
  > ###### RETURN:
  >
  > next value of the sequence
  >
  > ###### ERROR:
  >
  > self ~= nil and type(self) == 'table'
  > Db_name and seq_name should not be nil and should be a string
### get_systimestamp:
  > ###### DESCRIPTION:
  >
  > the get_systimestamp() function returns the current system timestamp of the server on which the server database instance is installed.
  >
  > ###### PARAMETERS:
  >
  > db_name: string
  >
  > ###### RETURN:
  >
  > system timestamp
  >
  > ###### ERROR:
  >
  > self and db_name should not be nil.
### get_sysdate:
  > ###### DESCRIPTION:
  >
  > The get_sysdate() function returns the current date from a database.
  >
  > ###### PARAMETERS:
  >
  > db_name: string
  >
  > ###### RETURN:
  >
  > system date
  >
  > ###### ERROR:
  >
  > self and db_name should not be nil.
