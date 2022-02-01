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

Create a specification for both ubuntu and centos VM's, by going to Policies and Profiles -> VM Customization Specifications

![image](https://user-images.githubusercontent.com/54637271/152016175-e4c642e3-aa4d-4e75-a221-e125fb2579a4.png)

Upload an Ubuntu VM to datastore2

Create a new VM on vsphere, choose the ubuntu iso as CDROM

sec350-internal network

The rest are defaults

Run through the Ubuntu installation

Install open-vm-tools and perl. Then power down and point CDrom to the host device

Take a snapshot

Convert the VM into an OVA by navigating here:
![image](https://user-images.githubusercontent.com/54637271/152010459-c3f13915-6844-400c-a8c1-6b2d39410ce6.png)

Go to the second tab in vsphere and edit your new OVA

Now right click on the OVA and choose "deploy from template"

![image](https://user-images.githubusercontent.com/54637271/152011759-4e18d9dc-e3d8-42f4-a6d4-8ed1942d064a.png)

Do the same thing again but with a CentOS ISO

## Reflection

In this lab I learned about nested virtualization and OVA templating. This lab was similar to the last one in that it was just a bit tedious and not overwhelmingly difficult. At first, I deployed some VM's straight from the OVA without creating a specification first. This could create problems for me in the future if I kept it that way, as every cloned VM would be configured with the same IP address. I made sure to create those specifications afterwards so that I wouldn't run into that problem down the road.