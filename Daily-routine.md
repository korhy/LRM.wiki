# 1. Start Dockerised services

``` 
docker compose up -d
```
**-d** : starts the services in the background

# 2. Start a local web server

To start the server, use the command `symfony`:
```
symfony server:start -d
```
**-d** : starts the web server in the background

The server has started on the first available port (starting from 8000). 

To save time, you can open the website in a browser from the command line:
```
symfony open:local
```

# 3. Stream symfony logs
``` 
symfony server:log
```

# 4. Compile CSS in realtime
```
php bin/console tailwind:build --watch
```



