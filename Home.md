service_utils is a layer of lua code in evlua

The lua components built on top of evpoco provide an interface to evpoco components to lua and provide certain additional features, together necessary for developing a evlua "web application" as well as a "standalone application".

The general assumption in the applications is that IO is event driven and cooperative multi-tasking is achieved, while having a fixed number of underlying OS threads.

The library itself depends on a host of other libraries listed within this document. Most significant ones being luaffifb, lua_schema, efio

##### Components
1. [common](https://github.com/Tekenlight/service_utils/wiki/Common)
2. [jwt](https://github.com/Tekenlight/service_utils/wiki/jwt)
3. [WS (Web Sockets)](https://github.com/Tekenlight/service_utils/wiki/Web-Sockets)
4. [email client](https://github.com/Tekenlight/service_utils/wiki/email_client)
5. [schemarules](https://github.com/Tekenlight/service_utils/wiki/schemarules)
6. [orm](https://github.com/Tekenlight/service_utils/wiki/orm)
7. [db](https://github.com/Tekenlight/service_utils/wiki/db)
8. [REST](https://github.com/Tekenlight/service_utils/wiki/REST)
9. [Package](https://github.com/Tekenlight/service_utils/wiki/Package)
