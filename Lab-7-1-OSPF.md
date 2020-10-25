**Start OSPF on router**

`(config)#router ospf <instance number>`

For example:

`(config)#router ospf 1`

**Advertise directly connected networks**

`(config-router)#network <network address> <wildcard_mask> area 0`

For example: 

`(config-router)#network 192.168.1.0 0.0.0.255 area 0`

To find wildcard mask, subtract every octet from 255. So a /19 (255.255.224.0) wildcard mask would be 0.0.31.255



