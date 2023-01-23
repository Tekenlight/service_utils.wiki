## Synposis
REST client for interfacing services which are within a local network

evlua platform provides a facility by which it is possible for each instance coming up to register the availablily of the services within the instance to a central REDIS cache. This cache acts as a mechanism to resolve URL information of services to host and port. The information here is subsequently used to acquire the IP and port of services in order to make TCP connections.

This is vis-a-vis the class [external_service_client](https://github.com/Tekenlight/service_utils/wiki/external_service_client), which is used to make make REST calls to services which are outside of the local network.

The services in this scheme are organized in 3 dimensions as product, module, class. A product can have 1 or more modules, a module can have 1 or more classes and each class has 1 or more methods.

A given interaction with a service will be with a \<product\>.\<module\>.\<class\>.\<method\>, for example, **"AAA.auth.credentials.validate_password"**. The corresponding URL for the service will be **http(s)://.../AAA/auth/credentials/validate_password**

The services mentioned here are described using an interface language IDL, and the tool for generating the interface classes is [gidl](https://github.com/Tekenlight/service_utils/wiki/gidl)

```
local service_client = require('service_utils.REST.external_service_client');
```

### service_client.get_interface_method_properties(context, inp);
> #### DESCRIPTION
> Returns interface class and method properties for a particular service method identified by (product, module, class, method).
>  
> #### PARAMETERS
> context : table, [user_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)   
> inp: table, containing members {product_name, module_name, class_name, method_name}   
>
> #### RETURN
> As definition of [idl spec](https://github.com/Tekenlight/service_utils/wiki/gidl)  
> method_properties: table  
> interface_class: table


### service_client.core_transcieve(context, inp, [clear_cache_on_failure]);
> ##### DESCRIPTION
> Transmits (send) the request and receives the response, blocks until the response is available.
> The method does the following
> 1. Takes the service name and resolves it to host and ip using the REDIS service lookup
> 2. It uses the inputs to get properties of the class and method to be invoked 
> 3. Input data is serrialized to a JSON based on schema (IDL spec)
> 4. Request is sent to the service endpoint
> 5. The received response is handled (for any errors)
> 6. Upon success the response body is deserialized to the schema (IDL spec)
>
> ##### PARAMETERS
> context: table, [user_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)   
> inp: table containing members {service_name, product, module, class, method}  
>
> ##### RETURN
> status, response_json, http_status, headers
>
> ##### ERROR
>
> headers should be a table
> uri and request json should be string


