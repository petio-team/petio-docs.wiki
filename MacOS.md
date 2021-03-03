# Installation

**Note** Macs with the new M1 chip (arm64 arch) do not yet support Mongo locally installed. Please use either [Remote MongoDB Hosting](#remote-mongodb-hosting) or [Docker Compose](Docker).

## Running Petio As A Service

* First make a directory for Petio:

```bash
sudo mkdir /opt/Petio
```

* Download the latest version of Petio:

```bash
sudo curl -L https://petio.tv/petio-*.*.*-alpha.zip --output petio-*.*.*-alpha.zip
```

* Extract Petio to the directory we just made:

```bash
sudo unzip petio-*.*.*-alpha.zip -d /opt/Petio
```

* To have Petio running in the background without user input, we will use `launchctl` to more-or-less control `launchd`.
  * Define a service for Petio like shown below and save it as `tv.petio.plist` in the `~/Library/LaunchAgents/` folder.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        <key>Label</key>
        <string>tv.petio</string>
        <key>ProgramArguments</key>
        <array>
            <string>/opt/Petio/bin/petio-macos</string>
        </array>
        <key>RunAtLoad</key>
        <true/>
    </dict>
</plist>
```

* Load the service using:

```bash
launchctl load ~/Library/LaunchAgents/tv.petio.plist`
```

* Start the service using:

```bash
launchctl start tv.petio
```

* Verify that Petio is indeed running by running:

```bash
launchctl list | grep tv.petio
```

* Once this is complete you can navigate to `http://<ip or hostname>:7777/admin/` to start [configuring Petio](https://github.com/petio-team/petio-docs/wiki/Configuration#first-time-setup).

* To stop Petio, run:

```bash
launchctl stop tv.petio
```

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
