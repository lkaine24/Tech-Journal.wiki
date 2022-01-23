## Install ESXI

First, launch the Java application by clicking on remote-control -> console redirection

Then, get to the virtual storage page by clicking on Virtual Media

On this page, select "ISO File" in the drop-down for the logical drive type **MAKE SURE TO PLUG IN**

Reboot the machine and get to bios with f11. Pick the UEFI Virtual CDROM, then boot to the installer for ESXI

Install ESXI on the smallest drive you currently have attached. When it is finished, unplug the ISO and reboot the box

## Configure Management Network

Change IPv4 to static instead of dynamic

Change the default gateway to 192.168.3.250

Change Subnet mask to /24

Change IPv4 address to whatever address was assigned on the network sheet. In my case, it was 192.168.3.16

Change Primary DNS to 192.168.4.4 and Secondary to 192.168.4.5

Change hostname to super<your_number>

Change Custom DNS Suffix to cyber.local

You can now access the esxi web GUI by navigating to https://super<your_number>.cyber.local

## Configuring Datastores

Login to your ESXI Web GUI

Click on the "Storage" tab on the left hand side

Then click "New datastore"

Name it "datastore2-super<your_number>"

Choose VMFS6

Open the "Datastore browser" and create a new folder called "isos" within it

Within this directory, upload both a xubuntu iso and a pfsense iso

## Networking and VSwitches

Create a new internal switch named 350-internal

Add a port group and attach it to the sec350-internal switch you just created by selecting it in the "Virtual switch" dropdown

## Pfsense hardware configuration

Give it the following hardware specs:

2GB RAM

2 Network Cards (One on VM network other on sec350-internal)

Leave the rest as default

Make sure it's thin provisioned!

## Pfsense networking

Set WAN to IP provided in network sheet /24

Set LAN to 10.0.17.2/24

## mgmt hardware configuration

Give it the following hardware specs:

5GB of ram

2 CPU

30 GB Thin Disk provisioned

On VMNetwork for now

## mgmt networking

IP: 10.0.17.100/24

Gateway: 10.0.17.2

DNS: 1.1.1.1

Finish pfsense's configuration by going to http://10.0.17.2
