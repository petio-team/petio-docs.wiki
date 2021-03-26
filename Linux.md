# Installation

Petio can be installed on most Linux distros. Below we provide instructions for Ubuntu, CentOS and Debian 10.

## Ubuntu 20.04

### Installing MongoDB on Ubuntu

Petio supports two ways of connecting to a Mongo Database instance, [locally](#using-mongodb-locally-on-ubuntu) or [remote](#remote-mongodb-hosting-on-ubuntu). We recommend the locally hosted MongoDB option.

#### Using MongoDB Locally on Ubuntu

* Import the public key used by the package management system:

```bash
wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -
```

* Create the /etc/apt/sources.list.d/mongodb-org-4.4.list file:

```bash
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list
```

* Reload local package database:

```bash
sudo apt-get update
```

* Install the MongoDB packages:

```bash
sudo apt-get install -y mongodb-org
```

* Start MongoDB:

```bash
sudo systemctl start mongod
```

* Verify that MongoDB has started successfully:

```bash
sudo systemctl status mongod
```

* To make sure MongoDB starts after restart use:

```bash
sudo systemctl enable mongod
```

#### Remote MongoDB Hosting on Ubuntu

We are looking for contributors!

### Installing Petio on Ubuntu

* Create a user for Petio:

```bash
sudo useradd -M --shell=/bin/false petio
```

* Make a directory for Petio:

```bash
sudo mkdir /opt/Petio
```

* Change ownership of the directory for Petio:

```bash
sudo chown petio /opt/Petio
```

* Download the latest version of Petio:

```bash
sudo wget https://petio.tv/releases/latest -O petio-latest.zip
```

* Extract Petio to the directory we just made:

```bash
sudo unzip petio-latest.zip -d /opt/Petio
```

* Create the petio service with systemd:

```bash
sudo vi /etc/systemd/system/petio.service

[Unit]
Description=Petio a content request system
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=on-failure
RestartSec=1
ExecStart=/opt/Petio/bin/petio-linux
User=petio

[Install]
WantedBy=multi-user.target
```

* Reload systemd:

```bash
sudo systemd daemon-reload
```

* Start Petio:

```bash
sudo systemctl start petio
```

* Once this is complete you can navigate to `http://<ip or hostname>:7777/admin/` to start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#first-time-setup).

## Update Petio
* Stop the Petio service.
```bash 
sudo systemctl stop petio
```
* Download the latest version of Petio.
```bash
 sudo wget https://petio.tv/releases/latest -O petio-latest.zip
```
* Extract to petio folder.
```bash
 sudo unzip petio-latest.zip -d /opt/Petio
```
* Start Petio service.
```bash
 sudo systemctl start petio
```
* Remove the file you downloaded so you are ready for a new update later on.
```bash
 sudo rm petio-latest.zip
```

## Red Hat / CentOS

### Installing MongoDB on Red Hat / CentOS

Petio supports two ways of connecting to a Mongo Database instance, [locally](#using-mongodb-locally-on-red-hat--centos) or [remote](#using-mongodb-remotely-on-red-hat--centos). We recommend the locally hosted MongoDB option.

#### Using MongoDB Locally on Red Hat / CentOS

* Configure the package management system (yum)
* Create a /etc/yum.repos.d/mongodb-org-4.4.repo file so that you can install MongoDB directly using yum:

```bash
sudo nano /etc/yum.repos.d/mongodb-org-4.4.repo
```

* Paste in the nano / terminal window:

```bash
[mongodb-org-4.4]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.4/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.4.asc
```

* Press: "CTRL + O" to save and "CTRL+X" to exit.
* To install the latest stable version of MongoDB, issue the following command:

```bash
sudo yum install -y mongodb-org
```

* Start MongoDB:

```bash
sudo systemctl start mongod
```

* Verify that MongoDB has started successfully:

```bash
sudo systemctl status mongod
```

* To make sure MongoDB starts after restart use:

```bash
sudo systemctl enable mongod
```

#### Using MongoDB Remotely on Red Hat / CentOS

We are looking for contributors!

### Installing Petio on Red Hat / CentOS

* Create a user for Petio:

```bash
sudo useradd -M --shell=/bin/false petio
```

* Make a directory for Petio:

```bash
sudo mkdir /opt/Petio
```

* Change ownership of the directory for Petio:

```bash
sudo chown petio /opt/Petio
```

* Download the latest version of Petio:

```bash
sudo wget https://petio.tv/releases/latest -O petio-latest.zip
```

* Extract Petio to the directory we just made:

```bash
sudo unzip petio-latest.zip -d /opt/Petio
```

* Create the petio service with systemd:

```bash
sudo vi /etc/systemd/system/petio.service

[Unit]
Description=Petio a content request system
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=on-failure
RestartSec=1
ExecStart=/opt/Petio/bin/petio-linux
User=petio

[Install]
WantedBy=multi-user.target
```

* Reload systemd:

```bash
sudo systemd daemon-reload
```

* Start Petio:

```bash
sudo systemctl start petio
```

* Once this is complete you can navigate to `http://<ip or hostname>:7777/admin/` to start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#first-time-setup).

## Debian 10

### Installing MongoDB on Debian 10

Petio supports two ways of connecting to a Mongo Database instance, locally or remote. We recommend the locally hosted MongoDB option.

#### Using MongoDB Locally on Debian 10

* Import the public key used by the package management system:

```bash
wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -
```

* Create the /etc/apt/sources.list.d/mongodb-org-4.4.list file:

```bash
echo "deb http://repo.mongodb.org/apt/debian buster/mongodb-org/4.4 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list
```

* Reload local package database:

```bash
sudo apt-get update
```

* Install the MongoDB packages:

```bash
sudo apt-get install -y mongodb-org
```

* Start MongoDB:

```bash
sudo systemctl start mongod
```

* Verify that MongoDB has started successfully:

```bash
sudo systemctl status mongod
```

* To make sure MongoDB starts after restart use:

```bash
sudo systemctl enable mongod
```

### Installing Petio on Debian 10

* Create a user for Petio:

```bash
sudo useradd -M --shell=/bin/false petio
```

* Make a directory for Petio:

```bash
sudo mkdir /opt/Petio
```

* Change ownership of the directory for Petio:

```bash
sudo chown petio /opt/Petio
```

* Download the latest version of Petio:

```bash
sudo wget https://petio.tv/releases/latest -O petio-latest.zip
```

* Extract Petio to the directory we just made:

```bash
sudo unzip petio-latest.zip -d /opt/Petio
```

* Create the petio service with systemd:

```bash
sudo vi /etc/systemd/system/petio.service

[Unit]
Description=Petio a content request system
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=on-failure
RestartSec=1
ExecStart=/opt/Petio/bin/petio-linux
User=petio

[Install]
WantedBy=multi-user.target
```

* Reload systemd:

```bash
sudo systemd daemon-reload
```

* Start Petio:

```bash
sudo systemctl start petio
```

* Once this is complete you can navigate to `http://<ip or hostname>:7777/admin/` to start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#first-time-setup).

## Update Petio
* Stop the Petio service.
```bash 
sudo systemctl stop petio
```
* Download the latest version of Petio.
```bash
 sudo wget https://petio.tv/releases/latest -O petio-latest.zip
```
* Extract to petio folder.
```bash
 sudo unzip petio-latest.zip -d /opt/Petio
```
* Start Petio service.
```bash
 sudo systemctl start petio
```
* Remove the file you downloaded so you are ready for a new update later on.
```bash
 sudo rm petio-latest.zip
```
