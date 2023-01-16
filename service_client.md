REST client for interfacing services which are within one LAN.

* ### service_client.get_interface_method_properties :

  > ###### DESCRIPTION :
  >
  > Returns interface class and method properties for a particular set of module name, class name, method name and product name.
  >  
  > ###### PARAMETERS :
  >
  > connection object, input object(module name, class name, method name, product name)
  >
  > ###### RETURN :
  >
  > method properties, interface class
  >
  > ###### ERROR :
  >
  > module name, class name, method name, product name should not be nil and should be a string.
  > Invalid method <class_name>.<method_name>(If the name of the method does not match).

* ### service_client.core_transcieve :

  > ###### DESCRIPTION :
  >
  > This is the main method that handles the request and returns the response from the server.
  >  
  > ###### PARAMETERS :
  >
  > context object, rest_client, uri, headers, request json
  >
  > ###### RETURN :
  >
  > status, response_json, http_status, headers
  >
  > ###### ERROR :
  >
  > headers should be a table
  > uri and request json should be string

* ### service_client.prepare_request_json :

  > ###### DESCRIPTION :
  >
  > It prepares the request json based on the input object provided in the parameter. This request is then sent to the server.
  >  
  > ###### PARAMETERS :
  >
  > context, method properties, input object(containing the request_object)
  >
  > ###### RETURN :
  >
  > request json
  >
  > ###### ERROR :
  >
  > input request_object should not be nil and should be a table.

* ### service_client.make_connection_to_internal_host :

  > ###### DESCRIPTION :
  >
  > This function makes connection with the internal host.
  >  
  > ###### PARAMETERS :
  >
  > context object, service name, clear_cache_on_failure
  >
  > ###### RETURN :
  >
  > client object
  >
  > ###### ERROR :
  >
  > service_name should be a string.
  > clear_cache_on_failure should be a boolean value.
  > Could not resolve host address for <service_name> from CONFIG SERVICE.
  > HOST CONFIG FOR ["..service_name.."] NOT FOUND.

* ### service_client.prepare_headers :

  > ###### DESCRIPTION :
  >
  > This function prepares the header to be sent with the request.
  >  
  > ###### PARAMETERS :
  >
  > method properties
  >
  > ###### RETURN :
  >
  > prepared header
  >
  > ###### ERROR :
  >
  > method properties should be a table

* ### service_client.prepare_uri :

  > ###### DESCRIPTION :
  >
  > This function prepare the uri object(Uniform Resource Interface) which is an input to all methods implementing REST API
  >  
  > ###### PARAMETERS :
  >
  > context, input object
  >
  > ###### RETURN :
  >
  > uri object
  >
  > ###### ERROR :
  >
  > input object should be a table
  > input_object.module_name should be a string and should not be nil.
  > input_object.product_name should be a string and should not be nil.
  > input_object.query_params should be a string and should not be nil.

* ### service_client.prepare_response_obj :

  > ###### DESCRIPTION :
  >
  > This function prepares the response object out of the response json which comes from the server.
  >  
  > ###### PARAMETERS :
  >
  > context, method_properties, response_json
  >
  > ###### RETURN :
  >
  > response object
  >
  > ###### ERROR :
  >
  > method properties should be a table.
  > response_json should be a string and should not be nil.

* ### service_client.transceive_using_client :
* ### service_client.transceive :