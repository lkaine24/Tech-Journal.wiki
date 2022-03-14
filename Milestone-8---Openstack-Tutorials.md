Lucas Kaine
Professor Paden
SYS350
8 March 2022

## Tutorial 2

- List all projects
microstack.openstack server list –all-projects

![image](https://user-images.githubusercontent.com/54637271/158245684-51b27de3-c1fe-406a-9bbc-b561780ec873.png)

- Alias
sudo snap alias microstack.openstack openstack

![image](https://user-images.githubusercontent.com/54637271/158245759-6b22e51d-ae81-4874-959e-bbdfb2da1c82.png)

- Getting SQL password

![image](https://user-images.githubusercontent.com/54637271/158245938-3ffc995d-d653-461d-ae3c-2b7a1451d76a.png)

- List rabbitmqctl queues

![image](https://user-images.githubusercontent.com/54637271/158246019-b7aaa74d-5f44-4fe1-a877-29ab189b9d16.png)

- Get root password
sudo snap get microstack config.credentials.keystone-password

- Download OpenStack RC File

![image](https://user-images.githubusercontent.com/54637271/158246071-9a75c4b8-dd91-44af-9681-9635ba17e1b0.png)

- Unalias

![image](https://user-images.githubusercontent.com/54637271/158246093-b9e128d2-80e9-4bcf-8a66-474798ec866a.png)

- Install openstackclients

![image](https://user-images.githubusercontent.com/54637271/158246199-8df89ccc-0e55-4fce-9d30-9650b3f58078.png)

- Before setting up environment variables make sure to add the authentication URL to admin-openrc.sh

![image](https://user-images.githubusercontent.com/54637271/158246228-e0141469-c612-444d-8d45-35a857de6687.png)


- Set environment variables

![image](https://user-images.githubusercontent.com/54637271/158246281-8f7b6141-ed2b-48f2-b65e-7e03d7b28cc5.png)

- Insecure server list. Not showing anything because I have no instances up and running just yet

![image](https://user-images.githubusercontent.com/54637271/158246316-9b068779-eb4b-471e-ba40-9ece238cbc68.png)


## Tutorial 3 “Services”

- To list registered openstack services

![image](https://user-images.githubusercontent.com/54637271/158246527-075346a6-3441-4ef0-bf22-e54d7caff5d8.png)

- To list all users

![image](https://user-images.githubusercontent.com/54637271/158246614-277bff19-32e4-4918-8461-d7298fcfb407.png)

- List all images uploaded to Glance

![image](https://user-images.githubusercontent.com/54637271/158246756-0ee553a6-7090-4abb-a514-7520e4ebad15.png)

- List all virtual networks created by Neutron

![image](https://user-images.githubusercontent.com/54637271/158246815-1e79955c-146f-4d0c-9a17-0f30107565ca.png)

- List all hypervisors managed by Nova

![image](https://user-images.githubusercontent.com/54637271/158246870-25a016c5-9d03-4c9f-ad08-82d07ac0b72b.png)

- List all volumes created by Cinder

![image](https://user-images.githubusercontent.com/54637271/158246921-0d48564c-9e6c-421a-82e4-23de49565764.png)

## Tutorial 4 - Dashboards

- Change admin password

To change the admin’s password, head to https://10.20.20.1. Login and click on “admin” in the top right corner of the page, then click settings. Click change password on the left side of the page and enter a new admin password. When you make these changes you have to source the admin-openrc.sh file again.

Then run the following command:

`source ~/Downloads/admin-openrc.sh`


- Project settings

API Access - API endpoint information
Compute - Instance access
Volumes - Storage access
Network - Network access

- List all running instances inside of the admin project

![image](https://user-images.githubusercontent.com/54637271/158247114-ef5efc48-5668-4299-9f5e-4c842276a991.png)

- Admin panel has 5 sections

Overview - Metrics
Compute - Access to computer resources
Volume - Access to storage resources like volumes
Network - Access to networking such as RBAC
System - Access to global settings

- List all hypervisors

Admin -> Compute -> All Hypervisors

![image](https://user-images.githubusercontent.com/54637271/158247229-10fb8ee0-a04e-44f4-b730-7ccadc7584d9.png)

- Identity is grouped into 5 sections

Projects - Access to project accounts
Users - Access to user accounts
Groups - Access to user groups
Roles - Access to user roles
Application Credentials - Access to application credentials

- How to list all user accounts

Identity -> Users

![image](https://user-images.githubusercontent.com/54637271/158247358-8262c16b-e411-497c-8ffe-156c44d29129.png)


## Tutorial 5 Templates

- Upload Ubuntu 20.04 to Glance
openstack – insecure image create –disk-format qcow2 –min-disk 8 –min-ram 512 –file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img –public 20.04

![image](https://user-images.githubusercontent.com/54637271/158247499-08fcaf28-d906-4e3a-a55d-d8f3c4d81034.png)

- Upload Ubuntu 18.04 to Glance

![image](https://user-images.githubusercontent.com/54637271/158247546-e26f374f-c0f7-4ae2-852a-f5b8c588d653.png)

- Create flavor

![image](https://user-images.githubusercontent.com/54637271/158247607-c7efb98a-d75d-4d94-b942-83a35ba837cd.png)

- List flavors

![image](https://user-images.githubusercontent.com/54637271/158247633-41f59b59-e334-4bf8-9687-04f96441a1db.png)

