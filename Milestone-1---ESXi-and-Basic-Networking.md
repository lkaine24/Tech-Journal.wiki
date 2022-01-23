## Install ESXI

First, launch the Java application by clicking on remote-control -> console redirection

![console_redirection](https://user-images.githubusercontent.com/54637271/150691475-4258061e-349a-4d24-8c39-0d58d8b4f285.JPG)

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

## Reflection

Overall the hardest part of this lab was getting ESXI to install on the bare-metal supermicro. This is something that I haven't done in the past, so it definitely took up the majority of my time that I spent on this lab. At first I was trying to install it via the ipmi browser, but this was clunky and hard to navigate through. Launching the Java application, I found that it was much easier to use than the ipmi browser. It was simple to look at the virtual storage and quickly attach the ISO I needed.

One problem that I ran into soon after this was when I was attaching the ESXI ISO to supermicro. At first I forgot to "Plug in" the ISO before I rebooted, and I ran into a blank command line. I now know to always press that button before I try and boot ESXI for the first time.