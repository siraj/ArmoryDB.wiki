```nginx
#/etc/ngnix/nginx.conf
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;
include /etc/nginx/proxy.conf;

events {
	worker_connections 768;
	# multi_accept on;
}
```

```nginx
#/etc/nginx/proxy.conf

http {
map $http_upgrade $connection_upgrade {
        default upgrade;
        '' close;
    }


# Add some basic load balancing. Because requests can take awhile to fill, use
# "least connected" load balancing.
    upstream snpubs-test {
	least_conn;
	server 192.168.8.107:19001 weight=2;
	server 192.168.8.108:19001;
    }

    upstream snpubs-main {
	least_conn;
	server 192.168.8.110:19001 weight=2;
	server 192.168.8.111:19001;
    }

    server {
        listen       80;
        server_name  snpub-main;

        # Websocket support. Feed into the load balancer.
        location / {
            root           /;
            proxy_pass http://snpubs-main;
            proxy_read_timeout    60;	#allow 1h connections keep-alive
            proxy_connect_timeout 60;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
        }
    }

    server {
        listen       81;
        server_name  snpub-test;

        # Websocket support. Feed into the load balancer.
        location / {
            root           /;
#            health_check;
            proxy_pass http://snpubs-test;
            proxy_read_timeout    3600;	# allow 1h connections keep-alive
            proxy_connect_timeout 3600;

            proxy_http_version 1.1;

            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
        }
    }
}
```