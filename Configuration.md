# Configuration

## First Time Setup

After installing Petio, and visting `http://<ip or hostname>:7777/admin` you will be presented with the following screen:

### Step 1

![setup_screen_1](https://github.com/petio-team/petio-docs/blob/master/img/setup_screen_1.png)

Click `Login With Plex` and follow the steps to log in.

### Step 2

After you log in with Plex you will need to specify your Petio specific admin credentials, by default it uses your Plex username and email but you still need to specify your own password.

![setup_screen_2](https://github.com/petio-team/petio-docs/blob/master/img/setup_screen_2.png)

### Step 3

After setting up your credentials, you need to pick your Plex server.

![setup_screen_3](https://github.com/petio-team/petio-docs/blob/master/img/setup_screen_3.png)

### Step 4

Once you select your server, you need to configure how Petio will connect to your database. You will either use the self-hosted MongoDB instructions or the remote hosted MongoDB database instructions for your OS. See sidebar for links to each OS.

![setup_screen_4](https://github.com/petio-team/petio-docs/blob/master/img/setup_screen_4.png)

### Step 5

If you configured everything correctly, the last screen you should look like this.

![setup_screen_5](https://github.com/petio-team/petio-docs/blob/master/img/setup_screen_5.png)

### Step 6

Once the last step is finished, you will be presented with a login screen. Use your Plex username and the password you set up on [Step 2](#step-2). You can now get started with configuring [Radarr](#radarr), [Sonarr](#sonarr) and start requesting!

## General Settings

The general settings tab has very simple settings that include the option to log in with Plex agan and test if the Plex connection exists. Additionall it contains the option to configure [Email Settings](#email) as well.

### Email

These settings are pretty self-explanatory. You will need to specify the username and password you use to authenticate with your SMTP server, more often than not this is the same username/email and password you use to log in.

The port will depend on your email provider but most places will default to `587`.

If you are using Google make sure to click on the link at the bottom to create a "less secure app" that gives you a one time password that allows you to bypass 2FA.

### Base Path

A base path is helpful if you are wanting to serve Petio behind a reverse proxy using the subdirectory method, otherwise known as a `base URL`, `base path`, or `subdirectory`. Please see our [reverse proxy](reverse-proxy) section for more information and examples.

### User Login

This setting will determine which login method is used to login to Petio. For the admin panel you will **always** need a username/password but for the user panel you can specify `Standard Login` or `Fast Login`. The difference is that with `Fast Login` your users will only need to specify their Plex email/username whereas with `Standard Login` you will need to use your Plex email/username and password.

### Petio discord notification bot
* Create a new chat or use an existing one.
* Click `Edit Channel`.
* Click `integrations`.
* Click `Webhooks`.
* Click `New Webhook`.
* Give it a `name` and select the `correct channle` then copy `Webhook URL` and save.
* Go to petio then Admin panel -> Settings. Scroll down until you find `Discord`.
* Paste the `webhook url` -> Save -> Test.

## Radarr

You can add multiple Radarr servers to your Petio instance. This will show you how to connect an existing Radarr server to Petio.

**NOTE:** In the screenshots we assume you are using locally accessible docker containers that are on the same network and are on bridge mode.

**NOTE:** We only support Radarr V3.

### Radarr Step 1

Click on `Add New`

![radarr_setup_1](https://github.com/petio-team/petio-docs/blob/master/img/radarr_setup_1.png)

### Radarr Step 2

After clicking `Add New` you need to specify all your Radarr settings and give it a friendly name you can recognize. Your `host` and `port` fields will vary depending on what installation method you chose.

If you are hosting Radarr behind a reverse proxy and have configured a base URL, you need to specify it on the `URL Base` field. If this all sounds like alien speak, you don't have to write anything there.

You can obtain your Radarr API key by going to your Radarr instance and clicking on `Settings > General`.

![radarr_setup_2](https://github.com/petio-team/petio-docs/blob/master/img/radarr_setup_2.png)

### Radarr Step 3

Hit `Test` to make sure you configured it correctly. You will not be able to configure your `Profile` and `Path` without testing the connection ahead of time. You should see a little message on the bottom right that says `Radarr Test Connection success!`

![radarr_setup_2](https://github.com/petio-team/petio-docs/blob/master/img/radarr_setup_3.png)

Once you are done hit `Save` and you are ready to requests movies!

## Sonarr

You can add multiple Sonarr servers to your Petio instance. This will show you how to connect an existing Sonarr server to Petio.

**NOTE:** In the screenshots we assume you are using locally accessible docker containers that are on the same network and are on bridge mode.

**NOTE:** We support Sonarr V2/V3 for now. Once V3 is released as stable, V2 support will be dropped.

### Sonarr Step 1

Click on `Add New`

![sonarr_setup_1](https://github.com/petio-team/petio-docs/blob/master/img/sonarr_setup_1.png)

### Sonarr Step 2

After clicking `Add New` you need to specify all your Sonarr settings and give it a friendly name you can recognize. Your `host` and `port` fields will vary depending on what installation method you chose.

If you are hosting Sonarr behind a reverse proxy and have configured a base URL, you need to specify it on the `URL Base` field. If this all sounds like alien speak, you don't have to write anything there.

You can obtain your Sonarr API key by going to your Sonarr instance and clicking on `Settings > General`.

![sonarr_setup_1](https://github.com/petio-team/petio-docs/blob/master/img/sonarr_setup_2.png)

### Sonarr Step 3

Hit `Test` to make sure you configured it correctly. You will not be able to configure your `Profile` and `Path` without testing the connection ahead of time. You should see a little message on the bottom right that says `Sonarr Test Connection success!`

![sonarr_setup_3](https://github.com/petio-team/petio-docs/blob/master/img/sonarr_setup_3.png)

Once you are done hit `Save` and you are ready to requests TV Shows!

## Console

The console can be used to view the logs live. You can filter by `INFO`, `WARNING`, `ERROR` and `VERBOSE`.

## Filters

Filters can be used to send media to specific Sonarr / Radarr servers depending on their attributes. Multiple criteria can be specified using `AND`/`OR` operators. Any one of the `OR` conditions can trigger a match, whereas an `AND` operator must always be true for the entire filter to match.
