## Adding VCSA and Server 2019 ISO's to datastore 2

SSH into super: `ssh root@super6.cyber.local`

Navigate to datastore 2: `cd /vmfs/datastore2-super6`

Use wget to grab the Windows server ISO and the VMware ISO

`wget http://192.168.3.110/VMware-VCSA-all-7.0.0-15952498.iso`

`wget http://192.168.3.110/SW_DVD9_Win_Server_STD_CORE_2019_1900.4_64Bit_English_DC_STD_MLF_X22-29333.ISO`

Ensure that they have uploaded successfully by checking the datastore browser

![image](https://user-images.githubusercontent.com/54637271/151849610-8b416a9a-988d-48cb-959c-6cb1db7de73c.png)

## Configure Windows Server

Register the VM on the VMNetwork

Give it the following specs:

* Name: ad350-yournamehere
* OS: Windows Server 2016
* CDROM: Windows server ISO you downloaded earlier
* Specs: 2 CPU, 4 GB RAM, 40 GB thin provisioned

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

Create DNS records for the following machines:

![image](https://user-images.githubusercontent.com/54637271/151853140-1fd5ca42-88c8-4ac4-8452-e217666a94d0.png)

Make sure they have PTR records created as well.

## Vcenter

Very important!!! -- Before moving forward change MGMT's DNS server to 10.0.17.4. This is required for the vcenter installation to succeed.

Edit MGMT's VM settings so that the CDROM points to the vcenter ISO you grabbed earlier. Make sure to connect it.

Mount the ISO with the following command: `sudo mount /dev/cdrom /mnt`

Navigate to the installer's directory with the following command: `cd /media/useraccounthere/VMware VCSA/vcsa-ui-installer/lin64`

Run the installer script: `./installer`

You will see something like this

![image](https://user-images.githubusercontent.com/54637271/151853945-6009ac9a-86d2-4cbe-96f4-eb1a664ac986.png)

Navigate through the installer and give it the following settings

![image](https://user-images.githubusercontent.com/54637271/151888519-905d36c1-b31d-4ab9-9125-f06868abb1bc.png)

Once that's done, continue to the 2nd stage and give it the following settings

![image](https://user-images.githubusercontent.com/54637271/151888587-723b3edb-0b9c-4080-b785-c8cdd90821ee.png)

Go to https://vcenter.yourname.local:5480 to access the management console

On the left-hand side, click updates. Choose the most recent update and click "stage and install"

Log back into vsphere

Right click on vcenter.yourname.local and click "new datacenter". Call it "SYS350"

Right click on your new datacenter and add a new host with the following settings:

![image](https://user-images.githubusercontent.com/54637271/151889128-2bd8edd3-2d0c-4364-88ba-1a910452ad0e.png)

Go to Vsphere's menu and click on Licenses. Then click add. Add a license for center first.

Then click on the assets tab and assign a license for vcenter

Do the same for vsphere

## Integrating Active Directory

Ensure that AD's time is synchronized with pool.ntp.org

`w32tm /query /source`

If the output isn't pool.ntp.org, run the following command:

`w32tm.exe /config /manualpeerlist: pool.ntp.org /syncfromflags:manual /update`

Then update with `w32tm /config /update`

Go to the menu of vsphere and click "administration"

Click on Configuration under Single SIgn On, then Active Directory Domain. Click "Join AD"

Enter your AD's info

Reboot vcenter

Go back to the administration menu and click "configuration"

Click "Identity provider" and add an identity source as Active Directory

Set it as the default identity source

Click on Users and Groups

Click Groups, then Administrators

Add a member from lucas.local, and add "domain admins" to it

To make sure it worked, log in as a domain admin

## Reflection

In this lab, I learned how to install vcenter create a datacenter, add a host to a datacenter, license hosts, and integrate vsphere with active directory. I didn't have any particular trouble with this lab, it was just a lot of waiting around. 




