**Modes and How to Traverse Them**

"Device_Name>" = User mode

"Device_Name#" = Admin mode

"Device_Name(config)#" = Config mode

To get from user mode to admin mode, type "enable" in the console and press enter

To get from admin mode to config mode, type "config" in the console while in admin mode and press enter

To exit any given mode, type "exit" in the console and press enter.

**How to Create VLANS on Switch**

In config mode type:
```
(config)#interface vlan <desired_number>
(config-if)#description <desired_description>
```

**How to Set Access and Trunk Ports Given a Range of Interfaces**

In config mode type:
```
(config)#interface range FastEthernet 0/x-y
(config-if-range)#switchport access vlan x
```

**How to Enable Routing on Multi-Layer Switches**

In config mode type:
```
(config)#ip routing (enables routing)
(config)#interface vlan <desired_vlan_number> (specify vlan to config)
(config-if)#ip address <ip_address> <subnet_mask> (set the ip address for vlan on a routing switch)
```