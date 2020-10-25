**To send default route to other routers in area**

`default-information originate`

**To advertise all known OSPF routes**

`redistribute ospf 1`

**To define router instance**

`router bgp <AS_Number>`

**To identify peers**

`neighbor <ip of peer> remote-as <number of peer>`

**Advertise Networks**

`network <network address> mask <network mask>`