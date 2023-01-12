##### REST
Collection of classes useful in handling of REST requests, making new ones as well as responding to incoming requests

* gidl : Tool to specify as well as generate REST API mapping.
* context_harness: Class to create a new operating context object, which is an input to all methods implementing REST API.
* service_client: REST client for interfacing serices which are within one LAN.
* external_service_client: REST client for interfacing services across internet.
* controller: provides single point of entry to all REST requests "handle_request", to which handle to request and response are passed. This in turn locates the lua class and method to be run for the request based on url.