Lucas Kaine
Professor Paden
SYS350
8 March 2022

## Tutorial 2 - Components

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

# Tutorial 6 Identities

- Create domain

![image](https://user-images.githubusercontent.com/54637271/158247880-d70de0ea-1f86-4304-9500-b4d0c326d11e.png)

- List domains

![image](https://user-images.githubusercontent.com/54637271/158247938-b3ae3998-4235-4ef8-851b-80df5f845b37.png)

- Create admin user to manage identities

![image](https://user-images.githubusercontent.com/54637271/158248174-9ffe35cb-7589-420e-b4a7-5b688028b47b.png)

- Create role

![image](https://user-images.githubusercontent.com/54637271/158248837-f55f7c47-1791-45ba-90ca-d2d9a9c3de51.png)

- List roles

![image](https://user-images.githubusercontent.com/54637271/158249806-87dd2d74-da0c-4717-818c-9579440ef082.png)

- Create project

![image](https://user-images.githubusercontent.com/54637271/158250077-1e1bb92e-fd2e-4af1-af99-663bd81f8c25.png)

- List projects

![image](https://user-images.githubusercontent.com/54637271/158250160-49f8d87d-0d3f-4143-b7dc-f26df69fdd3e.png)

- Create user

![image](https://user-images.githubusercontent.com/54637271/158250333-5d9b185d-2d83-462d-bb59-d80e65ce57a4.png)

- List users

![image](https://user-images.githubusercontent.com/54637271/158250400-e37e940d-c79e-414f-b7b9-d890bed6fe20.png)

- Create group

![image](https://user-images.githubusercontent.com/54637271/158250732-8ba633b9-600d-4c97-9cb3-48aaa5df9cdc.png)

- List groups

![image](https://user-images.githubusercontent.com/54637271/158250887-2810a22a-0534-49e3-9270-5755b39969de.png)

- Add user to group

![image](https://user-images.githubusercontent.com/54637271/158251051-a6231fd8-89a1-45d2-b93d-914127e25d15.png)

- Assign member role to group on a project

![image](https://user-images.githubusercontent.com/54637271/158251397-d1e55929-2c27-40bd-8352-92a92f96765b.png)

- Assign roles

![image](https://user-images.githubusercontent.com/54637271/158251981-2542c51e-636c-48dc-8a5a-ecdf10359297.png)

# Tutorial 7 Multi-Tenancy

- Create key pair

![image](https://user-images.githubusercontent.com/54637271/158252418-e639dc7a-2a24-4f71-8ef3-774f22c904b2.png)

- List keypairs

![image](https://user-images.githubusercontent.com/54637271/158252534-24b6c3b6-7407-494a-8c9a-36231b177528.png)

# Tutorial 8 - Network

- Create network

![image](https://user-images.githubusercontent.com/54637271/158252941-8e56ba22-e20a-4279-b142-161214294693.png)

- List networks

![image](https://user-images.githubusercontent.com/54637271/158253067-93b8d630-1609-4bc3-acd9-e8f6dd58363e.png)

- Create subnet

![image](https://user-images.githubusercontent.com/54637271/158253360-24827945-8a26-4e21-8bb5-a884173d824b.png)

- List subnets

![image](https://user-images.githubusercontent.com/54637271/158253457-2a0dfde9-38a6-4fe9-902f-c100468ce734.png)

- Create router

![image](https://user-images.githubusercontent.com/54637271/158253584-6da6148b-a7a0-460b-ad74-da4052c30410.png)

- List routers

![image](https://user-images.githubusercontent.com/54637271/158253672-240c6122-c661-47af-9912-4cd958fd15f5.png)

- Set the external network as gateway for the router

![image](https://user-images.githubusercontent.com/54637271/158253838-0414e651-8d38-4b6b-9364-de0e9a4d8b97.png)

- Attach router to mysubnet

![image](https://user-images.githubusercontent.com/54637271/158253940-427702d6-ca29-43a8-9652-8b29eb558d1b.png)

- Allocate floating IP

![image](https://user-images.githubusercontent.com/54637271/158254112-fdb8b296-40a0-4088-b108-978342d6f10c.png)

- List floating IP's

![image](https://user-images.githubusercontent.com/54637271/158254190-1dbdd7c3-e86e-4b66-acd2-6530566ee8b6.png)

- Create security group

![image](https://user-images.githubusercontent.com/54637271/158254302-9572b264-36a7-4aea-9faf-bd63c11d5d89.png)

- List security groups

![image](https://user-images.githubusercontent.com/54637271/158254394-61540357-c125-4729-bf53-1bff6c20d9b5.png)

- Add rule to security group

![image](https://user-images.githubusercontent.com/54637271/158254612-00878b14-c305-4fd5-94fa-74feee63a0fc.png)

- List rules in security group

![image](https://user-images.githubusercontent.com/54637271/158254757-4168f6fd-53b1-4187-bdd3-9f518da9fbfe.png)

## Tutorial 9 - Instances

- Launch instance

![image](https://user-images.githubusercontent.com/54637271/158255176-9f11e576-37ed-4eb4-8a9c-5c0898173205.png)

- List instances

![image](https://user-images.githubusercontent.com/54637271/158255261-ae1cbf82-7777-4f2a-a3bb-0bbf8b393a9f.png)

- Associate floating IP

![image](https://user-images.githubusercontent.com/54637271/158255491-98dffb12-b5d3-4db2-8e8d-ada0f6d3e850.png)

- Set permissions for keypair

![image](https://user-images.githubusercontent.com/54637271/158255583-2c4e8922-b9a6-4acc-b935-e597e6c216ee.png)

- Attatch security group

![image](https://user-images.githubusercontent.com/54637271/158255802-73c44636-665c-418a-a6ab-6fa5b709d769.png)

- SSH to instance

![image](https://user-images.githubusercontent.com/54637271/158256037-c4739c45-1659-44fa-87ce-3f347dafbfd8.png)

- Delete instance

![image](https://user-images.githubusercontent.com/54637271/158256203-089e94af-cfca-421d-b2fb-c0b67890d0bb.png)

## Tutorial 12 - Teardown

**Disclaimer: I didn't actually execute these commands as I would like to keep my openstack installation if possible**

- First stop microstack

`sudo snap stop microstack`

- Then disable it

`sudo snap disable microstack`

- Uninstall microstack

`sudo snap remove --purge microstack`


