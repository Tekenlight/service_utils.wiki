Class to create a new operating context object, which is an input to all methods implementing REST API.

* ### context_harness.prepare_uc :

  > ###### DESCRIPTION :
  >
  > As the name suggest this function pepares the user context(an object containing data like user_id, token, module path) which afterwards can be used in any repository, the user is working in.
  >
  > ###### PARAMETERS :
  >
  > databases connection params table, module path, jwt_token 
  >
  > ###### RETURN :
  >
  > user context or error message
  >
  > ###### ERROR :
  >
  > database should not be nil.
  > module path should not be nil and should be a string.
  > jwt_token should not be nil and should be a string.

* ### context_harness.prepare_uc_REST :

  > ###### DESCRIPTION :
  >
  > This function takes care of a request, it checks if the request needs any authentication and then the token in the request. This function also returns user context. 
  >
  > ###### PARAMETERS :
  >
  > request, url parts 
  >
  > ###### RETURN :
  >
  > user context or error message
  >
  > ###### ERROR :
  >
  > header X-Auth:JWT token not present.(JWT token not present in the request)
  > Only access tokens are allowed(token is not in the correct format)
 
