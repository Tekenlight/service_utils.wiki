##### REST
Service utils makes it easy to develop, host and interface with REST service APIs. The features of REST module solve some of the repititive requirements of making service calls.

evlua platform provides a facility by which it is possible for each instance coming up to register the availablily of the services within the instance to a central REDIS cache. This cache acts as a mechanism to resolve URL information of services to host and port. The information here is subsequently used to acquire the IP and port of services in order to make TCP connections.

1. [controller](https://github.com/Tekenlight/service_utils/wiki/controller):  The controller acts as a server skeleton and is the single point of entry for all REST-HTTP requests. It provides for implementation of some of the repetitive requirements of all REST API implementations.
	1. Routing of requests to correct implementation class
	2. Authentication and authorization chekcs
	3. Error handling
	4. Marshalling and unmarshalling JSON messages to lua tables
	5. Database transaction management
	6. Access to databases via connection pools
2. [Service client](https://github.com/Tekenlight/service_utils/wiki/service_client): Class to interface with services that are developed using the faclities of service_utils and hosted within the same network of the installation.
2. [External service client](https://github.com/Tekenlight/service_utils/wiki/external_service_client): Class to interface with services that are developed third parties and/or hosted outside the network of the currentl installation
3. Some of the other features of rest module are
	* [gidl](https://github.com/Tekenlight/service_utils/wiki/gidl):
	* [context\_harness](https://github.com/Tekenlight/service_utils/wiki/context_harness)
