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
> client: table   
> headers: table   
> input: table
>
> #### RETURN:
> function status, response object, http_status, headers, client


