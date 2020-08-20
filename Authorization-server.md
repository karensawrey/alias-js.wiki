# How to run an authorization server

This guide explains how to install and launch your own authorization server for **Alias-js** using Docker.
This example is a very basic implementation. Its only purpose is to serve as a reference design for
others.

## Building and launching
Step 1: [Clone and build the Alias-js project](https://github.com/karensawrey/alias-js/wiki/How-to-build-Alias-js).  

Step 2: Build the necessary Docker images.

```bash
make build-docker
```

Step 3: Create a file `docker-compose.yml` with the following content (or download it [here][docker-compose]).

```yaml
version: "2"

services:
    provider.alias:
        image: alias/provider
        ports:
            - "8080:80"

        links:
            - redis.provider.alias
            - processor.provider.alias

        volumes:
            - config:/config

    processor.provider.alias:
        image: alias/processor
        volumes:
            - config:/config

    redis.provider.alias:
        image: redis
        volumes:
            - redis:/data
        command: redis-server --appendonly yes

volumes:
    config:
    redis:
```

Step 4: Start the server with Docker Compose.

```bash
docker-compose up
```

> Note: Your authorization server will listen on port 8080.  

[docker-compose]: https://github.com/progressive-identity/proposal-2/blob/master/provider/docker-compose.yml