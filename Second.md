sudo nano /etc/nginx/nginx.conf
```
load_module /usr/lib/nginx/modules/ngx_stream_module.so;

events {}

stream {
  upstream k3s_servers {
    server 192.168.0.80:6443;
    server 192.168.0.110:6443;
  }

  server {
    listen 6443;
    proxy_pass k3s_servers;
  }
}
```
add this
```
worker_processes auto;
pid /run/nginx.pid;
worker_rlimit_nofile 40000;
load_module /usr/lib/nginx/modules/ngx_stream_module.so;

events {
  worker_connections 8192;
}

stream {
  upstream rancher_servers_http {
    least_conn;
    server 192.168.0.80:80 max_fails=3 fail_timeout=5s;
    server 192.168.0.110:80 max_fails=3 fail_timeout=5s;
  }

  upstream rancher_servers_https {
    least_conn;
    server 192.168.0.80:443 max_fails=3 fail_timeout=5s;
    server 192.168.0.110:443 max_fails=3 fail_timeout=5s;
  }

  server {
    listen 80;
    proxy_pass rancher_servers_http;
  }

  server {
    listen 443;
    proxy_pass rancher_servers_https;
  }
}
```