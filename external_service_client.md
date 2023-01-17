REST client for interfacing services across internet.

* ### external_service_client.make_connection :

  > ###### DESCRIPTION :
  >
  > This function establish connection based on the given port and url.
  >
  > ###### PARAMETERS :
  >
  > input(object containing port number, url, secure(boolean)) : table \  
  >
  > ###### RETURN :
  >
  > connection object
  >
  > ###### ERROR :
  >
  > input object should be a table.
  > inp.url should be a string.
  > inp.port should be a integer.
  > inp.secure should be an boolean. 

* ### external_service_client.transceive :

  > ###### DESCRIPTION :
  >
  > This method handles the request json and returns the response json.
  >
  > ###### PARAMETERS :
  >
  > client : table \
  > headers : table \
  > input : table
  >
  > ###### RETURN :
  >
  > function status, response object, http_status, headers, client
  >
  > ###### ERROR :
  >
  > client, headers and input should be tables.