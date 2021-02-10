# Installation

We will go over how to install Petio using [Docker Compose](https://docs.docker.com/compose/).

In this example, `petio` and `mongo` are on a network called `petio-network`.

```YAML
version: "3"
networks:
  petio-network:
    driver: bridge
services:
  petio:
    image: ghcr.io/petio-team/petio:latest
    container_name: "petio"
    hostname: petio
    ports:
      - "7777:7777"
    networks:
      - petio-network
    volumes:
      - ./config:/app/api/config
      - ./logs:/app/logs

  mongo:
    image: mongo:latest
    container_name: "mongo"
    hostname: mongo
    ports:
      - "27017:27017"
    networks:
      - petio-network
    volumes:
      - ./db:/data/db

```

Once you configure the services, you need to spin up the container using `docker-compose up -d`. Once this is complete you can navigate to `http://<ip or hostname>:7777/admin/` to start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#first-time-setup).
