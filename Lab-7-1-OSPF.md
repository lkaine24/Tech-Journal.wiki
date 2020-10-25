**Start OSPF on router**

`(config)#router ospf <instance number>`

For example:

`(config)#router ospf 1`

**Advertise directly connected networks**

`(config-router)#network <network address> <wildcard_mask> area 0`

For example: 

`(config-router)#network 192.168.1.0 0.0.0.255 area 0`

