## Connecting to SMB Share

Execute the following commands:

`sudo apt-get install cifs-utils`

`mkdir super6`

`sudo mount -t cifs -o user=super6,vers=1.0 //192.168.3.10/super6 super6`

![image](https://user-images.githubusercontent.com/54637271/156082647-cdd698e7-1bb0-4e3d-b5e3-4fc78745a4a6.png)

To view the drive, you can use smbclient

`sudo smbclient //192.168.3.10/super6 -U super6`

## Adding an NFS Share

Right-click on SYS350

Navigate to Storage -> New Datastore

Run through the prompts

- server 192.168.3.10
- hosts super6.lucas.local
- folder /volume1/super6

## Deploy template to supermircro

Right click on SYS350 and then deploy template

Deploy the ovf template using the URL: http://192.168.3.110/ova/xubuntu.21.10.2022.base.ova

Make sure to thin provision

## Role Based Access Control

Right-click sys350, then click new folder -> new vm and templates folders

Name it rbac

Create 4 new folders:

- alice
- bob
- charlie
- shared-vms

Then go into Active Directory and create 2 new groups:

- sys350-power-user
- sys350-restricted-user

Add alice to the power user group

Add bob and charlie to the restricted user group

Adjust permissions on alice folder

User group sys350-power-user, role is virtual machine power user (sample)

Adjust permissions on bob and charlie folder

User group sys350-restricted-user, role is virtual machine console user

## Cloning role

Go to the vcenter menu and click on administration

Navigate to roles

Clone the role

Edit it to remove power on and off permissions

Save it and go back to the charlie folder, edit the permissions so that it is using your new role