**Commands to configure PAT with explanation**

This is the command that creates the public address pool for NAT:

`(config)#ip nat pool <name of pool> <First IP> <Last IP> netmask <subnet mask>`

Create access-list to permit desired networks to be able to use the public IP address:

`(config)#access-list <desired number> permit <network id> <wildcard mask>`

Assign pool and access rule to interface:

`(config)#ip nat inside source list <access list number> pool <NAT pool> overload`

To show NAT translations table:

`#show ip nat translations`

**Using Simulation Mode and protocol filters in Packet Tracer**

Simulation mode is used to visualize the travel of packets throughout a network. You can see how they travel step by step so it can be a great help for troubleshooting. You can also edit the packet filter to specify which packets you want to visualize. You can further specify by ipv4 or ipv6.