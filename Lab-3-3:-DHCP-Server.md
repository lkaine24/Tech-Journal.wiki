**How to Create Pools**

Go to Services tab on DHCP server

Click on DHCP

Enter Pool name, Default gateway, DNS server (if applicable), start IP, Subnet mask, maximum amount of users, and 0.0.0.0 for TFTP and WLC addresses

Click "Add"

**Working with serverPool**

serverPool is the default pool and cannot be removed

Usually used for VLAN1 and is disabled by default

Should change last octet to .100

**Assigning ip helper addresses**

Go to multilayer switch or router cli tab

Get to config interface

`interface vlan <vlan number>`

`ip helper-address <DHCP IP>`

Press enter

**Issues I encountered**

N/A