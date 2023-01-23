The module provides WEBSOCKET interface to evlua platform. It is a partially complete implementation of [RFC 6455](https://datatracker.ietf.org/doc/html/draft-ietf-hybi-thewebsocketprotocol-17).  

Given a live HTTP session, the interface provides API to upgrade connetion to WEBSOCKET as well as handle the request for upgrade coming from the client.

Facility to specify lua classes is there to enable calling of specified lua methods when different events take place 

1. Upon arrival of the upgrade request at the server, the URL is parsed to deduce the lua class that will handle messages coming on this socket (handler) and the method "init" is invoked on the handler. Upon different events of WEBSOCKET viz. ping, pong, data fraame, approriate methods on the handler are invoked (handle_ping, handle_pong, handle_message).  
**Note**: that this class has to be stateless, i.e. it can only be a collection of related methods and not contain any global state, because the lua_State within which handler instance is present may get terminated and a new lua_State may be used in subsequent processing of requests. All
   state related information must be persisted in order to be availbale in processing of subsequent messages
2. Similarly on the client side, it is possible to specify a message handler, which deals with various events that take place on a WEBSOCKET. This is achieved by using the platform privided function [platform.set_ws_recvd_msg_handler](https://github.com/Tekenlight/evpoco/wiki/Platform#platformset_ws_recvd_msg_handler)
3. The following frame Opcodes are supported TEXT(0x01), BINARY(0x02), CLOSE(0x08), PING(0x09), PONG(0x0a) and the folloing are not CONT(0x00), BITMASK(0x0f), RAW (0x100). NB: Continuation frames are not supported, complete data has to be sent in a single frame.

Lifecycle methods such as connect and accept are impletemented in the lua class **web_socket** and operations are impletemented in the lua class **ws_util**


* [web_socket](https://github.com/Tekenlight/service_utils/wiki/web_socket)
* [ws_util](https://github.com/Tekenlight/service_utils/wiki/ws-util)
