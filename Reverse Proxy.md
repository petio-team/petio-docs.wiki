# Reverse Proxy

We are not going to show you how to set up a reverse proxy, how to buy a domain or how to serve Petio behind a domain. This only aims to provide a very basic reverse proxy configuration example using Nginx.

If you want to get started in learning about what a reverse proxy is, what SSL certs are, etc., we recommed [this guide](https://docs.linuxserver.io/general/swag).
## Nginx

### Subdomain example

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

<<<<<<< HEAD:Reverse Proxy.md
Subdirectory Example. Make sure you've set a [base path](Configuration#base-p)
=======
### Subdirectory example
Make sure you've set a [base path](Configuration#base-path).
>>>>>>> b51d2bd0a55123a7e49b566afea7eb3fe6aab0cd:Reverse-Proxy.md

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

## Traefik (v2)

### Subdomain example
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
