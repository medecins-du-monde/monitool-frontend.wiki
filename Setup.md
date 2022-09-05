# Links 

- Clone [frontend](https://github.com/medecins-du-monde/monitool-frontend) and [backend](https://github.com/medecins-du-monde/monitool) 

# Backend

- In the backend, go into the docker folder and change compose-develop.yml into docker-compose.yml
- Go into the 'api' folder and run npm i
- Start the server with docker-compose up --build

# Configure couchdb

When first starting CouchDB, it is required to configure the admin account.

This can be easily done by:
- Going to http://localhost:5984/_utils
- Configure as single node
- Configure admin account
- Update docker-compose file with the chosen credentials

Failing to do so will cause CouchDB to flood the logs with the following error:

```
[error] 2020-04-22T13:26:16.631859Z nonode@nohost <0.215.0> --------
Supervisor couch_secondary_services had child index_server started with
couch_index_server:start_link() at <0.217.0> exit with reason
{'EXIT',{{'EXIT',{database_does_not_exist,[{mem3_shards,load_shards_from_db,
"_replicator",[{file,"src/mem3_shards.erl"},{line,395}]},{mem3_shards,
load_shards_from_disk,1,[{file,"src/mem3_shards.erl"},{line,370}]},
{mem3_shards,for_db,2,[{file,"src/mem3_shards.erl"},{line,54}]},
{mem3_shards,local,1,[{file,"src/mem3_shards.erl"},{line,146}]},
{couch_index_server,handle_db_event,3,[{file,"src/couch_index_server.erl"},
{line,281}]},{couch_event_listener_mfa,handle_event,3,
[{file,"src/couch_event_..."},...]},...]}},...}} 
at couch_event_listener:do_event/3(line:150) in context child_terminated
```

# Frontend

- Run npm i to install the packages
- npm start to start the project

# Import the prod database

To make it easier to debug Prod issues, we recommend importing the prod db locally.

- Get the prod db (available on the drive)
- Run docker ps to get your list of container
- Get the container ID for couchdb
- run 
```
docker cp <db_folder> <container_id>:/opt/couchdb
```