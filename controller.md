Super controller of REST API requests.  
Acts as a single point of entry for all REST API requests   

## Assumptions / Constraints / Requirements
* REST endpoints must be specified using [IDL](https://github.com/Tekenlight/service_utils/wiki/idldef), further [gidl](https://github.com/Tekenlight/service_utils/wiki/gidl) must be run on the IDL file and the generated lua code must be deployed in LUA\_PATH (environmental variable that specifies lua deployment path)
* Request and response bodies (JSON) must be specified in XSD, further [gxsd](https://github.com/Tekenlight/lua_schema/wiki) must be run on the XSD files and the generated files must be deployed in LUA\_PATH (environmental variable that specifies lua deployment path)
* Each query param if present, must be defined as a schema element in the XSD
* URL of the request specifies the path of the request lua handler and the method in the request handler (last part of the URL is the method and path till the last part is the request handler classes). This is used to instantiate the request handler (using require function of lua) as well as to instantiate the interface stub generated using IDL

## Relevant properties
* service\_utils.REST.controller.appBasePath: string: incremental path to be prepended to the path in the URL in the request
* service\_utils.REST.controller.appBasePathNotToBeUsed: boolean, to control the usage of service\_utils.REST.controller.appBasePath
* service\_utils.REST.controller.noAuthUrls: string, (JSON) { urls: [strings] }. Specifies the set of URLS for which authentication will not be performed. e.g. { urls : [ "url1", "url2" ] }

## Processing


## rest\_controller.handle\_request(request, response);
> #### DESCRIPTION:
> Single poing of entry for request handling in service\_utils framework.
> Invokes appropriate REST endpoint implementation class developed in lua  
>
> #### PARAMETERS:
>  request, response
>
> #### RETURN:
> none
>
> #### ERROR:
> Badly formed URL(if uri is nil).   
> Unable to deduce Controller class name and/or method(if class\_name or func is nil which is extracted from url parts).   
> Unable to derserialize JSON, schema not specified.   
> Null message received, while expecting one(If request object doesn't have record, while the request is expecting one).   
> Invalid error code returned <ret_status>.(When ret\_status is not a number or 200 < ret < 500).   
> Protocal not supported.
> Protocol not supported in socket implementation.
