Class to create a new operating context object, which is an input to all methods implementing REST API.

## Initialization : 
```
local harness = require('service_utils.unitt.harness');

```
## Methods :

* ### context_harness.prepare_uc :

  > ###### DESCRIPTION :
  >
  > As the name suggest this function pepares the user context(an object containing data like user_id, token, module path, creation data, updation data etc.) which afterwards can be used in any repository, wherever the user is working.
  >
  > ###### PARAMETERS :
  >
  > databases table(containing database name) : table \
  > module path : string \
  > jwt_token : string 
  >
  > ###### RETURN :
  >
  > user context or error message
  >
  > ###### ERROR :
  >
  > database should not be nil. \
  > module path should not be nil and should be a string. \
  > jwt_token should not be nil and should be a string.

* ### context_harness.prepare_uc_REST :

  > ###### DESCRIPTION :
  >
  > This function prepare user_context for a REST API, it takes the url and prepares the user context for the request(which is passed in the function as a parameter). 
  >
  > ###### PARAMETERS :
  >
  > request : table \
  > url parts : table
  >
  > ###### RETURN :
  >
  > user context or error message
  >
  > ###### ERROR :
  >
  > header X-Auth:JWT token not present.(JWT token not present in the request) \
  > Only access tokens are allowed(token is not in the correct format)