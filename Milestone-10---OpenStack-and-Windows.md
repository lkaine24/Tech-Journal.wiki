### Download required files

[Windows Server 2019 ISO](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2019)

[VirtIO Drivers](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)

[Virtual Machine Manager](https://virt-manager.org/download/)

### Virtual Machine Manager

Install Virtual Machine Manager and launch it with `sudo virt-manager`

Go to File -> New Virtual Machine. Choose the 2019 ISO you just downloaded

![image](https://user-images.githubusercontent.com/54637271/161396133-ce23457d-c106-4773-8c23-6dd1587c460b.png)

### Creating VM on virt-manager

- On step 3:

**CPUs: 2**

**RAM 4096 MiB:**

- On step 4:

Click "Manage" and create a new raw volume with 20-25 GB of storage space. Then choose the volume

- On step 5:

Check "Customize configuration before install" then click finish

### Customizing VM on virt-manager

You will need 3 disks, 1 VirtIO, and 2 SATA disks.

![image](https://user-images.githubusercontent.com/54637271/161396336-1ea27976-b935-40ba-839d-c24e3af7d64b.png)

VirtIO -

![image](https://user-images.githubusercontent.com/54637271/161396364-5d311449-8b49-43e8-a573-13e35df3b67a.png)

SATA CDROM 1 -

![image](https://user-images.githubusercontent.com/54637271/161396382-35497715-b06e-4ce7-b3db-201f843ea9ff.png)

SATA CDROM 2 - 



### Configuring Windows Server 2019

### Creating Windows Server 2019 Instance on Openstack