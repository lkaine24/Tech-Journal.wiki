## Download required files

[Windows Server 2019 ISO](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2019)

[VirtIO Drivers](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)

[Virtual Machine Manager](https://virt-manager.org/download/)

## Virtual Machine Manager

Install Virtual Machine Manager and launch it with `sudo virt-manager`

Go to File -> New Virtual Machine. Choose the 2019 ISO you just downloaded

![image](https://user-images.githubusercontent.com/54637271/161396133-ce23457d-c106-4773-8c23-6dd1587c460b.png)

## Creating VM on virt-manager

On step 3:

- **CPUs: 2**

- **RAM 4096 MiB:**

On step 4:

- Click "Manage" and create a new raw volume with 20-25 GB of storage space. Then choose the volume

On step 5:

- Check "Customize configuration before install" then click finish

## Customizing VM on virt-manager

You will need 3 disks, 1 VirtIO, and 2 SATA disks.

![image](https://user-images.githubusercontent.com/54637271/161396336-1ea27976-b935-40ba-839d-c24e3af7d64b.png)

**VirtIO:**

![image](https://user-images.githubusercontent.com/54637271/161396364-5d311449-8b49-43e8-a573-13e35df3b67a.png)

**SATA CDROM 1**

![image](https://user-images.githubusercontent.com/54637271/161396403-429001d1-f260-4660-a51c-bd01d17bf445.png)

**SATA CDROM 2** 

![image](https://user-images.githubusercontent.com/54637271/161396412-15c6b832-2c25-42e3-b280-251be4a679cc.png)

Make sure the NIC's device model is virtio

![image](https://user-images.githubusercontent.com/54637271/161396425-f30eea27-db13-426a-97de-892a85f9f218.png)

## Windows Server 2019 Installer

Choose the custom installation option. Load the following drivers:

- NetKVM -> 2k19 -> amd64
- viostor -> 2k19 -> amd64
- vioscsi -> 2k19 -> amd64

Finally, install Windows on Drive 0. 

## Configuring Windows Server 2019

Complete the following checklist:

- Set timezone to EST
- Set updates to manual
- Run `Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP`
- Goto Start->Settings, search for Remote Desktop, and check the box for allowing remote connections
- Run `Set-ExecutionPolicy Unrestricted`
- Find the virtio drivers, they should be on another drive called `virtio-win-gt-x64`. Run through the installer
- In the same location should be an installer named `virtio-win-guest-tools`. Run through that installer as well
- Download the [cloudbase-init](https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi) installer and run through the installation. Check the "Run Cloudbase-Init service as LocalSystem."
- Finally check both options at the end of the installer to create an image as well as shutdown the VM when it is finished.

## Creating Windows Server 2019 Instance on Openstack

Upload the image created by sysprep to Openstack:

```
openstack –-insecure image create -–disk-format raw -–min-disk 20 -–min-ram 512 -–file <path-to-image> win2k19
```

Create an instance with the image:

```
openstack --insecure server create --flavor m1.medium --image win2k19 --network SYS350 --key-name sys350 "Windows Server 2019"
``` 

Attach a Security Group to the instance:

```
openstack --insecure server add security group win2k19 sys350
```

Associate a floating IP to this instance through the GUI

Get the admin password using nova:

`nova --insecure get-password "Windows Server 2019" 2>/dev/null | base64 -d | openssl rsautl -decrypt -inkey keys/sys350.key`

Use an RDP client such as Remmina to RDP into your Windows Server Instance

## Reflection

This was much more tedious than deploying Windows Server 2019 on vSphere. All you had to do was download it via wget into the datastore and you were pretty much good to go. To prep the image for OpenStack, there were several installers that you have to run through to get the image prepped. It wasn't difficult, it just took longer than it would on vSphere.