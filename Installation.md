# Installation

Petio supports multiple installation methods and operating systems.

- [Docker Compose](#docker-compose)
- [Windows](#windows)
- [Linux](#linux)
- [Mac](#mac)

## Docker Compose

We will go over how to install Petio using [Docker Compose](https://docs.docker.com/compose/).

In this example, `petio` and `mongo` are on a network called `mern-app`.

```YAML
version: "3"
networks:
  mern-app:
    driver: bridge
services:
  petio:
    container_name: petio
    image: ghcr.io/petio-team/petio:latest
    hostname: petio
    logging:
      driver: json-file
      options:
        max-file: 10
        max-size: 200k
    networks:
      - mern-app
    ports:
      - 7777:7777
    volumes:
      - /path/to/config:/app/api/config
  mongo:
    container_name: mongo
    image: mongo:latest
    hostname: mongo
    logging:
      driver: json-file
      options:
        max-file: 10
        max-size: 200k
    networks:
      - mern-app
    ports:
      - 27017:27017
    volumes:
      - /path/to/db:/data/db
```

After you spin up the container using `docker-compose up -d`, you can navigate to `http://<ip or hostname>:7777/admin` to start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#plex).

## Windows
1. Download the latest version of Petio from [Releases](https://github.com/petio-team/petio/releases).
2. Run the file as admin and follow the instructions.
3. Navigate to `http://<ip or hostname>:7777/admin` and start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#plex).

## Mac

## Linux

### Admin Panel
