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

After you spin up the container using `docker-compose up -d`, you can navigate to `http://<ip or hostname>:7777/admin/` to start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#plex).

## Windows
 In windows, there are two ways to connect to Mongo Database.
 ## **Option 1:** Using MongoDB Community Server
* Download MongoDB Community Server [here](https://www.mongodb.com/try/download/community). The latest version only support Windows 10 and Server 2019. If you are on older OS you need to download Community Server Edition v4.2.
* Install MongoDB using default instructions on screen.
* Download the latest version of Petio from [Releases](https://github.com/petio-team/petio/releases).
* Navigate to `http://<ip or hostname>:7777/admin/`, setup Plex and when you get to the MongoDB setup, instead of `mongo:27017` use `localhost:27017`
 
###  **Option 2 :** Remote MongoDB hosting. *(Not Recommended)*
* Register for Atlas [here](https://www.mongodb.com/cloud/atlas/register).
* Create a free cluster.![Create free clusters](https://i.imgur.com/vENGUbl.jpg)
*  Change the provider or region if you need to. It may take some time to create the cluster. ![Servers and Region](https://i.imgur.com/6nFScc3.jpg)
* After the cluster is made, click on connect and select MongoDB Compass and follow the instructions on screen.![MongoDBCompass](https://i.imgur.com/NG5Z6Xs.jpg)
* Download the latest version of Petio from [Releases](https://github.com/petio-team/petio/releases).
* Navigate to `http://<ip or hostname>:7777/admin/`, setup Plex and when you get to the MongoDB setup, click on `mongo://` to switch it to `mongo+srv://` and copy the connection string from Atlas, without the `mongo+srv://` and `/test` and replace the `<password>` with your password.
The syntax should be `user:password@cluster.mongodb.net`

**NOTE**: If your password contains any special characters you should encode it using [URLEncoder](https://www.urlencoder.org/).

## Mac

## Linux

### Admin Panel
