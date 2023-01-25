Implementation if Redis client prototcol for evlua.

The module uses the underlying evpoco [redis client](https://github.com/Tekenlight/evpoco/wiki/Redis-client) to fulfill the functionality of the interface.

## Synopsis
The calling program should have access to a running Redis cache db instance. The [connection parameters](https://github.com/Tekenlight/service_utils/wiki/client_params) to the database should be configured.

```
local ev_redis_db = require("service_utils.db.ev_redis");
```

The client implementation provides two classes, viz. <b>ev\_redis\_connection and ev\_redis\_db</b>, these classes connection, and database handle respectively.


## ev\_redis\_db
### ev\_redis\_db.open\_connection(host, port, dbname, user, password);
> #### DESCRIPTION:
> Opens a new connection to the Redis server instance
>
> #### PARAMETERS:
> conn: table, [connection handle](https://github.com/Tekenlight/service_utils/wiki/ev_redis#ev_redis_connection)   
>
> #### RETURN:
> params: table, parameter data  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism



## ev\_redis\_connection

