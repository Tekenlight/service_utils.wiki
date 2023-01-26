## Synopsis
Utility class to create a new operating context object.
This class useful in [service\_utils.REST.controller](https://github.com/Tekenlight/service_utils/wiki/controller) and standalone evlua programs where an operating context needs to be established.

```
local context_harness = require('service_utils.REST.context_harness');
```

## Methods:

### context\_harness.prepare\_uc(databases, module\_path, jwt\_token);
> ###### DESCRIPTION:
> Prepares a [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context) object using the inputs provided
> This method is useful in standalone evlua programs  
>
> ###### PARAMETERS:
> databases: table, array of database names to which connection has to be established  
> module\_path: string, module path of the calling program   
> jwt\_token: string 
>
> ###### RETURN:
> [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context): table


### context\_harness.prepare\_uc\_REST(request, url\_parts);
> ###### DESCRIPTION:
> Partially prepares a [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context) object using the inputs provided, the reamining part if user context is prepared within service\_utils.REST.controller  
> This method is used in [service\_utils.REST.controller](https://github.com/Tekenlight/service_utils/wiki/controller)
>
> ###### PARAMETERS:
> request: userdata, [httprequest](https://github.com/Tekenlight/evpoco/wiki/Request-handling)    
> url\_parts: table
>
> ###### RETURN:
> user\_context: table   



