Utility class to support implementation of operation methods of the evlua websocket module (ping, pong, message handling)

## Synopsis
```
local ws_util = require("service_utils.WS.ws_util");
```


## Data related Methods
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

### ws.send_msg(conn, msg);
> ###### DESCRIPTION:
> Sends a string message over an establised WEBSOCKET
>
> ###### PARAMETERS:
> conn: table, [web_socket connection](https://github.com/Tekenlight/service_utils/wiki/web_socket#ws_connection)
> msg: string
>
> ###### RETURN:
> meta_data: table, containing details of the message sent

### ws.close(conn);
> ###### DESCRIPTION:
>
> Closes the given WEBSOCKET
>
> ###### PARAMETERS:
> conn: table, [web_socket connection](https://github.com/Tekenlight/service_utils/wiki/web_socket#ws_connection)
>
> ###### RETURN:
> send_meta: table, metatada of the message sent to peer for closing the WEBSOCKET session

### ws.ping(conn, [payload]);
> ###### DESCRIPTION:
> Sends a ping frame along with a given string payload
>
> ###### PARAMETERS:
> conn: table, [web_socket connection](https://github.com/Tekenlight/service_utils/wiki/web_socket#ws_connection)
> [payload]: string, optional
>
> ###### RETURN:
> send_meta: table, metatada of the message sent to peer for closing the WEBSOCKET session

## Methods to help manage WEBSOCKETS in a pool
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
> connection.\_ss(stream socket) should be a userdata and should not be nil
