Implementation if Postgresql client prototcol for evlua.

The module uses the underlying [evpoco postgresql client](https://github.com/Tekenlight/evpoco/wiki/Postgresql-client) to fulfill the functionality of the interface.

## Synopsis
The calling program should have access to a running Posgresql database instance. The [connection parameters](https://github.com/Tekenlight/service_utils/wiki/client_params) to the database should be configured.

Datatypes needed to interace with the system are either lua datatypes or those defined as part of [lua\_schema](https://github.com/Tekenlight/lua_schema/wiki)
* int8\_t: userdata, CDATA
* int16\_t: userdata, CDATA
* int32\_t: userdata, CDATA
* int64\_t: userdata, CDATA
* float: userdata, CDATA
* string: lua string
* double: lua number
* boolean: lua boolean
* binary data: hex\_data\_s\_type: userdata, CDATA  
* date: dt\_s\_type: userdata, CDATA
* datetime: dt\_s\_type: userdata, CDATA
* timestamp: dt\_s\_type: userdata, CDATA
* duration: dur\_s\_type: userdata, CDATA
* numeric: userdata, CDATA (big decimal implementation)

```
local ev_postgres_db = require("service_utils.db.ev_postgres");
```

The client implementation provides five classes, viz. <b>ev\_postgres\_conn, ev\_postgres\_stmt, ev\_postgres\_cursor, ev\_postgres\_cursor\_res and ev\_postgres\_db</b>, these classes represent, connection, statement, cursor, cursor set and database handle respectively.

## ev\_postgres\_db
### ev\_postgres\_db.open\_connection(host, port, dbname, user, password);
> #### DESCRIPTION:
> Opens a new connection to the Postgresql database server instance
>
> #### PARAMETERS:
> conn: table, [connection handle](https://github.com/Tekenlight/service_utils/wiki/ev_postgres#ev_postgres_conn)   
>
> #### RETURN:
> params: table, parameter data  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


## ev\_postgres\_conn
### ev\_postgres\_conn:begin();
> #### DESCRIPTION:
> Starts a database transaction using the underlying connection (session)
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> flg: boolean, true - successful, false - unsuccessful  
> msg: string, error message in case of flg being false  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_conn:commit();
> #### DESCRIPTION:
> Commits the insert(s), update(s) and delete(s) done in the transaction
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> flg: boolean, true - successful, false - unsuccessful  
> msg: string, error message in case of flg being false  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_conn:rollback();
> #### DESCRIPTION:
> Rolls back the insert(s), update(s) and delete(s) done in the transaction
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> flg: boolean, true - successful, false - unsuccessful  
> msg: string, error message in case of flg being false  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_conn:reset\_connection\_error();
> #### DESCRIPTION:
> Resets the [connection handle](https://github.com/Tekenlight/service_utils/wiki/ev_postgres#ev_postgres_conn) so that it can be reused for other operations
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> none
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_conn:prepare(sql\_stmt);
> #### DESCRIPTION:
> Prepares the input SQL statement for execution in the database reuses the cached statement if already present and the prepared statment is cached for further usage  
>
> #### PARAMETERS:
> sql\_statement: string  
>
> #### RETURN:
> stmt: table, [prepared statement](https://github.com/Tekenlight/service_utils/wiki/ev_postgres#ev_postgres_stmt)
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_conn:close\_open\_cursors();
> #### DESCRIPTION:
> Closes any open cursors in the database transaction session
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> flg: boolean, true - successful, false - unsuccessful  
> msg: string, error message in case of flg being false  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_conn:get\_systimestamp();
> #### DESCRIPTION:
> Gets the current system time, it is expected that the clock on host on which application service is running is synchronized with that of the host on which database is running
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> time: userdata, CDATA of type (char\*) representing "datetime|tz"  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_conn:get\_sysdate();
> #### DESCRIPTION:
> Gets the current system date, it is expected that the clock on host on which application service is running is synchronized with that of the host on which database is running
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> date: userdata, CDATA of type (char\*) representing "date|tz"  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_conn:get\_sequence\_nextval(seq\_name);
> #### DESCRIPTION:
> Gets the next value of the given sequence definied in the database
>
> #### PARAMETERS:
> seq\_name: string, name of the sequence  
>
> #### RETURN:
> nextval: userdata, CDATA of type (int64\_t)  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_conn:open\_cursor(cursor\_id, sql\_stmt, ...);
> #### DESCRIPTION:
> Prepares the input SQL statement for execution and opens a cursor with the SQL statement and identified by the passed cursor\_id
>
> #### PARAMETERS:
> cusor\_id: string  
> sql\_statement: string  
>
> #### RETURN:
> cur: table, [cusror handle](https://github.com/Tekenlight/service_utils/wiki/ev_postgres#ev_postgres_cursor)
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


## ev\_postgres\_stmt
### ev\_postgres\_stmt:execute(...);
> #### DESCRIPTION:
> Executes the prepared statement using the bind variables passed as arguments 
>
> #### PARAMETERS:
> ...: vararg, bind variables of various types, which will be used to execute the SQL statement
>
> #### RETURN:
> flg: boolean, true - successful, false - unsuccessful  
> msg: string, error message in case of flg being false  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_stmt:affected();
> #### DESCRIPTION:
> Returns the number of rows affected by the SQL statement that has got executed, this is applicable in case of INSERT, UPDATE and DELETE operations
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> num: number
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_stmt:fetch\_result();
> #### DESCRIPTION:
> Fetches the next incremental record from the result set, if the record exists
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> rec: table, tuple (array) of result fields
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_stmt:columns();
> #### DESCRIPTION:
> Fetches the column names returned by the ev\_postgres\_stmt.fetch\_result operation
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> columns: table, array of column names
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_stmt:map(res\_tuple, col\_map);
> #### DESCRIPTION:
> Maps the data returned by ev\_postgre\_stmt.fetch\_result to the fields mentioned in col\_map according to position
>
> #### PARAMETERS:
> res\_tuple: table, tuple returned from ev\_postgre\_stmt.fetch\_result
> col\_map: table, tuple of field names
>
> #### RETURN:
> record: table, result object, indexed by field names  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_stmt:close();
> #### DESCRIPTION:
> Closes the Postgresql statement and initiates garbage collection
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> none
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


## ev\_postgres\_cursor
A cursor is opened using the function [ev\_postgres\_conn:get\_sequence\_nextval(seq\_name)](https://github.com/Tekenlight/service_utils/wiki/ev_postgres#ev_postgres_connopen_cursorcursor_id-sql_stmt-)


### ev\_postgres\_cursor:fetch\_all();
> #### DESCRIPTION:
> Fetches all the records as reclared by the cursor in a single go
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> cur\_res: table, [cursor result](https://github.com/Tekenlight/service_utils/wiki/ev_postgres#ev_postgres_cursor_res) that can be iterated over  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_cursor:fetch\_next\_set(props);
> #### DESCRIPTION:
> Fetches a set of records from the cursor based on parameters given in the argument
> * If props is passed as nil then all the records of the cursor are fetched from the current position in the cursor
> * If props.num_\recs is is passed as nil or 0, then all the records of the cursor are fetched from the current position in the cursor, else as many records will be fetched
> * If props.num_\recs is is passed as nil or 0, then all the records of the cursor are fetched from the current position in the cursor
> * If props.offset is is passed as nil or 0, then fetch will be commenced from the first record, else fetch will commence from the mentioned offset.
>
> #### PARAMETERS:
> props: table, {offset, num\_recs}  
>
> #### RETURN:
> cur\_res: table, [cursor result](https://github.com/Tekenlight/service_utils/wiki/ev_postgres#ev_postgres_cursor_res) that can be iterated over  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_cursor:fetch\_rec();
> #### DESCRIPTION:
> Fetches an incremental record from the cusror from the current position in the cursor
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> cur\_rec: table, tuple of fields as retured based on the SQL query of the cursor.  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_cursor:close();
> #### DESCRIPTION:
> Closes the open cursor
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> none
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


## ev\_postgres\_cursor\_res
The cursor result is obtained by calling the function [ev\_postgres\_cursor:fetch\_next\_set(props)](https://github.com/Tekenlight/service_utils/wiki/ev_postgres#ev_postgres_cursorfetch_next_setprops)


### ev\_postgres\_cursor\_res:fetch\_rec();
> #### DESCRIPTION:
> Fetches an incremental record from the cusror from the current position in the cursor
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> cur\_rec: table, tuple of fields as retured based on the SQL query of the cursor.  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_cursor\_res:map();
> #### DESCRIPTION:
> Maps the data returned by ev\_postgres\_cursor\_res:fetch\_rec to the fields mentioned in col\_map according to position
>
> #### PARAMETERS:
> res\_tuple: table, tuple returned from ev\_postgre\_stmt.fetch\_result
> col\_map: table, tuple of field names
>
> #### RETURN:
> record: table, result object, indexed by field names  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_postgres\_cursor\_res:close();
> #### DESCRIPTION:
> Closes the open cursor
>
> #### PARAMETERS:
> none
>
> #### RETURN:
> none
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism






