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
> ###### DESCRIPTION
> Returns interface class and method properties for a particular service method identified by (product, module, class, method).
>  
> ###### PARAMETERS
> context : table, [user_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)   
> inp: table, containing members {product_name, module_name, class_name, method_name}   
>
> ###### RETURN
> As definition of [idl spec](https://github.com/Tekenlight/service_utils/wiki/gidl)  
> method_properties: table  
> interface_class: table
>
> ###### ERROR
> module name, class name, method name, product name should not be nil and should be a string.
> Invalid method <class_name>.<method_name>(If the name of the method does not match).


### service_client.core_transcieve;
> ###### DESCRIPTION
>
> This is the main method that handles the request and returns the response from the server. Two more functions are same and calls core_transcieve, user can call any of the two function depending upon what all information is available: 
> * service_client:transcieve_using_client(context, inp, client)
> * service_client:transcieve(context, inp, clear_cache_on_failure)
>
> ###### PARAMETERS
>
> context object : table   
> rest_client : table   
> uri : string   
> headers : table   
> request json : string
>
> ###### RETURN
>
> status, response_json, http_status, headers
>
> ###### ERROR
>
> headers should be a table
> uri and request json should be string


### service_client.prepare_request_json;
> ###### DESCRIPTION
>
> It prepares the request json based on the input object provided in the parameter. This request is then sent to the server.
>  
> ###### PARAMETERS
>
> context : table   
> method properties : table   
> input object(containing the request_object) : table
>
> ###### RETURN
>
> request json
>
> ###### ERROR
>
> input request_object should not be nil and should be a table.


### service_client.make_connection_to_internal_host;
> ###### DESCRIPTION
>
> This function makes connection with the internal host.
>  
> ###### PARAMETERS
>
> context object : table   
> service name : string   
> clear_cache_on_failure : boolean
>
> ###### RETURN
>
> client object
>
> ###### ERROR
>
> service_name should be a string.
> clear_cache_on_failure should be a boolean value.
> Could not resolve host address for <service_name> from CONFIG SERVICE.
> HOST CONFIG FOR ["..service_name.."] NOT FOUND.


### service_client.prepare_headers;
> ###### DESCRIPTION
>
> This function prepares the header to be sent with the request.
>  
> ###### PARAMETERS
>
> method properties : string
>
> ###### RETURN
>
> prepared header
>
> ###### ERROR
>
> method properties should be a table


### service_client.prepare_uri;
> ###### DESCRIPTION
>
> This function prepare the uri object(Uniform Resource Interface) which is an input to all methods implementing REST API
>  
> ###### PARAMETERS
>
> context : table   
> input object : table
>
> ###### RETURN
>
> uri object
>
> ###### ERROR
>
> input object should be a table
> input_object.module_name should be a string and should not be nil.
> input_object.product_name should be a string and should not be nil.
> input_object.query_params should be a string and should not be nil.


### service_client.prepare_response_obj;
> ###### DESCRIPTION
>
> This function prepares the response object out of the response json which comes from the server.
>  
> ###### PARAMETERS
>
> context : table   
> method_properties : string   
> response_json : table
>
> ###### RETURN
>
> response object
>
> ###### ERROR
>
> method properties should be a table.
> response_json should be a string and should not be nil.

