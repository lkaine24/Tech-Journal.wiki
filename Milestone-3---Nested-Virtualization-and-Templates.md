## Add DNS records

Create DNS records for:

* nested1: 10.0.17.20
* nested2: 10.0.17.30
* nested3: 10.0.17.40

## Deploy OVF Template

Go to http://192.168.3.110/ova/ and download the ESXI ova.

In Vcenter, deploy the OVF Template with the following settings:

![image](https://user-images.githubusercontent.com/54637271/151997746-c5c8b8d5-692c-4035-94a9-e5db83f34ce0.png)

Deploy the OVA 2 more times using IP's for nested2 and nested3

Edit the 350-internal vswitch to have the following settings:

![image](https://user-images.githubusercontent.com/54637271/151999460-613f3d2e-0e0f-404d-a100-1c7d10ddb0c7.png)

Power on each nested node

Add host to SYS350. Nested1, 2, and 3's config should look similar to the screenshot below

![image](https://user-images.githubusercontent.com/54637271/152001855-88929c60-a79e-4dd3-9850-bd293314e305.png)

## Creating an OVA

Upload an Ubuntu VM to datastore2

Create a new VM on vsphere, choose the ubuntu iso as CDROM

sec350-internal network

The rest are defaults

Run through the Ubuntu installation

Install open-vm-tools and perl. Then power down and point CDrom to the host device

Take a snapshot

Convert the VM into an OVA by navigating here:
![image](https://user-images.githubusercontent.com/54637271/152010087-076b1155-e5e4-456c-9d6c-beeda1d1591e.png)
