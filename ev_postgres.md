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
* string
* double
* boolean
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
### ev\_postgres\_conn:begin()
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


### ev\_postgres\_conn:commit()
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


### ev\_postgres\_conn:rollback()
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


### ev\_postgres\_conn:reset\_connection\_error()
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


### ev\_postgres\_conn:prepare(sql\_stmt)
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


### ev\_postgres\_conn:close\_open\_cursors()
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


### ev\_postgres\_conn:get\_systimestamp()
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


### ev\_postgres\_conn:get\_sysdate()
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


### ev\_postgres\_conn:get\_sequence\_nextval(seq\_name)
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


## ev\_postgres\_stmt
### ev\_postgres\_stmt:execute(...)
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


## ev\_postgres\_cursor


## ev\_postgres\_cursor\_res


