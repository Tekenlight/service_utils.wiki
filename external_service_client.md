Client class for interfacing with REST end points (as against service\_client which acts as a client for service\_utils based REST end points hosted within the internal network)

It is expected that the interface to the service is available as an IDL spec and correpsonding code generation has taken place.

### external_service_client.make_connection(inp);
> #### DESCRIPTION:
> This function establish connection based on the given port and url.
>
> #### PARAMETERS:
> inp: table, {secure (boolean), url, port }
>
> #### RETURN:
> conn: table with methods send_request, recv_response   


### external_service_client.transceive(client, headers, inp);
> #### DESCRIPTION:
> Manages the sending of request and receiving of response to a REST endpoint
> Any error handling is done, within
>
> #### PARAMETERS:
> client: table returned by the function [external_service_client.make_connection](https://github.com/Tekenlight/service_utils/wiki/external_service_client#external_service_clientmake_connectioninp)    
> headers: table, a set of header field names and values, to be passed to the end point   
> inp: table, containing fields {product_name, module_name, class_name, method_name, request_obj }   
>        request\_obj if present will get serialized to JSON based on schema specified in the IDL
>
> #### RETURN:
> status: boolean, true if successful, false otherwise  
> obj: Response deserialized table (based on schema)  
> hdrs: Response headers  
> client: the service client object used for sending and receiving the messages, returned for the purposes of caching if any   


### external_service_client.transceive_using_client(context, inp, client);
> #### DESCRIPTION:
> Manages the sending of request and receiving of response to a REST endpoint using the client passed
> Any error handling is done, within
>
> #### PARAMETERS:
> context: table, [user\_context](https://github.com/Tekenlight/service_utils/wiki/user-Context)  
> inp: table, containing fields {product_name, module_name, class_name, method_name, request_obj }   
> client: table returned by the function [external_service_client.make_connection](https://github.com/Tekenlight/service_utils/wiki/external_service_client#external_service_clientmake_connectioninp)    
>        request\_obj if present will get serialized to JSON based on schema specified in the IDL
>
> #### RETURN:
> status: boolean, true if successful, false otherwise  
> obj: Response deserialized table (based on schema)  
> http_status: integer, one of 200, 300, 400, 500 series  
> hdrs: Response headers  
> client: the service client object used for sending and receiving the messages, returned for the purposes of caching if any   



