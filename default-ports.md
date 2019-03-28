## If you need change default ports:

### on docker:

`docker run -d --restart=always -p 28888:8888 -p 29876:9876 --name producer ...`

_where 28888, 29876 - example port_

### on config.ini:

`p2p-listen-endpoint = 0.0.0.0:29876`

`http-server-address = 0.0.0.0:28888`

_where 28888, 29876 - example port_