Utility to make connection to a database
```
local ev_db = require('service_utils.db.ev_database');
```

## Methods

### ev\_db..make\_db\_connection(db\_name);
> #### DESCRIPTION:
> Establishes connection to a given database name
> It is assumed that the database client params are already initialized using [client\_params](https://github.com/Tekenlight/service_utils/wiki/client_params)
>
> #### RETURN:
> conn: table, connection handle to the given database  
>
> #### ERROR:
> Throws exceptions if any

