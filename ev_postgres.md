Implementation if Postgresql client prototcol for evlua.

The module uses the underlying [evpoco postgresql client](https://github.com/Tekenlight/evpoco/wiki/Postgresql-client) to fulfill the functionality of the interface.

## Synopsis
The calling program should have access to a running Posgresql database instance. The [connection parameters](https://github.com/Tekenlight/service_utils/wiki/client_params) to the database should be configured.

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


## ev\_postgres\_stmt


## ev\_postgres\_cursor


## ev\_postgres\_cursor\_res


