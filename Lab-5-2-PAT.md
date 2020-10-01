**Commands to configure PAT**

Create address pool:

`(config)#ip nat pool <name of pool> <First IP> <Last IP> netmask <subnet mask>`

Create access-list:

`(config)#access-list <desired number> permit <network id> <wildcard mask>`

Assign pool and access rule to interface:

`(config)#ip nat inside source list <access list number> pool <NAT pool> overload`

To show NAT translations table:

`#show ip nat translations`