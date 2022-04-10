## Install HyperV and Management Tools

Change your hostname to super#

Open up Windows Server Manager

Add Roles and Features:

![image](https://user-images.githubusercontent.com/54637271/162618454-f095feb5-589f-4520-a887-77c2cc0d9a87.png)

Navigate to Server Roles -> Hyper-V and install that role.

![image](https://user-images.githubusercontent.com/54637271/162618490-36289a9c-5406-4479-8498-2c4ad9429b3b.png)

## Configure HyperV Network

After the installation of the Hyper-V role, you will be able to launch Hyper-V Manager.

Launch the application and on the right-hand side under "Actions", you should see "Virtual Switch Manager". Click on it

You will need to add an internal and external switch in this interface if they both don't already exist.

Select "New virtual network switch". Create an external and internal switch. The external switch will have to have a connection to your external network, so make sure to select the proper interface.

![image](https://user-images.githubusercontent.com/54637271/162618672-4e0c6f65-232d-49cb-98eb-4e876a5f8edb.png)

## Install WAC

I have created the relevant documentation regarding the installation of Windows Admin Center [here](https://github.com/lkaine24/Tech-Journal/wiki/Windows-Admin-Center)

## Create and configure PFsense

Download the pfsense iso [here](https://www.pfsense.org/download/)

Create a new virtual machine by opening Hyper-V Manager, right-clicking on your Hyper-V host, and selecting new -> virtual machine

** Anything that I don't mention specifically can be left default **

In the Specify Generation step, select Generation 1

In the Installation Options step, select "Install an operating system from a bootable CD/DVD-ROM"

Select the pfsense ISO that you downloaded earlier

Once you finish, do not boot the VM until you've added another network interface. This will allow both the WAN and LAN interface to be assigned once pfsense is installed

After it is installed, assign the wan and lan interfaces like normal, and enable DHCP for the LAN subnet

## Create and Configure Windows 11 Host

Download the pfsense iso [here](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/)

Create a new virtual machine by opening Hyper-V Manager, right-clicking on your Hyper-V host, and selecting new -> virtual machine

** Anything that I don't mention specifically can be left default **

In the Specify Generation step, select Generation 1

In the Assign Memory step, give it at least 4 GB of memory

In the Configure Networking step, select the internal switch that you created earlier

In the Connect Virtual Hard Disk step, select the virtual hard disk included in the zipped Windows 11 download

After you finish with the New Virtual Machine Wizard, Windows 11 should boot normally and because you enabled DHCP earlier it will also pick up an IP address

## Reflection

Hyper-V was simple and quick to install. I have a bit of experience with Windows Server, so adding Hyper-V through server manager was a breeze. The most difficult part was setting up the Virtual Switches. It just took a bit of clicking around before I found the Virtual Switch Manager. Creating virtual machines is quick and easy, and no vmware-tools installation is needed.