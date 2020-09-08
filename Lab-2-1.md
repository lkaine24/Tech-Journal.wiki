**Modes and How to Traverse Them**

"Device_Name>" = User mode

"Device_Name#" = Admin mode

"Device_Name(config)#" = Config mode

To get from user mode to admin mode, type "enable" in the console and press enter

To get from admin mode to config mode, type "config" in the console while in admin mode and press enter

**How to Create VLANS on Switch**

In config mode type:
```
(config)#interface vlan <desired_number>
(config-if)#description <desired_description>
```
