**Commands to configure PAT**

This is the command that creates the public address pool for NAT:

`(config)#ip nat pool <name of pool> <First IP> <Last IP> netmask <subnet mask>`

Create access-list to permit desired networks to be able to use the public IP address:

`(config)#access-list <desired number> permit <network id> <wildcard mask>`

Assign pool and access rule to interface:

`(config)#ip nat inside source list <access list number> pool <NAT pool> overload`

To show NAT translations table:

`#show ip nat translations`

**