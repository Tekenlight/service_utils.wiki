## Sample database configuratoin in a product built using service\_utils
```
local dbp = require('service_utils.db.client_params');

local p = {
	REGISTRAR = {
		client_type = 'rdbms',
		handler = 'service_utils.db.ev_postgres',
		params = {'127.0.0.1', '5432', 'ROC', 'gen', 'GEN'}
	},
	AAA = {
		client_type = 'rdbms',
		handler = 'service_utils.db.ev_postgres',
		params = {'127.0.0.1', '5432', 'AAA', 'gen', 'GEN'}
	},
	SUBSCRIBER = {
		client_type = 'rdbms',
		handler = 'service_utils.db.ev_postgres',
		params = {'127.0.0.1', '5433', 'SUBSCRIBER', 'gen', 'GEN'}
	},
	XCHANGE = {
		client_type = 'rdbms',
		handler = 'service_utils.db.ev_postgres',
		params = {'127.0.0.1', '5434', 'XCHANGE', 'gen', 'GEN'}
	},
	CONFIG = {
		client_type = 'redis',
		handler = 'service_utils.db.ev_redis',
		params = {'127.0.0.1', '6379', 'CONFIG', 'gen', 'GEN'}
	},
};

local master_db_params = dbp.new(p);

return master_db_params;

```
