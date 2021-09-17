## Nginx Load Balancer

First install nginx

`sudo apt install nginx`

Then navigate to /etc/nginx/conf.d and create a file named "loadbalancer.conf". Include the following in the file:

```
upstream backend {
	server 10.0.5.100;
	server 10.0.5.101 backup;
}
	
server {
	listen 80;

	location / {
		proxy_pass http://backend;
	}
}
```

Then check to make sure that the configuration has no errors by running the command:

`sudo nginx -t`

## Keepalived

Install keepalived

`sudo apt install keepalived`

Create configuration file located at /etc/keepalived/keepalived.conf and place the following into the file:

```
global_defs {
  router_id nginx
}

vrrp_script check_nginx {
  script "/bin/check_nginx.sh"
  interval 2
  weight 50
}

vrrp_instance VI_01 {
  state MASTER
  interface ens160
  virtual_router_id 150
  priority 110

  virtual_ipaddress {
    10.0.6.10/24
  }
  track-script {
    check_nginx
  }
  authentication {
    auth_type AH
    auth_pass secret
  }
}
```

Restart both nginx and keepalived

```
sudo systemctl restart nginx
sudo systemctl restart keepalived
```