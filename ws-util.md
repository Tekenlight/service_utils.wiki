Utility class to support implementation of operation methods of the evlua websocket module (ping, pong, message handling)

## Synopsis
```
local ws_util = require("service_utils.WS.ws_util");
```




## Methods
### ws.send_frame(inp);
> ###### DESCRIPTION:
> Sends a frame of data over a connected WEBSOCKET
>
> ###### PARAMETERS:
> inp: table, containing the following fields
> * ss: userdata(streamsocket), handle to WEBSOCKET
> * size: integer, size of data to be sent
> * buf: userdata, cdata, allocated memory buffer
> * use_mask: boolean
>
> ###### RETURN:
> inp: table, The input table is updated with more information and returned


### ws.recv_frame(conn);
> ###### DESCRIPTION:
> Receives a frame of data from a connected WEBSOCKET
>
> ###### PARAMETERS:
> conn: table, [web_socket connection](https://github.com/Tekenlight/service_utils/wiki/web_socket#ws_connection)
>
> ###### RETURN:
> msg: table, containing the following fields of significance
> * buf: userdata, memory buffer with received bytes from WEBSOCKET
> * payload_len: integer, size of data in buf

### ws.send_msg(conn, msg);
> ###### DESCRIPTION:
> Sends a string message over an establised WEBSOCKET
>
> ###### PARAMETERS:
> conn: table, [established WEBSOCKET](https://github.com/Tekenlight/service_utils/wiki/web_socket#ws_connection)
> msg: string
>
> ###### RETURN:
> meta_data: table, containing details of the message sent
>
> ###### ERROR:
>
> connection object should be a table.   
> connection should have an element ss (stream socket) which should not be nil.   
> msg should not be nil and should be a string.

### ws.close;
> ###### DESCRIPTION:
>
> This method closes a particular connection between hosts.
>
> ###### PARAMETERS:
>
> connection(can be retrieved using function ws_util.get_ws_from_pool) : table
>
> ###### RETURN:
>
> returns object(containing information such as size of msg, flags, use_mask_flag etc): table
>
> ###### ERROR:
>
> connection object should be a table.

### ws.ping;
> ###### DESCRIPTION:
>
> The function enables either of the host to send a ping to the other, in return that host(client/server) recieves a pong. And, hence both the client and server will be assured that the connection is intact. 
>
> ###### PARAMETERS:
>
> connection(can be retrieved using function ws_util.get_ws_from_pool) : table   
> payload: string
>
> ###### RETURN:
>
> returns object(containing information such as size of msg, flags, use_mask_flag etc): table
>
> ###### ERROR:
>
> connection object should be a table.   
> payload must be a string.

### ws_util.get_ws_from_pool;
> ###### DESCRIPTION:
>
> The function is used to get a connection from a pool of connections based on the name of the websocket. 
>
> ###### PARAMETERS:
>
> wsname(Name of the websocket): string
>
> ###### RETURN:
>
> object(containing socket stream and shared_flag): table. or nil   
>
>
> ###### ERROR:
>
> Name of the wesocket should not be nil.

#### ws_util.add_ws_to_pool;
> ###### DESCRIPTION:
>
> The function adds a connection to a connection pool.
>
> ###### PARAMETERS:
>
> connection(can be retrieved using function ws_util.get_ws_from_pool) : table   
> name(name of the websocket to be added): string
>
> ###### RETURN:
>
> nil
>
> ###### ERROR:
>
> connection object should not be nil and should be a table.   
> name of the connection should not be nil and should be a string.   
> connection._ss(stream socket) should be a userdata and should not be nil
