## <u> pool_repos: </u>

A framework to manage multiple connection pools, hence the name pool respository.
{ ( name, repository) }, where each repository is a set of socket connection pools { (name, pool) }
and a pool is a list of connected socket handles

This framework depends upon the underlying evpoco library [evl pool repository](https://github.com/Tekenlight/evpoco/wiki/Client-Socket-Pool-Repository)

## Synopsis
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
### pool_repos:add_to_pool(name, ss);
> ###### DESCRIPTION:
> Adds a connection to the pool (identified by name).
>
> ###### PARAMETERS:
> name: string
> ss: userdata, handle to connected socket
>
> ###### RETURN:
> none

### pool_repos:get_from_pool(name);
> ###### DESCRIPTION:
> Gets a connection from the pool for exclusive usage of the caller.
>
> ###### PARAMETERS:
> name: string, pool identifier
>
> ###### RETURN:
> ss: userdata, handle to client socket

### pool_repos:share_from_pool(name);
> ###### DESCRIPTION:
> Gets a connection from the pool for shared  usage by the caller.
> The same socket handle can be shared by multiple threads.
> This is useful in case of WEBSOCKET implementation of evlua, which
> supports the same socket handle being concurrently used by more than one thread
>
> ###### PARAMETERS:
> name: string, pool identifier
>
> ###### RETURN:
> ss: userdata, handle to client socket

