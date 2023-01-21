WS(Web Sockets): 

A module providing acces to WEBSOCKET protocol to evlua platform.  
This provides a nearly complete implementation of [RFC 6455](https://datatracker.ietf.org/doc/html/draft-ietf-hybi-thewebsocketprotocol-17).  
Given a live HTTP session, the interface provides API to upgrade connetion to WEBSOCKET as well as handle the request for upgrade coming from the client.

Facility to specify lua classes is there to enable calling of specified lua methods when different events take place 

1. Upon arrival of the upgrade request at the server, the URL is parsed to deduce the lua class that will handle messages coming on this socket (handler) and the method "init" is invoked on the handler. Upon different events of WEBSOCKET viz. ping, pong, data fraame, approriate methods on the handler are invoked (handle_ping, handle_pong, handle_message).  
**Note**: that this class has to be stateless, i.e. it can only be a collection of related methods and not contain any global state, because the lua_State within which handler instance is present may get terminated and a new lua_State may be used in subsequent processing of requests. All
   state related information must be persisted in order to be availbale in processing of subsequent messages
2. Similarly on the client side, it is possible to specify a message handler, which deals with various events that take place on a WEBSOCKET


* [web_socket](https://github.com/Tekenlight/service_utils/wiki/web_socket)
* [ws_util](https://github.com/Tekenlight/service_utils/wiki/ws-util)
