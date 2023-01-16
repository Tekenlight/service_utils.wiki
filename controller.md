This utility provides single point of entry to all REST requests "handle_request", to which handle to request and response are passed. This in turn locates the lua class and method to be run for the request based on url.

* ### rest_controller.handle_service_request :

  > ###### DESCRIPTION :
  >
  > This method handles service request by splitting the url and using each part. handle_service_request returns the response along with the status.
  >
  > ###### PARAMETERS :
  >
  >  request, response
  >
  > ###### RETURN :
  >
  > nil
  >
  > ###### ERROR :
  >
  > Badly formed URL(if uri is nil).
  > Unable to deduce Controller class name and/or method(if class_name or func is nil which is extracted from url parts).
  > Unable to derserialize JSON, schema not specified.
  > Null message received, while expecting one(If request object doesn't have record, while the request is expecting one).
  > Invalid error code returned <ret_status>.(When ret_status is not a number or 200 < ret < 500)

* ### rest_controller.handle_websocket_upgrade : 
* ### rest_controller.handle_upgrade_request :
* ### rest_controller.handle_request : 