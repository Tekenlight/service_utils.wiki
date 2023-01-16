### <u> pool_repos : </u>

Provides a repository of named connection pools, currently used in websockets.

- ### add_to_pool :

  > ###### DESCRIPTION :
  >
  > Adds a connection to the pool.
  >
  > ###### PARAMETERS :
  >
  > connection object, name, ss
  >
  > ###### RETURN :
  >
  > \*adds a connection to the pool
  >
  > ###### ERROR :
  >
  > connection object should be a table and not nil \
  > connection_object.\_pool should be a userdata and not nil \
  > Name should be a string and not nil \
  > Ss should be a userdata and not nil \

- ### get_from_pool :

  > ###### DESCRIPTION :
  >
  > Gets a connection from the pool.
  >
  > ###### PARAMETERS :
  >
  > connection object, name
  >
  > ###### RETURN :
  >
  > ss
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
  > connection object, name
  >
  > ###### RETURN :
  >
  > ss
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
  > poolname, allow_sharing
  >
  > ###### RETURN :
  >
  > pool
  >
  > ###### ERROR :
  >
  > poolname should not be nil and should be a string \
  > allow_sharing should be a boolean value