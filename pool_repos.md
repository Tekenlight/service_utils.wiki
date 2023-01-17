### <u> pool_repos : </u>

Provides a repository of named connection pools, currently used in websockets.

- ### add_to_pool :

  > ###### DESCRIPTION :
  >
  > Adds a connection to the pool.
  >
  > ###### PARAMETERS :
  >
  > connection object : table \
  > name of the pool : string \
  > ss : handle to client socket \
  >
  > ###### RETURN :
  >
  > \*adds a connection to the pool
  >
  > ###### ERROR :
  >
  > connection object should be a table and not nil \
  > connection_object.\_pool should be a userdata and not nil \
  > name of the pool should be a string and not nil \
  > ss should be a userdata and not nil \

- ### get_from_pool :

  > ###### DESCRIPTION :
  >
  > Gets a connection from the pool.
  >
  > ###### PARAMETERS :
  >
  > connection object : table \
  > name of the pool : string \
  >
  > ###### RETURN :
  >
  > ss : handle to client socket
  >
  > ###### ERROR :
  >
  > connection object should be a table and not nil \
  > connection_object.\_pool should be a userdata and not nil \
  > Name should be a string and not nil \
  > connection_object.allow_sharing sharing should be true \

- ### share_from_pool :

  > ###### DESCRIPTION :
  >
  > Shares a connection from the pool.
  >
  > ###### PARAMETERS :
  >
  > connection object : table \
  > name : string \
  >
  > ###### RETURN :
  >
  > ss : handle to client socket
  >
  > ###### ERROR :
  >
  > connection object should be a table and not nil \
  > connection_object.\_pool should be a userdata and not nil \
  > Name should be a string and not nil \ 
  > connection_object.allow_sharing sharing should be true \

- ### new :

  > ###### DESCRIPTION :
  >
  > Creates a new pool of connections. By default allow_sharing flag is set to false(if not specified).
  >
  > ###### PARAMETERS :
  >
  > poolname : string \
  > allow_sharing : boolean(true if user wants to enable sharing of pool) \
  >
  > ###### RETURN :
  >
  > pool
  >
  > ###### ERROR :
  >
  > poolname should not be nil and should be a string \
  > allow_sharing should be a boolean value