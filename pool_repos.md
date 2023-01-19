### <u> pool_repos: </u>

A framework to manage multiple connection pools, hence the name pool respository.
{ ( name, repository) }, where each repository is a set of socket connection pools { (name, pool) }
and a pool is a list of connected socket handles

This framework depends upon the underlying evpoco library [evl pool repository](https://github.com/Tekenlight/evpoco/wiki/Client-Socket-Pool-Repository)

Synopsis
```
local pool_repos_lib = require('service_utils.common.pool_repos');

local pool_repos = pool_repos_lib.new(repos_name, sharable);
repos_name: string
sharable: boolean
```

## Initialization of a new pool

### pool_repos_lib.new();

> ###### DESCRIPTION:
> Creates a new pool of connections. By default allow_sharing flag is set to false(if not specified).
>
> ###### PARAMETERS:
> poolname: string  
> allow_sharing: boolean (true if user wants to enable sharing of connections in the pool)
>
> ###### RETURN:
> pool: table, representative of a connection pool

## Operations on a pool
### add_to_pool;

> ###### DESCRIPTION:
>
> Adds a connection to the pool.
>
> ###### PARAMETERS:
>
> connection object: table \
> name of the pool: string \
> ss: handle to client socket
>
> ###### RETURN:
>
> \*adds a connection to the pool
>
> ###### ERROR:
>
> connection object should be a table and not nil \
> connection_object.\_pool should be a userdata and not nil \
> name of the pool should be a string and not nil \
> ss should be a userdata and not nil \

### get_from_pool;

> ###### DESCRIPTION:
>
> Gets a connection from the pool.
>
> ###### PARAMETERS:
>
> connection object: table \
> name of the pool: string
>
> ###### RETURN:
>
> ss: handle to client socket
>
> ###### ERROR:
>
> connection object should be a table and not nil \
> connection_object.\_pool should be a userdata and not nil \
> Name should be a string and not nil \
> connection_object.allow_sharing sharing should be true \

### share_from_pool;

> ###### DESCRIPTION:
>
> Shares a connection from the pool.
>
> ###### PARAMETERS:
>
> connection object: table \
> name: string
>
> ###### RETURN:
>
> ss: handle to client socket
>
> ###### ERROR:
>
> connection object should be a table and not nil \
> connection_object.\_pool should be a userdata and not nil \
> Name should be a string and not nil \ 
> connection_object.allow_sharing sharing should be true \

