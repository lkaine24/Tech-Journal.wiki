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

Change hostname to super\<your_number\>

Change Custom DNS Suffix to cyber.local

You can now access the esxi web GUI by navigating to https://super\<your_number\>.cyber.local


