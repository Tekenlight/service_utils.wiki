##### ws_util
It is  a class to close, ping, send and receive messages, access websockets from pool. Each method in the class can be invoked when the connection is upgraded to a WebSocket.

- #### ws.send_msg :
  > ###### DESCRIPTION :
  >
  > This method is used to send a message through a given connection. Since, WebSockets enables bidirectional flow of data, any of the entity, server or client can be a sender of message.
  >
  > ###### PARAMETERS :
  >
  > connection(can be retrieved using function ws_util.get_ws_from_pool) : table \
  > msg(msg object) : table
  >
  > ###### RETURN :
  >
  > object(containing information such as size of msg, flags, use_mask_flag etc) : table
  >
  > ###### ERROR :
  >
  > connection object should be a table. \ 
  > connection should have an element _ss(stream socket) which should not be nil. \
  > msg should not be nil and should be a string. \

- #### ws.close :
  > ###### DESCRIPTION :
  >
  > This method closes a particular connection between hosts.
  >
  > ###### PARAMETERS :
  >
  > connection(can be retrieved using function ws_util.get_ws_from_pool)  : table
  >
  > ###### RETURN :
  >
  > returns object(containing information such as size of msg, flags, use_mask_flag etc) : table
  >
  > ###### ERROR :
  >
  > connection object should be a table.

- #### ws.ping :
  > ###### DESCRIPTION :
  >
  > The function enables either of the host to send a ping to the other, in return that host(client/server) recieves a pong. And, hence both the client and server will be assured that the connection is intact. 
  >
  > ###### PARAMETERS :
  >
  > connection(can be retrieved using function ws_util.get_ws_from_pool)  : table \
  > payload : string
  >
  > ###### RETURN :
  >
  > returns object(containing information such as size of msg, flags, use_mask_flag etc) : table
  >
  > ###### ERROR :
  >
  > connection object should be a table. \
  > payload must be a string.

- #### ws_util.get_ws_from_pool : 
  > ###### DESCRIPTION :
  >
  > The function is used to get a connection from a pool of connections based on the name of the websocket. 
  >
  > ###### PARAMETERS :
  >
  > wsname(Name of the websocket) : string
  >
  > ###### RETURN :
  >
  > object(containing socket stream and shared_flag) : table. or nil \
  >
  >
  > ###### ERROR :
  >
  > Name of the wesocket should not be nil.

- #### ws_util.add_ws_to_pool : 
  > ###### DESCRIPTION :
  >
  > The function adds a connection to a connection pool.
  >
  > ###### PARAMETERS :
  >
  > connection(can be retrieved using function ws_util.get_ws_from_pool)  : table \
  > name(name of the websocket to be added) : string
  >
  > ###### RETURN :
  >
  > nil \
  >
  >
  > ###### ERROR :
  >
  > connection object should not be nil and should be a table. \
  > name of the connection should not be nil and should be a string. \
  > connection._ss(stream socket) should be a userdata and should not be nil