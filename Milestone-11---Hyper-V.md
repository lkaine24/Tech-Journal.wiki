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

## Create and configure PFsense

## Import and Configure Windows 11 Host