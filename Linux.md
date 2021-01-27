# Installation

## Installing Petio
### Ubuntu 20.04:
### First install MongoDB:
* Import the public key used by the package management system: `wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -`
* Create the /etc/apt/sources.list.d/mongodb-org-4.4.list file: `echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list`
* Reload local package database: `sudo apt-get update`
* Install the MongoDB packages: `sudo apt-get install -y mongodb-org`
* Start MongoDB: `sudo systemctl start mongod`
* Verify that MongoDB has started successfully: `sudo systemctl status mongod`
* To make sure MongoDB starts after restart use: `sudo systemctl enable mongod`
### Getting Petio:
* First make a directory for Petio: `sudo mkdir /opt/Petio`
* Download the latest version of Petio: `sudo wget https://petio.tv/petio-0.2.18.1-alpha.zip`
* Extract Petio to the directory we just made: `sudo unzip petio-0.2.18.1-alpha.zip -d /opt/Petio`
* Start Petio: `sudo '/opt/Petio/bin/petio-linux'`
* Navigate to `http://<ip or hostname>:7777/admin/`, setup Plex and when you get to the MongoDB setup, instead of `mongo:27017` use `localhost:27017`

## Using MongoDB Locally

## Remote MongoDB Hosting
