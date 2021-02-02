# Installation

### Ubuntu 20.04

<details>

## Installing Petio
* First make a directory for Petio:

```bash
sudo mkdir /opt/Petio
```

* Download the latest version of Petio:

```bash
sudo wget https://petio.tv/petio-0.2.18.1-alpha.zip
```

* Extract Petio to the directory we just made:

```bash
sudo unzip petio-0.2.18.1-alpha.zip -d /opt/Petio
```

* Start Petio:

```bash
sudo '/opt/Petio/bin/petio-linux'
```

* Once this is complete you can navigate to `http://<ip or hostname>:7777/admin/` to start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#first-time-setup).

### Installing MongoDB

Petio supports two ways of connecting to a Mongo Database instance, [locally](#using-mongodb-locally) or [remote](#remote-mongodb-hosting). We recommend the locally hosted MongoDB option.

## Using MongoDB Locally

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

## Remote MongoDB Hosting
</details>

### Red Hat / CentOS
<details>

## Installing Petio
* First make a directory for Petio:

```bash
sudo mkdir /opt/Petio
```

* Download the latest version of Petio:

```bash
sudo wget https://petio.tv/petio-0.3.6-alpha.zip
```

* Extract Petio to the directory we just made:

```bash
sudo unzip petio-0.2.18.1-alpha.zip -d /opt/Petio
```
* Once this is complete you can navigate to `http://<ip or hostname>:7777/admin/` to start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#first-time-setup).

### Installing MongoDB

Petio supports two ways of connecting to a Mongo Database instance, [locally](#using-mongodb-locally) or [remote](#remote-mongodb-hosting). We recommend the locally hosted MongoDB option.

## Using MongoDB Locally
### Configure the package management system (yum).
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
</details>