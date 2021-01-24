# Installation

Petio supports multiple installation methods and operating systems.

- [Docker Compose](#docker-compose)
- [Windows](#windows)
- [Linux](#linux)
- [Mac](#mac)

## Docker Compose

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

After you spin up the container using `docker-compose up -d`, you can navigate to `http://<ip or hostname>:7777/admin/` to start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#plex).

## Windows

In Windows, there are two ways to connect to Mongo Database.

### **Option 1:** Using MongoDB Community Server

* Download MongoDB Community Server [here](https://www.mongodb.com/try/download/community). The latest version only support Windows 10 and Server 2019. If you are on older OS you need to download Community Server Edition v4.2.
* Install MongoDB using default instructions on screen.
* Download the latest version of Petio from [Releases](https://github.com/petio-team/petio/releases).
* Navigate to `http://<ip or hostname>:7777/admin/`, setup Plex and when you get to the MongoDB setup, instead of `mongo:27017` use `localhost:27017`

### **Option 2 :** Remote MongoDB hosting. *(Not Recommended)*

* Register for Atlas [here](https://www.mongodb.com/cloud/atlas/register).
* Create a free cluster.![createfreecluster](https://user-images.githubusercontent.com/54862871/104341754-26035880-5520-11eb-881d-1b46777a9ccd.jpg)
* Change the provider or region if you need to. It may take some time to create the cluster. ![servers region](https://user-images.githubusercontent.com/54862871/104342007-6662d680-5520-11eb-815d-1f6d8b109df1.jpg)
* After the cluster is made, click on connect and select MongoDB Compass and follow the instructions on screen.![mongodbcompass](https://user-images.githubusercontent.com/54862871/104342056-71b60200-5520-11eb-9c80-900e7fdf75c6.jpg)
* Download the latest version of Petio from [Releases](https://github.com/petio-team/petio/releases).
* Navigate to `http://<ip or hostname>:7777/admin/`, setup Plex and when you get to the MongoDB setup, click on `mongo://` to switch it to `mongo+srv://` and copy the connection string from Atlas, without the `mongo+srv://` and `/test` and replace the `<password>` with your password.
The syntax should be `user:password@cluster.mongodb.net`

**NOTE**: If your password contains any special characters you should encode it using [URLEncoder](https://www.urlencoder.org/).

## Run Petio as a service
### Recommended: Using NSSM

* Download the latest release of [NSSM](https://nssm.cc/download)
* Extract the zip folder anywhere you want on your system. We recommend the root of your `C:\` drive on a folder called `NSSM`.
  * Add the `NSSM` folder to your Windows Path.
    * Go to Control Panel > System > Advanced System Settings
    * Click on `Environment Variables` at the bottom
    * Under `System Variables` scroll down until you see `Path` and double click on it
    * Click `New` and type `C:\NSSM`
* Type `nssm install <servicename>`, then the NSSM service installer will start.
* In the `Application` window direct the path to where your `Petio.exe` is, and use the argument: `--port=7777`, then click install service.
* To start the service use `nssm start <servicename>`
* To check if the service is up and running use `nssm status <servicename>`
* If you later wish to remove this service use `nssm remove <servicename>`

### Using Shawl

* Grab the latest release of [Shawl](https://github.com/mtkennerly/shawl/releases).
* Shawl is portable, so place it anywhere you want on your system; we recommend the root of your `C:\` drive in a folder called `Shawl`.
* Open up an administrator command prompt and navigate to the directory where you placed Shawl. In our case:
  * `cd C:\Shawl`
* Create a service for Petio with Shawl using the command:
  * `shawl.exe add --name Petio -- "C:\path\to\petio.exe"`
* Then, start the Petio service like so (if you used PowerShell, replace `sc` by `sc.exe`):
  * `sc start Petio`
* Verify that Petio is running by navigating to [http://localhost:7777/admin](http://localhost:7777/admin) or by viewing the `.log` file that Shawl created for Petio in the same directory where you placed Shawl.
* To stop Petio, use
  * `sc stop Petio`.

## Linux

### Installing Petio

### Self-hosted Database

### Remote Hosted Database

## Mac

**Note** Macs with the new M1 (arm64 arch) do not yet support mongo locally installed. Please use either Remote Hosted Database[#remote-hosted-database] or [Docker Compose](#docker-compose)

### Installing Petio

### Self-hosted Database

### Remote Hosted Database

### Admin Panel
