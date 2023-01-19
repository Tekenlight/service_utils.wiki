##### web_socket
WebSocket is bidirectional, a full-duplex protocol that is used in the same scenario of client-server communication.It is a stateful protocol, which means the connection between client and server will keep alive until it is terminated by either party (client or server). After closing the connection by either of the client and server, the connection is terminated from both ends. 

web_socket is a class to connect fresh and accept incoming websocket connection requests.

- #### ws.accept :
  > ###### DESCRIPTION :
  >
  > This method accepts an incoming connection request to upgrade a connection.
  >
  > ###### PARAMETERS :
  >
  > request : table \
  > response : table \
  > user_context : table
  >
  > ###### RETURN :
  >
  > true(if connection is accepted) / false(if connection fails). \
  > reponse object is updated with response status and header fields (status:101[success] status:400[failure])
  >
  > ###### ERROR :
  >
  > Missing Sec-WebSocket-Version(tells the server, the subprotocols that are supported in a particular version) in handshake request(If Websocket version is not present in the request header). \
  > Unsupported WebSocket version requested(version 13 is used). \
  > Missing Sec-WebSocket-Key in handshake request(if Sec-WebSocket key is not present in the request). \
  > Path empty: Unable to deduce message handler(if the request does not have a url or is nil).

- #### ws.connect :
  > ###### DESCRIPTION :
  >
  > This function upgrades a connection to websocket between client and server. 
  >
  > ###### PARAMETERS :
  >
  > input : table, containing following elements : 
  > * input.url : string
  > * input.credentials : table
  > * input.msg_handler : string
  > * input.hdrs : table
  > * input.external : boolean
  > * input.secure : string
  > * input.timeout : number
  > 
  > ###### RETURN :
  > connection table, response status, response headers
  >
  > ###### ERROR :
  >
  > Assertions : all the above parameters should be not nil and should be of correct type. \
  > No Connection: Upgrade header in handshake response(response header does not contain Connection key or it's value is not equal to Upgrade). \
  > No Upgrade : websocket header in handshake response(response header does not contain Upgrade key or it's value is not equal to websocket). \
  > Invalid or missing Sec-WebSocket-Accept header in handshake response(response header does not contain Sec-WebSocket-Accept key or it's value is not equal to nonce).

- #### ws.handle_msg :
  > ###### DESCRIPTION :
  >
  > This function is invoked at the receiver side. Since, websocket is a bidirectional full duplex function, both client and server can recieve messages. 
  >
  > ###### PARAMETERS :
  > request, response
  > 
  > ###### RETURN :
  > nil
  >
  > ###### ERROR :
  >
  > Invalid Op_Code(Op code in the accepted stream socket object is not equal to 0x09(frame_op_ping))