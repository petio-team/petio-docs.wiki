# Reverse Proxy

This guide will not explain what a reverse proxy is, how to set up a web server or how to buy a domain. We aim to provide example configurations for the most popular applications that can be used to server reverse proxies such as Nginx, Traefik, Caddy, etc.

If you want to get started in learning about what a reverse proxy is, what SSL certs are, etc., we recommed [this guide](https://docs.linuxserver.io/general/swag).

## Caddy

### Caddy For Windows

* Download the newest release from here: [download](https://Caddyserver.com/v2)
* Create a folder named `Caddy` on root of the `C:\` drive or where you got Windows installed.
* Extract the Caddy zip in the folder you just created.
* In the new Caddy folder make another folder called `logs`.

#### Make a Caddy File

* Create a new text file, rename it to `Caddyfile` and make sure it doesn't have an extension.
* In the Caddy file paste:

```json
example.ddns.net {
    encode gzip
       log {
                output file C:\Caddy\logs\petio.log
                {
                roll true               # Rotate logs, enabled by default
                roll_size_mb 5          # Set max size 5 MB
                roll_gzip true          # Whether to compress rolled files
                roll_local_time true    # Use localhost time
                roll_keep 2             # Keep at most 2 log files
                roll_keep_days 7        # Keep log files for 7 days
                }
            }
    reverse_proxy localhost:7777
}
```

* Remember to change `localhost` and port accordingly.

#### Start Caddy

* You have two ways to run Caddy.
  * You can do it manually by creating a bat file:

    ```cmd
    'cd C:\Caddy
    Caddy run'
    ```

  * You can run it as a service. Just folow the [NSSM](Windows#nssm) or [Shawl](Windows#shawl) guides.

#### Port Forwarding

* Open port `80` and `443` if you don't know how to port forward you should check out [Portforward](https://portforward.com/router.htm) and find your router.

#### Firewall

* Open port `80` and `443` in your firewall, to open Windows Firewall, go to the Start menu, select Run, type `WF.msc` and then select OK.
* Now click on Inbound Rules, then on the right side you want to click new rule.
* Select Port click next.
* Select TCP and type inn `80, 443` then next
* Allow the connection and hit Next. Then just choose a name like "Caddy".

#### DNS

* Now you need to get DNS redirect setup some examples you can get is [noip](https://www.noip.com/) or [DuckDNS](https://www.duckdns.org/). Just make sure you set the record type as “DNS Host (A)”.

## Nginx

### Nginx Subdomain example

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;

# Make sure you create a CNAME with your domain registrar
    server_name petio.*;

    include /config/nginx/ssl.conf;

    client_max_body_size 0;

    location / {
        include /config/nginx/proxy.conf;
# Delete the line below if you aren't using Docker DNS
        resolver 127.0.0.11 valid=30s;
# Change the line below to the IP of where Petio is installed if you aren't using Docker DNS
        set $upstream_app petio;
# You can leave the next 3 lines as is,
# unless you are using a different port or you are somehow using HTTPS internally
        set $upstream_port 7777;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }

# This is optional and only if you want to protect your `/admin` endpoint
# with some sort of auth in front of it.
# No auth example is being provided
    location /admin/ {
        include /config/nginx/proxy.conf;
# Delete the line below if you aren't using Docker DNS
        resolver 127.0.0.11 valid=30s;
# Change the line below to the IP of where Petio is installed if you aren't using Docker DNS
        set $upstream_app petio;
# You can leave the next 3 lines as is,
# unless you are using a different port or you are somehow using HTTPS internally
        set $upstream_port 7777;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }
}
```

### Nginx Subdirectory Example

Make sure you've set a [base path](Configuration#base-path).

```nginx
location ^~ /petio {
    include /config/nginx/proxy.conf;
# Change the line below to the IP of where Petio is installed if you aren't using Docker DNS
    set $upstream_app petio;
# You can leave the next 3 lines as is,
# unless you are using a different port or you are somehow using HTTPS internally
    set $upstream_port 7777;
    set $upstream_proto http;
    proxy_pass $upstream_proto://$upstream_app:$upstream_port;
}
```

## Nginx Proxy Manager

Expose web services on your network · Free SSL with Let's Encrypt · Designed with security in mind · Perfect for home networks

* Install the latest version of [NGINX Proxy Manager](https://nginxproxymanager.com/#quick-setup/).
* Click on proxy host on dashboard.
* Click Add proxy host

### Details Tab

* Doman names: add your domain example: "example.duckdns.org".
* Scheme: keep at http.
* Forward hostname / ip: add your host ip example: "192.168.X.X or localhost".
* Forward port: add the port for petio "7777".
* Access list: set to "Publicly Accessible".

![Nginx_Proxy_Manager_Details](https://github.com/petio-team/petio-docs/blob/master/img/Nginx_Proxy_Manager_Details.png)

### SSL Tab

* SSL Certificate: Select "Request a new SSL Certificate".
* Enable "Force SSL"
* Email address for Let's Encrypt: type inn the email you want to use for registration on Let's encrypt.
* Click on the "I Agree to the Let's Encryot Terms of Serivce".
* Hit save and your all done. Now you shuld be able to accses Petio from your domain name.

![Nginx_Proxy_Manager_SSL](https://github.com/petio-team/petio-docs/blob/master/img/Nginx_Proxy_Manager_SSL.png)

## Traefik (v2)

### Traefik Subdomain Example

Assuming a basic setup like [the one in the Traefik documentation](https://doc.traefik.io/traefik/user-guides/docker-compose/acme-dns/) where an entrypoint called `websecure` exists, adding these labels to the Petio container should be the minimum that's needed to reverse proxy Petio.

``` yaml
labels:
    - "traefik.enable=true"
    ## HTTP Routers
    - "traefik.http.routers.petio-rtr.entrypoints=websecure"
    - "traefik.http.routers.petio-rtr.rule=Host(`petio.mydomain.com`)"
    - "traefik.http.routers.petio-rtr.tls=true"
    ## HTTP Services
    - "traefik.http.routers.petio-rtr.service=petio-svc"
    - "traefik.http.services.petio-svc.loadbalancer.server.port=7777"
```
