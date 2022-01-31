## Adding VCSA and Server 2019 ISO's to datastore 2

SSH into super*

Use wget to grab the Windows server ISO and the VMware ISO

Ensure that they have uploaded successfully by checking the datastore browser

![image](https://user-images.githubusercontent.com/54637271/151849610-8b416a9a-988d-48cb-959c-6cb1db7de73c.png)

## Configure Windows Server

Register the VM on the VMNetwork

Fully update the system by going to settings -> updates -> check for updates. Reboot if necessary

Then set updates to manual after the windows installation has updated fully.

Set the system time to be in EST by going to settings -> date & time. You can change the timezone here.

Install VMWare tools

![image](https://user-images.githubusercontent.com/54637271/151850352-efac8e11-f5d9-4517-811e-9d4b39166770.png)

Sysprep the system by running the following [script](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1)

If the script fails reboot and run the last line again.

Power the system off.

Change the network adapter to 350-internal

Change the CDROM to host device and make sure to connect

Change your hostname to ad350-yournamehere

Install ADDS/DNS with remote management tools

Begin networking windows server.

* IP: 10.0.17.4/24
* Gateway: 10.0.17.2
* DNS: 10.0.17.2
* Domain Name: yournamehere.local

Add a new user called yournamehere.adm, make it a member of Domain Admins and Enterprise Admins Group. 
