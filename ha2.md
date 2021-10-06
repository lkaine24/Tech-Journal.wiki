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
  state BACKUP
  interface ens160
  virtual_router_id 150
  priority 100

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

Start and enable nginx and keepalived

```
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl start keepalived
sudo systemctl enable keepalived
```

## Configuration Files
[keepalived-ha2.conf](https://github.com/lkaine24/Tech-Journal/blob/master/docs/SEC440/week3/keepalived-ha2.conf)

[nginx-load-balancer.conf](https://github.com/lkaine24/Tech-Journal/blob/master/docs/SEC440/week3/nginx-load-balancer.conf)