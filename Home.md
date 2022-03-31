`nginx-proxy-docker.sh`

```bash
#!/bin/bash

NETWORK_NAME="nginx-proxy"
if [ -z $(docker network ls --filter name=^${NETWORK_NAME}$ --format="{{ .Name }}") ] ; then 
     docker network create ${NETWORK_NAME} ; 
fi

exec docker run --rm -p 80:80 \
	--name nginx-proxy \
    	-v /var/run/docker.sock:/tmp/docker.sock:ro \
    	--net nginx-proxy \
	--init \
	-i \
    	jwilder/nginx-proxy
```



```bash
root@devserver:~/scripts# cat mysql-docker.sh
#!/bin/bash

VOLUME_NAME="mysql-data"
if [ -z $(docker volume ls --filter name=^${VOLUME_NAME}$ --format="{{ .Name }}") ] ; then 
     docker volume create ${VOLUME_NAME} ; 
fi

exec docker run \
    --rm \
    -e MYSQL_ROOT_USERNAME=XXXXX \
    -e MYSQL_ROOT_PASSWORD=XXXXX \
    -v mysql-data:/var/lib/mysql \
    --name mysql \
    --init \
    -i \
    mysql:8.0
```

```bash
root@devserver:~/scripts# cat phaistos-docker.sh 
#!/bin/bash

NETWORK_NAME="phaistos-net"
if [ -z $(docker network ls --filter name=^${NETWORK_NAME}$ --format="{{ .Name }}") ] ; then 
     docker network create ${NETWORK_NAME} ; 
fi

# connect nginx-proxy container to the phaistos-net network
docker network connect ${NETWORK_NAME} nginx-proxy || true

# connect mysql conatiner to the phaistos-net network
docker network connect ${NETWORK_NAME} mysql --alias mysql || true


exec docker run --rm --name phaistos \
    -e DJANGO_SETTINGS_MODULE=phaistos.settings.staging \
    -e DB_NAME=phaistos_db \
    -e DB_USER=phaistos \
    -e DB_PASS=phaistos \
    -e DB_HOST=mysql \
    -e DB_PORT=3306 \
    -e VIRTUAL_HOST=phaistos-dev.dide.ira.net \
    --network phaistos-net \
    --init \
    -i \
    dideira/phaistos-web:latest

```


```
root@devserver:/etc/supervisor/conf.d# cat mysql.conf 
[program:mysql]
command=/root/scripts/mysql-docker.sh
autostart=true
autorestart=true
startsecs=10
numprocs=1
redirect_stderr=true
stdout_logfile=/var/log/docker/mysql.log
stopsignal=TERM
stopwaitsecs=10

```

```
root@devserver:/etc/supervisor/conf.d# cat nginx-proxy.conf 
[program:nginx-proxy]
command=/root/scripts/nginx-proxy-docker.sh
autostart=true
autorestart=true
startsecs=10
numprocs=1
redirect_stderr=true
stopsignal=TERM
stdout_logfile=/var/log/docker/nginx-proxy.log
stopwaitsecs=10
```


```
root@devserver:/etc/supervisor/conf.d# cat phaistos.conf
[program:phaistos]
command=/root/scripts/phaistos-docker.sh
autostart=true
autorestart=true
startsecs=10
stopwaitsecs=10
numprocs=1
redirect_stderr=true
stdout_logfile=/var/log/docker/phaistos.log
stopsignal=TERM

```
