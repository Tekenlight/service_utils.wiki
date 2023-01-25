Implementation if Redis client prototcol for evlua.

The module uses the underlying evpoco [redis client](https://github.com/Tekenlight/evpoco/wiki/Redis-client) to fulfill the functionality of the interface.

The implementation supports only a limited set of verbs supported by REDIS, the ones included here are the ones used in service\_utils. As and when more verbs are to be used, they will be added as methods to the connection class.

## Synopsis
The calling program should have access to a running Redis cache db instance. The [connection parameters](https://github.com/Tekenlight/service_utils/wiki/client_params) to the database should be configured.

```
local ev_redis_db = require("service_utils.db.ev_redis");
```

The client implementation provides two classes, viz. <b>ev\_redis\_connection and ev\_redis\_db</b>, these classes connection, and database handle respectively.


## ev\_redis\_db
### ev\_redis\_db.open\_connection(host, port, dbname, user, password);
> #### DESCRIPTION:
> Opens a new connection to the Redis server instance
>
> #### PARAMETERS:
> conn: table, [connection handle](https://github.com/Tekenlight/service_utils/wiki/ev_redis#ev_redis_connection)   
>
> #### RETURN:
> params: table, parameter data  
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism



## ev\_redis\_connection

### ev\_redis\_connection:get(key)
> #### DESCRIPTION:
> Gets the value of a scalar given the key
>
> #### PARAMETERS:
> key: string
>
> #### RETURN:
> status: boolean, true if found false otherwise  
> value: string   
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_redis\_connection:del(key)
> #### DESCRIPTION:
> Deletes the key 
>
> #### PARAMETERS:
> key: string
>
> #### RETURN:
> status: boolean, true if found false otherwise  
> count: integet, number if records deleted (nil in case of error)     
> msg: string, error message when there is an error      
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_redis\_connection:getdel(key)
> #### DESCRIPTION:
> Deletes the key and returns the value that was deleted
>
> #### PARAMETERS:
> key: string
>
> #### RETURN:
> status: boolean, true if found false otherwise  
> value: string, value of the key when present, nil otherwise  
> msg: string, error message when there is an error      
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_redis\_connection:set(key, value)
> #### DESCRIPTION:
> Set key to hold the string value. If key already holds a value, it is overwritten, regardless of its type. Any previous time to live associated with the key is discarded on successful SET operation.
>
> #### PARAMETERS:
> key: string
> value: string/boolean/number   
>
> #### RETURN:
> status: boolean, true if successful   
> msg: string, error message when there is an error      
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_redis\_connection:zadd(key, score, value)
> #### DESCRIPTION:
> Adds the specified member with the specified score to the sorted set stored at key. If a specified member is already a member of the sorted set, the score is updated and the element reinserted at the right position to ensure the correct ordering.
>
> If key does not exist, a new sorted set with the specified members as sole members is created, like if the sorted set was empty. If the key exists but does not hold a sorted set, an error is returned.
> 
> The score values should be the number or string representation of a double precision floating point number. +inf and -inf values are valid values as well.
>
> #### PARAMETERS:
> key: string
> score: number/string   
> value: string/number   
>
> #### RETURN:
> status: boolean, true if successful   
> msg: string, error message when there is an error      
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_redis\_connection:zrem(key, value)
> #### DESCRIPTION:
> Removes the specified members from the sorted set stored at key. Non existing members are ignored.
>
> An error is returned when key exists and does not hold a sorted set.
>
> #### PARAMETERS:
> key: string
> value: string/number   
>
> #### RETURN:
> status: boolean, true if successful   
> msg: string, error message when there is an error      
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_redis\_connection:zremrangebyscore(key, score1, score1\_inclusive, score2, score2\_inclusive)
> #### DESCRIPTION:
> Removes all elements in the sorted set stored at key with a score between min and max (inclusive).
>
> #### PARAMETERS:
> key: string
> score1: string/number, valid score value
> score1\_inclusive: boolean, if true (<=)  
> score2: string/number, valid score value
> score2\_inclusive: boolean, if true (<=)  
>
> #### RETURN:
> status: boolean, true if successful   
> ret: integer, when status is true this return will bear the number of items removed   
> msg: string, error message when there is an error      
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


### ev\_redis\_connection:zrangebyscore(key, score1, score1\_inclusive, score2, score2\_inclusive)
> #### DESCRIPTION:
> Returns all the elements in the sorted set at key with a score between min and max (including elements with score equal to min or max). The elements are considered to be ordered from low to high scores.
>
> The elements having the same score are returned in lexicographical order (this follows from a property of the sorted set implementation in Redis and does not involve further computation).
>
>
> #### PARAMETERS:
> key: string
> score1: string/number, valid score value
> score1\_inclusive: boolean, if true (<=)  
> score2: string/number, valid score value
> score2\_inclusive: boolean, if true (<=)  
>
> #### RETURN:
> status: boolean, true if successful   
> response: table, array of elements matching the criterial   
> msg: string, error message when there is an error      
>
> #### ERROR:
> Throws exceptions if any, which can be caught by pcall/xpcall mechanism


