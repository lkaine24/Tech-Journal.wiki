## Domain and Project

### Set up IP Forwarding

`sudo sysctl -w net.ipv4.ip_forward=1`

### Create domain

`openstack --insecure domain create --description "Lucas' Domain" lucas`

### Update credentials with OpenStack

- Download the admin-rc.sh file from the OpenStack web application

Run the following command:

`source ~/Downloads/admin-openrc.sh`

### Create user with admin powers over the domain created earlier

`openstack --insecure user create --domain lucas --password <password> <admin_username>`

`openstack --insecure role add --domain lucas --user-domain lucas --user <admin_username> admin`

### Enable multi-tenancy

```
sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF

OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True

EOF

sudo snap restart microstack.horizon-uwsgi
```

### Create a project within the domain

`openstack --insecure project create --domain lucas SYS350`

### Give admin roles to administrator user over the project in the domain

`openstack --insecure role add --project SYS350 --project-domain lucas --user lucas-adm --user-domain lucas member`

`openstack --insecure role add --project SYS350 --project-domain lucas --user lucas-adm --user-domain lucas admin`

### Create keypair

OpenStack --insecure keypair create --private-key ~/Downloads/sys350.pem --type ssh sys350

## Network

### Create Network

![image](https://user-images.githubusercontent.com/54637271/160508338-d17ac288-3d1f-416c-be5e-05b159b07e3a.png)

### Create Subnet

![image](https://user-images.githubusercontent.com/54637271/160508489-801cb07c-ac12-4cfc-8232-1b5414a6e613.png)

### Create Router

![image](https://user-images.githubusercontent.com/54637271/160508548-e51b6dd0-ad99-460c-8af0-3028423cefb5.png)

### Set external router and adding a subnet to it

![image](https://user-images.githubusercontent.com/54637271/160506233-928459fa-9e4c-42d1-a9ba-705420889ade.png)

### Create security group

![image](https://user-images.githubusercontent.com/54637271/160508831-b961ea58-1e6e-452b-b4f5-26e29a5b2106.png)

### Add Rules

#### SSH

`openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol TCP --ingress SYS350_SecGroup --project SYS350 --project-domain lucas`

#### RDP

`openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 3389:3389 --protocol TCP --ingress SYS350_SecGroup --project SYS350 --project-domain lucas`

#### ICMP

`openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --protocol icmp --ingress SYS350_SecGroup --project SYS350 --project-domain lucas`

#### Output Example (SSH)
![image](https://user-images.githubusercontent.com/54637271/160508920-9d749971-5c87-4968-a495-1fe9ac1dba8b.png)

### Create Instance. If you want to add it to a project you HAVE to create the instance through the GUI

Make sure you DON'T add a volume

![image](https://user-images.githubusercontent.com/54637271/160511933-c93ddbed-4c42-40fe-9e61-952e5c97db73.png)

Continue through the installer, selecting the network SYS350, and the Security group that you created earlier

Create a keypair called sys350

![image](https://user-images.githubusercontent.com/54637271/160512010-33ceff76-f7ff-40af-b554-91ed7743242d.png)

### Assign floating IP

`IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')`

`openstack --insecure server add floating ip sys350-cirros $IP`

SSH into cirros machine you just created

![image](https://user-images.githubusercontent.com/54637271/160507521-c9faf8b5-e242-4f73-90f4-6d620806b507.png)

### Add image to glance

![image](https://user-images.githubusercontent.com/54637271/160512788-8ae6bab1-1e15-4286-bed1-cda2cdc21b0d.png)

## Reflection

This lab made me re-evaluate my opinion of OpenStack. If done through the command line, unscripted, then creating a domain, network, router etc. takes a long time. This fact really hit me when I tried to launch an instance inside a project through the command line. To my knowledge, and after a few attempts at doing so, it appears that the only way to add an instance to a project is by creating it through the web application itself. This means that it would not be possible to script adding an instance to a project, and it would always have to be done through the GUI. 

What caused me the most trouble was figuring out which commands I had to specify my domain and project for. I had to see the help page of every command I wanted to run before I did so to make sure I specified my domain and project when necessary. Although this isn't a huge problem, it made things a bit more tedious. 
