##### db :  A set of connectors to different databases (Currently only Postgresql and REDIS [WIP])

* client_params: A class to hold a set of connection parameters to different databases
* ev_database: util to make connection to a database
* ev_postgres: Interface to postgresql, provides functions to make connection and execute DML statements
* ev_redis: Interace to access data (read and write) in REDIS