In CentOS8, network.service no longer exists. This new service is called Network Manager, and nmcli directly impacts this service.

You can do many things with nmcli, like change your hostname, the status of your network, turning your connection on and off, and much more.

To change your hostname, enter "nmcli general hostname example_hostname"

To turn the network off and on enter "ncmli networking on" or "nmcli networking off"

To check the status of the network you can use "nmcli networking connectivity interface_name"

To change your IP address use the command "nmcli con mod ens192 ipv4.addresses desired_ip/subnet_mask"

You can also change your ipv6 address with that command by changing ipv4.addresses to ipv6.addresses.

There are many commands and uses for nmcli, but these are the main ones. 

Source:https://developer.gnome.org/NetworkManager/stable/nmcli.html