**Setting NAT interfaces**

To set nat inside on CLI of router,

`(config)#interface fastethernet <desired interface>`

`(config-if)#ip nat inside`

`(config-if)#exit`

To set nat outside on CLI of router,

`(config)#interface fastethernet <desired interface>`

`(config-if)#ip nat outside`

`(config-if)#exit`

**Creating Static NAT rule**

`(config)#ip nat inside source static <private IP> <public IP>`

For example, if one of my servers had a private address such as 192.168.1.2, but I wanted it to be accessed by a public IP address such as 50.0.0.1 I would type:

`(config)#ip nat inside source static 192.168.1.2 50.0.0.1`