Implementation if Redis client prototcol for evlua.

The module uses the underlying evpoco [redis client](https://github.com/Tekenlight/evpoco/wiki/Redis-client) to fulfill the functionality of the interface.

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

### ev\_redis\_connection:get(self, key)
	valid\_self(self);
	valid\_key(key);

	local query = 'GET '..key;
	local status, response, msg = self.\_conn:transceive(query);
	if (not status) then
		return status, nil, msg;
	else
		return status, response;
	end
end

### ev\_redis\_connection:del(self, key)
	valid\_self(self);
	valid\_key(key);

	local query = 'DEL '..key;
	local status, response, msg = self.\_conn:transceive(query);
	if (not status) then
		return status, nil, msg;
	else
		return status, response;
	end
end

### ev\_redis\_connection:getdel(self, key)
	valid\_self(self);
	valid\_key(key);

	local query = 'GETDEL '..key;
	local status, response, msg = self.\_conn:transceive(query);
	if (not status) then
		return status, nil, msg;
	else
		return status, response;
	end
end

### ev\_redis\_connection:set(self, key, value)
	valid\_self(self);
	valid\_key(key);
	valid\_value(value);

	local query = 'SET '..key..' '..tostring(value);
	local status, response, msg = self.\_conn:transceive(query);
	if (not status) then
		return status,  msg;
	else
		return status;
	end
end

### ev\_redis\_connection:zadd(self, key, score, value)
	valid\_self(self);
	valid\_key(key);
	valid\_score(score);
	valid\_value(value);

	--local query = 'ZADD '..key..' '..tostring(score)..' \"'..tostring(value)..'\"';
	local query = 'ZADD '..key..' '..tostring(score)..' '..tostring(value);
	local status, response, msg = self.\_conn:transceive(query);
	if (not status) then
		return status,  msg;
	else
		return status;
	end
end

### ev\_redis\_connection:zrem(self, key, value)
	valid\_self(self);
	valid\_key(key);
	valid\_value(value);

	--local query = 'ZADD '..key..' '..tostring(score)..' \"'..tostring(value)..'\"';
	local query = 'ZREM '..key..' '..tostring(value);
	local status, response, msg = self.\_conn:transceive(query);
	if (not status) then
		return status,  msg;
	else
		return status;
	end
end

### ev\_redis\_connection:zremrangebyscore(self, key, score1, score1\_inclusive, score2, score2\_inclusive)
	valid\_self(self);
	valid\_key(key);
	valid\_score(score1);
	assert(score1\_inclusive ~= nil and type(score1\_inclusive) == 'boolean');
	if (score ~= nil) then
		valid\_score(score2);
		assert(score2\_inclusive ~= nil and type(score2\_inclusive) == 'boolean');
	end

	if (score1\_inclusive) then score1\_inclusive = ''; else score1\_inclusive = '('; end
	if (score2 ~= nil) then
		if (score2\_inclusive) then score2\_inclusive = ''; else score2\_inclusive = '('; end
	end

	local query = 'ZREMRANGEBYSCORE '..key..' '..score1\_inclusive..tostring(score1);
	if (score2 ~= nil) then
		query = query..' '..score2\_inclusive..tostring(score2);
	end
	local status, response, msg = self.\_conn:transceive(query);
	if (not status) then
		return status, nil, msg;
	else
		return status, response;
	end
end

### ev\_redis\_connection:zrangebyscore(self, key, score1, score1\_inclusive, score2, score2\_inclusive)
	valid\_self(self);
	valid\_key(key);
	valid\_score(score1);
	valid\_score(score2);
	assert(score1\_inclusive ~= nil and type(score1\_inclusive) == 'boolean');
	assert(score2\_inclusive ~= nil and type(score2\_inclusive) == 'boolean');

	if (score1\_inclusive) then score1\_inclusive = ''; else score1\_inclusive = '('; end
	if (score2\_inclusive) then score2\_inclusive = ''; else score2\_inclusive = '('; end

	local query = 'ZRANGEBYSCORE '..key..' '..score1\_inclusive..tostring(score1)..' '..score2\_inclusive..tostring(score2);
	local status, response, msg = self.\_conn:transceive(query);
	if (not status) then
		return status, nil, msg;
	else
		return status, response;
	end
end
