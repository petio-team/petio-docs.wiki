# Installation

**Note** Macs with the new M1 chip (arm64 arch) do not yet support Mongo locally installed. Please use either [Remote MongoDB Hosting](#remote-mongodb-hosting) or [Docker Compose](Docker-Compose).

## Installing Petio
* First make a directory for Petio:

```bash
sudo mkdir /opt/Petio
```

* Download the latest version of Petio:

```bash
sudo curl -L https://petio.tv/petio-0.3.6-alpha.zip --output petio-0.3.6-alpha.zip
```

* Extract Petio to the directory we just made:

```bash
sudo unzip petio-0.2.18.1-alpha.zip -d /opt/Petio
```

* Start Petio:

```bash
sudo '/opt/Petio/bin/petio-macos'
```

* Once this is complete you can navigate to `http://<ip or hostname>:7777/admin/` to start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#first-time-setup).

## Installing MongoDB

Petio supports two ways of connecting to a Mongo Database instance, [locally](#using-mongodb-locally) or [remote](#remote-mongodb-hosting). We recommend the locally hosted MongoDB option.

## Using MongoDB Locally

Note - Install [homebrew](https://brew.sh/#install) to run the following commands

* Add the Official MongoDB Repo to homebrew:
```bash
brew tap mongodb/brew
```

* Install MongoDB:
```bash
brew install mongodb-community@4.4
```

* Start MongoDB as a service:
```bash
brew services start mongodb-community
```

## Remote MongoDB Hosting
